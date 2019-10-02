# 目的
Stamina譜面の情報を一覧化して閲覧したい欲求をかなえるためのサービス。

# 構成
（工事中）

# 動作環境
* プラットフォーム
  * Heroku
* ランタイム
  * Node.js 
    * Version:Heroku Default(※2019/10/02 10.15.3)
* DB
  * Heroku Postgres
    * Version: Heroku Default(※2019/10/02 11)
* フレームワーク
  * express
* ライブラリ
  * pg
  * sequelize

# 開発環境
* 使用言語
  * JavaScript
* バージョン管理
  * git
* CI
  * TravisCI.org (!= TravisCI.com)
    * Lintの実行

# デプロイ手順
GitHubのリポジトリにPushすれば自動でデプロイされる。

# DB更新手順
（工事中）
* ローカルでpgコマンド実行してDBに直接接続してSQL流し込む…？
* ローカルではpgAdmin4使ってSQL実行してたような。
* データを流し込むのに使ったSQLが行方不明。

# DB設計
設計書、特になし

# WebAPI設計
設計書、特になし（昔swaggerで書いたような気がする…）

# アクセス
* Root
  * https://stamina-groove.herokuapp.com/
* 楽曲一覧取得
  * https://stamina-groove.herokuapp.com/api/v1/songs