## 2022.07.21
<img width="930" alt="Screen Shot 2022-07-21 at 7 00 02 PM" src="https://user-images.githubusercontent.com/42828602/180187156-51a717eb-af8f-43e9-8b5a-91f9e949552f.png">

(2022.07.21) 업데이트 
1. orders_menu와 menu간 의존성 제거 : orders_menu는 스냅샷의 역할로 menu와의 의존성은 필요없음
2. orders_menu_group, orders_menu_option 제거 : orders_menu의 menu_option 컬럼에 json 형식으로 데이터 저장


## 2022.06.30
![Untitled](https://user-images.githubusercontent.com/101194263/176351797-22604c45-0522-4068-b576-8c01418060cb.png)

(2022.06.30) 병길 ERD

장점

- 역할을 분리할 수 있다

단점

- 인증을 한 곳에서 처리할 수 있다
---
<img width="1407" alt="스크린샷 2022-06-27 오후 7 53 28" src="https://user-images.githubusercontent.com/101194263/176351911-2c8adf57-e101-49a1-8b83-417ee3fb26b3.png">

(2022.06.30) 태균 ERD

장점

- 하나의 테이블로 처리할 수 있다
- 인증을 한 곳에서 처리할 수 있다

단점

- 하나의 테이블이 많은 책임을 가진다
- 조인을 감내할 수 있냐
- 필요없는 컬럼이 들어갈 수도 있다

