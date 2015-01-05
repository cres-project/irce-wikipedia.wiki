実験環境のサーバ側として Mac mini を使ってみる。

## 初期設定

* ソフトウェアアップデート
* アカウント作成
    * 必要に応じて、 システム環境設定 → ユーザとグループ より、管理アカウントを追加しておく
* Spotlight無効化
    * 索引付けを自動で行うのがうっとおしいので、無効にしておく。
      ```
      sudo mdutil -a -i off
      ```
* Javaインストール
    * ターミナルで java と打った際に、実行環境が無い場合には自動的にインストールが始まる。
* Xcodeインストール
    * OS Xのバージョンによっては、最新版がインストールできない場合もあるので、そのときは、開発者向けサイトから過去のダウンロードを入手してくる。
    * [Xcode公式サイト](https://developer.apple.com/xcode/)より過去の[ダウンロードリンク](https://developer.apple.com/downloads/)をたどり、ダウンロードファイルを取得して、インストールする（Mac OS X 10.7.5 (Lion)の場合は、Xcode 4.6.3 がインストールできる）。
* Xcodeコマンドラインツールのインストール
    * Xcodeメニュー → Preference → Downloadsタブ内にある「Command Line Tools」を選択、インストールする。
* 開発環境（Homebrew - ソフトウェアパッケージ管理）
    * http://brew.sh より Homebrew をインストールしておく。
* git インストール：
      ```
      brew install git
      ```

* Ruby環境のセットアップ

   ```
   $ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
   ```
   ~/.bashrc にてPATHを変更：
   ```
   export PATH=$HOME/.rbenv/shims:$PATH
   ```
   ruby-buildをインストール：
   ```
   $ sudo brew install ruby-build
   ```
   rubyをインストール
   ```
   $ rbenv install 2.2.0
   $ rbenv global 2.2.0
   $ rbenv rehash
   $ ruby -v
   ruby 2.2.0p0 (2014-12-25 revision 49005) [x86_64-darwin11.0]
   ```

* Rubyライブラリ各種をインストール: rspec, rsolr, libxml-ruby, etc.
    
    ```
    $ gem install bundler rspec rsolr libxml-ruby sqlite3
    ```

* KiwiライブラリをGithubから取得し、コンパイル:
    * まず、先にパーサジェネレータpegをインストールしておく:
        * http://piumarta.com/software/peg/ から最新版を入手:
            
            ```
            wget http://piumarta.com/software/peg/peg-0.1.15.tar.gz
            tar zxvf peg-0.1.15.tar.gz
            cd peg-0.1.15
            make
            sudo make install
            ```
            
    * 続いて、FFIライブラリをインストールする。

        ```
        sudo gem install ffi
        ```

    * 続いて、KiwiをGithubから取得する

        ```
        git clone https://github.com/masao/kiwi.git
        cd kiwi
        make
        ```

* Apacheの起動と設定
    * (Lionの場合)  システム環境設定 → 共有 から、「Web共有」を有効にする。
* Apacheの設定
    * 以下の設定を /etc/apache2/httpd.conf に追加しておく:

      ```
      Alias /ircepedia /Users/masao/irce-wikipedia/webapp
      <Directory "/Users/masao/irce-wikipedia/webapp">
        Options All MultiViews
        AllowOverride All
        AddHandler cgi-script .cgi
      </Directory>
      ```

## ircepediaスクリプトを取得

```
$ git clone git@github.com:masao/irce-wikipedia.git
```
だけで ircepedia のソースコードが入手できる。

## Solr起動、設定確認、索引コピー

```
cd irce-wikipedia/solr/example
java -Dsolr.clustering.enabled=false -jar start.jar
```

以上にて、Solrサーバが起動する。
http://localhost:18983/solr/ にアクセスしてみて、起動していることを確認すること。


## Wikipediaダンプの変換

### Wikipediaダンプの取得

* http://dumps.wikimedia.org/jawiki/

から適当な日付のものを取得できる。たとえば http://dumps.wikimedia.org/jawiki/20141211/ など。

### xml2sqlのインストール

まず xml2sql をインストールする。
ただし、[オリジナルのxml2sql](https://github.com/Tietew/mediawiki-xml2sql)はかなり古く更新されていないので、他の開発者によるフォーク版をインストールしておく。ex. https://github.com/tri-star/mediawiki-xml2sql

```
git clone git@github.com:tri-star/mediawiki-xml2sql.git
cd mediawiki-xml2sql
./configure
make
sudo make install
```

### Wikipediaダンプのデータベースインポート

まずMediaWikiのDBテーブルを作成しておく。
```
sqlite3 my_wiki.sqlite < mediawiki-db.sql
```

次に、データ変換する。

```
sudo php maintenance/importBackup.php --report 1000 ../jawiki-20141211-pages-meta-current1.xml.bz2
```

以下のコマンドで page.sql  revision.sql  text.sql  の3ファイルが生成される。
```
xml2sql -m data/jawiki-20131005-pages-meta-current1.xml
```
これらのうちページ情報が登録されている page.sql を取り込む。

```
sqlite-import.rb page.sql
```

以上でエラーが出なければ、同じ要領で、
data/jawiki-20131005-pages-meta-current2.xml
data/jawiki-20131005-pages-meta-current3.xml
data/jawiki-20131005-pages-meta-current4.xml
についても同様の処理を行う。

## MediaWikiのインストール

最新版ソースを取得する。

```
git clone https://gerrit.wikimedia.org/r/p/mediawiki/core.git mediawiki
git clone https://gerrit.wikimedia.org/r/p/mediawiki/vendor.git
cd mediawiki/extensions
git clone https://git.wikimedia.org/git/mediawiki/extensions/ParserFunctions.git
git clone https://git.wikimedia.org/git/mediawiki/extensions/Cite.git
cd mediawiki/skins
git clone https://git.wikimedia.org/git/mediawiki/skins/Vector.git
```
