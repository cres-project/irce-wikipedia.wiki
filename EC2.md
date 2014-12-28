* [[Mac mini]]がフリーズしたので、ECにて動作検証テスト。

## 環境セットアップ

### 初期ログイン
```
$ ssh -i ~/.ssh/cf-sx2cygwin.pem ec2-user@54.64.162.xx
```

初期ログインおよび初期設定を行い、動作ユーザを設定する：

```
$ sudo yum update
$ sudo adduser masao
$ sudo su - masao
$ mkdir .ssh
$ chmod 0700 .ssh
$ vi authorized_keys
$ chmod 0600 authorized_keys
$ exit
$ cd /etc
$ sudo sed -e 's/ec2-user/masao/g' sudoers.d/cloud-init > sudoers.d/masao
```

### 開発環境インストール

```
sudo yum install gcc
sudo yum install httpd php php-xml php-mbstring
sudo yum install mysql mysql-server
sudo yum install git libxml2-devel
```

### MySQLセットアップ
cf. http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-LAMP.html
```
sudo chkconfig mysqld on
sudo service mysqld start
sudo mysql_secure_installation
```

### Apache HTTPDセットアップ

```
sudo chkconfig httpd on
sudo service httpd start
```

## MediaWikiセットアップ

```
git clone https://gerrit.wikimedia.org/r/p/mediawiki/core.git mediawiki
cd mediawiki
git clone https://gerrit.wikimedia.org/r/p/mediawiki/vendor.git
cd extensions
git clone https://git.wikimedia.org/git/mediawiki/extensions/ParserFunctions.git
git clone https://git.wikimedia.org/git/mediawiki/extensions/Cite.git
cd ../skins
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

## Wikipediaダンプの取得

```
wget http://dumps.wikimedia.org/jawiki/20141211/jawiki-20141211-pages-meta-current1.xml.bz2 http://dumps.wikimedia.org/jawiki/20141211/jawiki-20141211-pages-meta-current2.xml.bz2 http://dumps.wikimedia.org/jawiki/20141211/jawiki-20141211-pages-meta-current3.xml.bz2 http://dumps.wikimedia.org/jawiki/20141211/jawiki-20141211-pages-meta-current4.xml.bz2
```
