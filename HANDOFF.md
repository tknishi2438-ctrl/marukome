# マルコメ杯アプリ 引き継ぎメモ（最終更新 2026-12-23）

## プロジェクト概要
競馬仲間3人（西澤／髙坂／小出）で使う競馬ゲームアプリ。
- **マルコメ杯POG**（`pog.html`）… 指名馬育成ゲーム。ランキング／指名馬／レース結果／**コラム**／各種設定のタブ構成
- **G1三頭勝負**（`santozanmai.html`）… 毎週G1で3頭を選んでポイント対決

ユーザー（tknishi2438-ctrl）はアプリ運営者。毎週末、netkeibaのPOGページのスクリーンショットを3人分貼って
「レース結果更新して」と依頼してくるのが定期作業。

---

## ファイル構成
```
/Users/nishitk_apple/Claude/marukome/
  ├── index.html                トップページ（画像＋POG／三頭勝負バナー）
  ├── pog.html                  POGアプリ（コラム記事もこの中にHTML直書き）
  ├── santozanmai.html          G1三頭勝負アプリ
  ├── pog_race_history.csv      POG出走レース記録（ローカル控え。アプリは読まない）
  ├── HANDOFF.md                このファイル
  ├── top_2609_g1.png           ★現在使用中のトップ画像（秋G1版）
  ├── top_2609.png / top_2607_natsu.png / top_2607.png / top_2606.png / top_2605.jpg  旧画像
  ├── marukome-kun.png          マスコット全身（コラム見出し用）
  ├── marukome-kun_face.png     表情6種のシート（元画像）
  └── marukome-{normal,wink,smile,tehe,happy,serious}.png  表情を切り出した320×320
```
`.claude/launch.json` に `marukome`（`python3 -m http.server 8081`）を定義済み。
プレビューは必ず `preview_start {name:"marukome"}` → `http://localhost:8081/pog.html` で開くこと。
**`data:` URLで開くと相対パスの画像（マスコット）が全部壊れて見える**ので注意（実際には壊れていない）。

---

## インフラ
| 項目 | 内容 |
|------|------|
| ホスティング | GitHub Pages |
| URL | https://tknishi2438-ctrl.github.io/marukome/ |
| GitHub | https://github.com/tknishi2438-ctrl/marukome |
| データ保存 | Firebase Firestore（プロジェクト：marukome-cup） |
| ブランチ | `main` に直接コミット＆プッシュ |

### Firebase設定（コード内に埋め込み済み）
```
apiKey: "AIzaSyCxtkpZ-jVcjk7713SwvfGLn6XN5OE81Hs"
projectId: "marukome-cup"
```

### Firestoreのドキュメント構造
- **POG（現在シーズン）**: `db.collection('g1app').doc('pog_data')`
- **POG（アーカイブ）**: `db.collection('g1app').doc('pog_s31')` など回数ごと
- **POGメタ情報**: `db.collection('g1app').doc('pog_meta')` → `{ archives: [{round, title, archivedAt}] }`
- **三頭勝負**: `db.collection('g1app').doc('data')`

セキュリティルールは `allow read, write: if true;`（仲間内アプリ）。

---

# ★ 定期作業：レース結果の登録

## 全体の流れ
1. ユーザーが3人分のnetkeibaスクリーンショットを貼る（**前走しか写らないので取りこぼしに注意**）
2. **JRA全頭監査スクリプトを走らせて、Firestore未登録のレースを機械的に洗い出す**（下記）
3. 1着の馬があれば **万券ボーナス・レコードボーナスを確認**（下記）
4. Firestoreに `races` をPATCH、`nRId` を更新
5. `pog_race_history.csv` に追記
6. 再監査して0件を確認 → コミット＆プッシュ

## 監査スクリプト（これが本体。スクラッチパッドは消えるので毎回作り直す）
scratchpadに `common.py`（Firestore読み書きヘルパ）と本体を置き、
**`cat common.py body.py > run.py` で連結してから `python3 -I run.py`** で実行する。

> ⚠️ `python3 -I` は**スクリプトのあるディレクトリをsys.pathから外す**ので、
> `from common import load` は必ず失敗する。だから連結して1ファイルにする。

```python
# common.py
import urllib.request, json
KEY="AIzaSyCxtkpZ-jVcjk7713SwvfGLn6XN5OE81Hs"
BASE="https://firestore.googleapis.com/v1/projects/marukome-cup/databases/(default)/documents/g1app/pog_data"
def val(v):
    k=list(v.keys())[0]
    if k=="integerValue": return int(v[k])
    if k=="arrayValue": return [val(x) for x in v[k].get("values",[])]
    if k=="mapValue": return {kk:val(vv) for kk,vv in v[k].get("fields",{}).items()}
    if k=="nullValue": return None
    return v[k]
def enc(v):
    if isinstance(v,bool): return {"booleanValue":v}
    if isinstance(v,int): return {"integerValue":str(v)}
    if isinstance(v,str): return {"stringValue":v}
    if isinstance(v,list): return {"arrayValue":{"values":[enc(x) for x in v]}}
    if isinstance(v,dict): return {"mapValue":{"fields":{k:enc(x) for k,x in v.items()}}}
    raise TypeError(v)
def load():
    d=json.load(urllib.request.urlopen(BASE+f"?key={KEY}"))
    json.dump(d,open("pog_raw.json","w"),ensure_ascii=False)
    return {k:val(v) for k,v in d["fields"].items()}
```

```python
# audit body（4並列。全頭で約4秒）
import re
from concurrent.futures import ThreadPoolExecutor
S=load(); horses=S["horses"]; races=S["races"]
O={o["id"]:o["name"] for o in S["owners"]}
have={(r["horseId"], r["date"].replace("/","-")) for r in races}
ROW=re.compile(r'(\d{4})年(\d{1,2})月(\d{1,2})日 (\S{1,6}) (.{2,24}?) (芝|ダ|障芝|障ダ)(\d+) (\S+) (\d+) (\d+) (\S+) ')
def get(h):
    req=urllib.request.Request(h["jraUrl"],headers={"User-Agent":"Mozilla/5.0"})
    t=urllib.request.urlopen(req,timeout=30).read().decode("shift_jis","replace")
    return h,re.sub(r"\s+"," ",re.sub(r"<[^>]+>"," ",t))
n=rows=0
with ThreadPoolExecutor(4) as ex:
    for h,tt in ex.map(get,[h for h in horses if h.get("jraUrl")]):
        for m in ROW.finditer(tt):
            y,mo,da,ba,rn,sf,di,cd,hd,pop,fin = m.groups()
            rows+=1; dt=f"{y}-{int(mo):02d}-{int(da):02d}"
            if (h["id"],dt) not in have:
                n+=1; print(dt,O[h["ownerId"]],h["name"],ba,rn.strip(),f"{sf}{di}",hd+"頭",pop+"人気","→",fin+"着")
print("JRAの行数",rows,"／登録",len(races),"／未登録",n)
```

> ⚠️ **jraUrl未登録の馬は監査に出てこない。** デビュー戦はスクショで必ず拾うこと
> （実例：ベルオナチュレルの12/19新馬戦）。

### ⚠️ 正規表現で踏んだ罠（2回踏んだ）
- **レース名を `(.+?)` にしてはいけない。** ページ上部の生年月日（例「2024年1月9日」）から
  マッチが始まり、`.+?` が血統・賞金のかたまりを全部飲み込んで壊れたデータを出す。
  → **`(.{2,24}?)` のように長さで縛る**こと。場も `(\S{1,6})` で縛る。
- ダート表記は JRAでは **`ダ1400`（「ダート」ではない）**。`(芝|ダ|障芝|障ダ)` にすること。

### ⚠️ JRAの成績表は反映が遅れる（週明け火曜ごろまで）
日曜開催の翌日に監査すると、**出走レース表にまだ当日の行がない**ことがある。
そのときは同じページの **「出走・出馬投票履歴」欄**に結果が出ている：
```
... | 12月5日 | 12月6日 | - | - | - | - | 阪神4 | レース | -7着 | - | ...
```
8つの日付カラムに対して8つの結果セルが並ぶ構造。何番目のセルかで日付が決まる。
ここで「どの競馬場の第何レースで何着か」を特定し、
**レース名・頭数・払戻はnetkeibaで裏取り**する（下記）。

### netkeibaでの裏取り手順
CORSプロキシ `https://r.jina.ai/` 経由で取得する（他のプロキシは全滅）。
```bash
# その日の全レースID一覧
curl -s "https://r.jina.ai/https://race.netkeiba.com/top/race_list.html?kaisai_date=20261205" -o k.txt
grep -oE "race_id=[0-9]{12}" k.txt | sort -u
# race_id = 年(4) + 場(2) + 回(2) + 日(2) + R(2)
#   場コード: 01札幌 02函館 03福島 04新潟 05東京 06中山 07中京 08京都 09阪神 10小倉
# レース結果＋払戻
curl -s "https://r.jina.ai/https://race.netkeiba.com/race/result.html?race_id=202609050104" -o r.txt
grep -nE "^\| *(単勝|馬連|馬単|複勝) " r.txt     # 払戻
grep -oE "^\| [0-9]+ \| [0-9]+ \| [0-9]+ \| \[[^]]+\]" r.txt   # 着順一覧（頭数の確認に使う）
```

---

## ⚠️ レースデータのフィールド構造（間違えると画面に出ない）
`races` 配列の各要素は `pog.html` がそのまま `S.races` として使う。
**必ずこのフィールド名・型で登録すること**（`raceName`/`result` ではない）：
```json
{
  "id": 75,                    // integer。nRIdの現在値から連番
  "horseId": 1,                // integer。horses配列のid
  "date": "2026/12/13",        // string "YYYY/MM/DD"（スラッシュ区切り）
  "name": "阪神JF(G1)",         // string。レース名（格付けは()付きで含める慣習）
  "grade": "G1",               // G1|G2|G3|OP|flat|maiden|newface
  "region": "JRA",             // JRA|local|overseas
  "place": "9",                // string！
  "confirmed": true,           // boolean
  "sp_record": false, "sp_tansho": false, "sp_umaren": false,
  "sp_umatan": false, "sp_derby": false, "sp_g1x2": false
}
```
登録後は `nRId` を「最後のid+1」に更新する。
PATCHは `?key=<APIKEY>&updateMask.fieldPaths=races&updateMask.fieldPaths=nRId`。
読み込み時の `updateTime` を `&currentDocument.updateTime=` に付けると、その間に誰かがアプリで保存していた場合に上書きせずエラーで止まる。

### gradeの対応表
| 画面表記 | grade |
|---|---|
| 2歳新馬 | `newface` |
| 2歳未勝利 | `maiden` |
| ◯◯賞(1勝クラス) | `flat` |
| クローバー賞(OP) / アイビーS(L) | `OP` |
| 重賞 | `G1` / `G2` / `G3` |

### ⚠️ 着順（place）の登録値
`"10"` や `"13"` など9を超える数字を入れてはいけない（アプリの選択肢にない）。
- 1〜8着 → `"1"`〜`"8"`
- 9着以下（最下位を除く）→ `"9"`（0pt）
- **最下位（ドンジリ）→ `"last"`（−3ptペナルティ）** 頭数と着順を必ず見比べる
- 競走中止 → `"99"`（−3pt）／競走除外・取消 → `"98"`（0pt）

（実例：ユタライト13頭立て13着を`"13"`で登録しかけた→`"last"`が正解。
　ジーティーギャングの8頭立て7着は最下位ではないので`"7"`。）

### ⚠️ 万券ボーナス（単勝・馬連・馬単）の適用条件
**指名馬が1着になったときだけ**確認・適用する（ユーザー確認済み 2026-07-27）。
2着以下なら馬連・馬単に絡んでいても対象外で、払戻を見る必要すらない。
1着のときだけレース結果ページの払戻を見て、単勝・馬連・馬単がそれぞれ10,000円以上かを確認し、
該当すれば `sp_tansho` / `sp_umaren` / `sp_umatan` を true にする。

### ⚠️ レコード勝ちの確認（1着のときのみ）
レコードは勝ち馬にしか付かないので、**1着のときだけ**確認すればよい。
馬ページの出走履歴にはレコード表記が出ないので、netkeibaのレース結果ページで確認する。
（実例：2026/07/05 ショウナンガレオンの函館2歳新馬1着はレコード勝ちで+5pt）

### ⚠️ netkeibaのグループページは使えない
netkeibaのPOGグループ（group_id=112540）は**第31回のもの**。第32回の馬とは別。
`pog-race-scraper` スキルは現状使えない。情報はスクショ＋JRA＋netkeibaレース結果から取る。

---

# 現在のデータ状態（2026-12-23時点）

| 項目 | 値 |
|------|-----|
| シーズン | **第32回**（2026-06-13 〜 2027-05-30） |
| レース数 | **74件**（id 9〜82、`nRId`: 83）※id 1〜8は欠番 |
| 指名馬 | 45頭（id 1〜15 西澤／16〜30 髙坂／31〜45 小出） |
| JRAリンク | 38頭登録済み・**7頭未登録**（いずれも未デビュー） |

## 順位（2026-12-23）
| 順位 | 指名者 | ポイント | 勝ち上がり | 未デビュー |
|---|---|---|---|---|
| 1位 | 小出 | **63pt** | 3頭 | 6頭 |
| 2位 | 西澤 | **60pt** | 7頭 | 2頭 |
| 3位 | 髙坂 | **53pt** | 6頭 | 4頭 |

**首位から3位まで10pt差。首位と2位は3pt差の大接戦。**

### 馬別ポイント上位
| pt | 馬名 | 指名者 | 内訳 |
|---|---|---|---|
| 53 | ショウナンガレオン | 小出 | 新馬1着(8)＋レコード(5)＋札幌2歳S・G3 1着(20)＋東スポ杯・G2 2着(20) |
| 25 | ゴールデンプロミス | 髙坂 | 未勝利1着(5)＋ラジオNIKKEI杯京都2歳S・G3 1着(20) |
| 13 | インカルナータ | 西澤 | 新馬1着(8)＋馬単万券(5) |
| 10 | ラガリーガ | 西澤 | 未勝利1着(5)＋レコード(5) |

## 未デビュー12頭（ここから順位がひっくり返る可能性あり）
| 指名者 | 馬名 | 父 × 母 | jraUrl |
|---|---|---|---|
| 西澤 | ククイプカ | マカヒキ × **アパパネ** | 済 |
| 西澤 | アステリアドンナ | エピファネイア × ― | 未 |
| 髙坂 | ラトナジャーラ | サートゥルナーリア × **シンハライト** | 済 |
| 髙坂 | スターリーフライト | コントレイル × ヤングスター | 済 |
| 髙坂 | サルティリア | サートゥルナーリア × ― | 未 |
| 髙坂 | レヴェレーター | エピファネイア × ― | 未 |
| 小出 | オールシティキング | **Flightline** × セルフレスリー | 済 |
| 小出 | ベラジオパンテーラ | キズナ × ダイワダッチェス | 済 |
| 小出 | リーベスグルース | キタサンブラック × ― | 未 |
| 小出 | ソウマムソウ | Frankel × ― | 未 |
| 小出 | シャムリベルク | エピファネイア × ― | 未 |
| 小出 | オディオペルデレ | レイデオロ × ― | 未 |

※レジューノワール（キタサンブラック×**アーモンドアイ**／西澤）は11/29に新馬勝ちでデビュー済み。
※ベルオナチュレル（モーリス×マスクオフ／小出）は12/19の新馬戦3着でデビュー済み。jraUrl・血統も登録済み。

### JRA馬名検索のやり方（Claude in Chrome／デビュー後にjraUrlを登録する手順）
1. `https://www.jra.go.jp/keiba/` に移動し「競走馬検索」リンクをJSで `click()`（直接URLはパラメータエラー）
2. `input[name="iv_h_name"]` に馬名を入れ、**`a[onclick*="doSearch"]`** を `click()`
   → 「検索」というテキストのリンクが2つあり（1つはヘッダーのmodal_open）、
     テキスト一致で拾うと**何も起きない**。必ず `onclick` で選ぶこと
3. 結果ページの `a[href*="accessU"]` から馬ページURL（CNAME）を取得
4. 結果ページにも検索フォームが残るので「結果読み取り＋次の馬の検索」を1回のJS実行にまとめると速い
5. 馬ページはPython+urllibで取得可（**shift_jisデコード**）。父・母・母父・調教師・毛色・馬主・生産牧場をパースしてPATCH

### アーカイブ
- `pog_s31`：第31回（レース148件・馬45頭・優勝 髙坂171pt）

---

## ポイント表（Firestoreにシーズンごと保存）
```
ptTable = {G1:[50,30,20,15,10,5], G2:[30,20,15,0,0,0], G3:[20,15,10,0,0,0],
           OP:[15,8,0,0,0,0], flat:[10,0,0,0,0,0], maiden:[5,0,0,0,0,0], newface:[8,0,0,0,0,0]}
spPts   = {record:5, tansho:10, umaren:5, umatan:5, derby:50, g1x2:50}
```
配列は1着〜6着の順。最下位 `last` と競走中止 `99` は −3pt。
アーカイブ参照時はそのシーズン当時の設定で計算される。

---

# コラム「マルコメくんの血統ラボ」（pog.htmlのcolumnタブ）

馬型ロボットAI「**マルコメくん**」が、45頭の血統とレースデータを解析して書く、という体裁のブログ記事。
HTMLは `pog.html` の `<div id="column" class="sec">` 内に直書き。**新しい号を一番上に差し込む**。

| 号 | タイトル | 日付 |
|---|---|---|
| vol.5 | 6勝して最下位、4勝して首位 | 2026.11.24 |
| vol.4 | 45頭の現在地 | 2026.10.20 |
| vol.3 | 衝撃の6馬身差（Flightline産駒） | 2026.09.08 |
| vol.2 | 種牡馬分析 | ― |
| vol.1 | ― | ― |

### 使えるCSSクラス
`article` / `article-head` / `article-label` / `article-title` / `article-sub` / `lab-byline` /
`article-body` / `article-h`（緑の見出しバー）/ `article-h2` / `article-hl`（黄色マーカー）/
`article-box`（囲み）/ `article-caption` / `article-note`（出典）/
`article-scroll` + `article-table`（横スクロール表。`tr.pick` で緑ハイライト）/
`mk-comment` + `mk-bubble`（マルコメくんの吹き出し）/ `lab-sign`（締めの署名）

### 書くときの約束ごと
- **順位（ランキング）の数字をコラムに重ねて書かない**…と以前言われたが、
  vol.5では「ねじれ」が記事の主題だったので順位表を入れてユーザーOKだった。主題次第。
- マスコット画像は表情を使い分ける（`normal` → `serious` → `tehe` → `wink` → `smile` の流れが定番）。
  **同じ表情を連続させない**。
- 誰かを落とす書き方にしない。数字が厳しい人にはマルコメくんがフォローを入れる。
- 記事末に `article-note` で「データ：マルコメ杯POG登録データ（YYYY年M月D日時点・全45頭／登録レース N件）、JRA公式」を入れる。

### vol.5の内容（vol.6を書くときの前提）
「勝ち星とポイントのねじれ」が主題。11/24時点で髙坂6勝なのにポイント最下位、小出4勝で首位。
**重賞・OPで動いた40ptすべてがショウナンガレオン1頭のもの＝100%独占**という数字を柱にした。
→ **その後11/28にゴールデンプロミスがG3を勝ったので、この「100%独占」は過去のものになっている。**
vol.6を書くなら「30pt差が10pt差になった」「西澤が首位と3pt差まで接近」「髙坂が重賞0ptから脱出」が素直な続き。

---

## 直近の変更履歴（詳細は `git log`）
| コミット | 内容 |
|---|---|
| e1bdcf3 | POG：12/19〜12/20のレース結果5件（プロテウス未勝利勝ち） |
| f819701 | POG：12/13のレース結果3件 |
| eb272e9 | POG：11/28〜12/5のレース結果7件（ゴールデンプロミスG3制覇） |
| 5e5a557 | POG：コラムvol.5 |
| d7b7dac | POG：11/7〜11/23のレース結果11件 |
| a253445 | 三頭勝負：レース結果ページのURLから着順まで自動取り込み |
| 87cac71 | 三頭勝負：馬名プリセットをURL貼り付けで取り込めるように |
| 674c770 | POG：コラムvol.4 |
| eb0b61f | トップページ画像を秋のG1版に差し替え |

### santozanmai.html の最近の改修（2026-11）
netkeibaの**レース結果ページのURLを貼るだけ**で、レース名・頭数・全着順を自動取り込みするようにした。
- `normalizeMarkdown()`…画像を除去してから入れ子リンクを3回ほどく（netkeibaの馬名セルが `[馬名![img](..)](.. "名")` という形のため）
- `parseRaceResult()`…結果テーブルをパースして `{raceName, date, rows, starters}` を返す
- `applyRaceResult()`…中止→99／除外・取消・失格→98 に変換して `importedPlaces` に入れる
- 取得は `HORSE_IMPORT_PROXY = 'https://r.jina.ai/'`。失敗時は貼り付けフォールバックのdetailsが自動で開く

---

## 残件・次にやること
- **レース結果の定期登録**（毎週末）
- **年末2歳G1**：朝日杯FS（12/20）は指名馬の出走なしで終了。残るはホープフルS（12/26・中山 芝2000）
  → ショウナンガレオンがホープフルSに向かえば今シーズンの決着点。G1は1着50pt・2着30ptなので順位は一撃で変わる
- **コラムvol.6**：年末G1の答え合わせ（上記参照）
- **未デビュー12頭**：デビューしたらJRA検索してjraUrl・血統をFirestoreへ（7頭はjraUrlすら未登録）
- 「2歳未勝利」は年内で終わるが、年明けからは「3歳未勝利」として続く。未勝利の馬もシーズン終了（2027-05-30）までは勝ち上がれる

---

## ユーザー情報・進め方
- GitHubユーザー名：tknishi2438-ctrl
- **競馬アプリ運営は趣味。技術は初心者なので丁寧に説明する**
- **ターミナル操作はコマンドを1行ずつ教えない。Claudeが直接実行する**
- コミット・プッシュは「プッシュして」と言われてから行う（勝手にやらない）
- コミットは関連ファイルだけをaddする。`.DS_Store` / `pog_data.json` / `pog-race-scraper/` /
  `.claude/settings.local.json` などは未追跡・未コミットのまま置いてある
