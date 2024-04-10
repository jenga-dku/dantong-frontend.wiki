# 

# ☑️ 1주차 구현
- [ ] 회원가입 화면
- [ ] 로그인 화면

<br/>


# 📝 기능명세서
| 기능        | 개요                         | 사용자 인터페이스 | 상호작용 설명 |
| ----------- | ---------------------------- | ----------------- | ------------- |
| 1. 회원가입 | 1.1 단국대학교 이메일 인증   | [<img src="https://blog.kakaocdn.net/dn/dCtsqD/btsGwwqbNCT/0qksMCiIQqwtCrFILnhbdK/img.png" width="400"/>](https://blog.kakaocdn.net/dn/dCtsqD/btsGwwqbNCT/0qksMCiIQqwtCrFILnhbdK/img.png)    |회원가입 진행 시 단국대학교 이메일 인증을 진행한다. <br/>이메일의 인증 완료 링크 클릭 시 회원가입이 완료된다.|
|             | 1.2 회원가입 정보 입력       |[<img src="https://blog.kakaocdn.net/dn/dCtsqD/btsGwwqbNCT/0qksMCiIQqwtCrFILnhbdK/img.png" width="400"/>](https://blog.kakaocdn.net/dn/dCtsqD/btsGwwqbNCT/0qksMCiIQqwtCrFILnhbdK/img.png)   | 회원가입에 필요한 정보들을 입력하여 회원가입 절차를 진행한다 |
|             |  1.3 회원가입 완료 모달     |[<img src="https://blog.kakaocdn.net/dn/blevPw/btsGwLOov5U/HVEODC2dTtThQ2Roi3WEg1/img.png" height="150"/>](https://blog.kakaocdn.net/dn/blevPw/btsGwLOov5U/HVEODC2dTtThQ2Roi3WEg1/img.png)   |  회원가입 완료 시 회원가입 성공 페이지로 이동한다 |
| 2. 로그인   | 2.1 단국대학교 이메일 로그인 | [<img src="https://blog.kakaocdn.net/dn/dJZl73/btsGw2vzTEz/6VQKhzi5ZdAk978UjtVJPk/img.png" width="400"/>](https://blog.kakaocdn.net/dn/dJZl73/btsGw2vzTEz/6VQKhzi5ZdAk978UjtVJPk/img.png)   |가입시 입력한 이메일과 비밀번호를 통해 로그인 후 토큰을 로컬 저장소에 저장한다|
|             | 2.2 로그인 정보 불일치 모달  |[<img src="https://blog.kakaocdn.net/dn/cYzomh/btsGwhNMWbv/pboWzAZNzD7St2px0NmocK/img.png" height="150"/>](https://blog.kakaocdn.net/dn/cYzomh/btsGwhNMWbv/pboWzAZNzD7St2px0NmocK/img.png)   |로그인 실패 시 원인에 따른 토스트를 띄운다|

<img src="https://blog.kakaocdn.net/dn/bsY9LD/btsGwxvRyBK/VKMR8qWTGjqxL5jJhHlsz0/img.png"/>


<br/> 
<br/> 

# 📝 기술 명세서
| 기능 제목          | 구현 기간     | 구현 담당 팀원 | 구현 단계 표시 | 데이터베이스 스키마 | 알고리즘 혹은 아키텍처                                       |
| ------------------ | ------------- | -------------- | -------------- | ------------------- | ------------------------------------------------------------ |
| 시작 화면          | 04.11         | 이가은         | 진행 전        |                     | 첫 화면 진입시 회원가입과 로그인 페이지로 이동할 수 있다.    |
| 이메일 인증 화면   | 04.11         | 이가은         | 진행 전        |                     | 유저가 이메일을 입력하고 전송을 누르면 유저 이메일로 인증 리다이렉트 URL이 전송되고, 이를 클릭하여 인증된 유저는 단국대학교 학생 인증을 마칠 수 있다. |
| 회원정보 입력 화면 | 04.12 ~ 04.14 | 이가은         | 진행 전        |                     | UX를 향상하기 위해 모든 화면에 input을 띄우지 않고 하나의 input이 완료될 때마다 자동으로 다음 input으로 focus 되게 하였다. |
| 비밀번호 입력 화면 | 04.12 ~ 04.14 | 이가은         | 진행 전        |                     | 비밀번호를 정규식 패턴에 알맞게 입력해야 비밀번호 확인 input이 표시되고, 비밀번호 확인 input의 값이 입력한 비밀번호와 일치해야 한다. |
| 회원가입 성공 화면 | 04.12 ~ 04.14 | 이가은         | 진행 전        |                     | 위에서 입력된 정보를 api에 POST하여 회원가입에 성공했다는 response를 받으면 이 화면으로 이동한다. |
| 로그인 화면        | 04.12 ~ 04.14 | 이가은         | 진행 전        |                     | 이메일과 비밀번호를 입력받아 로그인을 한다. 로그인 정보가 알맞지 않을시 오류 메세지를 토스트로 띄운다. |
