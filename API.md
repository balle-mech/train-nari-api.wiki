# API

## User

### ユーザー一覧

METHOD: GET

```
http://localhost:3000/api/v1/users
```


### ユーザー登録

METHOD: POST

```
http://localhost:3000/api/v1/users
```

body

```json
{
  "name" : "名前",
  "email" : "test@email",
  "password" : "pass1"
}
```