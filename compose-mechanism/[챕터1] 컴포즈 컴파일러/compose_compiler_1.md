## @Composable: 어노테이션에서 코드 변환까지

- Composable은 함수의 타입 자체를 바꾼다.

```kotlin
@Composable
fun Balloon(
	builder: Ballon.Builder,
	balloonContent: (@Composable () -> Unit)? = null,
	content: @Composable (BalloonWindow) -> Unit,
)
```

- content 의 타입은 @Composable (BalloonWindow) → Unit 이다.
    - 이 자리에는 일반 람다를 넘길 수 없다.
    - 즉, 컴파일러는 일반 람다와 @Composable 람다를 서로 다른 타입으로 간주한다.

- @Composable 호출은 그것을 감싸는 람다가 컴포저블이기만 하면 어디서든 허용된다.
    - 따라서 forEach, map, filter, repeat를 비롯한 대부분 표준 라이브러리 컬렉션 연산자는 문제없이 동작한다.
    - 모두 인라인 함수이고, 람다 본문이 컴포저블 호출 지점에 그대로 삽입되기 때문이다.

```kotlin
@Composable
fun ItemList(items: List<Item>){
	items.forEach { item ->
		ItemRow(item)
	}
}
```

- 컴포저블 람다를 인라인이 아닌 함수 매개변수로 넘기는 상황에는 컴파일이 되지 않는다.
    - () → Unit 에는 그 람다를 받을 Composer가 존재하지 않기 때문이다.

```kotlin
@Composable
fun ItemList(items: List<Item>) {
	val render: () -> Unit = { ItemRow(items[0]) } // 에러 발생
	Button(onClick = { ItemRow(items[0]) }) { Text("Add") } // onClick 에서 에러 발생
}
```

## suspend vs @Composable: 동전의 양면

- suspend
    - suspend () → Unit 이 컴파일 되면? (Continuation<Unit>) → Any? 가 된다.
    - Continuation : 코루틴의 실행 상태와 재개를 위한 콜백을 담고 다닌다.
    - Any? 인 이유는? : 호출 결과가 두 가지일 가능성이 있기 때문이다.
        - suspend 함수가 바로 끝나면 Unit 반환
        - **실행이 중단되면** `COROUTINE_SUSPENDED`라는 특수 값을 반환.
    - 또 다른 suspend 함수나 코루틴 빌더(launch, async, runBlocking)에서만 호출할 수 있다.
- @Composable
    - @Composable () → Unit 이 컴파일 되면? (Composer?, Int) → Unit 이 된다.
    - Composer: 컴포지션의 슬롯 테이블 상태를 담는다.
        - 슬롯 테이블이란? : Compose가 UI를 구성하면서 나중에 다시 쓸 정보를 기록해 두는 내부 자료구조, 예를 들어 remember 가 있다.
    - Int: $changed 비트마스크
    - 또 다른 @Composable 함수나 컴포지션 진입점(setContent, Composition.setContent)에서만 호출할 수 있다.
- suspend, @Compsable의 호출에 대한 제약이 같은 이유인 이유는, 숨겨진 컨텍스트 매개변수가 호출을 감싸는 스코프 안에 반드시 마련되어 있어야 하기 때문이다.

### @Composable이 타입 시스템을 바꾸는 방식

```kotlin
@Composable
fun Greeting(name: String){
	Text("Hello, $name")
}
```

- @Composable 어노테이션은 Greeting을 똑같은 시그니처를 가진 일반 함수와는 다른 종류의 함수로 만든다.
- Compose 컴파일러 플러그인은 Kotling 타입 시스템을 수정해 @Composable을 타입 한정자로 취급한다.
    - 컴포저블이 아닌 함수에서는 Greeting 을 호출할 수 없다.
    - 타입이 호환되지 않으므로 컴포저블이 아닌 함수가 와야할 자리에 ::Greeting을 넘길 수 없다.
    - ::Greeting 같은 함수 참조는 타입 추론을 거치는 동안에도 자신이 컴포저블이라는 상태를 그대로 지니고 다닌다.
    - 오버로드 해석은 함수 타입을 맞춰볼 때 컴포저블 어노테이션을 고려한다. 따라서 컴포저블 오버로드와 비컴포저블 오버로드는 서로 별개이다.
- 위 Greeting 함수가 변환을 거치면 `fun Greeting(name: String, $composer: Composer?, $changed: Int)`  가 된다.
- $composer 매개 변수가 호출을 감싸는 스코프 안에 반드시 마련되어 있어야 하기 때문에 타입 시스템은 컴포저블이 아닌 문맥에서 호출되는 일이 없도록 보장한다.

!image.png

- 컴파일러는 $composer, $changed 매개변수를 주입한다.
- 본문을 startRestartGroup, endRestartGroup으로 감싼다.
- 매개변수 비교에 기반한 건너뛰기 로직을 추가하고 런타임이 recomposition 동안 함수를 다시 호출할 수 있도록 updateScope 람다를 등록한다.
- 이 모든 단계는 컴파일러가 자동으로 처리해주므로 개발자가 할 것은 없다.

- 모든 컴포저블 호출이 컴포저블 문맥 안에서 일어난다는 타입 시스템의 보장 덕분에, $composer 매개변수는 항상 호출을 감싸는 스코프 안에 마련되어 있다.
    - 유일한 예외 : 컴포지션 진입점
        - setContent {}, composeView.setContent {}, Composition(applier, parent).setContent{}
        - 얘네는 비컴포저블 코드와 컴포저블 코드를 이어주는 다리 역할을 한다.
        - 이 지점부터 안쪽으로 모든 컴포저블 호출이 매개변수 주입 사슬을 따라 $composer를 전달받는다.

## @Composable 어노테이션 선언

```kotlin
@MustBeDocumented
@Retention(AnnotationRetention.BINARY)
@Target(
	AnnotationTarget.FUNCTION,
	AnnotationTarget.TYPE,
	AnnotationTarget.TYPE_PARAMETER,
	AnnotationTarget.PROPERTY_GETTER,
)
annotation class Composable
```

- @Composable이 타입 시스템 수준에서 작동하므로 타깃에는 FUNCTION 이외에도 TYPE, TYPE_PARAMETER가 들어있다.
- 또한 PROPERTY_GETTER가 포함되어 있어 접근할 때마다 컴포지션에서 값을 읽어 오는 프로퍼티를 작성할 수 있다 .
    - 예 ) `val appColors: AppColors @Composable get() = LocalAppColors.current`

## 컴파일러가 강제하는 제약들

- @Composable과 suspend는 상호 배타적이다.
    - 한 함수가 컴포저블이면서 suspend 함수일 수는 없다. 컴파일러가 이를 발견하면 `COMPOSABLE_SUSPEND_FUN`  을 보고한다.
    - suspend와 @Composable 은 컨텍스트 매개변수를 주입하는 방식으로 함수 시그니처를 변환한다. 하지만 두 런타임 모델은 서로 호환되지 않는다.
    - suspend 함수는 코루틴 디스패처에 제어권을 넘기지만, 컴포저블 함수는 슬롯 테이블에 노드를 방출한다.
- @Composable fun main()은 금지되어 있다.
    - 프로그램이 시작되는 시점에는 컴포지션 컨텍스트가 존재하지 않기 때문에 Kotlin 진입점은 컴포저블이 될 수 없다.
- 컴포저블 프로퍼티는 var가 아니라 val이어야 한다.
    - 컴포저블 프로퍼티 게터는 접근할 때마다 컴포지션에서 값을 읽어온다.
    - 만약 var 라면 setter가 컴포지션에 값을 써야하는데, 프로퍼티 세터가 컴포지션에 참여할 수 있는 메커니즘은 없다.
- expect와 actual 선언은 컴포저빌리티가 서로 일치해야 한다.
    - expect 함수가 @Composable 이라면 그것의 actual 짝도 반드시 @Composable이어야 하며 반대도 마찬가지다.
    - 컴파일러가 컴포저블 시그니처를 일반 시그니처와는 다르게 변환하기 때문이다.
- 컴포저블 호출은 try 블록 안에서는 금지되지만, catch와 finally 안에서는 허용된다.
    - try 블록 안의 컴포저블 호출이 슬롯 테이블에 그룹을 방출하기 때문이다.
        - try 안에서 컴포저블을 호출하고 실행 중 예외가 나면 catch로 이동한다. 그 상태에서 catch에서 다른 UI를 그리기 시작하면 Compose의 그룹 기록이 어긋날 수 있다.
    - catch 블록에서 허용되는 이유는 try 블록이 끝난 뒤에 실행되기 때문이다. finally도 마찬가지이다.