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
        
<br>     
<br>     
   
  
### Why: 왜 쓰는가?

## 강한 결합도를 피하기 위해서!!
1:N의 의존성을 갖는 객체들이 있을 때, N의 객체(이하 Observer객체) 상태를 "직접" 변경하는 1의 객체(이하 Subject객체)를 정의하는 것은 Subject 객체를 재사용하기 어렵고, 테스트하기 어렵게 만듭니다. 객체들이 이렇게 결합되어있는 상태를 강한 결합(Tight coupling)이라고 합니다.   
옵저버 패턴은 Subject객체와 Observer객체들이 느슨하게 결합(Loosely coupled)되어 있는 디자인을 제공합니다.

<br>  

### 느슨한 결합(Loose coupling)
객체들이 느슨하게 결합되어 있다는 것은 객체들이 상호작용을 하기는 하지만, 상호 의존성은 최소화되어 있다는 말입니다. 즉, 서로가 서로를 잘 모른다는 말입니다. Subject는 Observer들에 대하여 아는 것이라고는 특정 Interface를 구현하고 있다는 것 정도입니다.  
* Subject는 특정 interface를 구현하고 있는 객체들의 리스트에만 의존하고 있기 때문에 동적으로 Observer객체를 추가하거나 삭제하여도 문제가 되지 않습니다.
* 현재 특정 interface를 구현하고 있는 Observer 클래스가 1개라고 할 때, 새로운 구현 클래스가 생기더라도 Subject 클래스를 수정할 필요가 없습니다. 새로운 구현 클래스에서 특정 interface를 구현하고 Subject 객체에 등록만 하면, Subject 객체는 그 객체로 연락을 할 수 있게 됩니다.
* Subject와 Observer를 다른 용도로 사용하더라도 느슨하게 결합되어 있기 때문에 서로 독립적으로 재사용할 수 있습니다.