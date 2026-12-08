## 강한 건너뛰기 모드 (Strong Skipping Mode)

- Strong SKipping Mode 는 Kotlin 2.0.20 부터 기본값, Compiler 1.5.4부터 Opt in 플래그로 사용 가능
- 강한 건너뛰기 모드에서는 불안정한 매개변수도 구조적 동등성(equals()) 대신 참조 동등성(===)을 사용해 건너뛰기 검사에 참여한다.

```kotlin
@Composable
fun ItemList(items: List<Item>) {
	for (item in items) { ItemRow(item) }
}
```

- 강한 건너뛰기가 없으면 List<Item>은 불안정하므로 함수의 건너뛰기 검사가 비활성화 된다.
- 강한 건너뛰기가 있으면 컴파일러는 참조 동등성 검사를 생성하고, 같은 List 인스턴스가 전달되면 건너뛴다.
- 트레이드 오프
    - 참조 동등성은 빠르지만 새 객체가 옛 객체와 내용이 같은 경우를 놓친다.
    - 또한 참조를 바꾸지 않은 채 객체를 제자리에서 변경하면 ===가 true를 반환하므로, 내용이 달라졌는데도 컴포저블이 건너뛰는 버그를 만들 수 있다.

## 실전에서: 흔한 안정성 문제 해결하기

- 가장 자주 접하는 안정성 문제는 컴포저블에 List<User>를 넘기는 경우
- Kotlin 에서 List 는 인터페이스고 MutableList가 이를 구현하므로 컴파일러는 그 리스트가 리컴포지션 사이에 변경되지 않음을 증명할 수 없다.
- ImmutableList 나 PersistentList를 사용하여 해결할 수 있다.
    - 컬렉션 타입을 바꿀 수 없는 경우 @Immutable을 붙여 컴파일러에 안정성을 단언하면 된다.

## 람다 메모이제이션 : 불필요한 리컴포지션 방지

```kotlin
@Composable
fun Balloon(
	onBalloonWindowInitialized: (BalloonWindow) -> Unit = {},
	balloonContent: (@Composable () -> Unit)? = null,
	content: @Composable (BalloonWindow) -> Unit,
)
```

- 부모가 리컴포지션 될때마다 이 람다들은 새로운 객체로 다시 생성된다.
- 별다른 개입이 없다면 자식 컴포저블은 매번 새로운 매개변수를 전달받은 것으로 인식해 한번도 건너뛰지 못한다.
- 람다는 불필요한 리컴포지션을 일으키는 가장 흔한 원인 중 하나이다.
- 람다 메모이제이션은 이 문제를 막는 컴파일러 패스이다.

## 컴포저블 람다 래핑

- 컴파일러는 컴포저블 람다를 만나면 이를 ComposableLambdaImpl로 감싼다.
- 처리경로는 두가지로, 람다가 자신을 둘러싼 스코프에서 무엇을 캡처하는지에 따라 결정된다.
    - 캡처가 없는 경우 : 람다는 합성(synthetic) 클래스인ComposableSingletons$<File> 안 으로 끌어올려져(hoisting) 정적 프로퍼티가 됩니다.
    - 캡처가 있는 경우 : 람다는 호출 지점에 그대로 남아