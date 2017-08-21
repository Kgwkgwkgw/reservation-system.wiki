# 팩토리 메소드 패턴 정의
- 객체를 생성하기 위한 인터페이스를 정의하는데,
  어떤 클래스의 인스턴스를 만들지는 서브클래스에서 결정하게 만드는 것입니다. 
  팩토리 메소드 패턴을 이용하면 클래스의 인스턴스를 만드는 일을 서브클래스에게 맡기는 것입니다. 

# 코드 
### 코드를 통해 이해를 돕겠습니다. 
다음과 같이 type에 따라 피자를 생성하고, 피자를 준비하고, 굽고 포장해서 피자를 반환하는 함수가 있습니다.





    public class PizzaStore {

        Pizza orderPizza(String type) {

        Pizza pizza;
    
        if(type.equals("cheese")) {
            pizza = new CheesePizza();
        } else if (type.equals("greek") {
            pizza = new GreekPizza();
        } else if (type.equals("pepperoni") {
            pizza = new PepperoniPizza();
        }

        pizza.prepare();
        pizza.bake();
        pizza.cut();
        pizza.box();
        return pizza;

        }
    }






### 추가 요구사항
신제품이 출시되고, GreekPizza(그리스 피자)는 메뉴에서 제외하기로 하였습니다. 


    public class PizzaStore {

        Pizza orderPizza(String type) {
            Pizza pizza;
    
            if(type.equals("cheese")) {
                pizza = new CheesePizza();
            } else if (type.equals("pepperoni") {
                pizza = new PepperoniPizza();
            } else if (type.equals("clam") {
                pizza = new ClamPizza(); 
            } else if (type.equals("veggie") {
                pizza = new VeggiePizza(); 
            }

            pizza.prepare();
            pizza.bake();
            pizza.cut();
            pizza.box();
            return pizza;
        }
    }


위와 같이 수정하였더니, 클래스를 생성하는 부분인 if~else if블록은 변화하는 부분이었고
pizza.prepare()이하는 바뀌지 않는 부분임을 알았습니다.
바뀌는 부분을 캡슐화하면 변화하는 시기가 다른 코드를 분리할 수 있습니다. 

위의 PizzaStore클래스를 abstract클래스로 변경하고, if~else if블록을 createPizza(추상 메서드)로 변경합니다. 
이렇게 하면 Pizza 인스턴스를 만드는 일은 이제 createPizza 메소드가 맡아서 처리하게 됩니다.
createPizza 메소드가 팩토리 메소드입니다. 
  

    public abstract class PizzaStore
        Pizza orderPizza(String type) {
            Pizza pizza;
    
            pizza = createPizza(type);
            pizza.prepare();
            pizza.bake();
            pizza.cut();
            pizza.box();
            return pizza;
        }
        protected abstract Pizza createPizza(String type);
    }


# 팩토리 메소드 패턴 장점 
- 변화가 생길때 바뀌는 코드를 분리하므로써 관심사를 분리시킬 수 있었고, 유지 보수 측면에서도 큰 장점이 있습니다. 

