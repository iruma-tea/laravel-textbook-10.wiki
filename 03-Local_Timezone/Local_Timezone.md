# 3. ロケールとタイムゾーンの設定
Webアプリケーションのタイムゾーンや表示に使用する言語(ロケール)を設定する。   
プロジェクトの設定ファイルはプロジェクト名/config/app.php   


# 3.1. /config/app.phpの設定

|キー|変更前の値|変更後の値|
|---:|---:|---:|
|timezone|UTC|Asia/Tokyo|
|local|en|ja|
|faker_locale|en_US|ja_JP|

# 3.2. 日本語データの追加
- 翻訳ファイルの配置場所
  - `php artisan lang:publish`
- Laravel Breeze 日本語化パッケージ
  - [Laravel Breeze日本語化パッケージへ](https://github.com/askdkc/breezejp)
  - 導入手順
    - `composer require askdkc/breezejp --dev`
    - `php artisan breezejp`