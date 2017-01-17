꼬리재귀: 값을 그대로 돌려줘야 함. (@annotation.tailrec)

고차함수 (HOF, high order function): 다른 함수를 인자로 받는 함수, 계산 결과로 다른 함수를 돌려줄 수 있음

일급함수 (first-class)

일급객체 :https://ko.wikipedia.org/wiki/%EC%9D%BC%EA%B8%89_%EA%B0%9D%EC%B2%B4

부분함수 : 정의역에 모든 값이 아닌 부분만 적용되는 함수 (그 타입이 취할 수 있는 모든 값 중 일부만 정의한 함수)

부분적용함수 : 커링처럼 함수 일부값만 적용~

object : singletone

메서드에서 등호 왼쪽을 좌변 (서명,signature) , 오른쪽을 우변 (정의,definition)

부수효과가 나오는 함수: 절차(procecure) 또는 불순함수(impure function)

REPL(read-evaluate-print loop)

스칼라의 모든값은 객체 (java와 달리 primitive가 아닌 Int 객체)

연산자는 모두 메서드 (예: 2 + 1 은 2.+(1) 과 같다.)



def vs val : http://stackoverflow.com/questions/18887264/what-is-the-difference-between-def-and-val-to-define-a-function