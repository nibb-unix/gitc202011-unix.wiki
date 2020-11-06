# NIBB GITC 2020 NGS解析入門

基礎生物学研究所 ゲノムインフォマティクス・トレーニングコース 2020

「NGS解析入門」

[公式HP@NIBB](https://www.nibb.ac.jp/gitc/2020-2nd/)

## オンライン受講のための環境構築

* [[環境構築|setup]] 

* [[受講マニュアルおよび注意点|manual]]

## UNIX 環境の構築に関する資料

* [Mac UNIX環境構築ガイド](https://github.com/nibb-unix/gitc202002-unix/blob/master/documents/terminal.pdf)
* [Windows UNIX環境構築ガイド](https://github.com/nibb-unix/gitc202002-unix/blob/master/documents/WSL.pdf)

## 宿題

受講生の方は以下の宿題を終わらせてトレーニングコースにのぞんで下さい。

[[宿題|homework]] 

## 日程

[[Program|program]] 

## 講義資料 

カラー版PDF
#### 11/26分
* [ゲノムインフォマティクス・トレーニングコース概要]()
* [UNIX基本コマンド]()
* [R入門]()
* [統計学入門]()

#### 11/27分
* [NGS基本データフォーマット]()
* [クオリティコントロールとNGS基本ツール]()
* [エディタとスクリプト]()
* [UNIXによるテキストファイル処理]()
* [生物情報解析システムの紹介]()

講義資料の著作権は基礎生物学研究所に帰属します。無断転載や営利使用を禁止します。引用等のお問い合わせは内山准教授まで (uchiyama＠nibb.ac.jp：＠は半角に)

#### 講義資料補足
* [[qsub 実行例|qsub]]
* [macOSにおけるhomebrewの使い方](https://github.com/nibb-unix/gitc202002-unix/blob/master/documents/brew.pdf)

## 演習問題
* [[Exercise|Exercise]]

## サンプルデータ

* [サンプルデータ]()

## よくある質問
* [[FAQ|FAQ]]

## Errata
* [[Errata|Errata]]

## アンケート
* [受講後、アンケートにご協力ください]()

## Web links
R
- [R home](http://cran.r-project.org/)
    - R本家サイト
- [R japanese Wiki](http://www.okadajp.org/RWiki/)
    - R日本語Wiki
- [Try R](http://tryr.codeschool.com/levels/1/challenges/3)
    - R自習サイト（予習におすすめ）

次世代シーケンサー解析コマンド
- [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
    - ショートリードのリファレンスデータへのマッピング
- [samtools](http://www.htslib.org)
    - マッピング結果ファイルの処理
- [HTSeq](http://htseq.readthedocs.io/en/release_0.9.1/)
    - マッピング結果を領域ごとにカウント
- [Seqkit](https://github.com/shenwei356/seqkit)
    - 高速 FASTA/FASTQ 操作ツール
- [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
    - シーケンスのクオリティチェックツール
- [Cutadapt](https://cutadapt.readthedocs.io/en/stable/index.html)
    - アダプター配列を除去するツール


## 参考図書

自習による発展学習の参考に。

- [入門UNIXシェルプログラミング](http://www.sbcr.jp/products/4797321946.html)
    - 高度なシェルスクリプト作成を目指す方に
- [Rによる統計解析](https://www.ohmsha.co.jp/book/9784274067570/)
    - インストールから実際の解析まで
- [Rの基礎とプログラミング技法](https://www.maruzen-publishing.co.jp/item/b294191.html)
    - Rプログラミングの基礎からパッケージ作成法まで
- [次世代シークエンサーＤＲＹ解析教本 改訂第2版](https://gakken-mesh.jp/book/detail/9784780909838.html)
    - Macを使った解析の基本、Mac購入から設定等の情報も 2019年に全面改訂された最新版
