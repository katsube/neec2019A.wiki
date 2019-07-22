日本工学院八王子専門学校 ゲームクリエイター科 4年  
2019年度「クリエイティブリサーチ」のWikiページです。

## 目次
1. [授業概要](#授業概要)
1. [環境設定](#環境設定)
1. [チュートリアル](#チュートリアル)
1. [スライド・配布物](#スライド配布物)
    * [オンラインクイズ](#オンラインクイズ) 
1. [理解度チェック](#理解度チェック)
1. [その他](#その他)

## 授業概要
1. シラバス
    * [[AM](docs/syllabus/syllabus_am.png)] [[PM](docs/syllabus/syllabus_pm.png)]
1. 出席
    * 講義内で説明します
1. 課題
    * [[オンライン対戦]]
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
* 昨年度のVirtualBox+CentOSを利用します。
    * もし削除してしまった場合は[再セットアップ](https://github.com/katsube/neec2018B/wiki/%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97)を行ってください。
        * 教室でダウンロードすると大変時間がかかるため、USBメモリを教卓まで取りに来てください。


* 実習用サーバへログインするためには「**公開鍵**」が必要です。
    * [[実習用サーバ]]に記載されている内容に従って作成と提出を行ってください。

## チュートリアル
1. [[実習用サーバ]]
    * [[ポート番号]]
1. [[ECMAScript]]
    * [[逆引きJavaScript]]
    * [[JSプロジェクトの初め方]]
1. [[Git応用]]
1. MVC
    * View - [[Smarty]]
    * [[Model]]
    * [[Controller]]
1. [[SCRUM]]
1. [[a-frame]]

### おまけ

* [[発表のテンプレ]]


## スライド・配布物
| 回  | 日付 | スライド | 配布物 | 午前内容 | 午後内容 |
|:---:| ----- | :------: |:----:| -------- | ------ |
| 01  | 05-13 |  |  | オリエン       | 総復習         |
| 02  | 05-20 | [PDF](slide/20190520.pdf) [PPT](slide/20190520.pptx) |  | ECMAScript     | Git応用        |
| 03  | 05-27 | [PDF](slide/20190527.pdf) | [ZIP](attach/20190527.zip) | [HTML5] アセット | [MVC] View       |
| 04  | 06-03 | [PDF](slide/20190603.pdf) | [ZIP](attach/20190603.zip) | [HTML5] Canvas   | [MVC] Model      |
| 05  | 06-10 | [PDF](slide/20190610.pdf) | [ZIP](attach/20190610.zip) | [HTML5] WebGL    | [MVC] Controller |
| 06  | 06-17 | [PDF](slide/20190617.pdf) | [ZIP](attach/20190617.zip) | Node.js        | チーム制作1 |
| 07  | 06-24 | [PDF](slide/20190624.pdf) | [ZIP](attach/20190624.zip) | Socket.io 1    | チーム制作2 |
| 08  | 07-01 | [PDF](slide/20190701.pdf) | [ZIP](attach/20190701.zip) | Socket.io 2    | チーム制作3 |
| 09  | 07-08 | [PDF](slide/20190708.pdf) | [ZIP](attach/20190708.zip) | Socket.io 3    | チーム制作4 |
| 10  | 07-15 | [PDF](slide/20190715.pdf) |  | チーム制作5    | チーム制作6 |
| 11  | 07-22 | [PDF](slide/20190722.pdf) |  | 発表会準備     | 発表会 |
| 12  | 10-07 |  |  | まとめ         | まとめ |

### サンプルプロジェクト
AMの授業中に作成した「サンプル」を以下のリポジトリにアップしています。チーム制作や自習などの参考にしてください。必要に応じて適宜更新する場合があります。


* [オンラインクイズ](https://github.com/katsube/neec-quiz)
* [オンラインPaint](https://github.com/katsube/neec-paint)
 

## 理解度チェック
これまで実施した問題です。学籍番号と氏名を記入し7月22日の授業終了までに提出してください。より高い点数を希望する場合は再提出も受け付けています。

|  日付  |  ファイル   |  概要  |  備考  |
|:-----:| ------- | ------- | ------------ |
| 05-13 | [PDF](docs/check/1st_20190513.pdf) | 昨年度の復習  |  |
| 05-27 | [PDF](docs/check/2nd_20190527.pdf) | Git応用/ECMAScript | |
| 06-17 | [ZIP](docs/check/3rd_20190617.zip) | HTML5/MVC | [ソース](https://gist.github.com/katsube/d4bb7c173b776d712568c150dcaacbc1) |
| 07-08 | [PDF](docs/check/4th_20190708.pdf) | SCRUM/Socket.io | |

* 提出は印刷した物のみ受理します
* 学籍番号、氏名が記入されていない、または本人が特定できない場合は受理できません
* 自身で印刷する場合は1つのPDFが2ページ分ありますので、両面印刷を行うかバラバラにならないようホッチキスなどで留めてから提出してください。
* 再提出は何度でも可能です。


## その他
### よくある質問

<dl>
  <dt>Q. 実習用サーバに接続できません</dt>
  <dd>
  A. 質問に来てください。またその際に詳しい症状を教えてください。<strike>学内で利用する場合は無線LANに接続し、有線LANのコネクタはPCから物理的に外してください。</strike>(学内の有線LANからも接続できるようになりました)
  </dd>

  <dt>Q. 長らく休んでいましたがどうすれば良いですか？</dt>
  <dd>A. 環境設定を行い、理解度チェックの提出、チーム制作への参加をお願いします。インターン等で長期の公欠となった場合も提出物で成績をつけますので注意してください。なお欠席が4回以上ある場合は学校規定により単位認定が行われません（公欠を除く）</dd>

  <dt>Q. 単位を得られなかった場合の救済措置（レポート）はありますか？</dt>
  <dd>A. 本ページに記載されている「参考書」の内容に基づいた小論文の作成を予定しています。詳細は時期が来たら学校から伝達されます</dd>

  <dt>Q. チーム制作は1人で提出しては駄目ですか？</dt>
  <dd>A. 特別な事情があれば考慮しますが、原則複数人で1チームとします。クライアントとサーバに別れて開発を行う、またGitを複数人で同時に操作するやり方を学習をするためです。</dd>

  <dt>Q. チーム制作のアセットに他者の著作物が含まれても良いですか</dt>
  <dd>A. フリー素材など著作者が許可している利用方法であれば問題ありません。教育目的での利用ではありますが著作権に対する意識を持ち無断利用することは控えてください。</dd>

  <dt>Q. チーム制作が最後まで完成しませんでした。どうすれば良いですか</dt>
  <dd>A. できたところまでをGitHub上に登録し提出してください。発表会は本来作るはずだった物の説明を行ってください。最終的に提出や発表がされなかった場合は未提出として成績をつけます。</dd>
</dl>

### ドキュメント
| 技術         | ドキュメント                                |
| ----------- | ------------------------------------------|
| HTML        | [W3C](https://www.w3.org/TR/html5/) ( [日本語訳](https://momdo.github.io/html5/Overview.html) ) [MDN](https://developer.mozilla.org/ja/docs/Web/HTML)
| CSS         | [MDN](https://developer.mozilla.org/ja/docs/Web/CSS/Reference) |
| JavaScript  | [MDN](https://developer.mozilla.org/ja/docs/Web/JavaScript) |
| PHP         | [php.net](http://php.net/manual/ja/) |
| MySQL       | [MySQL.com](https://dev.mysql.com/doc/refman/5.6/ja/) |
| Node.js     | [Express](http://hideyukisaito.github.io/expressjs-doc_ja/guide/) [Socket.IO](https://socket.io/) |

### 素材
* 画像
    * キャラデータなど
        * [ジュエルセイバー](http://www.jewel-s.jp/download/)
        * [ゆるドラシル](http://yurudora.com/tkool/)
    * 背景
        * [きまぐれアフター](https://k-after.at.webry.info/)
    * 素材
        * [イラストや](https://www.irasutoya.com/)
        * [空想曲線](https://kopacurve.blog.fc2.com/)
        * [ajaxload](http://www.ajaxload.info/)
* 音
    * SE
        * [効果音ラボ](https://soundeffect-lab.info/)
        * [くらげ工房](http://www.kurage-kosho.info/)
    * BGM
        * [DOVA-SYNDROME](https://dova-s.jp/)
        * [魔王魂](https://maoudamashii.jokersounds.com/) 
        * [煉獄庭園](http://www.rengoku-teien.com/)
* ビッグデータ
    * [情報学研究データリポジトリ](http://www.nii.ac.jp/dsc/idr/index.html)

