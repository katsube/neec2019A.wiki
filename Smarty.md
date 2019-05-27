日本語の[公式ドキュメント](https://www.smarty.net/docs/ja/)が用意されています。詳細はそちらを参照してください。

## 目次
1. [基本的な利用方法](#基本的な利用方法)
    1. [ダウンロード](#ダウンロード)
    1. [HelloWorld](#helloworld)
    1. [修飾子](#修飾子)
        1. [大文字にする](#大文字にする)
        1. [HTMLで利用できない文字を変換する](#htmlで利用できない文字を変換する)
        1. [時間を指定した書式で表示する](#時間を指定した書式で表示する)
        1. [検索置換を行う](#検索置換を行う)
    1. [制御構造](#制御構造)
        1. [条件分岐](#条件分岐)
        1. [ループ](#ループ)
    1. [配列の走査](#配列の走査)
        1. [配列](#配列)
        1. [連想配列](#連想配列)
        1. [連想配列の配列](#連想配列の配列)
    1. [組み込み関数](#組み込み関数)
        1. [ファイルを埋め込む](#ファイルを埋め込む)
        1. [中括弧を利用する](#中括弧を利用する)
        1. [余分なスペースや改行を削除する](#余分なスペースや改行を削除する)
    1. [設定](#設定)


## 基本的な利用方法
### ダウンロード
公式サイトの`Smarty 3 latest`の項目からバージョン3系をダウンロードします。  
[https://www.smarty.net/download](https://www.smarty.net/download)


ダウンロード後、圧縮されているファイルを解凍し`smarty`ディレクトリを利用したいプロジェクトの好きな場所に配置します。

### HelloWorld

テンプレートの拡張子は`.tpl`とするのがお約束ですが、`.html`など自由につけてかまいません。ここでは`template.tpl`と命名しています。

```smarty
<html>
<head>
  <title>Hello Smarty</title>
</head>
<body>
  <h1>{$message}</h1>
</body>
</html>
```


Smartyクラスを利用しテンプレートに所定の文字列を差し込みます。ここでは`index.php`と命名しています。

```php
<?php
require_once('./smarty/libs/Smarty.class.php');

$smarty = new Smarty();
$smarty->assign('message', 'Helloworld');
$smarty->display('template.tpl');
```

実行する前に以下の作業を行います。

```shellsession
$ cd (index.phpが存在するディレクトリ)
$ mkdir templates_c/
$ chmod 666 templates_c/
$ sudo chmod 755 -R smarty/
```

テンプレートとPHPの2つのファイルを用意し、PHPを実行すると最終的に`<h1>{$message}</h1>`の部分が`<h1> Helloworld</h1>`に置き換わって表示されます。



### 修飾子
#### 大文字にする

index.php

```php
<?php
require_once('./smarty/libs/Smarty.class.php');

$smarty = new Smarty();
$smarty->assign('message', 'Helloworld');
$smarty->display('template.tpl');
```

template.tpl

```smarty
<h1>{$message|upper}</h1>
```

最終的に`<h1>HELLOWORLD</h1>`と出力されます。


#### HTMLで利用できない文字を変換する

index.php

```php
<?php
require_once('./smarty/libs/Smarty.class.php');

$smarty = new Smarty();
$smarty->assign('message', '<b>Helloworld</b>');
$smarty->display('template.tpl');
```

template.tpl

```smarty
{$message|escape}
```

最終的に`&lt;b&gt;Helloworld&lt;/b&gt;`と出力されます。


#### 時間を指定した書式で表示する

index.php

```php
<?php
require_once('./smarty/libs/Smarty.class.php');

$smarty = new Smarty();
$smarty->assign('now', time());
$smarty->display('template.tpl');
```

template.tpl

```smarty
{$now|date_format:'%Y-%m-%d %H:%M:%S'}
```

最終的に`2019-05-24 12:23:26`といった書式で現在の日時が出力されます。詳しい書式の指定方法については[公式ドキュメント](https://www.smarty.net/docs/ja/language.modifier.date.format.tpl)を参照してください。


#### 検索置換を行う

```php
<?php
require_once('./smarty/libs/Smarty.class.php');

$smarty = new Smarty();
$smarty->assign('message', 'たしたたにがたみはりんたごたしか食たべなたい');
$smarty->display('template.tpl');
```

template.tpl

```smarty
{$message|replace:'た':''}
```

最終的に`しにがみはりんごしか食べない`と出力されます。

### 制御構造
#### 条件分岐

index.php

```php
<?php
require_once('./smarty/libs/Smarty.class.php');

$smarty = new Smarty();
$smarty->assign('animal', 'cat');
$smarty->display('template.tpl');
```

template.tpl

```smarty
{if $animal === 'cat'}
  猫です
{elseif $animal === 'dog'}
  犬です
{else}
  {$animal}です
{/if}
```

#### ループ

index.php

```php
<?php
require_once('./smarty/libs/Smarty.class.php');

$smarty = new Smarty();
$smarty->assign('from', 3);
$smarty->assign('to',   5);
$smarty->display('template.tpl');
```

template.tpl

```smarty
<ul>
{for $i=$from to $to}
  <li>{$i}</li>
{/for}
</ul>
```

最終的に以下のHTMLが出力されます。

```html
<ul>
  <li>3</li>
  <li>4</li>
  <li>5</li>
</ul>
```

### 配列の走査
#### 配列

index.php

```php
<?php
require_once('./smarty/libs/Smarty.class.php');

$smarty = new Smarty();
$smarty->assign('animals', ['apple', 'banana', 'orange']);
$smarty->display('template.html');
```

template.tpl

```smarty
<ul>
{foreach $animals as $animal}
  <li>{$animal}</li>
{/foreach}
</ul>
```

#### 連想配列

index.php

```php
<?php
require_once('./smarty/libs/Smarty.class.php');

$value = [
    'name'    => '太郎'
  , 'address' => '北海道'
];

$smarty = new Smarty();
$smarty->assign('person', $value);
$smarty->display('template.tpl');
```

template.tpl

```smarty
<dl>
  <dt>名前</dt><dd>{$person.name}</dd>
  <dt>住所</dd><dd>{$person.address}</dd>
</dl>
```

#### 連想配列の配列

index.php

```php
<?php
require_once('./smarty/libs/Smarty.class.php');

$value = [
    ['name'=>'太郎', 'address'=>'北海道']
  , ['name'=>'次郎', 'address'=>'東京都']
  , ['name'=>'三郎', 'address'=>'沖縄県']
];

$smarty = new Smarty();
$smarty->assign('persons', $value);
$smarty->display('template.tpl');
```

template.tpl

```smarty
<dl>
  {foreach $persons as $person}
    <dt>名前</dt><dd>{$person.name}</dd>
    <dt>住所</dd><dd>{$person.address}</dd>
  {/foreach}
</dl>
```


### 組み込み関数
#### ファイルを埋め込む

index.php

```php
<?php
require_once('./smarty/libs/Smarty.class.php');

$smarty = new Smarty();
$smarty->display('template.tpl');
```


template.tpl

```smarty
<html>
<head>
  <title>Hello Smarty</title>
</head>
<body>
  <h1>Hello</h1>

  {include file="footer.tpl"}
</body>
</html>
```

footer.tpl

```smarty
<footer>
  Copyright © 2019 Foobar
</footer>
```

#### 中括弧を利用する

`{literal}〜{/literal}`で囲んだ間の文字列はSmarty構文が適用されなくなります。例えばJSやCSSをテンプレート内で利用する場合などに用います。

index.php

```php
<?php
require_once('./smarty/libs/Smarty.class.php');

$smarty = new Smarty();
$smarty->display('template.tpl');
```


template.tpl

```smarty
<script>
{literal}
  function hello(){
    alert("Hello!");
  }
{/literal}
</script>
```

#### 余分なスペースや改行を削除する

index.php

```php
<?php
require_once('./smarty/libs/Smarty.class.php');

$smarty = new Smarty();
$smarty->display('template.tpl');
```


template.tpl

```smarty
{strip}
<dl>
    <dt>名前</dt>
    <dd>太郎</dd>

    <dt>住所</dd>
    <dd>北海道</dd>
</dl>
{/strip}
```

最終的に以下のように出力されます。

```html
<dl><dt>名前</dt><dd>太郎</dd><dt>住所</dd><dd>北海道</dd></dl>
```


### 設定
Smartyには様々な設定項目が用意されています。開発中に変更したくなった時のことを考え、Smartyのインスタンスの作成は共通の関数やメソッドで行うのが定石です。

```php
<?php
require_once('./smarty/libs/Smarty.class.php');

/**
 * Smartyインスタンスを生成し返却する
 *
 * @param  void
 * @return object
 */
function getSmarty(){
  $smarty = new Smarty();

  // テンプレート設定
  $smarty->template_dir = 'templates/';   // テンプレートの保存ディレクトリ
  $smarty->compile_dir  = 'templates_c';  // コンパイルしたテンプレートの保存先

  // キャッシュ設定
  $smarty->caching        = true;      // キャッシュするか
  $smarty->cache_lifetime = 120;       // キャッシュ時間
  $smarty->cache_dir      = 'cache/';  // キャッシュデータの保存先

  return( $smarty );
}

$view = getSmarty();
$view->assign('message', 'Helloworld');
$view->display('template.tpl');
```

