Total Function ; 
모든 가능한 input values ( input universe ) 에 대해 정의되는 함수

Partial Function ; 
어떤 input valus 에 대해 정의되지 않는 함수 ( divied by zero ) 

Side Effect   ; 

Pure Function ; Side effect 가 없는 함수 + dEtecministic + total 

Immutability ; mutating variable 을 다루지않음 

Referential Transparency; function 을 정의로 대체할 수 있다
그러니까 add(2,3) 을 그냥 5로 치환해도 아무 문제가 없음. 왜냐하면 Side effect 가 없는 pure function 이기 때문에 언제 2,3 을 넣는 항상 5를 내놓기 때문. 
이러한 성질을 Referential Transparency 라고 함. 
이런 성질을 이용해서 두 function 을 결합할 수 있다 이런 composition 을 통해서 
.then 구문을 통해서 기존의 function 들로 새로운 function 들을 계속해서 composition 할수있다 


Function Currying; 
multi parameter function 을 unary parameter function 으로 표현하는 방식
예를 들면, return a+b+c+d 의 함수는
fun(a) 가 closure 를 리턴하면 된다. 그 closure f2 는 f2(b) 를 하고 다시 또 closure 를 리턴함. 이런형태로
각 closure 는 unary argument 를 캡쳐해있기 때문에 
fun(a)(b)(c)(d) 를 하면 a+b+c+d 가 나오게 됨. 이런 형태로 표현하는 것을 function currying 이라 함. 

Option;
type 은 set of values 임. 근데 partial function , 예를 들면 divide by zero 의 경우 null 을 리턴하는 식으로 total function 으로 만들었다 치자. 
그러면 기존에 set of values 에 더해 null 을 포함해야한다. 이런 형태로 새로운 타입을 만들 수 있는데 이것이 합타입으로 타입을 만드는 방식
Option(T) = Some(T) | None