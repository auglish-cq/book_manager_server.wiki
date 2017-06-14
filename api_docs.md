## 研修用APIサーバドキュメント

※ `token required` -> headerに`Authorization=token`を含める

※ Bookのimage_urlを取得するときはplistを以下のようにしないと取得できない。
```
<key>NSAppTransportSecurity</key>
<dict>
	<key>NSAllowsArbitraryLoads</key>
	<true/>
</dict>

```

***

### アカウントログイン

*POST* `/login` 

#### Parameters

| Field | Type | Description |
|:-----------|------------:|:------------:|
| email       |   String |     メールアドレス    |
| password     |      String |    パスワード    |

### Success Response

```
{
  "request_token": "hogehoge",
  "user_id": 1
}
```

***

### アカウント登録
*POST* `/signup`

#### Parameters

| Field | Type | Description |
|:-----------|------------:|:------------:|
| email       |   String |     メールアドレス    |
| password     |      String |    パスワード    |

### Success Response

```
{
  "request_token": "hogehoge",
  "user_id": 1
}
```

***

### アカウントログアウト
**token required**

*GET* `/logout`

#### Parameters

| Field | Type | Description |
|:-----------|------------:|:------------:|
|      |    |       |

### Success Response

```

```

***

### 書籍情報取得
**token required**

*GET* `/books`

#### Parameters

| Field | Type | Description |
|:-----------|------------:|:------------:|
| page      |   String |     ページング (ex. 0-15)    |
| user_id    |     Int |    ユーザID    |

### Success Response

```
{
  "result": [
    {
      "id": 1, 
      "image_url": "url1", 
      "name": "name1", 
      "price": 1980, 
      "purchase_date": "Mon, 10 Oct 2016 00:00:00 GMT"
    }, 
    {
      "id": 2, 
      "image_url": "url2", 
      "name": "name2", 
      "price": 4980, 
      "purchase_date": "Tue, 11 Oct 2016 00:00:00 GMT"
    }, 
    {
      "id": 3, 
      "image_url": "url3", 
      "name": "name3", 
      "price": 4980, 
      "purchase_date": "Tue, 11 Oct 2016 00:00:00 GMT"
    }, 
    {
      "id": 4, 
      "image_url": "url4", 
      "name": "name4", 
      "price": 4980, 
      "purchase_date": "Tue, 11 Oct 2016 00:00:00 GMT"
    }
  ]
}

```

#### 備考
- APIサーバのページングがうまく機能していない。汗 (FIXする予定: https://github.com/auglish-cq/book_manager_server/issues/8)
- `page: 0-100` くらいで送ると取得はできる。

***

### 書籍情報登録
**token required**

*POST* `/books`

#### Parameters

| Field | Type | Description |
|:-----------|------------:|:------------:|
| name      |   String |     タイトル    |
| price    |     Int |    価格  |
| purchase_date    |     String | 購入日        |
| image_data    |     String |    画像    |
| user_id    |     Int |    ユーザID    |

### Success Response

```
{
  "book_id": 1
}

```

#### 備考
- `purchase_date` は `yyyy-mm-dd` の形式で送る必要がある
- 画像サイズが大きすぎるとエラーを吐く...

***

### 書籍情報編集
**token required**

*PATCH* `/books/:id`

#### Parameters

| Field | Type | Description |
|:-----------|------------:|:------------:|
| name      |   String |     タイトル    |
| price    |     Int |    価格  |
| purchase_date    |     String | 購入日        |
| image_data    |     String |    画像    |

### Success Response

```
{
  "book_id": 1
}
```
#### 備考

- `purchase_date` は `yyyy-mm-dd` の形式で送る必要がある
- 画像サイズが大きすぎるとエラーを吐く...
