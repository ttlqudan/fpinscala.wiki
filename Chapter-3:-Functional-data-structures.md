함수적 자료구조

대수적 데이터타입: List, Tree, Point 등.. 스칼라의 대부분 자료 구조는 대수적 데이터 타입임.

(정의도 그렇고 사용 시 recursive 하게 처리할 수 있음)

abstract class / trait

공변 반공변 무공변 ?? +A .. 

동반객체: 자료형식과 같은 이름의 object  (흔히 자바의 static method)

=> 동반객체에 넣을 경우 object 에서 바로 함수 호출 가능 (객체의 메소드처럼 사용)

가변 인수 함수: * 같은것. Seq[A]

커링을 이용하여 두번째 매개변수의 형식 추론

List 의 apply 와 foldRight 에 Cons 와 함수가 동일함

=> List 는 뒤에서 부터 만들어져야 되기 때문에!

flatMap -> flatten + map

tailrec 의 go 함수를 이용할때, ListBuffer 사용

foldRight 의 foldList 를 이용해 구현한 버전은 간단히 reverse 로 구현하면 쉽다.

순서를 유지하려면 foldRight 로 하고, 역순으로 괜찮으면 foldLeft

