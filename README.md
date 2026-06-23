# CSS グラデーション ビジュアルビルダー

CSS の linear / radial / conic グラデーションをブラウザ上でビジュアル編集し、  
CSS コードと Tailwind 任意値クラスをワンクリックでコピーできる開発者向けツール。

## 機能

- **3種類対応**: linear（線形）/ radial（放射状）/ conic（円錐）グラデーション
- **カラーストップ**: 最大8件・色ピッカー＋位置スライダーで直感編集
- **角度スライダー**: 0〜360°（linear/conic）
- **リアルタイムプレビュー**: 編集内容を即時反映
- **コードコピー**: CSS `background:` 値 と Tailwind 任意値クラスをコピー
- **プリセット 30種**: クリック一発で適用
- **履歴 20件**: コピー時に自動保存、クリックで再呼び出し
- **localStorage 永続化**: ページを閉じても最後の状態を保持

## 使い方

1. ブラウザで `index.html` を開く
2. タイプ（Linear / Radial / Conic）を選択
3. カラーストップの色と位置を調整
4. プレビューを確認して CSS または Tailwind コードをコピー

## 技術仕様

- 静的 SPA（単一 index.html）
- Tailwind CSS CDN
- 外部 API・外部フォント CDN なし
- localStorage キー: `app-factory-gradient-css-visual-builder-v1`
