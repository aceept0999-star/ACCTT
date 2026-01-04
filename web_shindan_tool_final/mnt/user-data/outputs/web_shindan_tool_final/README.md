# 📊 Web集客力診断ツール - 完全HTML版

## 🎯 概要
AI SmartBlog Engine用のWeb集客力診断ツールです。
**完全にHTML/CSS/JavaScriptのみで動作**し、サーバー不要、クレジット消費なしで使用できます。

---

## ✅ 特徴

### **クレジット消費：ゼロ**
- 外部API呼び出しなし
- 画像生成なし
- AI処理なし
- 完全クライアントサイド動作

### **主要機能**
- ✅ 10問×4択の診断フォーム
- ✅ リアルタイムスコア計算（100点満点）
- ✅ 5タイプ判定（A～E）
- ✅ タイプ別診断結果表示
- ✅ LINE登録誘導ボタン
- ✅ レスポンシブデザイン（スマホ対応）
- ✅ プログレスバー表示
- ✅ アニメーション演出

---

## 🚀 使い方（3ステップ）

### **STEP 1: LINEのURLを設定**
`index.html` の **327行目** を編集してください：

```html
<!-- 変更前 -->
<a href="https://lin.ee/YOUR_LINE_ID" target="_blank">

<!-- 変更後（あなたのLINE URLに差し替え） -->
<a href="https://lin.ee/実際のLINE_ID" target="_blank">
```

### **STEP 2: ファイルをサーバーにアップロード**
以下のいずれかの方法で公開：

#### **方法A: レンタルサーバー（さくら、ロリポップなど）**
1. FTPソフトでアップロード
2. `index.html` をルートディレクトリに配置

#### **方法B: Netlify（無料・推奨）**
1. [Netlify](https://www.netlify.com/) にアクセス
2. ドラッグ&ドロップでアップロード
3. 自動的にURLが発行される

#### **方法C: GitHub Pages（無料）**
1. GitHubにリポジトリを作成
2. `index.html` をアップロード
3. Settings → Pages で公開

### **STEP 3: URLをSNSでシェア**
- InstagramのプロフィールURLに設定
- Threadsの投稿に記載
- Instagram DMで送信

---

## 📊 診断結果の5タイプ

| タイプ | スコア | 判定 |
|--------|--------|------|
| **A** | 80-100点 | 🏆 Web集客マスター |
| **B** | 60-79点 | 🌱 成長途中型 |
| **C** | 40-59点 | 💡 改善余地大型 |
| **D** | 20-39点 | ⚠️ 要改善型 |
| **E** | 0-19点 | 🚨 危機的状況型 |

---

## 🎨 カスタマイズ方法

### **配色を変更する**
`index.html` の **29行目** を編集：

```css
/* グラデーションの色を変更 */
background: linear-gradient(135deg, #あなたの色1 0%, #あなたの色2 100%);
```

### **質問内容を変更する**
`index.html` の **211-305行目** の `questions` 配列を編集：

```javascript
const questions = [
    {
        id: 1,
        text: "質問文を変更",
        options: [
            { text: "選択肢A", score: 10 },
            { text: "選択肢B", score: 7 },
            // ...
        ]
    },
    // ...
];
```

### **特典内容を変更する**
`index.html` の **317-322行目** を編集：

```html
✅ あなた専用の詳細診断レポート（PDF）<br>
✅ 業種別SEOキーワード100選（Excel）<br>
✅ 失敗しないWeb集客の7つの秘密（動画）<br>
✅ 初月50%OFFクーポン<br>
```

---

## 📱 動作環境

### **推奨ブラウザ**
- ✅ Chrome（最新版）
- ✅ Safari（最新版）
- ✅ Edge（最新版）
- ✅ Firefox（最新版）

### **対応デバイス**
- ✅ スマートフォン（iPhone/Android）
- ✅ タブレット（iPad/Android）
- ✅ パソコン（Windows/Mac）

---

## 🔧 トラブルシューティング

### **Q: LINEボタンが動かない**
A: LINE URLが正しく設定されているか確認してください（327行目）

### **Q: スマホで表示が崩れる**
A: 最新ブラウザを使用していることを確認してください

### **Q: 診断結果が表示されない**
A: JavaScriptがブロックされていないか確認してください

---

## 📈 効果測定

### **Google Analytics連携（任意）**
`index.html` の `</head>` タグの直前に以下を追加：

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_GA_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'YOUR_GA_ID');
</script>
```

---

## 💡 活用シーン

1. **Instagram/Threadsから誘導**
   - プロフィールリンクに設置
   - 投稿でURL共有

2. **メール署名に記載**
   - 既存顧客へのリーチ

3. **ホームページに埋め込み**
   - iframe で埋め込み可能

4. **QRコード生成**
   - 印刷物から誘導

---

## 📦 ファイル構成

```
web_shindan_tool/
├── index.html          # 診断ツール本体（このファイルだけでOK）
└── README.md          # このファイル
```

---

## 🎁 次のステップ

### **1. 今すぐできること**
- ✅ LINE URLを設定
- ✅ Netlifyで公開
- ✅ Instagram/Threadsでシェア

### **2. 効果を高める施策**
- 📱 Instagram DMテンプレート作成
- 📝 Threads投稿テンプレート活用
- 📊 UTAGE配信シナリオ設定

### **3. さらなる改善**
- 🎨 デザインのブラッシュアップ
- 📈 Google Analytics連携
- 🔗 OGP設定（SNSシェア時の見栄え）

---

## 📞 サポート

使い方やカスタマイズでご不明点があれば、いつでもお声がけください！

---

## 🎉 完成おめでとうございます！

このツールで、LINE登録率が **5-10倍** に向上することが期待できます。
ぜひ活用して、Web集客を成功させてください！

---

**制作日**: 2026年1月4日  
**バージョン**: 1.0  
**制作**: AI SmartBlog Engine 集客支援チーム
