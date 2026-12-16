## Configuration Deep Dive

- Codex CLI 의 유연성은 configuration 에서 나온다.
- config.toml 파일은 모델 선택, 샌드박싱, MCP 서버, 기능 플래그, 원격 측정 등 모든 것을 제어한다.

#### 설정 파일 위치 및 우선 순위

- Codex CLI는 특정 우선순위에 따라 구성을 불러온다.
- 설정 파일 위치 (우선 순위 높은 것부터 낮은 순)
    1. CLI 플래그 및 —config 재정의
        
        : 명령줄 인수가 항상 우선이다. 구성 파일을 수정하지 않고 일회성으로 재정의하려면 아래 구문 사용.
        
        ```kotlin
        codex --config (또는 -c) 'model_reasoning_effort="high"'
        ```
        
    2. 프로젝트 config (.codex/config.toml)
    3. 프로필 파일 (~/.codex/<name>.config.toml)
    4. 사용자 설정 (~/.codex/config.toml)
        1. 프로젝트와 관계없이 모든 세션에 적용되는 개인 기본 설정이다.
    5. 시스템 구성 (/etc/codex/config.toml)
        1. 기업 환경 배포 이외에는 거의 사용되지 않는다.
    6. 기본 설정 값
        1. 구성이 제공되지 않을 경우 하드코딩된 대체 값
- 사용자 콘피그는 기본 설정을 제공하고, 프로젝트 콘피그는 컨텍스트별 재정의를 추가한다.
- 프로필을 사용하면 이름이 지정된 설정 간에 전환할 수 있으며, CLI 플래그를 사용하면 실행할 때마다 설정을 변경할 수 있다.
- 프로젝트 설정은 여러 개 존재할 수 있다!
    - 프로젝트에는 반드시 하나의 config.toml 만 존재할 필요가 없다.
    - 하위 디렉터리에도 별도의 설정 파일을 둘 수 있다.
        - 이 경우, 현재 작업 디렉터리에 더 가까운 설정 파일을 우선한다.
- 기업 환경에는 requirements.toml 등을 통해 특정 설정을 강제할 수 있다.
    - 이 경우, 관리자가 막아놓은 특정 권한을 CLI 플래그로 요청하더라도 사용할 수 없다.

#### 핵심 설정: 모델, 샌드박스, 승인 정책

- 모델, 샌드박스, 승인 정책은 프롬프트를 실행하는 모델, 실행을 제한하는 조건 등을 결정한다.

**모델 선택**

- 어떤 모델이 처리할지 결정한다.

`model = "gpt-6.3-astra"`

**샌드박스 모드**

- Codex가 기술적으로 수행할 수 있는 작업을 제어한다.

```toml
sandbox_mode = "read-only" 
sandbox_mode = "workspace-write" 
sandbox_mode = "danger-full-access"
```

| 권한 | `read-only` | `workspace-write` | `danger-full-access` |
| --- | --- | --- | --- |
| 파일 읽기 | O | O | O |
| 작업 공간 내 파일 수정 | X | O | O |
| 작업 공간 외부 파일 수정 | X | 제한 | O |
| 네트워크 접근 | 제한 | 설정에 따라 | O |
| 샌드박스 제한 | 있음 | 있음 | 없음 |
- config.toml에 없는 경우도 있다. 이 경우 다른 설정 파일이나 Codex의 내장 기본값을 따르게 된다.
- Codex CLI에서 /status 를 입력해서 확인할 수 있다.


**승인 정책**

- Codex가 사용자에게 승인을 요청하기 위해 일시 중지하는 시점을 제어한다.
- 기본 설정은 on-request 이다.
- 이밖에도 untrusted, never, granular가 있다.

| 설정값 | 설명 |
| --- | --- |
| `on-request` | 필요한 경우 Codex가 사용자에게 승인을 요청 |
| `untrusted` | 신뢰된 명령어를 제외한 명령어 실행 시 승인 요청 |
| `never` | 사용자에게 승인을 요청하지 않음 |
| `granular` | 승인 요청 유형별로 허용 여부를 세부 설정 |

**추론 정도**


- 모델이 응답하기 전에 얼마나 많이 생각하는지를 제어한다.
- low / medium / high / ultra 가 있으며 높을수록 문제 해결 능력 향상, 하지만 시간과 토큰 사용량 증가한다.
- 복잡한 버그 디버깅, 아키텍처 설계에서 high / ultra 사용 권장.

#### 기능 플래그 및 실험적 기능

- Codex CLI는 기능 플래그를 사용해서 선택적, 실험적 기능을 제한하고 있다.
- [features] 에서 켜고 끄고 할 수 있다.


#### 다양한 워크플로우를 위한 프로필

- 프로필을 사용하면 이름이 지정된 레이어를 저장하고 CLI에서 전환할 수 있다.
- 요구사항이 서로 다른 여러 프로젝트를 진행할 때 유용하다.

**프로필 생성**
- ~/.codex/이름.config.toml 로 파일을 생성한다.

```kotlin
approval_policy = "untrusted"
model_reasoning_effort = "high"
```

- 자동화를 위한 ~/.codex/auto.config.toml 도 생성한다.

```kotlin
approval_policy = "never"
sandbox_mode = "workspace-write"
model = "gpt-5.6-luna"
model_reasoning_effort = "low"
```

**프로필 사용**
- CLI에서 원하는 프로필을 선택한다.

```kotlin
codex --profile strict
codex --profile auto 
```