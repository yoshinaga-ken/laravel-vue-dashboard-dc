[English](./README.md) | **日本語**

# Laravel + Vue3 + 📊Dimensional chart Dashboard テンプレート

Laravel と Vue で実装された、📊次元チャートを使用したダッシュボード付き管理パネルのテンプレートプロジェクトです。

- [ライブデモ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=covid19-data-2021-02-28)

[![img.png](doc/img/dashboard-covid19.png)](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc?data=covid19-data-2021-02-28)

- [Dimensional chart](http://dc-js.github.io/dc.js/) はワンクリックで切り替え・比較ができ、多次元での分析が容易です。
  ![image](doc/img/covid19-dc-demo-v1.gif)

## 📊多次元チャート デモ一覧

[ライブデモ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-drink&fopen)
[![img.png](doc/img/dcchart-datas.png)](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-drink&fopen)
[各チャートのデータの詳細](./public/data/README.ja.md)

- 感染症・公衆衛生
  - [新型コロナウイルス 日本国内 感染状況 @2020/4~](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=covid19-data-2021-02-28)
  - [新型コロナウイルス 全世界 感染状況 @2020/4~](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=covid19-world)
- [選挙](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-election-shugiin-candidates&fopen=1&fopen_filter=ja-election-)
  - [参議院選挙 当選当確一覧 @2025 2022 2019](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-election-sangiin-2025)
  - [衆議院選挙 当選当確一覧 @2024 2021](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-election-shugiin-2024)
  - [東京都知事選挙 候補者別得票数 @2024/7/7](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-election-tokyo-gubernatorial-2024.csv)
- [📺🎮日本のテレビゲーム](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-fc&layout=tube&fopen=1&fopen_filter=game-)
  - 据置型ゲーム機
    - [第4世代](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-gen4.csv&layout=tube)
      - [ファミコン](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-fc.csv&layout=tube) | [スーパーファミコン](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-smc.csv&layout=tube) | [メガドライブ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-smd.csv&layout=tube) | [PCエンジン](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-pce.csv&layout=tube)
    - [第3～5世代](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-gen3.csv&layout=tube)
    - 第5世代
      - [NINTENDO64](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-n64.csv&layout=tube) | [🎮Playstation1](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-ps1.csv&layout=tube) | [SEGA SATURN](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-ss&layout=tube) | [NEOGEO](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-ac.csv&name=SNK&date=1990-01-01+2005-01-01&layout=tube)
    - 第6世代
      - [Game Cube](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-gc&layout=tube) | [Xbox](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-xbox&layout=tube) | [🎮プレイステーション2](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-ps2&layout=tube) | [Dreamcast](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-dreamcast&layout=tube)
    - 第7世代
      - [Wii](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-wii&layout=tube) | [Xbox 360](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-xbox360&layout=tube) | [🎮プレイステーション3](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-ps3&layout=tube)
    - 第8世代
      - [🎮プレイステーション4](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-ps4&layout=tube) | [Xbox One](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-xboxone&layout=tube)
    - 第9世代
      - [Nintendo Switch](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-switch&layout=tube) | [🎮プレイステーション5](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-ps5&layout=tube) | [Xbox Series X/S](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-xboxseries&layout=tube)
  - 携帯型ゲーム機
    - 第3世代
      - [Game Boy](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-gb.csv&layout=tube)
    - 第5世代
      - [Game Boy Advance](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-gba.csv&layout=tube)
    - 第6世代
      - [Nintendo DS](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-ds&layout=tube)
      - [PlayStation Portable](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-psp&layout=tube)
    - 第7世代
      - [Nintendo 3DS](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-3ds&layout=tube)
      - [PlayStation Vita](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-vita&layout=tube)
  - [アーケードビデオゲーム 1974～2024](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-ac.csv&layout=tube)
  - パーソナルコンピュータ
    - [MSX](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-msx.csv&layout=tube)
  - ゲームタイトル
    - [ドラゴンクエスト3 モンスター一覧](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-title-dq3-monster)
    - [ドラゴンクエスト4 モンスター一覧](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-title-dq4-monster)
- 天気
  - [日本の主要12都市の「🌡️平均気温」の推移 @1986年～（40年間）](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-weather-temperature)
  - [日本の主要12都市の「☔降水量」の推移 @1986年～（40年間）](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-weather-precipitation.csv)
  - [日本の主要3都市の「🌡️平均気温」の推移 @1872年～（153年間）](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-weather-temperature-3)
  - [日本の主要3都市の「☔降水量」の推移 @1872年～（153年間）](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-weather-precipitation-3)
- スポーツ
  - [⚾日本の高校野球選手権大会リスト](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=sports-hsb.csv)
  - [🏸スポーツサークル参加動向](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=checkin-sakana)
  - [🏸スポーツサークルHPアクセス動向](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=sakana-hp-access)
- 食べ物
  - [🍜日本のラーメンリスト](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=food-ramen.csv)
- 映画
  - [🎬日本映画一覧（興行上位＋高評価選）](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-movie-list&layout=tube2)
  - [🎬スタジオジブリ劇場公開作品一覧](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-movie-ghibli-films)
- 音楽
  - [🎵邦楽ヒット曲ランキング](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-song-hit&layout=tube)
- 🎤芸能データ
  - [🎤日本の芸能人・タレント一覧](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-talent-list)
- [歴史・文化](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-hist-rulers&fopen=1&fopen_filter=-hist-)
  - [🏯日本の城一覧](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-castle&is_gmap_3d=1)
  - [👑日本史の歴代統治者（在位）](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-hist-rulers)
  - [🏯戦国時代の歴史人物一覧](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-hist-sengoku-figures)
  - [⚔️日本の合戦一覧](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-hist-battles)
  - [🌏日本史の外交イベント一覧](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-hist-diplomacy)
- [自然・植物](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-timeline&layout=gmap3&fopen&fopen_filter=inature-)
  - [☘️植物観測記録](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-1&layout=gmap3)
  - [☘️クロマツ観測記録](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-135655&layout=gmap)
  - [☘️トウカエデ観測記録](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-337792&layout=gmap)
  - [☘️イロハモミジ観測記録](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-63512&layout=gmap3)
  - [☘️ニシキギ科観測記録](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-47539&layout=gmap3)
  - [☘️ビャクシン属観測記録](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-47574&layout=gmap3)
  - [☘️ミカン科観測記録🌎3D](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-50623&layout=gmap3&is_gmap_3d=1)
  - [☘️ヤブツバキ観測記録🌎3D](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-83056&layout=gmap3&is_gmap_3d=1&gmap_3d_mode=fca)
  - [☘️ツバキ属観測記録🌎3D](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-83058&layout=gmap3&is_gmap_3d=1&gmap_3d_mode=fca)
  - [🐟メダカ属（Oryzias）観測記録(taxon:90534)](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-90534&layout=gmap3)
  - [🪲カブトムシ族（Dynastinae）観測記録(taxon:324734)](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-324734&layout=gmap3)
  - [🦦カワウソ属（Lutra）観測記録(taxon:41848)](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-41848&layout=gmap3)
  - [🌈トンボ科（Libellulidae）観測記録(taxon:47819)](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-47819&layout=gmap3)
  - [🐕イヌ（Canis familiaris）観測記録(taxon:47144)](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-47144&layout=gmap3)
  - [🐈ネコ（Felis catus）観測記録(taxon:118552)](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=inature-118552&layout=gmap3)
- 災害・防災
  - [能登半島地震による行方不明者リスト @2024/1/1](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-quake-noto-safety.csv)
- 市場分析
  - [🏬スーパーマーケット店舗数](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=store-cnt)
  - [📈スーパーマーケット事業動向](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=store-di)
- 地域経済分析
  - [🌾「品目別農業産出額」2016～2021年 @日本](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=resas-agriculture.csv)
  - [✈️「指定地域別外国人訪問者数」1994～2021年](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=resas-tourism-foreigners.csv)
  - [💰「年間商品販売額」1994～2021年 @日本](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=resas-product-sales.csv)
  - [🏢「企業数（市区町村・産業分類・産業別）」2009～2016年 @日本](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=resas-municipality-company.csv)
  - [👥都道府県別の性別・年齢人口推移 2005~2022:18年間](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ssdse-b-population)
  - [🏥都道府県別の人口と各種施設(病院・🏫学校等)推移 2005~2022:18年間](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ssdse-b-building)
  - [🌡️都道府県別の平均気温推移 2005~2022:18年間](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ssdse-b-weather-temperature)
  - [👥都道府県別の年齢人口推移 1960~2025:65年間 @日本](https://sakanaclub.xsrv.jp/prefecture-population-dc/?data=population.csv)
  - [👥市区町村別の性別・年齢人口 2020年](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ssdse-a-population)
  - [👥市区町村別の人口と各種人数 2020年](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ssdse-a-population2)
  - [🏥市区町村別の人口と各種施設(病院・🏫学校等) 2022年](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ssdse-a-building)
  - [🏢市区町村別の人口と各種民営事業所 2021年](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ssdse-a-office)
- サンプルデータチャート
  - 以下のサンプルチャートの詳細については、[こちら](https://github.com/yoshinaga-ken/laravel-vue-dashboard-dc/issues/17) を参照してください。
  - ※すべてのテストデータは、データ分析手法と可視化技術の学習および検証を目的として作成されたサンプルです。
  - 基本テストデータ
    - [🍹飲料評価データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-drink)
    - [🍱昼食購入データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-lunch)
    - [📁ユーザー別ディレクトリ使用量](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-user-directory)
  - 教育分野テストデータ
    - [🎓大学入試データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-university-entrance)
    - [📚学力テストデータ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-academic-achievement)
  - 交通・モビリティ分野テストデータ
    - [🚗交通事故データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-traffic-accident)
    - [🚌公共交通機関利用データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-public-transport)
  - 住宅・不動産分野テストデータ
    - [🏠不動産取引データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-real-estate)
    - [🏗️住宅建設統計](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-housing-construction)
  - 消費者行動分野テストデータ
    - [💰家計調査データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-household-survey)
    - [🛒Eコマースデータ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-ecommerce)
  - 環境・エネルギー分野テストデータ
    - [🌱環境調査データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-environment-survey)
  - 労働・雇用分野テストデータ
    - [💼雇用・労働データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-employment-labor)
  - 国際・グローバルデータ分野テストデータ
    - [🌍地球環境・気候変動データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-global-climate-environmental)
    - [🌏グローバル教育・人間開発データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-global-education-human-development)
    - [🏥グローバル健康・医療システムデータ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-global-health-medical-systems)
  - その他の分野テストデータ
    - [🚨犯罪統計データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-crime-statistics)
    - [💻インターネット利用データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-internet-usage)
    - [📈投資信託データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-investment-trust)
    - [🏥医療調査データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-medical-survey)
    - [🏛️美術館来場者データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-museum-visitor)
    - [📋特許出願データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-patent-application)
    - [🛍️小売調査データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-retail-survey)
    - [🚢国際貿易データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-international-trade)
    - [✈️訪日外国人消費データ](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-foreign-visitor-consumption)
    - [📄記事の👍いいね数](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-article-like)

## 機能

- [Dimensional chart(dc.js)](http://dc-js.github.io/dc.js/) を使用したダッシュボード
  - [例:記事ダッシュボード](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-article-like)
  - ダッシュボードモード: 📊Chart | <img src="public/img/google-map-48.png" width="16">GoogleMap | <img src="public/img/icons8-street-view-60.png" width="16">StreetView | <img src="public/img/yutube.gif" width="16">YouTube
    - 画面のレイアウトが各モードに適したレイアウトに調整されます
      <details open>
        <summary>詳細を展開</summary>
        <div style="display: flex; gap: 10px; text-align: center;">
          <div>
              <h3>📊Chart モード</h3>
              <a href="https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=covid19-data-2021-02-28&layout=default">
                <img src="doc/img/dashboard-mode-chart.png" alt="Chart Mode Image">
                🌡️新型コロナウイルス 日本国内 感染状況
              </a>
              <a href="https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-election-sangiin-2025&layout=default">
                <img src="doc/img/dashboard-mode-chart-ja-election-sangiin-2025.jpg" alt="Chart Mode Image">
                参議院選挙 当選当確一覧
              </a>
          </div>
          <div>
              <h3>
                  <img src="public/img/google-map-48.png" width="20">GoogleMap モード
              </h3>
              <a href="https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-quake-noto-safety&layout=gmap">
                <img src="doc/img/dashboard-mode-gmap.png" alt="Google Map Mode Image">
                能登半島地震
              </a>
              <a href="https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ssdse-a-building&name=%E5%8D%83%E8%91%89%E7%9C%8C+%E6%9D%B1%E4%BA%AC%E9%83%BD+%E7%A5%9E%E5%A5%88%E5%B7%9D%E7%9C%8C+%E5%9F%BC%E7%8E%89%E7%9C%8C+%E8%8C%A8%E5%9F%8E%E7%9C%8C&layout=gmap">
                <img src="doc/img/dashboard-mode-gmap-ssdse-a-tokyo.jpg" alt="Google Map Mode Image">
                🏥市区町村別の人口と各種施設
              </a>
              <a href="https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=covid19-data-2021-02-28&is_gmap_3d=1&name=%E5%A4%A7%E9%98%AA%E5%BA%9C">
                <img alt="Image" src="https://github.com/user-attachments/assets/3ee31c05-ffbd-4464-bcd4-bbee38ea8c0a" />
                🌡️新型コロナウイルス 日本国内 大阪府 感染状況 (🌏3D表示モード) 
              </a>      
          </div>
          <div>
              <h3>
                  <img src="public/img/icons8-street-view-60.png" width="20">StreetView モード
              </h3>
              <a href="https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-quake-noto-safety&layout=sview">
                <img src="doc/img/dashboard-mode-sview.png" alt="Street View Mode Image">
                能登半島地震
              </a>
              <a href="https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=ja-streetview&name2=%E4%BA%AC%E9%83%BD%E5%B8%82%E5%8F%B3%E4%BA%AC%E5%8C%BA%E5%B5%AF%E5%B3%A8%E4%B8%AD%E3%83%8E%E5%B3%B6%E7%94%BA&layout=sview&is_gmap_3d=1">
                <img src="doc/img/dashboard-mode-sview-ja-streetview.jpg" alt="Street View Mode Image">
                🎞️ストリートビュー動画
              </a>
          </div>
          <div>
              <h3>
                <img src="public/img/yutube.gif" width="20">YouTube モード
              </h3>
              <a href="https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=food-ramen&layout=tube">
                <img src="doc/img/dashboard-mode-tube.jpg" alt="YouTube Mode Image">
                🍜日本のラーメン店リスト
              </a>
              <a href="https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=game-fc&layout=tube">
                <img src="doc/img/dashboard-mode-tube-game-fc.jpg" alt="YouTube Mode Image">
                ファミコン ゲーム一覧
              </a>
          </div>
        </div>
      </details>
  - 時間 ▶️再生機能
      <details open>
        <summary>詳細を展開</summary>
        <div>
          <div>
            <a href="https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=resas-tourism-foreigners">
            例: 訪日外国人旅行者数の推移
            </a>
          </div>
          <img src="doc/img/dashboard-time-play.gif" alt="Chart Image">
        </div>
      </details>
- [Laravel Jetstream 機能](https://jetstream.laravel.com/introduction.html)
  - 認証
  - 登録
  - ユーザー管理
  - パスワード更新
  - パスワード確認
  - 二要素認証
  - ブラウザセッション
  - チーム管理
  - [Socialite](https://laravel.com/docs/13.x/socialite) による OAuth ログイン（Google、GitHub）
- 記事管理
  - CRUD 操作
  - 記事のいいね/よくないね操作
  - RESTful API
  - [記事のいいねを分析するダッシュボード用データの作成](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc?data=test-article-like)
- ユーザー管理
  - ユーザーのフォロー/アンフォロー操作
  - ユーザー行動を分析するダッシュボードデータの作成
- GraphQL

## 技術スタック

- バックエンド
  - PHP 8.3
  - [Laravel 13](https://laravel.com/)
    - [Eloquent ORM](https://laravel.com/docs/13.x/eloquent-relationships)
  - [Inertia.js 3](https://inertiajs.com/)
  - RESTful API
  - [GraphQL](https://graphql.org/) with [Lighthouse](https://lighthouse-php.com/)
  - [Sanctum](https://laravel.com/docs/13.x/sanctum) と [Socialite](https://laravel.com/docs/13.x/socialite) による認証
  - テスト
    - [Pest 4](https://pestphp.com/)
- フロントエンド
  - [Vue 3](https://vuejs.org/)
  - [Vite 8](https://vite.dev/)
  - [Tailwind CSS 4](https://tailwindcss.com/)
    - ダークモード
  - UI コンポーネント
    - [Vuetify 4](https://vuetifyjs.com/en/)
    - [Element Plus](https://element-plus.org/en-US/)
  - チャート: [dc.js](http://dc-js.github.io/dc.js/) / [D3](https://d3js.org/) / [Crossfilter](https://github.com/crossfilter/crossfilter)
  - [Apollo Client 4](https://www.apollographql.com/docs/react) と [Vue Apollo 5](https://apollo.vuejs.org/) を使用した [GraphQL](https://graphql.org/)
  - [Google Maps API](https://developers.google.com/maps/documentation/javascript/reference?hl=en)
  - [YouTube API](https://developers.google.com/youtube/v3/docs?hl=en)
  - テスト
    - [Vitest 5](https://vitest.dev/)
    - [Playwright](https://playwright.dev/) による e2e テスト
  - [Storybook 10](https://storybook.js.org/)
- 開発
  - [Laravel Boost](https://laravel.com/docs/13.x/boost)（AI ガイドライン / MCP）

## DeepWiki 説明

このリポジトリの内容の詳細な説明は、DeepWiki ページで確認できます:

[DeepWiki でこのリポジトリを読む](https://deepwiki.com/yoshinaga-ken/laravel-vue-dashboard-dc)

## データベース

- [mariadb-schema.sql](database/schema/mariadb-schema.sql)
  - [詳細](doc/database/er-mwb.png)
  - <img src="doc/database/er-a5er.png" alt="er" width="50%">
- [<img src="https://graphql.org/img/logo.svg" alt="GraphQL Logo" style="width: 1em; height: 1em; vertical-align: middle;">
  GraphQL schema](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/graphql-playground)

```mermaid
erDiagram
    users ||--o{ articles : hasMany
    articles ||--o{ article_tag : belongToMany
    tags ||--o{ article_tag : belongToMany
    users ||--o{ likes : belongToMany
    articles ||--o{ likes : belongToMany
    users ||--o{ followers : belongToMany
    teams ||--o{ team_user : belongToMany
    users ||--o{ team_user : belongToMany
    teams ||--o{ team_invitation : hasMany

    users {
        bigint id PK
        varchar email
    }
    articles {
        bigint id PK
        bigint user_id FK
    }
    article_tag {
        bigint id PK
        bigint article_id FK
        bigint tag_id FK
    }
    tags {
        bigint id PK
        varchar name
    }
    followers {
        bigint id PK
        bigint follower_id FK
        bigint following_id FK
    }
    likes {
        bigint id PK
        bigint user_id FK
        bigint article_id FK
    }
    team_user {
        bigint id PK
        bigint team_id FK
        bigint user_id FK
    }
    teams {
        bigint id PK
    }
    team_invitation {
        bigint id PK
        bigint team_id FK
    }

```

## クイックスタート

```bash [Terminal]
# バックエンド - Web サーバーを起動
php artisan serve

# フロントエンド - ウォッチビルド
pnpm run dev

```

サーバーは <http://127.0.0.1:8000> で実行されます

## セットアップ

```bash
# 設定ファイルのセットアップ:
cp .env.example .env

# Composer 依存関係のインストール
composer install

# NPM 依存関係のインストール
pnpm install

# アプリケーションキーの生成:
php artisan key:generate

# .env ファイルの DB_DATABASE フィールドにデータベースを作成してください。
# .env の DB_PASSWORD を設定してください。

# データベースマイグレーションの実行:
php artisan migrate

# データベースシーダーの実行:
php artisan db:seed
```

## 本番環境

本番環境対応の Vue.js フロントエンドアプリケーションをビルド

```bash
pnpm run build

# 出力ディレクトリ: ./public/build/
```

## テストの実行

```bash
# バックエンドテスト
composer test

# フロントエンド vitest
pnpm test

# e2e テスト
$ cd e2e
e2e$ pnpm test

```

## Storybook

```bash
# Storybook をビルドして起動し、ブラウザでコンポーネントを確認
pnpm storybook

# 本番環境用に Storybook をビルド
pnpm build-storybook
# 出力ディレクトリ: ./storybook-static/

```

Storybook は <http://localhost:6007/> で実行されます [🚀デモ](https://sakanaclub.xsrv.jp/laravel-sports-hp/storybook-static/?path=/docs/configure-your-project--docs)

## 関連リポジトリ

- [📊 Dimensional chart Dashboard library](https://github.com/yoshinaga-ken/dashboard-dc)
	- 本プロジェクトの`DcChart.vue` コンポーネントを、最新のアーキテクチャでチャートライブラリ化(モノレポ構成・<img src="https://github.com/yoshinaga-ken/dashboard-dc/raw/main/apps/docs/public/img/icon/react-icon.svg" alt="" width="16" height="16" valign="middle"> React | <img src="https://github.com/yoshinaga-ken/dashboard-dc/raw/main/apps/docs/public/img/icon/vue-icon.svg" alt="" width="16" height="16" valign="middle"> Vueをサポート)

- [新型コロナウイルス 感染者状況 多次元チャート](https://github.com/yoshinaga-ken/covid19-dc)
- [nuxt-ui-pro-dashboard-dc](https://github.com/yoshinaga-ken/nuxt-ui-pro-dashboard-dc)
