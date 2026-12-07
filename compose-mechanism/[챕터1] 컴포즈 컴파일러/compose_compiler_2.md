## 컴포저블 호출 검사: 타입 시스템의 강제

- Compose에서 가장 눈에 잘 띄는 규칙은 @Composable 함수가 오직 다른 @Composable 함수에서만 호출될 수 있다는 것

## 컴포저블 타입 추론: 람다가 컴포저블이 되는 과정

- 컴포저블 매개변수를 기대하는 함수에 람다를 넘길 때, 람다 자체에 @Composable을 적을 필요는 없다.
    - 컴파일러가 알아서 추론해준다.

```kotlin
@Composable
fun MyScreen(content: @Composable () -> Unit) { content() }

MyScreen { Text("Hello") }
```

## K2의 접근법: 일급 타입 종류로서의 Composable

- K2는 타입 해석을 가로채 함수 타입에 어노테이션을 덧대는 대신 ComposableFunction 이라는 전용 FunctionTypeKind를 도입한다.
- @Composable () → Unit 은 ComposableFunction0<Unit> 이다.
- K1의 접근법은 타입 시스템을 바깥에서 덧대듯 고치며 컴포저빌리티를 전파하기 위해 인터셉터와 바인딩 컨텍스트 슬롯에 의존한다.
- K2의 접근법은 이를 타입 시스템 인프라에 직접 녹여 넣어 컴포저블 함수를 일급 개념으로 만든다.