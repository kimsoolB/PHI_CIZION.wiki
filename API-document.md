***
## 회원 관련 API


***
### `POST` Login
> 회원가입을 통한 로그인

`http://127.0.0.1:5000/users/login`

📥 Request
```
email: email,
password: password
```
📤 Response
- 200: OK

- 400: 'wrong token format or token is not sended.'

- 403: 'err'

- 500: 'err'


### `POST` Create 
> 로그인 후 새로운 댓글 작성

`http://localhost:5000/comments/create`

📥 Request 
```
email: email,
password: password
```

📤 Response
- 201:OK 
```
"입력 데이터"
```
- 500: Internal Server Error
```
'err'
```

***

### `PUT` Delete 
> 본인이 작성한 댓글 삭제(soft delete)

`http://localhost:5000/comments/delete`

📥 Request
```
id: comments_id
```
📤 Response
- 200:OK 
```
'댓글이 삭제되었습니다.'
```
- 500: Internal Server Error
```
'err'
```


