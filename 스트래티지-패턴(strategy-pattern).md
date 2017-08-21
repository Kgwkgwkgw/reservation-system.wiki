# 스트래티지 정의
- *알고리즘군을 정의하고 각각을 캡슐화하여 교환해서 사용할 수 있도록 만든다. 
  스트래티지 패턴을 활용하면 알고리즘을 사용하는 *클라이언트와는 독립적으로 알고리즘을 변경할 수 있다. 

***알고리즘군** : 어떤 인터페이스나 추상 클래스를 구현한 구상 클래스들의 집합

***클라이언트** : 알고리즘군의 구상 클래스를 사용하는 객체

# 코드
### 코드를 통해 이해를 돕겠습니다. 

스트래티지 패턴 적용 전, Duck 클래스가 있고, 이를 상속한 RubberDuck, MallardDuck, RedheadDuck가 있습니다.
추가된 **요구 사항**은 오리들이 날 수 있도록 해야합니다.
![Duck, MallardDuck, RedheadDuck 클래스](https://github.com/Kgwkgwkgw/reservation-system/blob/master/wiki/startegyDuck.png?raw=true)

# 해결 방안
1. Duck클래스에 fly 메소드를 추가하여 이를 상속한 클래스가 모두 해당 메소드를 갖도록합니다.
 => 이렇게 했을 때 문제점은 RubberDuck의 경우, 고무 오리 장난감인데 날게되는 문제점이 있습니다. 

2. 인터페이스를 사용합니다. Flyable 인터페이스를 만들고 날 수 있는 오리에서 구현하도록 합니다. 
 => 이렇게 했을 떄 문제점은 서브클래스 MallardDuck, RedheadDuck들에 fly 메소드를 각각 오버라이드 시켜줘야하고,
   중복된 코드들이 발생하고, 재사용이 불가능한 코드가 됩니다.

3. 인터페이스를 사용합니다. FlyBehavior 인터페이스를 만들고 Duck클래스에 인스턴스 변수로 갖도록 합니다.
![FlyBehavior 인터페이스](https://github.com/Kgwkgwkgw/reservation-system/blob/master/wiki/FlyBehavior.png?raw=true)
(FlyBehavior 인터페이스)
![변경된 Duck 클래스](https://github.com/Kgwkgwkgw/reservation-system/blob/master/wiki/changedDuck.png?raw=true)

(변경된 Duck 클래스) 

이렇게 하면 기존 2번에서 발생한 문제였던, 재사용이 불가능한 코드들이 재사용 가능하게되고, 중복된 코드가 발생하지 않도록 해줍니다.
구상 클래스(Duck을 상속한 클래스(MallardDuck, RedheadDuck))를 생성 시에, 
적절한 FlyBehavior 인터페이스를 구현한 클래스로 초기화 시켜주면 됩니다. 
그리고 런타임시에 FlyBehavior 인터페이스를 구현한 클래스를 변경 가능한 장점도 있습니다. 

이렇게 FlyBehavior 인터페이스를 구현한 클래스를 동적으로도 변경가능하고, 
Duck을 상속한 클래스(MallardDuck, RedheadDuck)에서 상황에 따라 
FlyBehavior 인터페이스 인스턴스 변수의 구현체를 바꿔서 사용할 수 있는 것이 스트래티지 패턴입니다.