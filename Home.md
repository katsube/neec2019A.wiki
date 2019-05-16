日本工学院八王子専門学校 ゲームクリエイター科 4年  
2019年度「クリエイティブリサーチ」のWikiページです。

## 目次
1. [授業概要](#授業概要)
1. [環境設定](#環境設定)
1. [スライド・配布物](#スライド配布物)
1. [理解度チェック](#理解度チェック)
1. [その他](#その他)

## 授業概要
1. シラバス
    * [[AM](docs/syllabus/syllabus_am.png)] [[PM](docs/syllabus/syllabus_pm.png)]
1. 出席
    * 講義内で説明します
1. 課題
    * [[オンライン対戦]] (提出日 2019/07/22 授業終了まで )
    * 理解度チェック（全4〜5回程度）
1. 持ち物
    * 必須：PC、筆記用具
    * 任意：イヤホン
1. 教科書
    * 指定しません。
    * 任意で昨年度の教科書の持参を推奨します。 
        * [Linuxの常識](http://www.amazon.co.jp/exec/obidos/ASIN/4883379426/ichikorocom-22)
        * [SQL基本の知識](http://www.amazon.co.jp/exec/obidos/ASIN/4774144916/ichikorocom-22)
    * 以下の参考書の内容にも触れます。
        * [SCRUM BOOT CAMP THE BOOK](https://www.amazon.co.jp/dp/4798129712/ichikorocom-22)
        * [なぜ、あなたの仕事は終わらないのか](https://www.amazon.co.jp/dp/4905073413/ichikorocom-22)

## 環境設定
* 昨年度のCentOSを利用します。
    * もし削除してしまった場合は[再セットアップ](https://github.com/katsube/neec2018B/wiki/%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97)を行ってください。
        * 教室でダウンロードすると大変時間がかかるため、教卓にUSBメモリを取りに来てください。


* 実習用サーバへログインするためには「**公開鍵**」が必要です。
    * [[実習用サーバ]]に記載されている内容に従って作成と提出を行ってください。

## チュートリアル
1. [[実習用サーバ]]
1. [[ECMAScript]]
1. [[Git応用]]
1. [[SCRUM]]
1. [[a-frame]]


## スライド・配布物
| 回  | 日付 | スライド | 配布物 | 午前内容 | 午後内容 |
|:---:| ----- | :------: |:----:| -------- | ------ |
| 01  | 05-13 |  |  | オリエン       | 総復習         |
| 02  | 05-20 | [PDF](slide/20190520.pdf) [PPT](slide/20190520.pptx) |  | ECMAScript     | Git応用        |
| 03  | 05-27 |  |  | [HTML5] アセット | [MVC] View       |
| 04  | 06-03 |  |  | [HTML5] Canvas   | [MVC] Model      |
| 05  | 06-10 |  |  | [HTML5] WebGL    | [MVC] Controller |
| 06  | 06-17 |  |  | Node.js        | チーム制作1 |
| 07  | 06-24 |  |  | Socket.io 1    | チーム制作2 |
| 08  | 07-01 |  |  | Socket.io 2    | チーム制作3 |
| 09  | 07-08 |  |  | Socket.io 3    | チーム制作4 |
| 10  | 07-15 |  |  | チーム制作5    | チーム制作6 |
| 11  | 07-22 |  |  | 発表会準備     | 発表会 |
| 12  | 10-07 |  |  | まとめ         | まとめ |


## 理解度チェック
これまで実施した問題です。欠席したため提出をしたい、または再提出を希望する場合はPDFファイルを各自で印刷し、学籍番号と氏名を記入し7月22日の授業終了までに提出してください。

|  日付  |  ファイル   |  概要  |
|:-----:| ------- | -------|
| 05-13 | [PDF](docs/check/1st_20190513.pdf) | 昨年度の復習  |
| - |  |  |
| - |  |  |
| - |  |  |
| - |  |  |


## その他
### よくある質問

<dl>
  <dt>Q. 実習用サーバに接続できません</dt>
  <dd>
  A. 質問に来てください。またその際に詳しい症状を教えてください。学内で利用する場合は無線LANに接続し、有線LANのコネクタはPCから物理的に外してください。
  </dd>

  <dt>Q. 長らく休んでいましたがどうすれば良いですか？</dt>
  <dd>A. 環境設定を行い、理解度チェックの提出、チーム制作への参加をお願いします。なお欠席が4回以上ある場合は学校規定により単位認定が行われません（公欠を除く）</dd>

  <dt>Q. 単位を得られなかった場合のレポート内容は何ですか？</dt>
  <dd>A. 本ページに記載されている「参考書」の内容に基づいた小論文の作成を予定しています。詳細は時期が来たら学校から伝達されます</dd>

  <dt>Q. チーム制作は1人で提出しては駄目ですか？</dt>
  <dd>A. 特別な事情があれば考慮しますが、原則複数人で1チームとします。クライアントとサーバに別れて開発を行う、またGitを複数人で同時に操作するやり方を学習をするためです。</dd>
</dl>

### ドキュメント
| 技術         | ドキュメント                                |
| ----------- | ------------------------------------------|
| HTML        | [W3C](https://www.w3.org/TR/html5/) ( [日本語訳](https://momdo.github.io/html5/Overview.html) ) [MDN](https://developer.mozilla.org/ja/docs/Web/HTML)
| CSS         | [MDN](https://developer.mozilla.org/ja/docs/Web/CSS/Reference) |
| JavaScript  | [MDN](https://developer.mozilla.org/ja/docs/Web/JavaScript) |
| PHP         | [php.net](http://php.net/manual/ja/) |
| MySQL       | [MySQL.com](https://dev.mysql.com/doc/refman/5.6/ja/) |
| Node        | [Express](http://hideyukisaito.github.io/expressjs-doc_ja/guide/) [Socket.IO](https://socket.io/) |

### 素材
* 画像
    * [ジュエルセイバー](http://www.jewel-s.jp/download/)
    * [ゆるドラシル](http://yurudora.com/tkool/)
    * [イラストや](https://www.irasutoya.com/)
* ビッグデータ
    * [情報学研究データリポジトリ](http://www.nii.ac.jp/dsc/idr/index.html)

