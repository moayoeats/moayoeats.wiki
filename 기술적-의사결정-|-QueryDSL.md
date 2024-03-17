### QueryDSL

JPQL과 QueryDSL중에 QueryDSL을 선택한 이유는 다음과 같습니다.

- Complie 단계에서 문법 오류를 확인가능
- 개발 툴의 코드 자동완성 기능을 활용가능
- User 객체의 field(유저의 경도,위도)를 사용하여 비교문을 작성해야 하는데 JPQL보다 QueryDSL로 하는 것이 객체지향적이라 더 적합하다고 판단함
- 코드 형식이라 가독성이 좋음
