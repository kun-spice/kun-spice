# KUN SPICE スパイス図鑑 — 静的サイト版

Muse アーティファクト版「KUN SPICE スパイス図鑑」（slug: kun-spice-supaisutu-jian）の
移行用コピー。ビルド不要の静的ファイルのみで構成され、GitHub Pages にそのまま置ける。

## 公開先（確定）

- GitHub ユーザー名: **kun-spice**
- リポジトリ名: **kun-spice**（プロジェクトサイト）
- トップページ: `https://kun-spice.github.io/kun-spice/`
- スパイス別ページ（QR の飛び先）: `https://kun-spice.github.io/kun-spice/kun-05.html`
  （番号2桁ゼロ埋め、kun-01.html 〜 kun-70.html）

## 構成

| ファイル | 内容 |
|---|---|
| `index.html` | 一覧ページ。全70カード（グループ帯→写真→英名→和名→役割文→形態/大瓶/購入予定バッジ→辛さフッター）、検索、グループ絞り込みチップ、「瓶の番号で開く」フォーム |
| `kun-01.html` 〜 `kun-70.html` | スパイス別詳細ページ。両形態9種（01, 02, 05, 21, 22, 24, 25, 26, 27）はページ内でホール/パウダー切替 |
| `style.css` | 共通スタイルシート |
| `images/kun-01.jpg` 〜 `kun-70.jpg` | スパイス写真（3:2） |
| `images/lamp.png` | ランプのブランドマーク |

## データについて

- 全70枠の文面（specs / fields / recipes）は、現行図鑑（Muse アーティファクト）の
  SPICES 配列から **原文のまま転記**したもの。要約・言い換え・欠落項目の補完はしていない
  （例：購入予定20枠にはレシピ欄なし、50番サフランは fields 5項目のみ、という構造もそのまま）。
- 転記データと生成スクリプトは `~/workspace/kun-spice/spices_data.py` と
  `~/workspace/kun-spice/build_site.py` に保管。文面を直す場合はデータファイルを直して
  `python3 build_site.py` を再実行すれば、このフォルダが再生成される。
- 写真は原本 `~/workspace/recipe-book/photos-kun/kun-NN.png`（1920×1280 PNG）から
  JPG（最大幅1200px、品質86）に変換して収載した。原本は182MBあったためモバイル表示向けに
  軽量化したもので、写真そのもの・3:2 の比率は同一。原本はレシピブック側に残っている。

## デプロイ手順（デプロイ当日に実施）

1. GitHub（ユーザー **kun-spice**）でリポジトリ **kun-spice** を新規作成する（Public）。
2. この `site/` フォルダの **中身全部** をリポジトリのルートにアップロードする
   （index.html がルート直下に来ること）。
3. リポジトリの Settings → Pages で、Source を「Deploy from a branch」、
   Branch を `main` / `/ (root)` に設定して保存する。
4. 数分後に `https://kun-spice.github.io/kun-spice/` が開けることを確認する。
5. スマホ実機で `kun-05.html` など数ページを開き、表示と形態切替を確認する。

## デプロイ後に残る作業

- **ボトルラベルの QR 差し替え**（このサイト側の作業には含まれない）:
  現在のラベルの QR は Muse 共有リンク＋`#kun-NN` を指している。公開確認後、
  ラベル生成側（`build_label_land_v3.py` 等の QR_BASE）を
  `https://kun-spice.github.io/kun-spice/kun-NN.html` 形式に差し替えて再生成・再印刷する。
- 旧図鑑（Muse アーティファクト）はそのまま残してある。移行完了の判断後に閉じるか決める。
- 旧ラベルでこのサイトを開いた場合の救済として、一覧ページに「瓶の番号で開く」
  フォームを現行図鑑と同じ仕様で残してある。

## 現行図鑑との意図的な違い

- 詳細ページ下部の「QRパネル」（旧URLの表示・QR画像保存）は引き継いでいない
  （QR は瓶ラベル側で発行するもののため）。
- 一覧の「QRシート」タブは引き継いでいない（同上）。
- 詳細はスパイス単位で1ページに統一し、両形態はページ内切替にした
  （QR の URL はスパイス単位：kun-NN.html）。
