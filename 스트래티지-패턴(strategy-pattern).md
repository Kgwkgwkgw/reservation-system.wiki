# 스트래티지 정의
- *알고리즘군을 정의하고 각각을 캡슐화하여 교환해서 사용할 수 있도록 만든다. 
  스트래티지 패턴을 활용하면 알고리즘을 사용하는 *클라이언트와는 독립적으로 알고리즘을 변경할 수 있다. 

- *알고리즘군 : 어떤 인터페이스나 추상 클래스를 구현한 구상 클래스들의 집합
- *클라이언트 : 알고리즘군의 구상 클래스를 사용하는 객체

# 코드
### 코드를 통해 이해를 돕겠습니다. 

스트래티지 패턴 적용 전, Duck 클래스가 있고, 이를 상속한 MallardDuck, RedheadDuck가 있습니다.
![Duck, MallardDuck, RedheadDuck 클래스](https://github.com/Kgwkgwkgw/reservation-system/blob/master/wiki/startegyDuck.png?raw=true)
