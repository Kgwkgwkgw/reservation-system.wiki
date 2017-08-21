### 정의: 옵저버 패턴은 무엇인가?

> 한 객체의 상태가 바뀌면 그 객체에 의존하는 다른 객체들한테 연락이 가고 자동으로 내용이 갱신되는 방식으로 One-to-many 의존성을 정의하는 패턴
(@ Head First Design Pattern)

> 소프트웨어 디자인 패턴 중 하나로, Subject라고 불리는 객체가 그것에 의존하는 Observer라는 객체들의 리스트를 가지고 있고, 어떠한 상태의 변화가 발생했을 때, 옵저버들의 메서드를 실행함으로써 옵저버들에게 상태 변화를 알리는 방식.
(@ Wikipedia)

![](https://github.com/Kgwkgwkgw/reservation-system/blob/master/wiki/observer%20pattern%20structure.PNG?raw=true)



### 사용처: 언제, 어디에 쓰는가?

* 객체들이 1:N의 의존성을 가질 때, 느슨한 결합(Loose coupling)을 가지도록 하고 싶은 경우
* 한 객체가 무한한 숫자의 다른 객체들에게 notify를 하고 싶은 경우.
* 한 객체의 상태가 변경되었을때, 그 객체에 의존적인 무한한 숫자의 객체들에게 자동으로 동기식의 update를 하고 싶은 경우.

주로 "Event driven"소프트웨어에서 분산 이벤트 처리 시스템에서 사용된다. 자바에서도 event를 다루기 위해 사용하였고, 대부분의 GUI 툴킷에서 사용되고 있다.

### Why: 왜 쓰는가?
# 강한 결합도를 피하기 위해서.