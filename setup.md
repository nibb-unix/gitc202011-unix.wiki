# オンライン受講のための環境構築

今回のトレーニングコースはオンラインでの開催となります。受講生の皆さんは、以下ガイドにしたがって、事前にお手持ちのコンピュータで環境を構築しておいてください。

## 受講用
* オンラインレクチャー・サポートのためのソフトウェアをお手持ちの端末にインストールしてください。
  * Zoom　
    * https://zoom.us/jp-jp/meetings.html
    * 講義はZoomで配信されます。
    * クライアント版を推奨いたします。
    * インストール・利用方法は[こちら](https://github.com/nibb-unix/gitc202011-unix/blob/master/documents/Zoom_setup.pdf)

  * Slack
    * https://slack.com/intl/ja-jp/downloads/
    * 講義中でのマシントラブル、個別の質問などの対応に使用します。
    * PCやスマートフォンで利用可能です。
    * PCでご利用の場合はクライアント版を推奨いたします。
    * インストール方法やワークスペース等、詳細につきましては受講生の皆様にメールでご連絡いたします。

## ローカルPCにインストール
* コースで使う解析ソフトウェアをお手持ちの端末にインストールしてください。
  * IGV 
    * http://software.broadinstitute.org/software/igv/
  * R　
    * https://www.r-project.org/
    * 追加のパッケージとして edgeR, dendextend, gplots が必要です。関連するパッケージも含めてインストールしてください。
  * 表計算ソフトウェア（必須ではありません）
    * データの閲覧にのみ使用します。
    * Excel, Numbers, LibreOffice, OpenOffice Calc など何を使用しても構いません。

## リモートログイン・シェル環境の構築
* コースの実習では、基礎生物学研究所内の大型計算サーバ「生物情報解析システム」にログインしてUNIXを実行します。そのための環境をお手持ちの端末に準備ください。
  * VPN接続（Mac, Windows どちらも必須）
    * 基礎生物学研究所内の計算サーバにログインする前に、まず「VPN接続」と呼ばれる特別な接続を基礎生物学研究所に対して実行する必要があります。詳細につきましては受講生の皆様にメールでご連絡いたします。
  * MacOS
    * OS標準の"ターミナル.app"を使用します。使用方法は[こちら](https://github.com/nibb-unix/gitc202011-unix/blob/master/documents/terminal.pdf)
  * Windows10 
    * Windows Subsystem for Linux および Windows Terminal を使用します。使用方法は[こちら](https://github.com/nibb-unix/gitc202011-unix/blob/master/documents/WSL.pdf)