### Features

#### 그리드데이터를 출력

![screen shot 2015-05-27 at 5 54 13 pm](https://cloud.githubusercontent.com/assets/11814228/7832386/9f510e22-0499-11e5-91ff-c0872071b18e.png)

배열형태로 저장된 데이터를 그리드 형태로 출력할 수 있다.

#### 데이터 편집 가능

더블클릭을 통해 데이터를 편집모드로 변경하여, 수정이 가능하다.

![screen shot 2015-05-27 at 5 56 47 pm](https://cloud.githubusercontent.com/assets/11814228/7832409/dce6d230-0499-11e5-8189-db44007dc390.png)

#### 엑셀로 복사, 엑셀에서의 복사

그리드는 ctrl + c, ctrl + v를 통한 복사와 붙여넣기가 가능하다.<br>
그리드에서 ctrl + c를 사용할때 선택되어 있는 셀이 일반 텍스트 타입이 아닌경우, 해당 value값을 복사하여 넘겨준다.

![screen shot 2015-05-27 at 5 32 49 pm](https://cloud.githubusercontent.com/assets/11814228/7831981/7dcd01be-0496-11e5-97f9-40f1fb1501cf.png)

위와같이 선택한후 복사하게 되면, 클립보드에 저장되는 데이터는 다음과 같다.
```
모바일상품권	2011년 02월 13일	배송준비중
상품권	2011년 02월 13일	배송완료
상품권	2010년 01월 10일	배송중
```

엑셀에 붙여넣기 할 경우, 문제 없이 붙여넣기가 가능하다.<br>
마찬가지로 엑셀에서 복사해온 데이터는 데이터 셀에 적합한 데이터로 파싱되어 붙여넣어진다.

### 그리드 리사이징 및 컬럼 리사이징

그리드를 감싸고 있는 창의 크기가 변하면, 그리드의 크기도 자동으로 리사이징 된다.

![screen shot 2015-05-27 at 5 58 46 pm](https://cloud.githubusercontent.com/assets/11814228/7832434/2187ec12-049a-11e5-963c-b142cad80236.png)

![screen shot 2015-05-27 at 5 58 33 pm](https://cloud.githubusercontent.com/assets/11814228/7832435/22b35fb8-049a-11e5-9f6a-ed18b36718c3.png)

각 컬럼의 너비도 조절이 가능하다.

![screen shot 2015-05-27 at 6 03 33 pm](https://cloud.githubusercontent.com/assets/11814228/7832532/caa45a42-049a-11e5-808f-8dd8ea631533.png)

![screen shot 2015-05-27 at 6 04 49 pm](https://cloud.githubusercontent.com/assets/11814228/7832549/e66174a4-049a-11e5-89a3-bbe1d39fbd84.png)

### 셀 비활성화

셀을 비활성화 할수 있으며, 비활성화 된 셀은 선택이 불가능 하다.

![screen shot 2015-05-27 at 6 01 23 pm](https://cloud.githubusercontent.com/assets/11814228/7832497/88813a86-049a-11e5-86dc-b513b5ffd4d8.png)

![screen shot 2015-05-27 at 6 01 31 pm](https://cloud.githubusercontent.com/assets/11814228/7832498/8b5d0f6e-049a-11e5-98a6-48028faaeb70.png)

### 키보드를 사용한 조작

shift + 방향키 / end / home 을 사용한 기본적인 selection 기능이 지원된다.
shift가 없는 방향키로도 셀을 선택하는 것이 가능하며, 이때 비활성화 된 셀들은 선택되지 않는다.


