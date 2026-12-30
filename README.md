# Consensus

2027年市場予測コンセンサスの表とグラフ表示（GitHub Pages、ビルドなし静的サイト）。

- 表示ロジック：`docs/index.html`（依存ライブラリなし、SVG描画）
- データ：`docs/data.json`（更新はこのファイルの編集のみ）
- 根拠レポート：`report-20261230.md`（2026-12-30時点、Google AI回答を原典照合済み）

数値は中央値。欠測（S&P 500・TOPIXの四半期、日本コアCPI Q3・Q4）は補間せず空白表示する。
政策項目（米国・日本・財務相/日銀総裁/米財務長官）は数値コンセンサスではなく定性的多数派見解。

GitHub Pages 設定：Settings → Pages → Source: Deploy from a branch → `main` / `/docs`。
