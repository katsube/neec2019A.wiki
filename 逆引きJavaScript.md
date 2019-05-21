JavaScriptの処理を目的別に掲載しています。  
HTMLやCSSの操作など基本的な部分は[昨年のWiki](https://github.com/katsube/neec2018B/wiki/JavaScript%E3%81%AE%E3%81%AF%E3%81%98%E3%82%81%E6%96%B9)を参照してください。

## 目次
1. [サーバと通信をしたい](#サーバと通信をしたい)
1. [一定時間毎に処理をしたい](#一定時間毎に処理をしたい)

## 逆引き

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