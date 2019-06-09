## 目次
1. [利用例](#利用例)
1. [コントローラーの基本構成](#コントローラーの基本構成)
    1. [スーパークラス](#スーパークラス)
1. [ルーティング](#ルーティング)
    1. [イメージ](#イメージ)
    1. [go.php](#gophp)


## 利用例
[[Model]]と同様に、すべてのコントローラーで利用する機能をスーパークラスにまとめることで非常にスッキリとした印象を受けると思います。

```php
<?php
require_once('model/message.php');

class TalkController extends BaseController{
  private $mMessage;

  function __construct(){
    parent::__construct();
    $this->mMessage = new MessageModel();
  }

  function get(){
    $this->assign('msg', $this->mMessage->get());
    $this->display('talk/list.html');
  }

  function add(){
    $this->assign('result', $this->mMessage->add());
    $this->display('talk/add.html');
  }
}
```

後述するルーティングと併用することで、例えば`http://example.com/go.php/talk/add`にリクエストがあった場合、上記のaddメソッドを実行するといったことも可能です。



## コントローラーの基本構成
### 構成
![コントローラー](image/mvc/controller1.png)


### スーパークラス
```php
<?php
require_once('./smarty/libs/Smarty.class.php');

class BaseController{
  private $smarty;

  /**
   * コンストラクタ
   */
  function __construct(){
    $this->smarty = $this->_initSmarty();
  }

  /**
   * Smartyのラッパー
   */
  function assign($key, $value){
    $this->smarty->assign($key, $value);
  }

  function display($file){
    $this->smarty->display($file);
  }


  /**
   * Smarty インスタンス作成
   */
  private function _initSmarty(){
    $smarty = new Smarty();

    // 各種設定
    $smarty->template_dir = './view/';

    return($smarty);
  }
}
```



## ルーティング

### イメージ
![ルーティング](image/mvc/controller2.png)

### go.php

```php
<?php
require_once('./controller/base.php');
require_once('./model/base.php');

//-------------------------------
// リクエストされたURLを解析
//-------------------------------
$request = parse();
$ctrl   = $request['controller'];
$method = $request['method'];
$param  = $request['param'];
$file   = $request['file'];

//-------------------------------
// Controller読み込み
//-------------------------------
require_once($file);

//-------------------------------
// 存在すれば実行する
//-------------------------------
if(     is_callable([$ctrl, $method])           // 存在チェック
     && (strcmp('BaseController', $ctrl) != 0)  // スーパークラスは直接実行しない
     && !preg_match('/^_/', $method)){          // '_'で始まるメソッドは実行しない

  // 実行する
  $obj = new $ctrl();
  call_user_func([$obj, $method], $param);
}
else{
  // 存在しない
  header("HTTP/1.1 404 Not Found");
}


/**
 * URLをパースする
 *
 */
function parse(){
  $arr  = [];

  if( isset($_SERVER['PATH_INFO']) ){
    $query = $_SERVER['PATH_INFO'];
    $arr   = explode('/', ltrim($query, '/')); //先頭の'/'を削除しsplit
  }

  $ctrl   = (isset($arr[0]))?   ucfirst($arr[0]).'Controller' :  'IndexController';
  $method = (isset($arr[1]))?   $arr[1] : 'index';
  $param  = (count($arr) > 1)?  array_slice($arr, 2) : [];
  $file   = sprintf('./controller/%s.php', $arr[0]);

  return([
    'controller' => $ctrl,
    'method'     => $method,
    'param'      => $param,
    'file'       => $file
  ]);
}
```


