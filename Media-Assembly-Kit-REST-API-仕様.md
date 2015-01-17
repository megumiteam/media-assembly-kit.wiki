Media Assembly Kit REST API プラグインでは WordPress JSON REST API で提供されていないエンドポイントを提供します。

リクエストは `http://example.com/wp-json/エンドポイント` となります

## カスタムメニュー

```
GET /mak_menu/<theme_location>
```

戻り値
name: register_nav_menus で登録したロケーションのkey（ID）
content : nameに基づく wp_nav_menu の戻り値

## ウィジェトエリア

```
GET /mak_sidebar/
```

戻り値
name: register_sidebar で登録したID
content : nameに基づく dynamic_sidebar の戻り値

## テーマオプション

```
GET /mak_themeoption/
```

戻り値（配列）
name: オプション名
value : その値

## Media Assembly Kit AD 設定項目

```
GET /mak_adoption/
```

戻り値（配列）
name: オプション名
value : その値

## ピックアップ

```
GET /mak_pickup/
```

戻り値
content: カスタム投稿タイプ「ピックアップ」で入力した内容

## 関連記事

```
GET /mak_related/<device>/<id>
```

戻り値：
post_id: 記事ID
content: 書く投稿で入力した関連記事の内容

## 投稿の前後リンク

```
GET /posts/<id>/(prev|next)
```

戻り値：
content: 前後の投稿の情報。

## TOPスライド

```
GET /mak_slide/<device>
```

戻り値：
content: カスタム投稿タイプ「スライド」で入力したスライドのセット。

## カテゴリーのタブボックス mobile のみ

```
GET /mak_cat_tab/<device>
```

戻り値：
content: モバイル用HOMEのカテゴリータブのセット