엄격성 (non-strictness.. laziness): 이를 통해 효율성과 모듈성  
  : 하나이상의 인수들을 평가하지 않을 수 있다는 뜻


thunk : 표현식의 평가되지 않는 형태 '=>' 로 표시함. 단, lazy 키워드 사용 시, 처음 참조될 때 한번만 평가 함.(캐싱)

비엄격성 함수의 인수는 call by value 가 아니라 call by name 로 전달됨.