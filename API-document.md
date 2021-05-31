***
## 회원 관련 API


***
### `POST` Signup   
> 회원 가입 페이지   

`http://127.0.0.1:5000/users/signup`    

📥 Request    
```
full_name: full_name,
email: email,
password: password,
mobile: mobile,
login : 'basic'
```

📤 Response   
- 200: OK   
- 409: fail     
```
'Already a Registered User.'
```
- 500: Internal Server Error
```
'Some Internal Server Error occurred.'
```

### `GET` Email Check    
> 회원 가입시 이메일 중복 여부 확인  

`http://127.0.0.1:5000/users/email`    

📥 Request    
```   
email: email
```

📤 Response   
- 200: OK   
```
'You can use this email'  
```
- 201: fail  
```
'Already used Info, Try to Find ID or use another Info'   
```
- 400: fail  
```
'Unvalid INFO, Try again"   
```
- 500: Internal Server Error   
```
'Some Internal Server Error occurred.'
```
***
### `POST` Login
> 일반회원가입을 통한 고객

`http://127.0.0.1:5000/users/login`

📥 Request
```
email: email,
password: password
```
📤 Response
- 200: OK
```
Authorization: 발급한 token
```
- 201: fail
```
'unvalid user password'
```
or
```
'unvalid user email'
```
- 401: Unauthorized
```
'unvalid user'
```
- 500: Internal Server Error
```
'Some Internal Server Error occurred.'
```

***
### `GET` Get User Info
> 회원정보가져오기

`http://127.0.0.1:5000/users` 

📥 Request 
```
id : user_id(token)
```

📤 Response
- 200: OK
```
email
full_name
```
- 400: Fail
```
'you are currently not logined'
```
- 500: Internal Server Error
```
'Some Internal Server Error occurred.'
```



### `GET` Get bootcamplists
> 가장 초기 메인 화면에서, 모든 부트캠프리스트를 다 get해와서 모든 리뷰를 보여준다.

`http://localhost:4000/bootcamplists` 

📥 Request 

📤 Response
- 200:OK
```
0: {label: "Code States", bootcamp_id: 1, value: 1}
1: {label: "Fast Campus", bootcamp_id: 2, value: 2}
2: {label: "Wecode", bootcamp_id: 3, value: 3}
3: {label: "Vanilla Coding", bootcamp_id: 4, value: 4}
4: {label: "Sparta Codingclub", bootcamp_id: 5, value: 5}
5: {label: "Dream Coding", bootcamp_id: 6, value: 6}
6: {label: "Nomad Coders", bootcamp_id: 7, value: 7}
7: {label: "Code Lion", bootcamp_id: 8, value: 8}
```
- 500: Internal Server Error
```
'err'
```


***

### `POST` Create Reviews
> client에서 보내는 리뷰 내용을 reviews 테이블에 INSERT한다. ( 기존에 이미 작성한 부트캠프에 대한 중복 작성 불가)

`http://localhost:4000/reviews/create`

📥 Request 
- Form Data Parameters
```
users_id: users_id (req.session.userid),
  > foreign key JOIN
bootcampname
   > bootcamp_id: data.dataValues.id (bootcampname으로 bootcamp_lists 테이블에서 id를 find),
   > foreign key JOIN
githublink: githublink,
active: true,
price: price,
level: level,
recommend: recommend,
curriculum: curriculum,
comment: comment,
```
📤 Response
- 201:OK 
```
active: true
bootcamp_id: 1
comment: "gg"
createdAt: "2020-11-03T02:48:03.144Z"
curriculum: "불만족"
githublink: "https://github.com/Gracechung-sw"
id: 8
level: "쉬움"
price: "10만원 이하"
recommend: "비추천"
updatedAt: "2020-11-03T02:48:03.144Z"
users_id: 1
```
- 401: 잘못된 부트캠프이름 선택 시,
```
'unvalid name'
```
- 409: 
```
'해당 부트캠프에 대한 리뷰는 이미 작성했습니다.'
```
- 500: Internal Server Error
```
'err'
```

***

### `PUT` Delete Reviews
> user 본인이 작성한 리뷰카드를 삭제한다. 실제로는 soft delete를 구현하여, update 메소드를 통해 reviews 테이블 내의 active 칼럼을 false로 바꿔준다.

`http://localhost:4000/reviews/delete`

📥 Request
- Body Parameter :  
```
users_id: users_id(req.session.userid),
bootcampname: bootcampname,
```
📤 Response
- 201:OK 
```
active: false
```
- 500: Internal Server Error
```
'err'
```

***

### `PUT` Edit Reviews
> 유저가 자신이 작성한 리뷰를 수정 ( 하나의 부트캠프에 대한 중복 수정 및 기재 불가 )

`http://localhost:4000/reviews/edit`

📥 Request 

- Body Parameter :  
```
users_id: users_id (req.session.userid),
bootcampname : bootcampname(변경 원하는 부트캠프이름)
bootcampname_before(유저 별도 입력X)
   > bootcamp_id: data.dataValues.id (bootcampname으로 bootcamp_lists 테이블에서 id를 find),
   > client에서 별도로 보내주는 데이터, 리뷰 수정 시에, 변경하고자 하는 리뷰를 선택하는 기준자가 된다.
githublink: githublink,
active: true,
price: price,
level: level,
recommend: recommend,
curriculum: curriculum,
comment: comment,
```
📤 Response
- 201:OK 
```
active: true
bootcamp_id: 2
comment: "gg"
createdAt: "2020-11-03T02:48:03.144Z"
curriculum: "불만족"
githublink: "https://github.com/Gracechung-sw"
id: 8
level: "쉬움"
price: "10만원 이하"
recommend: "비추천"
updatedAt: "2020-11-03T02:48:03.144Z"
users_id: 1
```
- 401 : 
```
unvalid name
```
- 409 : 
```
해당 부트캠프에 대한 리뷰는 이미 작성했습니다.
```
- 500: Internal Server Error
```
'err'
```

