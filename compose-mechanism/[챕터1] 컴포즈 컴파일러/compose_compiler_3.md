## 안정성 추론: 컴파일러가 매개변수를 분류하는 방법

- 어떤 컴포저블이 예상과 다르게 리컴포지션되는 모습을 발견했다면, 가장 먼저 확인할 부분은 그 매개변수가 stable한지 여부이다.

```kotlin
@Immutable
data class StableHolder<T>(val value: T)
```

- @Immutable 어노테이션은 T가 무엇이든 상관없이 안정적인 타입으로 다루라고 컴파일러에게 알려준다.
    - 작성자가 이 값은 절대 변경되지 않을 것이라고 보증하는 것이다.
    - 컴파일러는 이 보증을 신뢰하고 더 이상 내부 필드를 따져 보지 않으므로, T의 실제 타입에 따라 분석이 흔들릴 일이 없다.

```kotlin
@Stable
class BalloonState internal constructor(
	private val context: Context,
	internal val builder: Ballon.Builder,
	private val lifecycleOwner: LifecycleOnwer,
): BallonWindow { ... }
```

- @Stable 어노테이션은 “변경이 일어나더라도 스냅샷 상태를 거쳐 관찰할 수 있다” 를 뜻한다.
    - 값이 바뀌면 Compose가 알아차릴 수 있다.

```kotlin
var count = 0
count = 1 // 값이 바뀌지만 Compose 는 이 변경을 알수가 없다.

var count by mutableStateOf(0)
count = 1 // 하지만?? mutableStateOf 사용하면 변경을 알 수 있음 
```

## Stability sealed class

- 컴파일러는 안정성 분석 결과를 sealed class 계층으로 표현한다.

```kotlin
sealed class Stability {
	class Certain(val stable: Boolean): Stability()
	class Runtime(val declaration: IrClass): Stability()
	class Unknown(val declaration: IrClass): Stability()
	class Parameter(val parameter: IrTypeParameter): Stability()
	class Combined(val elements: List<Stability>): Stability()
}
```

- Certain(true) : 안정적임이 증명된 타입, 원시 타입, 문자열, 함수 타입, enum class가 해당, 컴팡일러가 완전한 확신을 가지고 판정을 내릴 수 있다.
- Certain(false): 불안정함이 증명된 타입, 위임되지 않은 var 프로퍼티를 가진 클래스, 필드가 있는 불안정한 타입이 속한다.
- Runtime: 안정성 판단을 그 클래스가 컴파일된 $stable 비트마스크 필드로 미룬다.
- Unknown: 컴파일러가 안정성을 어느 쪽으로도 증명할 수 없어, 해당 타입을 보수적으로 안정적이지 않다고 간주하는 경우 (Certain(false)와 똑같이 동작한다.)
- Paramter: 안정성이 타입 매개변수에 달려 있는 경우. 예를 들어 Pair<A,B> 는 A와 B가 모두 안정적일 때만 안정적이다.
- Combined: 안정성이 여러 요인의 조합으로 결정되는 경우. 필드가 세개인 data class의 경우 세 필드 타입의 안정성을 한데 합친 Combined 안정성으로 분류된다.

## 어떤 타입이 안정적인가

- 원시타입 : Int, Long, Float, Double, Boolean, Char, Byte, Short
- String
- 함수 타입 : 함수 객체는 불변 참조이므로 컴포저블 함수 타입과 비컴포저블 함수 타입 모두 안정적이다.
- enum class : enum 값은 싱글톤이므로 항상 Certain(true)다. 각 enum 상수마다 인스턴스가 정확히 하나만 존재한다.
- MutableState<T>와 State<T>: Compose의 스냅샷 시스템이 상태 객체의 변경을 별도로 추적하므로, T가 무엇이든 Certain(true)로 간주된다.
- 어노테이션이 붙은 클래스 : @Stable 이나 @Immutable이 붙은 클래스는 안정적이다.
- 모든 필드가 안정적이고 불변인 data class
- var 프로퍼티를 지닌 클래스 : var x : Int by mutableStateOf(0) → 읽기와 쓰기가 위임 객체를 거치므로 컴파일러가 이를 무시한다./
- final이 아닌 클래스 (open, abstract, sealed): 코틀린 2.4.0부터 모든 필드가 안정적인 val 이더라도 Unknown이다.