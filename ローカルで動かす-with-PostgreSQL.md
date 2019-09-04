# ローカルでyusaku-app-serverを動かす
postgresqlが必要です

## postgresのインストール

Homebrewでインストールします

```sh
brew install postgresql
```

インストール後にデータベースクラスタがひとつ作成されます `/usr/local/var/portgres`

## postgresqlを裏(background)で動かす

本当はlaunchdする必要あるけど、これもHomebrewが楽に実行できるコマンドを提供しているので使います

```
brew services start postgresql
```

ログは `/usr/local/var/log/postgres.log` に残るようになっています

## 試しにコマンドラインから使う

裏で動いているpostgresqlのデータベースにアクセスするには`psql`コマンドを使います

デフォルトでpostgresという名前のデータベースが存在するのでこれにアクセスします

```
$ psql -d postgres
psql (11.4)
Type "help" for help.

postgres=#
```

シェルのようにコマンドラインでpostgrelと対話できます

- `\d` : テーブル一覧
- `\q` : 終了

など

参考: https://qiita.com/H-A-L/items/fe8cb0e0ee0041ff3ceb

## sequelize用に環境変数を設定する

sequelizeは`DATABASE_URL`という環境変数を用いてpostgresqlにアクセスします

`npm run dev`するのと同じシェルで以下のようにして環境変数を設定してください

`<username>`と`<password>`はそれぞれ自分のに置き換えてください(パスワードはベタ書き)

```
export DATABASE_URL="postgres://<username>:<password>@localhost:5432/postgres"
## 例
## export DATABASE_URL="postgres://yusaku:12345678@localhost:5432/postgres"
```
(5432はpostgresサーバのポート番号で、末尾の/postgresはデータベース名を指す)

## yusaku-app-serverを動かす

サーバを起動したら、投稿や投稿一覧の閲覧が可能になると思います

```
npm run dev
```

## 補足
### 別のデータベースを使う時の参考
デフォルトで存在したpostgresというデータベースではなく、新しくデータベースを作ってそれを用いるときは以下を参考...

- http://library.denet.ad.jp/2014/06/postgresql.html
  - データベースの作成
- https://www.postgresql.jp/document/9.4/html/manage-ag-templatedbs.html
  - 元から存在するpostgres、templete0、templete1データベースとは何か