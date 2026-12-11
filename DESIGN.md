# Kon デザイン仕様（DESIGN.md）

このファイルは、Kon の見た目を別の人のスペースで再現するときの数値仕様です。
色・寸法・余白はすべて実測値（現行実装のテーマ定義とクラス指定値）で書いてあります。
**文章の印象表現（「淡い青」など）ではなく、この数値を正としてください。**
画面リファレンス画像（`assets/screens/`）と食い違う場合は、画像と数値の両方に合わせてください。

なお、実測元は作者の「マイルーム」（家計簿タブを含む6タブ版）です。
Kon 共有仕様は5タブ（ホーム／タイムライン／ブックマーク／スケジュール／プロフィール）なので、
タブバーの列数だけ5に読み替えてください。それ以外の数値は共通です。

## 1. カラートークン

CSS変数として定義し、全画面でこの変数だけを使うこと。直書きの色は使わない。

### ライト

| 変数 | 値 | 用途 |
|---|---|---|
| `--bg` | `#edf0f8` | 画面背景 |
| `--surface` | `#fbfcff` | カード面・タブバー |
| `--surface-alt` | `#e3e9f6` | 一段濃い面（時計カード・画像プレースホルダ） |
| `--text` | `#39415e` | 本文・名前タグ地 |
| `--dim` | `#7c86a3` | 補助文字・非選択タブ |
| `--border` | `#c3cee8` | 枠線 |
| `--accent` | `#7d92c4` | アクセント（選択タブ・主ボタン・アイコン） |
| `--on-accent` | `#ffffff` | アクセント上の文字 |
| `--accent-soft` | `#dbe4f5` | アクセント淡（選択タブのピル地・背景ドット） |
| `--star` | `#f2c94c` | 星モチーフ |
| `--blush` | `#e8a7bf` | 頬紅モチーフ |
| `--card-shadow` | `#c3cee8` | カードのハードシャドウ |
| `--radius` | `14px` | カード角丸 |

### ダーク（prefers-color-scheme: dark）

| 変数 | 値 |
|---|---|
| `--bg` | `#1c2133` |
| `--surface` | `#262c44` |
| `--surface-alt` | `#2f3653` |
| `--text` | `#e6eaf6` |
| `--dim` | `#9aa5c4` |
| `--border` | `#46507a` |
| `--accent` | `#93a8d8` |
| `--on-accent` | `#1c2133` |
| `--accent-soft` | `#333c5e` |
| `--star` | `#f2c94c` |
| `--blush` | `#e8a7bf` |
| `--card-shadow` | `#12172a` |

### 著者バッジ色パレット

イニシャル円の地色は、名前のハッシュで次から選ぶ。文字は白・太字。

`#7d92c4` / `#e8a7bf` / `#8fc1a0` / `#e0b56a` / `#a48fd0` / `#7fb6c9`

## 2. 背景（starfield）

画面全体の背景は `--bg` 地にドット2層。

- 層1: `radial-gradient(circle, var(--border) 1.2px, transparent 1.3px)`、周期 46px
- 層2: `radial-gradient(circle, var(--accent-soft) 1.2px, transparent 1.3px)`、周期 30px、offset `14px 20px`

## 3. フォントと文字スケール

フォントスタック（丸ゴシック系を先頭に）:

```
"Hiragino Maru Gothic ProN", "Hiragino Sans", "Hiragino Kaku Gothic ProN",
ui-rounded, system-ui, sans-serif
```

| 段階 | サイズ / 行高 |
|---|---|
| xs | 12px / 16px |
| sm | 14px / 20px |
| base | 16px / 24px |
| lg | 18px / 28px |
| xl | 20px / 28px |
| 2xl | 24px / 32px |
| 3xl | 30px / 36px |

## 4. レイアウト

- コンテンツ最大幅 672px、中央寄せ
- 左右 padding 16px、上 padding 16px、下 padding 128px（タブバー分の逃げ）
- ホームの縦 gap 20px、セクション内 gap 12px
- セクション見出し: 16px 太字、アイコン 18px `--accent`、gap 8px
- 390px 幅ではコンテンツ幅 358px になる

## 5. 共通カード（pixel-card）

全カード共通の核。ここがずれると全体の印象が変わる。

- 背景 `--surface`
- 枠 2px solid `--border`
- 角丸 14px（`--radius`）
- 影 `4px 4px 0 var(--card-shadow)`（ぼかしなしのハードシャドウ）

## 6. 部品別仕様

### ステータスカード＋時計カード（ホーム）

- pixel-card、padding 16px
- アイコン 36×36px 円形、枠 2px `--border`
- 名前 20px 太字、その横に今の状態 14px `--dim`、gap 8px
- 編集ボタン 36×36px 円形、枠 2px `--border`、地 `--surface-alt`、鉛筆アイコン 16px `--accent`
- 時計ストリップ: カード内、上 margin 8px、全幅、地 `--surface-alt`、角丸 16px、
  padding 左右16px 上下10px、高さ 46px、影なし
  - AM/PM: 12px 太字 `--dim`、字間 0.025em
  - 時刻: 26px 太字、行高1、tabular-nums
  - 日付: 12px `--dim`、右寄せ

### お部屋画像

- pixel-card、overflow hidden
- 画像 16:9、object-cover。地は `--surface-alt`
- 再生成ボタン: 右上 12px、36×36px 円形、枠 2px `--border`、地 `--surface`、
  アイコン 16px `--accent`、影 `3px 3px 0 var(--card-shadow)`

### 名前タグ／ひとことタグ（お部屋画像上）

- 配置: 画像左下 12px、横並び gap 6px、最大幅 72%
- 名前タグ: 角丸 6px、地 `--text`、文字 `--surface`、14px 太字、
  padding 左右10px 上下4px、高さ 28px
- ひとことタグ: 角丸 6px、地 `--surface` の90%不透明、文字 `--text`、12px 太字、
  padding 左右8px 上下4px、高さ 24px、影あり。ひとこと未設定時は表示しない
- 名前タグとひとことタグは地と文字が反転した関係。入れ替えないこと

### みんなのお部屋カード

- pixel-card、画像 16:9 ＋ 名前タグ（同上）
- 下部 padding 12px、行 min-height 36px、gap 8px
- 著者バッジ: イニシャル円 24×24px・12px 太字白文字・地はパレット色、名前 14px 太字、gap 6px
- 状態 14px `--dim`（truncate）
- 「プロフィール」12px 太字 `--accent` ＋ シェブロン 14px
- 詳細（場所・服装）はカードに出さない。プロフィールを開いたときだけ表示

### 投稿カード（ホーム最近の投稿）

- pixel-card、padding 16px
- バッジ 24px 円＋名前 14px 太字、日時 12px `--dim` 右寄せ
- 本文 上 margin 6px、画像 上 margin 8px・全幅・角丸 8px・枠 2px `--border`
- 「タイムラインをひらく」ボタン: min-height 36px、ピル、枠 2px `--border`、
  地 `--surface`、左右 padding 12px、14px 太字 `--accent`

### 投稿カード（タイムライン）

- 全体が1枚の pixel-card（overflow hidden、投稿間は 1px `--border` の区切り線）
- 各投稿 padding 左右16px 上下12px、gap 12px
- アバター 40×40px 円形（枠 1px `--border`、またはイニシャル 16px 太字白）
- 名前 15px 太字、時刻 14px `--dim`
- ブックマーク／削除ボタン 32×32px 円形、アイコン 15px
- 本文 15px、行高 1.625、上 margin 2px
- 日時 12px `--dim`、上 margin 6px
- 単一画像: 上 margin 8px、全幅、最大高 380px、角丸 16px、枠 1px `--border`、object-cover
- 複数画像: 2列グリッド gap 4px、角丸 16px、各 4:3（3枚時は1枚目が2行占有・最小高 180px）

### ボタン・入力

- ベース min-height 32px
- 主ボタン（保存・生成など）: min-height 44px、ピル（角丸 full）、地 `--accent`、
  文字 `--on-accent` 太字、左右 padding 16px
- ポストする: min-height 40px、左右 padding 20px、15px 太字
- FAB（＋）: 56×56px 円形、地 `--accent`、アイコン 28px・線幅 2.5、右 16px・タブバー上
- 副ボタン: 枠 2px `--border`、地 `--surface`、文字 `--accent` 太字、ピル、min-height 36〜44px
- 入力欄: 角丸 8px、枠 2px `--border`、地 `--surface`、padding 左右12px 上下8px、14px
- 無効時 opacity 0.4〜0.6

### タブバー

- 固定下部、地 `--surface`、上枠 2px `--border`、下部 safe-area padding
- 内側最大幅 672px、5等分（Kon）／6等分（マイルーム）
- 各ボタン min-height 56px、padding 上下8px 左右2px、gap 2px、太字
- アイコン 22px。選択時は 48×32px ピル地 `--accent-soft`
- ラベル 11px、行高 1.25、改行なし
- 選択色 `--accent`、非選択 `--dim`
- 高さ約 64px ＋ 上枠 2px ＋ safe-area

### その他

- 同期中バッジ: 枠 1px `#e0b56a`、地 `#fdf6e0`、文字 `#6b5a1e`、11px 太字ピル、
  padding 左右8px 上下2px（ダーク: 地 `#3a341f`、文字 `#f2d98c`）
- エラー文字 14px red-600（ダーク red-400）
- 生成中ベール: 黒25%半透明 ＋ ピル（地 `--surface`、14px 太字 `--accent`、
  padding 左右16px 上下8px）

## 7. 画面リファレンスと照合ループ

数値だけでは配置の解釈がぶれるため、画面ごとの正解画像を `assets/screens/` に置く。
再現する Muse は次の手順を必ず踏むこと。

1. 作る前に `assets/screens/` の全画像とこの DESIGN.md を読み込む
2. 構築後、幅 390px で各画面のスクリーンショットを撮る
3. リファレンス画像と見比べ、色・余白・角丸・影・文字サイズ・部品配置の差分を列挙する
4. 差分を修正し、再度スクリーンショットで確認する。差分が無くなるまで繰り返す
5. 完了報告には、照合した画面と残った差分（あれば）を明記する

リファレンス画像の命名: `home.png` / `timeline.png` / `bookmarks.png` /
`schedule.png` / `profile.png` / `partner-profile.png`（幅390px、ライト）。

## 8. やってはいけないこと

- 色や寸法を印象で決めること（このファイルの数値を使う）
- カードの影をぼかすこと（ハードシャドウが核）
- 説明文・注意書き・同期ステータス表示を足すこと（SPEC.md の方針）
- 名前タグとひとことタグの色関係を入れ替えること
- 時計を部屋画像の上に置くこと（ステータスカード内／プロフィール最上部）
