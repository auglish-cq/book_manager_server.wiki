## 研修用APIサーバドキュメント

※ `token required` -> headerに`Authentication=token`を含める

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
| page      |   Int |     ページング    |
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

***

### 書籍情報登録
**token required**

*POST* `/books`

#### Parameters

| Field | Type | Description |
|:-----------|------------:|:------------:|
| name      |   String |     タイトル    |
| price    |     Int |    価格  |
| purchase_date    |     DateTime | 購入日        |
| image_data    |     String |    画像    |
| user_id    |     Int |    ユーザID    |

### Success Response

```
{
  "book_id": 1
}

```

***

### 書籍情報編集
**token required**

*PATCH* `/books/:id`

#### Parameters

| Field | Type | Description |
|:-----------|------------:|:------------:|
| name      |   String |     タイトル    |
| price    |     Int |    価格  |
| purchase_date    |     DateTime | 購入日        |
| image_data    |     String |    画像    |

### Success Response

```
{
  "book_id": 1
}
```











