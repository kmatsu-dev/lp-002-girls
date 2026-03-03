# LUMIÈRE LP 実装計画

## Context

20代女性向け"かわいい高見えファッションブランド" LUMIÈRE のランディングページを
ゼロから作成する。単一の `index.html` に HTML / CSS / バニラJS を集約し、
依存関係を最小化しながら高品質なLPを実現する。

**選定条件:**
- 技術スタック: HTML + CSS + バニラJS (CDN のみ、ビルドツール不要)
- カラーテーマ: ピンク系ガーリー
- ブランド名: LUMIÈRE（仮名）

---

## 出力ファイル

| ファイル | 役割 |
|---|---|
| `c:/dev/10_practice/lp_002_girls/index.html` | LP本体（単一ファイル完結） |

---

## カラーパレット

| 用途 | 値 |
|---|---|
| 背景 | `#FFF0F5` / `#FFFFFF` |
| プライマリ | `#FF6B9D` |
| ライト | `#FFB6C1` |
| ペール | `#FADADD` |
| テキスト | `#3D2B3D` |
| ゴールド | `#C9A470` |

---

## 外部CDN依存

| リソース | URL |
|---|---|
| Tailwind CSS v3 | `https://cdn.tailwindcss.com` |
| Google Fonts | `Cormorant Garamond` + `Noto Sans JP` |
| 画像 | `https://source.unsplash.com/WxH/?キーワード` |

---

## セクション構成

```
index.html
├── <head>      Google Fonts CDN, Tailwind CDN, tailwind.config, <style>
├── <nav>       固定ナビ（ロゴ + デスクトップメニュー + ハンバーガー）
├── #hero       ヒーロー（2カラム: テキスト左 / 画像右、フルスクリーン）
├── #concept    コンセプト 3カラムカード（かわいい/高見え/プチプラ）
├── #collection 新作コレクション 商品カード6点 + カテゴリフィルター
├── #styling    スタイリング提案 3ルック
├── #reviews    カスタマーボイス（総合4.8星 + レビュー4枚）
├── #instagram  Instagram グリッド 3×3 + フォローCTA
├── #newsletter メルマガ登録CTA（初回10%OFFクーポン）
├── <footer>    4カラム + コピーライト
└── <script>    バニラJS（5モジュール）
```

---

## CSS設計

### カスタムプロパティ（`<style>`内）

```css
:root {
  --color-primary: #FF6B9D;
  --color-light:   #FFB6C1;
  --color-pale:    #FADADD;
  --color-bg:      #FFF0F5;
  --color-text:    #3D2B3D;
  --color-gold:    #C9A470;
}
```

### Tailwind config（`<script>`内）

```js
tailwind.config = {
  theme: {
    extend: {
      colors: {
        brand: { primary:'#FF6B9D', light:'#FFB6C1', pale:'#FADADD',
                 bg:'#FFF0F5', text:'#3D2B3D', gold:'#C9A470' }
      },
      fontFamily: {
        heading: ['"Cormorant Garamond"', 'serif'],
        body:    ['"Noto Sans JP"', 'sans-serif'],
      }
    }
  }
}
```

### 主要CSSクラス

| クラス | 役割 |
|---|---|
| `.fade-in-up` | 初期 opacity:0 + translateY(30px)、`.visible` 付与でフェードイン |
| `.delay-100〜500` | transition-delay でスタガーアニメーション |
| `.btn-primary` | グラデーションピンク、pill形状、ホバー浮上 |
| `.btn-outline` | ピンクボーダー、ホバーで塗りつぶし |
| `.product-card` | ホバー浮上 + 画像ズーム |
| `.insta-item` | ホバーでピンクオーバーレイ |
| `.filter-btn` / `.filter-btn.active` | 商品フィルター切替ボタン |
| `.blob-bg` | ヒーロー背景のぼかし円形グラデーション（keyframe アニメーション） |
| `nav.scrolled` | スクロール時に白背景 + 影 |

---

## JavaScript設計（5モジュール、即時実行関数で分離）

| モジュール | 機能 |
|---|---|
| `initFadeIn()` | IntersectionObserver でスクロールフェードイン制御 |
| `initNav()` | ハンバーガー開閉 / スクロール時ナビ背景 / アクティブリンクハイライト |
| `initProductFilter()` | カテゴリフィルターボタン連動（opacity + display 切替） |
| `initNewsletter()` | メール形式バリデーション + 成功演出 |
| `initWishlist()` | ハートボタンのトグル + スケールアニメーション |

---

## 画像（Unsplash Source CDN）

| セクション | URL例 |
|---|---|
| ヒーロー | `/600x800/?fashion,woman,pink` |
| 商品1〜6 | `/400x530/?floral,dress` など各種 |
| スタイリング1〜3 | `/400x600/?coordinate,fashion,girly` など |
| Instagram 1〜9 | `/400x400/?fashion,pink` など各種 |

---

## 実装手順

1. `<head>` — Google Fonts, Tailwind CDN, tailwind.config, `<style>` 全CSSカスタム定義
2. `<nav>` — ロゴ + デスクトップメニュー + ハンバーガー
3. `#hero` — 2カラム、blob背景、フローティングバッジ
4. `#concept` — 3カラムカード（ゴールドborder-top）
5. `#collection` — 商品カード6点 + フィルターボタン
6. `#styling` — 3ルック（画像 + テキスト横並び）
7. `#reviews` — 総合評価バナー + レビュー4枚
8. `#instagram` — 3×3グリッド + フォローボタン
9. `#newsletter` — ダーク背景フォームセクション
10. `<footer>` — 4カラム + ゴールドディバイダー + コピーライト
11. `<script>` — 5モジュールのJS統合
12. レスポンシブ最終確認（スマホ/タブレット/PC）

---

## レスポンシブ方針

| BP | 主な変化 |
|---|---|
| モバイル (<768px) | ナビ→ハンバーガー、ヒーロー→縦積み、商品→2カラム |
| タブレット (768〜) | コンセプト3カラム表示開始 |
| デスクトップ (1024〜) | 商品3カラム、スタイリング横並び |

---

## 検証方法

1. `index.html` をブラウザで直接開く（`file://` でOK）
2. Chrome DevTools でモバイル表示確認（iPhone SE / Pixel 5）
3. スクロールしてフェードインアニメーションが動作するか確認
4. ハンバーガーメニューの開閉動作確認
5. 商品フィルターボタンの切替確認
6. メルマガフォームにダミーメールを入力→成功メッセージ確認
7. 全CTA・ナビリンクのスムーズスクロール動作確認
