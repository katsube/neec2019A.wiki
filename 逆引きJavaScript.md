JavaScriptの処理を目的別に掲載しています。  
HTMLやCSSの操作など基本的な部分は[昨年のWiki](https://github.com/katsube/neec2018B/wiki/JavaScript%E3%81%AE%E3%81%AF%E3%81%98%E3%82%81%E6%96%B9)を参照してください。

## 目次
1. [サーバと通信をしたい](#サーバと通信をしたい)
    1. [GETメソッド](#getメソッド)
    1. [POSTメソッド](#postメソッド)
1. [一定時間毎に処理をしたい](#一定時間毎に処理をしたい)
1. [ブラウザ内部にデータを保存する](#ブラウザ内部にデータを保存する)
1. [ページ中にデータを埋め込む](#ページ中にデータを埋め込む)
    1. [画像1](#画像1)
    1. [音声1](#音声1)
1. [事前ロードを行う](#事前ロードを行う)
    1. [画像2](#画像2)
    1. [音声2](#音声2)

## 逆引き

### 音声を再生したい

別の項目でもこの説明が登場するが、Webブラウザのセキュリティ対策の影響で、何らかのボタンをクリックしないと自動的に再生を開始することができなくなっている。逆に音声を再生するボタンを一度でもクリックしてもらえればあとは自由に再生できる。

```html
<audio id="target" preload="auto">
  <source src="click1.mp3" type="audio/mp3">
</audio>

<form>
  <button type="button" id="btn-play">SE</button>
</form>

<script>
  document.querySelector("#btn-play").addEventListener("click", ()=>{
    const se = document.querySelector("#target");
    se.play();
  });
</script>
```

loop属性を付加すると、ループ再生される。BGMなどに利用する。

```html
<audio loop>
```

controls属性を付加すると、再生や停止ボタンが表示される。ユーザーに音の操作を提供する場合に用いる。

```html
<audio controls>
```


### サーバと通信をしたい
ここでは昨年学習したXMLHttpRequestを利用したサンプルを掲載しています。  
最近では[Fetch API](https://developer.mozilla.org/ja/docs/Web/API/Fetch_API/Using_Fetch)を利用した方がシンプルに記述できますので興味があれば調べてみてください。


#### GETメソッド

```javascript
<script>
  // APIに渡す引数
  const query = "foo=" + encodeURIComponent("123") + "&" +
                "bar=" + encodeURIComponent("567");

  const request = new XMLHttpRequest();
  request.open("GET", `/api/foo.php?${query}`, false);
  request.onreadystatechange = function(){
    if( request.status === 200 || request.status === 304 ){
    	let text = request.responseText;
    	let json = JSON.parse(text);
    	
    	// ここに受信時の処理
    }
  }
  request.send();
</script>
```

#### POSTメソッド

```javascript
<script>
  // APIに渡す引数
  const query = "foo=" + encodeURIComponent("123") + "&" +
                "bar=" + encodeURIComponent("567");

  const request = new XMLHttpRequest();
  request.open("POST", "/api/foo.php", false);
  request.onreadystatechange = function(){
    if( request.status === 200 || request.status === 304 ){
    	let text = request.responseText;
    	let json = JSON.parse(text);
    	
    	// ここに受信時の処理
    }
  }
  request.setRequestHeader("Content-Type", "application/x-www-form-urlencoded");
  request.send(query);
</script>
```


### 一定時間毎に処理をしたい

1秒置きに"Hello"と表示され、5秒経過するとタイマーが解除されます。

```javascript
let counter = 1;

// タイマーセット
let timer = setInterval( () => {
  console.log("Hello");
  counter++;

  // タイマー解除
  if( counter > 5 ){
    clearInterval(timer);
  }
}, 1000);  // 間隔はミリ秒で指定
```

### ブラウザ内部にデータを保存する

WebStrorageの機能を利用します。いわゆるKVSです。

以下のサンプルをリロードする度にブラウザ内部に保管されている値が増えて行くのが確認できます。

```javascript
const storage = localStorage;

let foo = storage.getItem("foo");
if( foo === null ){
  storage.setItem("foo", 1);
}
else{
  storage.setItem("foo", Number(foo) + 1);
}
console.log(foo);
```

localStorageは永続的にデータが保存されますが、一時的な利用の場合はブラウザが終了する際にデータが破棄されるsessionStorageを使います。データの保管領域はある程度の上限があるので節約して利用します。


上記で取り上げた物以外にも以下のような機能が用意されています。

<dl>
  <dt>length</dt>
  <dd>保存されているデータの個数</dd>

  <dt>key(n)</dt>
  <dd>n番目の要素を返却</dd>

  <dt>removeItem(key)</dt>
  <dd>レコードkeyを削除</dd>

  <dt>clear()</dt>
  <dd>すべてのレコードを削除</dd>
</dl>

保存されるデータが文字列になる点に注意する必要があります。
上記の例では取り出した値をキャストしていますが、データ型を保持したまま保存したい場合はJSON文字列などに変換します。


```javascript
const storage = localStorage;
const data1   = {int:123, str:"Hello"};

// 保存
storage.setItem("bar", JSON.stringify(data1));

// 取り出し
const data2 = storage.getItem("bar");

console.log(JSON.parse(data2));
```


### ページ中にデータを埋め込む
#### 画像1

通常src属性にはURLを指定しますが、以下のようにdataスキームを利用することでデータを直接埋め込むことが可能です。

```html
<img src="data:image/png;base64,(BASE64でエンコードしたデータ)">
```

まずは利用したいデータをbase64コマンドでエンコードします。

```
$ base64 example.png
iVBORw0KGgoAAAA(中略)K5CYII=
```

imgタグにそのままコピペします。

```html
<img src="data:image/png;base64,iVBORw0KGgoAAAA(中略)K5CYII=">
```

JavaScriptで挿入したい場合は以下のようにします。

```html
<img id="target">

<script>
  const imgdata =   "data:image/png;base64,"         // dataスキーマ
                  + "iVBORw0KGgoAAAA(中略)K5CYII=";  // BASE64化した画像データ

  document.querySelector("#target").setAttribute("src", imgdata);
</script>
```

#### 音声1
音声も画像と同様に行うことができます。

```html
<audio>
  <source src="data:audio/mp3;base64,(BASE64でエンコードしたデータ)" type="audio/mp3">
</audio>
```



### 事前ロードを行う
ネットワーク上から指定ファイルをダウンロードし、メモリ上に展開する簡易的な方法について掲載します。

#### 画像2

```javascript
window.onload = () => {
  // 利用する画像のリスト
  const images = [
      'http://neecbox.net/asset/image/char01.png'
    , 'http://neecbox.net/asset/image/char02.png'
    , 'http://neecbox.net/asset/image/char03.png'
  ];

  // 事前ロード
  imageLoad(images, () => {
    alert("すべての画像をpreloadしました");
  });


  /**
   * 画像の事前ロード
   *
   * @param  {array}    images   画像のURL一覧
   * @param  {function} callback 全画像のロード完了後に実行する処理
   * @return {void}
   */
  function imageLoad(images, callback){
    let loaded = 0;    // ロードが完了した画像のカウンタ

    for (let i=0; i<images.length; i++){
      // 事前ロード
      const img = document.createElement('img');
      img.src = images[i];  // ここでネットワークからダウンロードし、
                            // メモリ上にロードしている

      // 読み込み完了時の処理
      img.onload = () => {
        console.log(`${images[i]} loaded!`);
        loaded++;
        
        // 全画像をロードした際の処理
        if( loaded === images.length){
          callback();
        }
      };
    }
  }
}
```

#### 音声2
HTML5で音声の取り扱いは若干面倒なため、今回は便利ライブラリである[HOWLER.js](https://github.com/goldfire/howler.js)を用いたサンプルを掲載する。

昨今Webブラウザのセキュリティ対策の影響で、何らかのボタンをクリックしないと自動的に再生を開始することができなくなっている。逆に音声を再生するボタンを一度でもクリックしてもらえればあとは自由に再生できる。

```html
<form>
  <button id="btn-bgm" type="button">BGM再生</button>
  <button id="btn-se" type="button">SE再生</button>
</form>

<script src="https://cdnjs.cloudflare.com/ajax/libs/howler/2.1.2/howler.min.js"></script>
<script>
var audios = [
   'http://neecbox.net/asset/sound/title.ogg'
 , 'http://neecbox.net/asset/sound/click1.mp3'
];

loadAudio(audios, (list) => {
  document.querySelector("#btn-bgm").addEventListener("click", ()=>{
    list['http://neecbox.net/asset/sound/title.ogg'].play();
  });
  document.querySelector("#btn-se").addEventListener("click", ()=>{
    list['http://neecbox.net/asset/sound/click1.mp3'].play();
  });
});


/**
 * 音声の事前ロード
 *
 * @param  {array}    audios   音声のURL一覧
 * @param  {function} callback 全音声のロード完了後に実行する処理
 * @return {void}
 */
function loadAudio(audios, callback){
  let result = {};  // 音声ファイルのオブジェクト格納先
  let loaded = 0;   // ロードが完了した画像のカウンタ

  for( let i=0; i<audios.length; i++ ){
    const url = audios[i];
    result[url] = new Howl({src: [url]});

    // 読み込み完了時の処理
    result[url].once('load', ()=>{
      console.log(`${url} loaded!`);
      loaded++;

      // 全音声ファイルをロードした際の処理
      if( loaded === audios.length ){
        callback(result);
      }
    });
  }
}
</script>
```

