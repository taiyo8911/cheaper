# Cheaper - どっちが安い計算アプリ

スーパーで買い物する時に、どちらの商品がお得かを単価で比較できる便利なWebアプリケーションです。

## 概要

2つの商品の **量** と **価格** を入力するだけで、自動的に単価を計算し、どちらが安いかを教えてくれます。

例えば：
- 商品A: 300g で 200円
- 商品B: 500g で 320円

このような場合、単価を計算してどちらがお得かを瞬時に判定できます。

## 主な機能

- ✅ 2つの商品の単価を自動計算
- ✅ どちらが安いかを自動判定
- ✅ 3桁までの数値入力に対応
- ✅ 入力後の自動フォーカス移動
- ✅ 単価は小数点第3位まで表示（四捨五入）

## 使い方

1. `index.html` をブラウザで開く
2. 商品1の「量」と「価格」を入力
3. 商品2の「量」と「価格」を入力
4. 「計算」ボタンをクリック
5. それぞれの単価とどちらが安いかが表示されます

## 技術スタック

- HTML5
- CSS3
- JavaScript (Vanilla)

## ファイル構成

```
cheaper/
├── index.html          # メインHTMLファイル
├── script/
│   └── main.js        # JavaScript処理
├── css/
│   └── style.css      # スタイルシート
└── README.md          # このファイル
```

## 主な処理内容

### 単価計算
```javascript
単価 = 価格 ÷ 量
```

計算結果は小数点第3位で四捨五入されます。

### 自動フォーカス移動
入力フィールドに3桁入力すると、自動的に次のフィールドにフォーカスが移動します。

## 参考サイト

開発時に参考にした技術記事：

- [入力フォームの桁数を制限する](https://qiita.com/Avocado/items/2148d3af400823f91ea5)
- [半角数字以外が入力されたらエラーを表示する](https://www.systemexpress.co.jp/htmlcss/validation.html)
- [入力フォームで計算させる](https://liveinhope.biz/archives/347)
- [指定した桁数を入力したらフォーカスを進める](https://javascript.programmer-reference.com/js-auto-focus-move/)
- [ページが表示されたらオートフォーカスする](http://html5.cyberlab.info/elements/forms/button-autofocus.html)
- [ボタンが押されたら表示する](https://itsakura.com/javascript-display)

## ライセンス

このプロジェクトは自由に使用できます。

---

**Happy Shopping!** 🛒
