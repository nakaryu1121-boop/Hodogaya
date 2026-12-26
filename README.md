# HODOGAYA AREA DEFENSE

保土ヶ谷エリア防衛ダッシュボード。運行情報・天気・災害情報を一画面で確認するための個人用ページです。

**公開ページ:** https://nakaryu1121-boop.github.io/Hodogaya/

## 内容

- **Transportation** — 横須賀線 / 湘南新宿ライン / 相鉄線 / 京急本線の運行情報（Yahoo!路線情報）
- **Weather Overview** — 神奈川県の天気概況（気象庁）
- **NERV Disaster** — 特務機関NERV（@UN_NERV）の災害フィード
- **Transit Live** — 鉄道遅延情報フィード（横須賀・湘南新宿・相鉄・京急を含む投稿を強調表示）
- **防災リンク** — 雨雲の動き / キキクル（気象庁）、強震モニタ

天気は10分ごと、フィードは5分ごとに自動更新されます。各パネルの RELOAD ボタンで手動更新もできます。

## 構成

- `index.html` — ページ本体（HTML / CSS / JavaScript すべてこの1ファイル）
- 外部ライブラリ不使用（フォントのみ Google Fonts）

## データ出典

- 気象庁 防災情報JSON（天気概況）
- Yahoo!路線情報
- Mastodon RSS（rss2json 経由）
