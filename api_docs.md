## 研修用APIサーバドキュメント

※ `token required` -> headerに`Authentication=token`を含める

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
*POST* `/sign_up`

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
  "request_token": "hogehoge",
  "user_id": 1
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
  "request_token": "hogehoge",
  "user_id": 1
}
```

***

### 書籍情報編集
**token required**

*POST* `/books/:id`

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
  "request_token": "hogehoge",
  "user_id": 1
}
```











