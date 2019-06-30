## 準備
### Node.js/npmのインストール

[公式サイト](https://nodejs.org/ja/)からLTS版をダウンロードし、インストールします。

WindowsならPowerShell、CentOSならTerminalを起動し正常にインストールされたか確認します。Node.jsをインストールするとnpmコマンドも同時に入ります。

```
$ node --version
v10.16.0

$ npm --version
6.9.0
```

## プロジェクトを始める

### ディレクトリの作成
適当な名前のディレクトリを作成し、カレントディレクトリを移動します。

```
$ mkdir myproject
$ cd myproject
```

このタイミングでGitHubなどにリポジトリを作成し、Gitの管理下に置くのがおすすめです。


### package.jsonの作成
プロジェクトの設定ファイルである`package.json`を、npmコマンドを実行して作成します。対話形式で必要な情報を入力することになりますが、現時点で不明な箇所はひとまずEnterキーで先に進むことができます。

```
$ npm init
package name: (myproject) 
version: (1.0.0) 
description: 
entry point: (index.js) 
test command: 
git repository: 
keywords: 
license: (ISC) 
About to write to /myproject/package.json:

{
  "name": "myproject",
  "version": "1.0.0",
  "description": "プロジェクトの説明",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Makito Katsube <katsubemakito@gmail.com> (http://github.com/katsube)",
  "license": "ISC"
}


Is this OK? (yes) 
```

`ls`コマンドを実行すると`package.json`が作成されているのが確認できます。中身は単なるJSONファイルなので適当なテキストエディタで編集することが可能です。

```
$ ls
package.json

$ cat package.json
{
  "name": "myproject",
  "version": "1.0.0",
  "description": "プロジェクトの説明",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Makito Katsube <katsubemakito@gmail.com> (http://github.com/katsube)",
  "license": "ISC"
}
```

### モジュールのインストール
例えば`express`や`Socket.io`などの標準モジュール以外のモジュールを利用する場合、別途インストールする必要があります。

expressをインストールするには以下のようにコマンドを実行します。ネットワーク経由でインストールされますので、インターネットに接続されている必要があります。

```
$ npm install express
npm notice created a lockfile as package-lock.json. You should commit this file.

+ express@4.17.1
added 50 packages from 37 contributors and audited 126 packages in 5.864s
found 0 vulnerabilities
```

expressの実行に必要なファイルがコマンド一発ですべて入ります。インストールされたファイルはすべて`node_modules`ディレクトリの下に保存されます。

```
$ ls
node_modules/      package-lock.json  package.json

$ ls node_modules 
accepts/             depd/                fresh/               mime-db/             range-parser/        type-is/
array-flatten/       destroy/             http-errors/         mime-types/          raw-body/            unpipe/
body-parser/         ee-first/            iconv-lite/          ms/                  safe-buffer/         utils-merge/
bytes/               encodeurl/           inherits/            negotiator/          safer-buffer/        vary/
content-disposition/ escape-html/         ipaddr.js/           on-finished/         send/
content-type/        etag/                media-typer/         parseurl/            serve-static/
cookie/              express/             merge-descriptors/   path-to-regexp/      setprototypeof/
cookie-signature/    finalhandler/        methods/             proxy-addr/          statuses/
debug/               forwarded/           mime/                qs/                  toidentifier/
```

インストールが完了すると`package.json`にも変化があります。`dependencies`の項目にインストールしたモジュールが自動的に記録されます。

```
$ cat package.json 
{
  "name": "myproject",
  "version": "1.0.0",
  "description": "プロジェクトの説明",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Makito Katsube <katsubemakito@gmail.com> (http://github.com/katsube)",
  "license": "ISC",
  "dependencies": {
    "express": "^4.17.1"
  }
}
```

新たに作成された`package-lock.json`は、モジュールの細かいバージョン情報を記録するためのものです。このファイルは基本的に編集しません。


### Gitに登録しないファイル

原則、`node_modules`の下にいるファイルはGitに登録しません。
以下のような内容のファイルを、`.gitignore`という名前で作成し、うっかり登録しないよう設定しておきます。

```
node_modules/
```

特別な事情がない場合`.gitignore`はプロジェクトの一番上の階層に置いておきます。

```
$ ls -a1
./
../
.gitignore
node_modules/
package-lock.json
package.json
```

`.gitignore`ファイルを作成したら、Gitで忘れずにcommitしておきましょう。


## プロジェクトを再現する

`node_modules`ディレクトリをGitへ登録しないため、他の開発者が自分の環境で動かしたい場合には必要なモジュールを各自でインストールする必要があります。


まずは適当な場所にcloneし、中に入ります。

```
$ git clone https://github.com/katsube/mypproject
$ cd myproject
```


コマンド一発で必要なモジュールがすべてインストールされます。`npm install`は`package.json`を参照し自動的にすべてのモジュールを取得してくれます。

```
$ npm install
```

