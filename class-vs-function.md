## 배경
처음 과제를 접했을 때, 걱정했던 부분은 class였습니다. 과제 초기 상태를 보면 클래스로 구현되어 있음을 알 수 있습니다. 

```js
class App {
  async run() {}
}

export default App;
```

지금까지 프로젝트를 하면서 class로 코드를 작성한 적이 없었습니다. 그래서 어떻게 class 기반으로 구현할지 고민이 있었습니다. 다행히 [@woowacourse/mission-utils의 Console을 분석](https://github.com/anonymousRecords/javascript-calculator-7/wiki/@woowacourse-mission%E2%80%90utils%EC%9D%98-Console-%ED%86%BA%EC%95%84%EB%B3%B4%EA%B8%B0)하면서 어떤 구조로 이루어진지 파악할 수 있었습니다.

그럼에도 의문이 남은 점은, **왜 과제를 class로 출제했는지** 그리고 제가 주로 사용하는 **function과의 차이점**이었습니다. 그래서 이번 글에서는 function과 class에 대해 알아보고 이 둘을 비교해보는 시간을 가져보려고 합니다.

## function
제가 함수형을 좋아하는 이유는 **직관적**이기 때문입니다. 이 생각이 100% 옳다고는 생각하지는 않지만, 모든 일을 완벽하게 파악하는 것은 쉬운 일이 아니라고 생각합니다. 완벽과 효율의 타협점이 필요하다고 생각하고 이런 상황을 대변하는 것이 바로 function의 직관적인 코드라고 생각합니다.

사각형의 넓이를 구하는 코드를 function을 사용하여 구현해보면 아래와 같습니다.
```js
function calculateArea(width, height) { 
	return width * height; 
} 
const area = calculateArea(5, 3); 
console.log(area); // 15
```

calculateArea라는 함수를 만들어, 함수의 용도를 직관적으로 표시하고 재사용성과 모듈화를 가능하게 합니다.

## class
반면에 class는 어떨까요? 클래스는 **객체를 생성하기 위한 템플릿 역할**을 한다고 볼 수 있습니다. 클래스는 객체 지향 프로그래밍(OOP)의 핵심 개념 중 하나로, 데이터와 그 데이터를 조작하는 메서드를 하나의 단위로 묶어 줍니다.

이번에 사각형의 넓이를 구하는 코드를 class 사용하여 구현해보았습니다.

```js
class Rectangle {
  constructor(width, height) {
    this.width = width;
    this.height = height;
  }

  calculateArea() {
    return this.width * this.height;
  }
}

const rect = new Rectangle(5, 3);
console.log(rect.calculateArea()); // 15
```

function을 사용했을 때와 달리, `new Rectangle()`을 통해 새로운 객체를 생성한 후, `rect.caculateArea()`로 메서드에 접근하여 사용하는 것을 알 수 있습니다.

## class vs function
솔직히 아직은 function 코드가 더 익숙하고 눈에 익습니다. 
하지만 클래스에 대해 알아보면서 느낀 점은 구조화에 강하다는 점입니다. 그런데 아직 와닿지는 않습니다. 

이번 시간에는 class와 function에 대해 간단하게 비교해보는 시간을 가졌다면, 앞으로는 아직 답을 찾지 못 한 왜 class를 사용하는지에 대해 계속 고민해 볼 계획입니다.