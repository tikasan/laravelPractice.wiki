# Wikiについて
開発によく使うコマンドや操作まとめ

## プロジェクト作成

```bash
composer create-project laravel/laravel test
```
[(メモ) Laravel 5.3入門 - Qiita](http://qiita.com/tukiyo3/items/2c02aecff2ac1c839b20)

***

## 開発系

### 起動

```bash
php artisan serve --port 8888 --host 0.0.0.0
```

### マイグレーション

```bash
php artisan make:migration table名
```

## Controller

```
php artisan make:controller 名前
```

### Model

```bash
php artisan make:model models/テーブル名
```


### デバック
[Laravel 5.3でデバッグバーを使用する方法 - Qiita](http://qiita.com/LowSE01/items/d0333fc30e433e68acfd)

***

## リリース Apache

```bash
sudo chmod -R 777 storage
```

```:.htaccess
AllowOverride All
```
