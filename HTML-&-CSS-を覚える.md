## HTML とは？

* すべてのウェブサイトは HTML で作られている。
* スマホアプリを作ることも可能。
* Windows や macOS などのデスクトップアプリを作ることも可能。
* ウェブサイトの仕組みのまま、スマホアプリのような動作をさせることも可能。（例: Progressive Web Application）

HTML にはバージョンがあり、現在は HTML5 が主流です。 ネットで検索すると HTML4 の情報がたまに出てきてしまうので注意。

## CSS とは？

* HTML に対して、デザイン（専門用語ではプレゼンテーション）をしていくための仕組み。

HTML も CSS も時代とともに徐々に進化はしているが、インターネット初期から現在まで変わらず中核となっている技術であり、今後もこれがなくなることは無いと思われる。

## 必要なソフトウエア

### Visual Studio Code

https://azure.microsoft.com/ja-jp/products/visual-studio-code/

* 無料かつオープンソースのプログラミング用エディター。エディターとはメモ帳のようなもの。
* 一見 Word と似ているが、Word とは違い純粋なテキスト（文字列）しか書くことができない。どちらかといえば「メモ帳」に近い。
* プログラミングを行う上で便利な機能が充実しているが、レポート等を書くのには向いていない。

### Git for Windows

https://gitforwindows.org/

* バージョン管理ソフトと呼ばれるもの。
* 複数の人たちで共同でソフトウエアを開発するために使用される。
* バージョン管理はソフトウエア開発だけでなく、本やマニュアルなどの執筆などでも利用されている。
* 現代のすべてのソフトウエアは、この Git を使用しているといっても間違いではないと言えるほどとても広く使われている。

たとえば、Linux は人類史上最大の共同事業と言われていますが、それを実現できているのはこのソフトのおかげです。

### Node.js

https://nodejs.org/ja/

* Node.js というプログラミング言語のエンジン。
* 動作テストなどで必要になります。

### その他

#### ブラウザ

* Chrome、Firefox、Edge などの最新版。
* Internet Explorer は、使わないようにしましょう。（[マイクロソフト、企業にInternet Explorerの使用をやめるよう要請。「IEは技術的負債もたらす」](https://japanese.engadget.com/2019/02/08/internet-explorer-ie/)）

#### メールアドレス

プログラミングをするのに際して、いくつかのサービスにサインアップする必要があります。

## HTML の構文

以下はもっとも基本的なウェブサイト。このコードは覚えなくても毎回コピペで大丈夫です。

```html
<!DOCTYPE html>
<html lang="ja">
  <head>
    <meta charset="utf-8" />
    <title>Hello World</title>
  </head>

  <body>
    <h1>Hello World</h1>
  </body>
</html>
```

### HTML の構文で覚えておくべきこと。

* 開始タグ（例: `<body>`）と終了タグ（例: `</body>`）で挟まれていること。
* 一部の例外では、開始タグと終了タグの区別がないケースもある。上の例では `<meta ... />` というタグがそう。この場合、末尾の `/` に注目。
* 連続した半角スペース及び、改行は無視される。
* 拡張子は `.html` が一般的。

### 要素、属性、オブジェクト

```html
<h1 class="title">Hello World</h1>
```

* `h1` は要素名。
* `class` は属性。上の例では、`class` という属性の値が `title` という意味。
* `<h1 class="title">` は俗にいうタグと呼ばれるが、タグという言葉はあまり重要ではありません。
* `<h1 class="title">` から `</h1>` までをオブジェクトという。
* 以上をまとめると、上の例は、「`h1` 要素が class 属性の値として `title` を持っている」と説明することができる。

## CSS の構文

```css
body {
  background-color: #ff0000;
}

h1 {
  color: #ffffff;
}
```

* `body` や `h1` の部分は、そのスタイルを適用したいオブジェクトを指定する。オブジェクトの指定方法は他にもたくさんありますので、余裕があれば 「CSSセレクタ」 などのキーワードで Google 検索してみてください。
* `background-color` や `color` はプロパティと呼ばれる。
* プロパティは、対象の要素によっていろいろありますので、「css プロパティ」などのキーワードで検索してみてください。

### CSS を HTML に添付する

以下の例では `<link rel="stylesheet" src="./style.css" />` という記述で CSS を読み込んでいます。

この場合、HTML ファイルと同じフォルダに、`style.css` というファイル名で CSS が保存されている必要があります。

```html
<!DOCTYPE html>
<html lang="ja">
  <head>
    <meta charset="utf-8" />
    <link rel="stylesheet" src="./style.css" />
    <title>Hello World</title>
  </head>

  <body>
    <h1>Hello World</h1>
  </body>
</html>
```

たとえば、一般的な商店や中小企業のホームページは、以上の HTML と CSS だけで作られているケースもたくさんあります。
もし時間があれば、簡単なウェブサイトづくりに挑戦してみましょう。

## おすすめの情報源

* [HTML5リファレンス](http://www.htmq.com/html5/) - HTML だけでなく CSS も幅広くまとまっています。ただし、同じサイト内に HTML4 のページもあるので、うっかりそっちを見てしまわないように注意しましょう。
* [HTML: The Living Standard](https://momdo.github.io/html/dev/) - HTML の公式な仕様書の日本語訳。個人が書いたブログや記事その他の情報源には常に誤りがあります。文章が難しいですが、おや？と思ったらこっちを見たほうが早いこともあります。