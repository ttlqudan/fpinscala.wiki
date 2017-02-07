예외는 왜 참조 투명성을 해칠까?
* 문맥에 의존하지 않아야하지만, 의존적임
* 형식에 안전하지 않다
> 그렇기 때문에, 오류의 처리와 전파에 관한 공통 패턴을 고차함수를 이용해 캡슐화

부분함수? 일부 입력에 대해 정의하지 않은 함수

대안?  
1. 가짜 값 => 전파/진짜인지 점검/고차함수 전달못함/경계값 유무  
2.처리할 수 없을 때의 기본값을 호출할때 넘기기 => 호출자가 기본값을 알아야함 / 큰 계산일 경우?  

Option vs Either  
Option 그냥 실패가 발생  
Either 실패의 원인을 추적하고 싶은 경우, 두 경우 모두 값을 가짐, 둘 중하나의 값을 대표함. 두 형식의 분리합집합

map vs flatmap ??  
flat 한다는 것은 .. list<list<K>> 에서 List<K> 만든것 처럼 Option<Option<k>> 를 Option<K> 로 하나 벗겨내는것  
flatmap은 한단계라도 취소 시 모든 과정이 취소  
map 이나 flatmap 은 값을 감싸고 있는데, 그 감싼 타입을 A -> B 로 전환하는 것

flatmap flatmap flatmap... map -> flatmap 은 some도 none 이 될수도 있으니까.. 맨 처음 수가 성공해도 뒤에서 실패 시 none  
그래서 마지막에만 map 을 사용함



parameter 에 => 를 넣음으로써 사용할때까지 평가하지 않는다.  
예:) orElse 나 getOrElse 에서 None 일때만.. 실제 사용할때만 사용하도록..

type parameter: 자바의 generic 같음. 

