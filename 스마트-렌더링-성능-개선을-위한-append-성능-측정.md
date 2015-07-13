## 테스트 목적

그리드는 내부적으로 **스마트 렌더링** 기능을 사용해서 스크롤의 변화에 따라 **화면에 보여지는 행(Row)만** 그려준다.
이는 데이터가 많아졌을때 느려지는 현상을 방지하기 위함이지만, 오히려 스크롤이 움직일때마다 렌더링을 다시하는 방식이 오히려 성능을 느리게 할 수가 있다. 이를 방지하기 위해 table의 tbody 태그 내부에 tr 태그를 추가/삭제 할 때 어떤 방식이 가장 빠른지를 테스트해서 렌더링 로직에 적용할 수 있도록 한다.

## 렌더링 방식

렌더링 방식은 크게 

- 1. jquery를 사용한 remove/append
- 2. innerHTML을 직접 변경

두가지로 나눌 수 있다. <br>
remove/append의 경우 tr요소 하나씩 append 하는 것이 아니라 전체 tr요소를 생성하는 HTML 문자열을 만들어 한번에 append 하는 방식을 사용한다. 그리고 innerHTML이 일반적으로는 remove/append 방식보다 빠르지만, 일부분만 다시 그리는 경우에는 전체를 다시 그리는 innerHTML보다 더 빠를 것이라는 가정 하에, remove/append 할 때에 변경되는 부분의 비율을 각각 20% / 40% / 60% / 80% 로 구분해서 각각의 테스트 결과를 비교했다. 

## IE7-9의 innerHTML 문제
IE7-9의 경우 tbody의 innerHTML이 **readonly** 속성이기 때문에 직접 변경할 수가 없다. 이를 해결하기 위해는 두가지의 방법이 있는데, 첫째로 table의 부모요소의 innerHTML값을 직접 변경하는 방법이다. 이를 위해서는 다음과 같이 table을 포함하는 HTML 문자열을 만들어 주어야 한다.

```javascript
parentDiv.innerHTML = '<table><tbody>' + trHTML + '</tbody></table>';
```
_(단순화했지만, 실제로는 table태그의 속성들과 tbody외의 자식 요소들까지 모두 포함하는 문자열이 필요하다)_

이 방법의 경우 속도는 빠르지만 다음과 같은 문제가 있다.
- table에 tbody 외의 자식 요소가 있는 경우(colgroup, thead...), 다른 자식 요소들도 다시 생성된다.
- table의 부모가 table외의 자식요소를 포함하는 경우, table만 포함하는 새로운 부모요소를 추가해 주어야 한다.
- table 요소가 다시 생성되기 때문에, 이벤트 핸들러나 table요소를 참조하는 변수들의 값을 다시 설정해주어야 한다.

이런 문제들을 조금 보완할 수 있는 방법으로는 임시로 div 요소를 만들어 위의 방법처럼 innerHTML을 이용해 table을 생성한 후, 실제 table의 tbody를 임시로 생성된 tbody 요소로 replace 해주는 방법이 있다.

```javascript
var tempDiv = document.createElement('div');
tempDiv.innerHTML = '<table><tbody>' + trHTML + '</tbody></table>';
tbody.parentNode.replaceChild(tempDiv.firstChild, tbody);
```
_(여기서도 단순화했지만, IE에서는 실제 table태그의 속성들과 colgroup 등의 자식요소들을 포함시켜 주어야 레이아웃이 틀어지지 않는다.)_

이 방법은 다른 요소들에 영향이 없이 tbody만 변경된다는 장점이 있지만, 직접 부모의 innerHTML을 변경하는 것보다는 상대적으로 느리다는 단점이 있다. 

## 측정 방식

열(td)의 개수가 10개, 행(tr)의 개수가 50개인 테이블을 생성한 후, 100번을 다시 그려 수행에 걸린 시간을 기록한다. (내부적으로 캐쉬를 통한 성능개선이 일어나는 것을 방지하기 위해 5000개의 행에 대한 HTML 문자열을 랜덤하게 미리 생성한 후, 순차적으로 50개씩 사용한다.) <br />
각각의 케이스별로 10번씩 수행한 후, 평균값을 계산한다.

테스트 케이스의 목록은 다음과 같다.

- **remove/append (20%)** - 전체 tr의 20%만 삭제/추가
- **remove/append (40%)** - 전체 tr의 40%만 삭제/추가
- **remove/append (60%)** - 전체 tr의 60%만 삭제/추가
- **remove/append (80%)** - 전체 tr의 80%만 삭제/추가
- **empty/append** - 전체 tr을 삭제/추가
- **innerHTML** - tbody의 innerHTML을 직접 변경 _(IE7-9는 사용불가)_
- **innerHTML (wrapper)** - table 부모의 innerHTML을 직접 변경
- **innerHTML (replace)** - 임시 요소의 innerHTML을 설정한 후 tbody replace

테스트 브라우저/OS의 목록과 테스트 환경은 다음과 같다.
- HP Compaq Elite 8300 Convertible Minitower (VM)
  - IE 7 - Windows XP
  - IE 8 - Windows XP
  - IE 9 - Windows 7
  - IE 10 - Windows 7
  - IE 11 - Windows 7
  - Chrome 43 - Windows 7 
- MacBook Pro Retina
  - Safari 8
  - Chrome 43

_(Mac과 Windows(VM)의 시스템 환경이 다르므로 환경에 따른 성능차이는 고려대상이 아님)_


## 1차 측정 결과
![tr appending-textcell](https://cloud.githubusercontent.com/assets/12269489/8642300/e344dc34-295c-11e5-8823-5349db90eb8b.png)

- IE의 경우 거의 대부분 innerHTML(wrapper 방식 포함)이 가장 빠름
- 단, IE9는 20%만 remove/append 할 경우 innerHTML 보다 2배가량 빠름
- OSX 환경(safari & chrome)에서는 20%만 remove/append 할 경우 innerHTML 보다 조금 더 빠름

결과에 따르면, 거의 대부분의 경우 innerHTML이 빠르며 IE9를 제외하면 remove/append를 통한 성능개선이 아주 조금이거나 없어보인다.<br>
그리고, IE7-9의 innerHTML 우회 방식에 따른 성능차이는 wrapper를 사용한 방법이 replace 방식에 비해 2배가량 빠른 것으로 나타났다.

## 2차 측정 결과
1차 측정 결과가 예상했던 결과와 약간 상이하게 나온 관계로, 테이블(td)의 내용을 일반 텍스트가 아닌 input 요소로 변경하고 다시 테스트를 해 보았다. 

![tr-appending-inputcell](https://cloud.githubusercontent.com/assets/12269489/8643734/a565d3d0-2972-11e5-9340-30c8c883d0f6.png)

- IE7,8에서 20% remove/append가 innerHTML에 비해 약간 더 빠름
- IE9 이상에서는 innerHTML의 성능이 remove/append 40%와 60%의 사이
- OSX 환경(safari & chrome)에서는 innerHTML의 성능이 remove/append 60%와 80%의 사이

1차 측정과 비교해 보면, remove/append의 성능이 innerHTML에 비해 상대적으로 높아졌다. table의 셀 내용이 복잡해질수록 전체를 다시 그리는 작업이 더 느려지기 때문이라 판단된다.<br />
IE7-9의 innerHTML 우회 방식에 따른 성능차이는 1차와 동일했다.

## 결론

1. IE7-9의 경우 innerHTML을 바로 사용할 수 없어서 우회하는 방법을 사용해야 하는데, 테스트 결과 **table 상위요소의 innerHTML을 직접 변경하는 방식이 다른 방식에 비해 현저하게 빠름**을 알 수 있다. 이 방법을 사용할 경우 코드의 많은 부분이 추가/수정되어야 하지만_(이벤트 위임처리 변경, DOM요소 참조 갱신, 부모 View 객체에 영향 등)_, 그 부분을 감안하더라도 성능을 위해 **수정할 가치가 있다고 판단**된다.

2. 테이블의 Cell 내용에 따라 (일반 텍스트 or Input 요소) 결과가 다르기 때문에, (주로 어떤 타입의 셀을 얼마나 사용하는지) **사용 실태를 알아보고 적절한 비율을 찾을 필요**가 있어 보인다. 만약 일반 텍스트로 된 셀을 주로 사용한다면 굳이 remove/append 처리를 하지 않고 innerHTML을 통해서만 렌더링하도록 하고, input 요소로 된 셀을 많이 사용한다면 특정 비율 (40%정도) 이상의 변경이 있을 때에만 innerHTML을 사용하는 식으로 조정하도록 한다.

3. (추가) 만약 input 요소의 사용이 많고, 이 부분이 성능에 차지하는 비율이 크다고 판명된다면 Input 태그를 처음부터 렌더링하지 않고, Focus 되었을 때만 그려주는 방식으로 변경해서 성능을 개선할 수 있을 것 같다.

