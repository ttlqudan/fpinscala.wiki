모노이드 유용함: 1. 여러조각으로 나눌 수 있어서 병렬계산 쉽게 2. 간단한 계산을 조립해서 복잡한 계산 만들기 유용

모노이드 = 결합법칙 + 항등법칙 (op + zero)

trait Monoid[A] {  
    def op (a1:A, a2:A) : A  
    def zero: A  
}  