Welcome to the webFramework2 wiki!


기존 실습에서 완성된 부분에서 많은 부분을 수정했다.
Customer 대신 Product 모델로 바꾸었고 칼럼이 달라짐에 따라 소스를 고쳤다.
age를 통해 찾는 게 아닌 category로 찾도록 하고 자료형도 달라지는 것 등을 신경써야했다.
Security 부분은 완전히 제거했다.

Postman을 이용한 API 요청 및 응답 메시지
![](https://user-images.githubusercontent.com/55422780/85853847-2b03f300-b7ee-11ea-888a-be106713ee5c.png)
GET 메소드로 product 전체를 불러온다.


![image](https://user-images.githubusercontent.com/55422780/85854226-f3e21180-b7ee-11ea-8f16-08b28a247ba3.png)
POST 메소드로 새로 laptop을 추가한다. id 11로 추가되었다.


![image](https://user-images.githubusercontent.com/55422780/85854308-1ecc6580-b7ef-11ea-9827-f4a21f7b8386.png)
GET 메소드로 id를 통해 항목을 가져온다.


![image](https://user-images.githubusercontent.com/55422780/85854382-3c013400-b7ef-11ea-8f66-57883a6ffdea.png)
GET 메소드로 category를 통해 항목들을 가져온다.


![image](https://user-images.githubusercontent.com/55422780/85854470-67841e80-b7ef-11ea-80bb-5030b6fffd04.png)
아까 추가한 laptop을 PUT 메소드로 name을 laptop2로 바꾸었다.


![image](https://user-images.githubusercontent.com/55422780/85854510-7bc81b80-b7ef-11ea-9009-7996cb524870.png)
DELETE 메소드로 아까 추가하고 수정한 laptop2를 지웠다

![image](https://user-images.githubusercontent.com/55422780/85854540-8a163780-b7ef-11ea-860b-b0eff7dfb752.png)
DELETE 메소드 후에는 id가 11이었던 laptop2이 검색되지 않는다.