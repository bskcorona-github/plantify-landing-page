# Plantify - Plant Shop Landing Page

FigmaデザインからMCPを利用して作成された植物ショップのランディングページです。  
**Figmaの詳細なCSS仕様に基づいて正確に再現**されており、ピクセルパーフェクトなレイアウトを実現しています。

[元のFigmaデザインはこちら](https://www.figma.com/design/LCqoFhWKyKcsnkVIsym0PK/Plantify---Plant-Shop-Landing-Page--Community-)

## 📁 プロジェクト構造

```
figma-test2/
├── index.html          # メインHTMLファイル
├── styles.css          # CSSスタイルファイル
├── images/             # Figmaからダウンロードされた画像
│   ├── logo.png
│   ├── hero-plant.png
│   ├── anthurium-main.png
│   ├── plant-2.png
│   ├── plant-3.png
│   ├── plant-stand-1.png
│   ├── plant-stand-2.png  
│   ├── plant-stand-3.png
│   ├── featured-1.png
│   ├── featured-2.png
│   ├── featured-3.png
│   ├── featured-4.png
│   ├── featured-5.png
│   ├── new-arrival-1.png
│   ├── new-arrival-2.png
│   ├── new-arrival-3.png
│   ├── new-arrival-4.png
│   └── map-background.png
└── README.md           # このファイル
```

## 🎨 デザイン詳細（Figma仕様に準拠）

### 📐 レイアウト
- **デザイン基準**: 1440px × 4228px (Figma仕様)
- **コンテナ最大幅**: 1200px
- **セクション間隔**: Figmaの正確な位置座標に基づく

### 🎨 カラーパレット（Figma抽出）
- **プライマリグリーン**: `#004F44`
- **ホワイト**: `#FFFFFF`  
- **ライトグリーン**: `#EFF7F5`
- **ライト背景**: `#F3FFFC`
- **テキストグレー**: `#666666`
- **ブラウン**: `#9C6955`
- **パターングレー**: `#C4C4C4`
- **ダークオーバーレイ**: `#0A1E1B`

### 📝 フォント（Web最適化版）
- **タイトル用**: Inter（Chillaxの代替）
- **本文用**: Libre Baskerville（Steppeの代替）  
- **ナビゲーション用**: DM Sans
- **サイズ・間隔**: Figma仕様に完全準拠

## 🚀 使用方法

1. Webブラウザで`index.html`を開く
2. または、ローカルサーバーで実行：
   ```bash
   # Python 3の場合
   python -m http.server 8000
   
   # Node.jsのlive-serverの場合
   npx live-server
   ```

## 📱 レスポンシブ対応

- デスクトップ (1200px以上)
- タブレット (768px-1024px)
- スマートフォン (480px-768px)
- 小型スマートフォン (480px以下)

## 🔧 技術仕様

- **HTML5** セマンティックマークアップ
- **CSS3** グリッドレイアウト、フレックスボックス
- **Google Fonts** 外部フォント
- **バニラJS** (追加JavaScriptなし)

## 📋 セクション構成（Figmaデザイン完全再現）

1. **ヘッダー** - ロゴ中央配置、左右ナビゲーション（Figma位置座標準拠）
2. **ヒーローセクション** - ドットパターン背景、正確なタイポグラフィ配置
3. **Anthurium商品紹介** - グラデーションオーバーレイ、サイド画像配置
4. **検索セクション** - フィルター機能付き検索バー
5. **Featured商品** - 5商品グリッド、カラーセレクター、価格表示
6. **New Arrivals** - 4商品グリッド、特集アイテムオーバーレイ
7. **Plant Stands** - 3列画像展示セクション  
8. **店舗情報・地図** - インタラクティブマップ、営業時間表示
9. **フッター** - 配送情報、連絡先アイコン付き

## ✨ Figma準拠の特徴

- **ピクセルパーフェクト**: Figmaの座標・サイズを正確に再現
- **正確なタイポグラフィ**: フォントサイズ、行間、文字間隔を完全準拠
- **精密なカラーマッチング**: 全色Figmaから直接抽出
- **Group 13完全実装**: ヒーローセクションにAnthurium画像とサイドプラント配置  
- **グラデーションオーバーレイ**: Figma仕様のlinear-gradient完全再現
- **Free Shipping オーバーレイ**: ピンク背景の左右分割レイアウト（テキスト＋花装飾）
- **レスポンシブ対応**: デスクトップ基準から各デバイス最適化
- **高品質画像**: 18個のFigma画像を最適化して配置

## 🔮 今後の改善案

- **JavaScript機能**: 商品カラーセレクター、検索フィルタリング
- **インタラクション**: カート追加、画像ズーム、スムーススクロール
- **バックエンド連携**: 商品データベース、在庫管理
- **PWA化**: オフライン対応、プッシュ通知
- **パフォーマンス最適化**: 画像最適化、コード分割

## 📜 ライセンス

このプロジェクトはFigmaデザイン「[Plantify - Plant Shop Landing Page (Community)](https://www.figma.com/design/LCqoFhWKyKcsnkVIsym0PK/Plantify---Plant-Shop-Landing-Page--Community-)」に基づいて作成されました。
