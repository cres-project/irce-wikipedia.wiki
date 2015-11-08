* [[Mac mini]]がフリーズしたので、ECにて動作検証テスト。

## 目次

* [初期ログインと環境セットアップ](#%E5%88%9D%E6%9C%9F%E3%83%AD%E3%82%B0%E3%82%A4%E3%83%B3%E3%81%A8%E7%92%B0%E5%A2%83%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97)
  * 初期ログイン
  * SWAP領域の追加
  * セキュリティ環境設定
* [開発環境インストール](#%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
* [MySQLセットアップ](#mysql%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97)
* [Apache HTTPDセットアップ](#apache-httpd%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97)
* [PHP設定](#php%E8%A8%AD%E5%AE%9A)
* [MediaWikiセットアップ](#mediawiki%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97)
  * Apache HTTPDの設定を追加
  * LocalSetting.phpの設定
* [MediaWikiスキン IRCE-Vector の追加](#mediawiki%E3%82%B9%E3%82%AD%E3%83%B3-irce-vector-%E3%81%AE%E8%BF%BD%E5%8A%A0)
* [Wikipediaダンプの取得とインポート処理](#wikipedia%E3%83%80%E3%83%B3%E3%83%97%E3%81%AE%E5%8F%96%E5%BE%97%E3%81%A8%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E5%87%A6%E7%90%86)
  * ダンプの取得
  * ダンプのインポート処理
  * Commonsウィキの画像メタデータのインポート処理
* [IRCEpediaの設定](#ircepedia%E3%81%AE%E8%A8%AD%E5%AE%9A)
* [Solr起動、設定確認、索引コピー](#solr%E8%B5%B7%E5%8B%95%E8%A8%AD%E5%AE%9A%E7%A2%BA%E8%AA%8D%E7%B4%A2%E5%BC%95%E3%82%B3%E3%83%94%E3%83%BC)

## 初期ログインと環境セットアップ

### 初期ログイン
```
$ ssh -i ~/.ssh/cf-sx2cygwin.pem ec2-user@54.64.162.xx
```

初期ログインおよび初期設定を行い、動作ユーザを設定する：

```
sudo yum update
sudo adduser masao
sudo su - masao
mkdir .ssh
chmod 0700 .ssh
vi .ssh/authorized_keys
chmod 0600 .ssh/authorized_keys
exit
cd /etc
sudo sed -e 's/ec2-user/masao/g' sudoers.d/cloud-init > sudoers.d/masao
```

### SWAP領域の追加
microインスタンスとして起動するとswap領域が無いので、追加しておく（ひとまず2GBほど?）。
http://stackoverflow.com/questions/17173972/how-do-you-add-swap-to-an-ec2-instance にある方法を採用：
```
sudo /bin/dd if=/dev/zero of=/var/swap.1 bs=1M count=1024
sudo chmod 0600 /var/swap.1
sudo /sbin/mkswap /var/swap.1
sudo /sbin/swapon /var/swap.1
```
/etc/fstabに以下の1行を追加：
```
/var/swap.1 swap swap defaults 0 0
```

### セキュリティ環境設定
```
sudo yum update
sudo yum install yum-cron-security
sudo service yum-cron start
sudo chkconfig yum-cron on
```

## 開発環境インストール

```
sudo yum install gcc
sudo yum install sysstat
sudo yum install mysql mysql-server mysql-devel
sudo yum install ruby20-devel git libxml2-devel ImageMagick
sudo yum install httpd php php-xml php-mbstring php-mysql php-intl php-pecl-apc
```

```
wget http://pkgs.repoforge.org/rpmforge-release/rpmforge-release-0.5.3-1.el7.rf.x86_64.rpm
sudo rpm -ivh rpmforge-release-0.5.3-1.el7.rf.x86_64.rpm
```

```
sudo gem install bundler rspec rsolr libxml-ruby mysql2 htmlentities
```

Ruby 2.1系より低いバージョンの場合は以下も必要：
```
sudo gem install string-scrub
```

## MySQLセットアップ
cf. http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-LAMP.html
```
sudo chkconfig mysqld on
sudo service mysqld start
sudo mysql_secure_installation
```

/etc/my.cnf を以下の内容に編集する：
```
[mysqld]
datadir=/var/lib/mysql
socket=/var/lib/mysql/mysql.sock
symbolic-links=0
character_set_server=utf8

key_buffer_size=2GB
max_allowed_packet=1G
table_cache=256
max_connections=500

innodb_data_file_path = ibdata1:50M:autoextend
innodb_buffer_pool_size=500M
innodb_additional_mem_pool_size=40M
innodb_log_file_size=250M
innodb_log_buffer_size=8M
innodb_flush_log_at_trx_commit=1

[mysqld_safe]
log-error=/var/log/mysqld.log
pid-file=/var/run/mysqld/mysqld.pid
character_set_server=utf8

[mysql]
default-character-set=utf8

[client]
default-character-set=utf8
```

## Apache HTTPDセットアップ

```
sudo chkconfig httpd on
sudo service httpd start
```

## PHP設定

```
sudo vi /etc/php.ini
```

デフォルトのメモリー量では処理できない場合があるので、制限値をあげておく（ひとまず512M）：
```
memory_limit = 512M
```

## MediaWikiセットアップ

```
git clone https://gerrit.wikimedia.org/r/p/mediawiki/core.git mediawiki -b REL1_24
git clone https://gerrit.wikimedia.org/r/p/mediawiki/vendor.git
cd extensions
git clone https://git.wikimedia.org/git/mediawiki/extensions/Interwiki.git -b REL1_24
git clone https://git.wikimedia.org/git/mediawiki/extensions/ParserFunctions.git -b REL1_24
git clone https://git.wikimedia.org/git/mediawiki/extensions/Cite.git -b REL1_24
git clone https://git.wikimedia.org/git/mediawiki/extensions/Scribunto.git -b REL1_24
git clone https://git.wikimedia.org/git/mediawiki/extensions/GeoData.git -b REL1_24
git clone https://git.wikimedia.org/git/mediawiki/extensions/Disambiguator.git -b REL1_24
git clone https://git.wikimedia.org/git/mediawiki/extensions/ImageMap.git -b REL1_24
```

### Apache HTTPDの設定を追加

/etc/httpd/conf.d/mediawiki.conf を作成し、以下の内容をコピー：

```
Alias /mediawiki /home/masao/mediawiki
<Directory "/home/masao/mediawiki">
  Options All MultiViews
  AllowOverride All
  AddHandler application/x-httpd-php .php
</Directory>
```

/home/masaoの読み取り権限を許可する：
```
chmod a+rx /home/masao
```

http://ローカルマシンのアドレス/mediawiki/ にアクセスして、初期設定を行う。

> 注意：この際、データベース内に保存する文字コードは バイナリ を選択し、UTF-8は選択しない.
> 選択すると current3.sql の実行中に以下のエラーが出現：
```
ERROR 1062 (23000) at line 487: Duplicate entry '2-' for key 'name_title'
```

### LocalSetting.phpの設定

名前空間をWikipedia本家と共通にする：
```
$wgExtraNamespaces[100] = "Portal";
$wgExtraNamespaces[101] = "Portal‐ノート";
$wgExtraNamespaces[102] = "プロジェクト";
$wgExtraNamespaces[103] = "プロジェクト‐ノート";
$wgExtraNamespaces[828] = "モジュール";
$wgExtraNamespaces[829] = "モジュール‐ノート";
```

[編集] リンクは不要なので、はずす：
```
$wgGroupPermissions['*']['edit']              = false;
```

## MediaWikiスキン IRCE-Vector の追加
### （初回のみ）IRCE-Vectorスキンの追加
```
https://gerrit.wikimedia.org/r/mediawiki/skins/Vector
cd Vector
git checkout REL1_24
git remote add upstream https://gerrit.wikimedia.org/r/mediawiki/skins/Vector
git remote remove origin
git remote add origin git@github.com:masao/IRCE-Vector.git
git push --all
```

### スキンの追加
```
cd mediawiki/skins
git clone git@github.com:masao/IRCE-Vector.git
cd IRCE-Vector
git checkout REL1_24
```

LocalSettings.php を編集し、IRCE-Vectorを採用する。
```
#require_once "$IP/skins/Vector/Vector.php";
require_once "$IP/skins/IRCE-Vector/Vector.php";
```

### Wikimedia Commonsの画像を自動取得するようにする

```
$wgUseInstantCommons = true;
```

## Wikipediaダンプの取得とインポート処理
### Wikipediaダンプの取得

```
wget http://dumps.wikimedia.org/jawiki/20141211/jawiki-20141211-pages-meta-current1.xml.bz2 http://dumps.wikimedia.org/jawiki/20141211/jawiki-20141211-pages-meta-current2.xml.bz2 http://dumps.wikimedia.org/jawiki/20141211/jawiki-20141211-pages-meta-current3.xml.bz2 http://dumps.wikimedia.org/jawiki/20141211/jawiki-20141211-pages-meta-current4.xml.bz2
```

### Wikipediaダンプのインポート処理

#### （MWDumperを使う場合）
https://www.mediawiki.org/wiki/Manual:MWDumper にある方法を用いる。

まず https://integration.wikimedia.org/ci/view/Java/job/MWDumper-package/ から mwdumper-1.16.jar をダウンロードしておく。

次に、初期データを削除する：
```
$ mysql -u root -p mediawiki
mysql> DELETE FROM page; DELETE FROM text; DELETE FROM revision;
mysql> exit
```

XMLダンプデータからSQLへの変換を行い、SQLデータをMySQLデータベースに投入する：
```
java -jar mwdumper-1.16.jar --format=sql:1.5 jawiki-20141211-pages-meta-current1.xml.bz2 > current1.sql
mysql -u root -p mediawiki < current1.sql
```
同じ要領で current2, current3, current4 も実行する。

すべてのインポートが終わったら、リダイレクトやカテゴリなどのテーブルも再作成する：
```
wget http://dumps.wikimedia.org/jawiki/20141211/jawiki-20141211-redirect.sql.gz
wget http://dumps.wikimedia.org/jawiki/20141211/jawiki-20141211-categorylinks.sql.gz http://dumps.wikimedia.org/jawiki/20141211/jawiki-20141211-category.sql.gz
wget http://dumps.wikimedia.org/jawiki/20141211/jawiki-20141211-interwiki.sql.gz
wget http://dumps.wikimedia.org/jawiki/20141211/jawiki-20141211-page_props.sql.gz
```
```
gzip -cd jawiki-20141211-redirect.sql.gz | mysql -u root -p mediawiki
gzip -cd jawiki-20141211-category.sql.gz | mysql -u root -p mediawiki
gzip -cd jawiki-20141211-categorylinks.sql.gz | mysql -u root -p mediawiki
gzip -cd jawiki-20141211-interwiki.sql.gz | mysql -u root -p mediawiki
gzip -cd jawiki-20141211-page_props.sql.gz | mysql -u root -p mediawiki
```

#### （importDump.phpを使う場合）

```
php maintenance/importDump.php --report 10 --no-updates jawiki-20141211-pages-meta-current1.xml.bz2
```

のような処理を実行する。メモリおよびディスクIOの速度に応じて変わるが、相当に遅いのである程度の処理を終わるまでの時間を見込んでおく必要がある（数日～1週間程度）。

### Commonsウィキの画像メタデータのインポート処理

リモートの [Commonsウィキ](https://commons.mediawiki.org) での画像を多用しているため、その画像のメタデータのみ、手元でインポート処理する（あわせて jawiki のローカル分も）。

```
wget http://dumps.wikimedia.org/jawiki/20141211/jawiki-20141211-image.sql.gz
wget http://dumps.wikimedia.org/commonswiki/20150301/commonswiki-20150301-image.sql.gz
```

通常のMediaWiki用とは別途にMySQL上にデータベースを用意して、そちらにインポートする。
ここでは、Commons用を<code>commonswiki</code>、jawiki用を<code>jawiki</code>として追加する。

```
mysql -u root -p
mysql> create database commonswiki;
Query OK, 1 row affected (0.00 sec)
mysql> create database jawiki;
Query OK, 1 row affected (0.00 sec)
```

SQLダンプをインポートする：
```
gzip -cd jawiki-20141211-image.sql.gz | mysql -u root -p jawiki
gzip -cd commonswiki-20150301-image.sql.gz | mysql -u root -p commonswiki
```

## IRCEpediaの設定

/etc/httpd/conf.d/ircepedia.conf を作成し、以下の内容をコピー：

```
Alias /ircepedia /home/masao/irce-wikipedia/webapp
<Directory "/home/masao/irce-wikipedia/webapp">
  Options All MultiViews
  AllowOverride All
  AddHandler cgi-script .rb
</Directory>
```

## Solr起動、設定確認、索引コピー

```
cd irce-wikipedia/solr/example
java -Dsolr.clustering.enabled=false -jar start.jar
```
以上にて、Solrサーバが起動する。 http://localhost:18983/solr/ にアクセスしてみて、起動していることを確認すること。

実際のWikipediaデータの索引付けは以下のスクリプトを実行する：
```
cd irce-wikipedia
./ext-mediawiki.rb
```

### Solr自動起動設定の追加

```
git clone git@github.com:masao/solr-initd.git
sudo ln -s /home/masao/solr-initd/solr.initd /etc/init.d/solr
sudo ln -s /home/masao/solr-initd/solr.conf /etc/solr.conf
sudo ln -s /home/masao/solr-initd/solr.start /var/lib/
sudo chkconfig --add solr
sudo chkconfig solr on
sudo service solr start
```

/etc/solr.conf の SOLR_HOME の内容だけ、以下のように修正しておく：
```
SOLR_HOME=/home/masao/irce-wikipedia/solr/example
```