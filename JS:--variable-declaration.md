##  let, const 그리고 var

* ES6 뒤로 공식적으로 javascript에서 사용되는 변수는 let과 const.

* const는 생긴대로 상수 선언 시 사용합니다.

`const a = 9;`

* let은 그밖에 변수를 선언할 때 사용합니다.

`let a = 9;`

* 하지만 제가 처음 js 개발을 시작했을 때 웹을 검색하다보면 변수 선언에 var를 사용하는 경우를 많이 볼 수 있었습니다. 이는 web에는 ES5 시절 작성된 예제들이 아직 많이 존재하기 때문이죠.

* 문제 없이 작성된다면 ES5는 browser들에서 문제 없이 동작하고, 사실 ES6로 작성된 코드들은 호환성 등 issue 때문에 ES5로 transpile 되어 배포됩니다.(이는 추후 기회가 되면 다루겠습니다.)

## ES6?

* Javascript가 '95년에 만들어지고, 그 근간이되는 표준이 '97년에 만들어졌습니다. 그 표준이 ECMAScript입니다(줄여서 ES).

* 현재 10번째 버전까지 만들어졌으나, 브라우저에서 널리 지원되는 최신 버전이 2015년 만들어진 6버전.

* 합치면 ES6.

* ES6를 통해 추가/변화된 기능이 많은데, 대표적인 것들은 class, arrow function 그리고 변수 선언.

## var

* ES5까지 변수 선언은 var를 통해 이루어져 왔습니다.

`var a = 9;`

* 그리고 일반적으로 쓰는 데에는 문제가 없어 보입니다

* (예제1)

* 하지만 var에는 한 가지 크리티컬한 문제가 있으니..

## var의 scope의 상태가...?!

* var은 block 단위가 아니라 function, module, namespace 단위로 scope을 책정합니다.

* (예제2)

* 이로 인해 위와 같이 단순히 이상해 보이는 것 뿐 아니라, 함수에 값을 넘길 때의 변수의 capturing 또한 직관적이지 않게 됩니다

* (예제3)

* 이는 프로그래머가 의도치 않게 오동작하는 코드를 작성하게 되는 빌미를 제공한다는 점에서 문제가 제기되어 왔습니다.

* let의 scope은 다른 언어들에서와 마찬가지로 block 단위의 scope을 사용합니다. 따라서 let을 사용하면 var에서 생겼던 문제들이 깔끔히 사라집니다

* (예제4,5)

## Destructing

* 추가적으로 ES6의 변수에 관한 내용 중 눈여겨 볼 것으로 destructing과 spread가 있습니다.

* Destructing은 말 그대로 변수에 값을 assign할 때 구조를 destruct 할 수 있는 개념입니다. Array, Object, Tuple에서 모두 사용 가능합니다.

* (예제6,7)

## Spread syntax

* Destructing과 대비되는 문법으로, 말 그대로 내용물을 전개하는 구문입니다. Array, Object, Tuple에서 무도 사용가능합니다.

* (예제8)