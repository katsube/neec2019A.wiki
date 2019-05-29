実際の開発ではO/Rマッパーなどのライブラリを用いるケースもありますが、今回は学習を目的として独自のModel用クラスを作成します。

## 目次
1. [利用例](#利用例)
1. [モデルの基本構成](#モデルの基本構成)
    1. [スーパークラス](#スーパークラス)
    1. [モデル](#モデル)


## 利用例

データの操作を「モデル」へ逃がすことで、非常にスッキリとした印象を受けると思います。このPHPの仕事は**仲介役**であることに注目してください。

```php
<?php
require_once('./models/MessageModel.php');
require_once('./smarty/libs/Smarty.class.php');

$msg = new MessageModel();
$log = $msg->get();

$smarty = new Smarty();
$smarty->assign('log', $log);
$smarty->display('template.tpl');
```

## モデルの基本構成

![Model](image/mvc/model1.png)



### スーパークラス

データを操作する基本的な機能を列挙していきます。ここではデータベースを利用していますが、これをテキストファイルや外部のサーバに変更した場合でも上の階層には影響がないような作りをするのがベストです。

```php
<?php
class BaseModel {
    // コンストラクタ
    function __construct(){
        $this->_connect();
    }

    // SQLを実行
    function query(){
      // 具体的な処理
    }

    // DBへ接続
    private function _connect(){
      // 具体的な処理
    }
}
```



### モデル

スーパークラスを継承し、データ種別ごとにクラスを用意していきます。実際にはValidationなどもモデルで行います。

```php
<?php
require_once('./models/BaseModel.php');

class MessageModel extends BaseModel{
    function get(){
        return( $this->query('SELECT * FROM Chat') );
    }

    function add($uname, $msg){
        $ret = $this->query(
              'INSERT INTO Chat(uname, msg, regist) VALUES(?,?,?)'
            , [$uname, $msg, time()]
        );

        return($ret);
    }
}
```

