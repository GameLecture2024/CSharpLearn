### 2-2. 클래스 설명

<!-- 종류: 클래스 / 추상 클래스 / 인터페이스 / 열거형. 상속·구현하면 "(부모 상속)"처럼 함께 씁니다. -->

| 클래스 | 종류 | 가진 것 (필드) | 하는 것 (메서드) | 이렇게 나눈 이유 |
| --- | --- | --- | --- | --- |
| `IUpdatable` | 인터페이스 | `IsActive` | `Update(deltaTime)` | 매 프레임 상태를 갱신해야 하는 동적 객체들의 공통 실행 계약을 정의하기 위해 분리함 |
| `ICollidable` | 인터페이스 | `Bounds` | `CheckAABB(other)` | 물리적 충돌 판정이 필요한 모든 게임 요소가 일관된 방식으로 AABB 충돌을 검사하도록 규약화함 |
| `ICoyoteJumpable` | 인터페이스 | `CoyoteDurationMs` (100ms), `CoyoteTimerMs` | `CanCoyoteJump()` | 지면을 벗어난 직후 100ms 동안 점프를 허용하는 코요테 타임 기능을 독립된 인터페이스로 추상화함 |
| `Vector2` | 구조체(클래스) | `X`, `Y` | `Add(v)` | 위치와 속도 좌표를 하나의 2차원 데이터 단위로 묶어 연산 가독성과 재사용성을 높이기 위함 |
| `GameObject` | 추상 클래스 (`ICollidable` 구현) | `Pos`, `Width`, `Height`, `Color` | `Draw(ctx, camX)`, `CheckAABB(other)` | 화면에 배치되는 모든 오브젝트의 공통 속성(위치, 크기, 렌더링, 충돌) 중복을 제거하기 위함 |
| `MovableEntity` | 추상 클래스 (`GameObject` 상속, `IUpdatable` 구현) | `Vel`, `Speed` | `Update(deltaTime)`, `Move()` | 고정된 오브젝트와 달리 속도를 가지고 프레임마다 좌표가 변하는 이동 객체들의 공통 로직을 묶기 위함 |
| `Player` | 클래스 (`MovableEntity` 상속, `ICoyoteJumpable` 구현) | `jumpForce`, `gravity`, `isGrounded`, `CoyoteDurationMs`, `CoyoteTimerMs` | `Jump()`, `CanCoyoteJump()`, `UpdateCoyoteTimer()`, `Update()`, `Draw()` | 사용자 입력, 중력 적용, 단일 점프 및 100ms 코요테 타임 판정 로직을 플레이어 전담 책임으로 캡슐화함 |
| `Enemy` | 클래스 (`MovableEntity` 상속) | `minX`, `maxX`, `Alive` | `Update(deltaTime)`, `Stomp()` | 지정된 구간 왕복 순찰 AI와 플레이어에게 밟혔을 때의 처치 상태 처리를 독립적으로 관리하기 위함 |
| `MovingPlatform` | 클래스 (`MovableEntity` 상속) | `minX`, `maxX` | `Update(deltaTime)`, `ReverseDirection()`, `CarryPlayer(p)` | 왕복 이동 경로 제어와 위에 올라탄 플레이어를 함께 이동시키는 특수 발판 로직을 분리하기 위함 |
| `Platform` | 클래스 (`GameObject` 상속) | `IsSolid` | `Draw(ctx, camX)` | 움직임 없이 플레이어와 적이 딛고 설 수 있는 정적 지형 지물의 역할을 단순하게 유지하기 위함 |
| `Trap` | 클래스 (`GameObject` 상속) | `Damage` | `Draw(ctx, camX)` | 접촉 시 플레이어에게 피해를 주는 위험 요소의 판정과 가시 형태 렌더링을 분리하기 위함 |
| `Item` | 클래스 (`GameObject` 상속) | `Points`, `Collected` | `Draw(ctx, camX)` | 획득 여부 상태와 점수 부여 책임을 지형·함정과 구분하여 관리하기 위함 |
| `Camera` | 클래스 | `X` | `Follow(target, mapWidth)` | 넓은 스테이지 맵에서 플레이어 위치를 추적하고 화면 스크롤 오프셋을 계산하는 역할을 전담하기 위함 |
| `InputManager` | 클래스 | `keys` | `IsKeyDown(code)`, `OnJumpPressed()` | 키보드 입력 감지 및 중복 입력 방지 로직을 게임 물리 연산과 분리해 유지보수성을 높이기 위함 |
| `Game` | 클래스 | `player`, `objects`, `camera`, `score`, `lives`, `state` | `LoadStage(index)`, `Update(deltaTime)`, `Draw()`, `ResetAll()` | 스테이지 데이터 초기화, 전체 게임 루프 제어, 점수·목숨·승패 상태 전환을 총괄하기 위함 |
| `GameState` | 열거형 | `PLAYING`, `CLEAR`, `GAMEOVER` | - | 게임의 현재 진행 상태를 문자열 대신 명확한 상수 집합으로 표현해 상태 분기 오류를 방지하기 위함 |
