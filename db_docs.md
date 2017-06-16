# 研修用DB docs

## テーブル

- books : 書籍情報
- users : ユーザ情報

### books

| Field | Type | Null | Key | Default | Extra |
|:------|-----:|:----:|----:|--------:|------:|
| id     | int | NO  | PRI | NULL | auto_increment |
| user_id     | int | NO  |  | NULL | |
| image_url     | varchar | YES  |  | NULL | |
| name     | varchar | YES  |  | NULL | |
| price     | decimal | YES  |  | NULL | |
| created     | timestamp | YES  |  | NULL | |
| updated   | timestamp | YES  |  | NULL | |

### users

| Field | Type | Null | Key | Default | Extra |
|:------|-----:|:----:|----:|--------:|------:|
| user_id     | int | NO  | PRI | NULL | auto_increment |
| mail_adduess     | varchar | YES  |  | NULL | |
| password     | varchar | YES  |  | NULL | |