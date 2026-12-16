## 캡처가 있는 컴포저블 람다

```kotlin
@Composable
fun Greeting(name: String) {
	Column {
		// 이 컴포저블 람다는 'name'을 캡처한다. 
		val content = @Composable { Text("Hello, $name") }
		Box { content() }
	}
}
```

- 컴파일러는 람다를 rememberComposableLambda로 감싼다.
    - name이 바뀌면 update가 새로운 name을 캡처한 새 람다를 끼워넣는다.
    - 그러나 remember 슬롯에 보관된 래퍼 객체는 변함없이 같은 인스턴스이다.
    - 따라서 Box는 동일한 람다 아이덴티티를 보게 되고 리컴포지션하지 않는다.
- 이처럼 아이덴티티(래퍼 객체)와 동작(block 필드)을 분리한 설계가 컴포저블 람다 메모이제이션의 핵심이다.
- 래퍼는 건너뛰기 검사에 필요한 안정적인 아이덴티티를 제공하고, 갱신 가능한 block은 매 호출마다 올바른 동작을 보장한다.
- 변하지 않아야 하는 것(아이덴티티)와 변해야 하는 것(동작)이 한 객체 안에서 깔끔하게 분리되어 있다.

## 컴포저블이 아닌 람다의 메모이제이션

- 컴포저블이 아닌 람다는 Compose 런타임이 추적하지 않는 평범한 함수 객체이다.
- 따라서 컴포저블 함수가 실행될 때마다 본문 속 람다 리터럴은 기본적으로 매번 새로운 함수 객체로 만들어진다.
- Strong Skipping Mode 에서 불안정한 캡처를 다룰 때는 메모이제이션이 equals()가 아니라 인스턴스 동등성 (===) 을 사용한다.

## IntrinsicRemember 최적화

- Compose의 remember 함수는 public inline fun remember로 선언되어 있다.
    - 따라서 호출 지점에 자기만의 restart 스코프나 그룹을 만들지 않고 인라인된 본문이 currentComposer.cache(…)를 호출한다.