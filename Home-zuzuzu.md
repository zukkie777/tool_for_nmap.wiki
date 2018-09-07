## Name
　NMAP-SUPPORT-TOOL



## Overview
　これはNMAP利用時の支援ツールであり、その主なスクリプトとその概要は二つである。

　1.nmap.sh
　　1)LAN内のNWアドレス自体の探索
  NMAP実行サーバ自身の全IPアドレスから、NWアドレスの計算(ipcalc)
　　2)1)結果に対しディスカバリ(nmap)を実行し、XMLファイルへ出力
　2)MAC-ADDRESS-Renewal.sh
　　1)IEEEのウェブサイトからMACアドレス一覧(oui.txt)の取得(curl)
　　2)1)結果に対し、NMAPフォーマットへ変換後(make-mac-prefixes.pl)に更新
　　　*make-mac-prefixes.plはnmapインストール時にnmapディレクトリ設置される




段落を分けるには、空行 を入れます。

使い方
インライン
インラインのコードは、バッククォート (`) で囲みます。

ブロックレベル
<script type="text/javascript" src="jquery.min.js"></script>
<script type="text/javascript">
$(function() {
    alert($); /* 先頭に4文字のスペース、
                 もしくはタブを挿入します */
});
</script>
パラメータの解説
リストの間に空行を挟むと、それぞれのリストに <p> タグが挿入され、行間が 広くなります。

def MyFunction(param1, param2, ...)
param1 :
パラメータ1 の説明

param2 :
パラメータ2 の説明

関連情報
リンク、ネストしたリスト
リンク1
画像1
リンク2
画像2
引用、ネストした引用
これは引用です。

スペースを挟んで > を重ねると、引用の中で引用ができますが、 GitHubの場合、1行前に空の引用が無いと、正しくマークアップされません。

ライセンス
Copyright © 2011 xxxxxx
Licensed under the Apache License, Version 2.0
Distributed under the MIT License.
Dual licensed under the MIT license and GPL license.

