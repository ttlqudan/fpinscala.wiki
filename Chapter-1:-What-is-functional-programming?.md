함수형 프로그래밍 (functional programming) : 순수함수로만, side effect 없는 함수로만 구축하는 것.
-> 변수 수정, 입출력, 예외 던지기 등 불가
=> 모듈성 증가, 테스트, 재사용성, 병렬화, 일반화, 분석성, 버그 적음


##FP 이점
부수 효과 있는 프로그램 :  

+ version1

 def buyCoffee( cc : CreditCard ) : Coffee = {  
   val cup = new Coffee()  
   cc.charge(cup.price)  
   cup  
 }  
-> creditcard와 직접 연결해서 확인? 

+ version2
    
 def buyCoffee( cc : CreditCard, p : Payments ) : Coffee = {  
   val cup = new Coffee()  
   p.charge(cc, cup.price)  
   cup  
 }  
-> p에서 하는 일만 따로 mock으로 한다면 그나마 나아짐 (하지만 여러 커피를 주문한다면 재사용도 사라지고, 청구도 여러번 됨)

+ version 3 (부수효과 제거)

그렇다면 어떻게 해야할까? 한 함수에는 하나의 일만 처리하도록.. 

 def buyCoffee( cc : CreditCard) : (Coffee, Charge) = {  
   val cup = new Coffee()  
   (cup, Charge(cc, cup.price))  
 }  

busCoffe에서는 신용카드를 받고 커피만 만들고 청구를 돌려준다. (청구는 여러건을 모아서 한번에 처리)
=> payment 에 대해 알 필요도 없음.

관찰되지 않도록? 코드의 구조를 짜기 (추후)

## 순수함수란 구체적으로 무엇?
항상 같은 값을 돌려줌 (2+3 = 5)

## 참조 투명성(reference transparency), 순수성, 치환 모형
함수가 '수행하는' 모든 것이 함수가 돌려주는 값으로 대표됨.

stringBuilder 의 append()의 경우, append 를 호출하는 객체를 변이 시킴.
<-> 반면 치환모델은 부수 효과가 국소적이라, 국소추론 (local reasoning )만으로 코드 이해가 가능.

순수함수는 하나의 '블랙박스' 
> 인풋 아웃풋이 어떻게 쓰일지는 생각 안함.
