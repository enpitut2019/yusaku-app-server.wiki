「IPアドレス 都道府県」などと調べると、Web上で確認できるツールとしてのサイトが多くヒットする。
ただ、これらはAPIとして提供されているものではないので、自由に使えない。

世の中にはIPアドレスと地理情報のマッピング (IP Geolocation) を、データベースとして提供したりWeb APIとして提供したりするサイト（企業）が多く存在する。

これはそんな参考リンクのまとめ。

### ブログ記事
* https://anton072.github.io/entry/2018-08-11/
  * MaxMindが提供するGeoLite2 Cityデータベースを、nodejsで利用
  * [GeoLite2](https://dev.maxmind.com/geoip/geoip2/geolite2/)のサイトを見てみると、[最近ダウンロードするのにアカウント登録とライセンスキーの取得が必要になった](https://blog.maxmind.com/2019/12/18/significant-changes-to-accessing-and-using-geolite2-databases/)らしい
* https://access-jp.co.jp/blogs/development/38
  * これもGeoLite2。 サンプルはPHP。
* https://entereal.co.jp/blog/view/443863
  * ちょっと古いまとめ記事
  * Google AJAX API, GeoIP2 JavaScript Client API, Free IP2Location LITE Databases, ...
* https://medium.com/@ipdata_co/what-is-the-best-commercial-ip-geolocation-api-d8195cda7027
  * ipdata.co社による、似たWeb APIサービスsのまとめ兼評価記事
  * 自社の製品を強く推す内容ではないことに驚くが、逆にどれも似たり寄ったりだなという印象になる
* (https://gigazine.net/news/20070413_myipaddress/)
  * （Web上で確認できるツール系のやつのまとめ）

### サービス
#### データベース系
* https://www.maxmind.com/en/geoip2-services-and-databases
  * MaxMind社のGeoIP2
  * GeoLite2は無料で提供している
* https://www.ip2location.com
  * IP2Location
  * https://lite.ip2location.com には無料のLITE版がある

#### Web API系
* https://geo.ipify.org
  * APIキーを取得すると使える
  * 無料だと 1000リクエスト/１ヶ月
  * `curl https://geo.ipify.org/api/v1?apiKey=YOUR_API_KEY&ipAddress=114.183.98.221`
* https://ip-api.com
  * 非商用ならAPIキーなしで無料。45リクエスト/1分
  * `curl http://ip-api.com/json/114.183.98.221`
* https://ipapi.co
  * 無料なら1000リクエスト/1日 30000リクエスト/１ヶ月。
  * **Please respect the plan limits**
  * `curl https://ipapi.co/114.183.98.221/json/`
* https://www.snoopi.io
  * 無料アカウント（APIキー付き？）なら10000リクエスト/１ヶ月。
  * お試し(Instant Access): `curl https://api.snoopi.io/114.183.98.221`
* https://ipdata.co
* https://ipstack.com
* https://ipinfo.io
  * Webサイトが似てるーズ
  * 無料で使うにはフリーアカウント作ってAPIキー貰うところもそっくり。
* https://ipinfodb.com
  * APIキーの取得が必要だけど無料のAPI
  * 中身はIP2Location LITE