# 2주차 · 플레이어 이동

지난주에 만든 캐릭터를 이제 **키보드로 움직여** 봅니다. ++w++ ++a++ ++s++ ++d++ 를 누르면 맵 위를 달리고, 움직이는 동안에는 **1주차에 만든 달리기 동작이 저절로** 나오게 만들어요. 이번 학기 첫 코드예요!

!!! gif "GIF 자리 : 오늘의 완성 모습"
    Arena 맵에서 WASD로 이리저리 달리다가 멈추고, 장애물에 부딪혀 미끄러지는 모습을 10초 정도 녹화해서 넣어 주세요.
    파일 이름 예시 : `images/week02/week02_result.gif`

!!! abstract "오늘의 목표"
    - [ ] 캐릭터에 **Rigidbody** 와 **Capsule Collider** 를 붙여 물리로 움직이게 할 수 있다
    - [ ] **Input System** 의 `Move` 입력을 코드로 읽을 수 있다
    - [ ] 2D 입력 `(x, y)` 를 3D 바닥 방향 `(x, 0, z)` 로 바꿀 수 있다
    - [ ] 대각선 이동이 빨라지지 않게 **정규화** 할 수 있다
    - [ ] 움직이는 빠르기를 Animator 의 `Speed` 에 넣어 **달리기 동작**을 연결할 수 있다

??? info "수업 흐름 (120분)"
    | 시간 | 내용 |
    | --- | --- |
    | 10분 | 1주차 복습, 오늘 완성 모습 보기 |
    | 15분 | 1~2. Player 오브젝트 만들기, Rigidbody · Collider |
    | 10분 | 3~4. 미끄러운 재질, 프리팹 만들기 |
    | 15분 | 5~6. Arena 씬 열기, 입력 설정 확인, 지난 학기 Axes 와 비교 |
    | 30분 | 7~8. PlayerMovement 코드 (입력 읽기 → 움직이기 → 정규화) |
    | 20분 | 9. 달리기 애니메이션 연결 |
    | 10분 | 10. 저장, 도전 미션 |
    | 10분 | 정리, 다음 주 예고 |

---

## 0. 오늘 만들 것 한눈에 보기

키를 누르고 캐릭터가 달리기까지, 매 순간 이런 일이 일어나요.

![키 입력부터 달리기 동작까지](images/week02/flow.svg)

오늘 쓰는 스크립트는 2개예요.

| 스크립트 | 하는 일 |
| --- | --- |
| `PlayerMovement` | 키보드 입력을 읽어서 캐릭터를 움직여요 |
| `CharacterAnimation` | 지금 얼마나 빠른지 Animator 에게 알려 줘요 |

---

## 1. Player 오브젝트 만들기

1주차 씬을 열고, 캐릭터를 **빈 오브젝트 안에** 넣어 줄 거예요.

1. Project 창에서 `Assets/Scenes/Week01` 씬을 더블클릭해서 엽니다.
2. Hierarchy 창에서 우클릭 → **Create Empty** 를 누르고 이름을 `Player` 로 바꿉니다.
3. Inspector 에서 `Player` 의 Position 을 `0, 0, 0` 으로 맞춥니다.
4. Hierarchy 에서 **Characters_Matt** 를 끌어다 `Player` 위에 놓습니다. `Player` 의 **자식**이 돼요.
5. Characters_Matt 를 선택하고 Position 을 `0, 0, 0` 으로 맞춥니다.

```
Player              ← 몸 (물리, 코드)
└─ Characters_Matt  ← 겉모습 (모델, Animator)
```

??? question "왜 빈 오브젝트 안에 넣나요?"
    **몸**(부딪히기, 움직이기)과 **겉모습**(모델, 애니메이션)을 나누어 두면 편해요.

    - 캐릭터를 Lis 나 Sam 으로 바꾸고 싶을 때 **겉모습만 갈아 끼우면** 돼요. 코드는 그대로!
    - 모델은 애니메이션 때문에 계속 흔들리지만, 바깥의 `Player` 는 흔들리지 않아서 움직임 계산이 깔끔해요.

!!! gif "GIF 자리 : Player 구조 만들기"
    Create Empty → 이름 바꾸기 → Characters_Matt 를 Player 위로 끌어 넣기를 녹화해서 넣어 주세요.
    파일 이름 예시 : `images/week02/player_hierarchy.gif`

---

## 2. Rigidbody 와 Capsule Collider 붙이기

지난 학기에 2D 에서 쓰던 `Rigidbody2D`, `Collider2D` 를 기억하나요? 3D 에서는 이름에서 **2D 만 빠져요.**

| | 2D (지난 학기) | 3D (이번 학기) |
| --- | --- | --- |
| 물리 | Rigidbody**2D** | **Rigidbody** |
| 충돌 모양 | Capsule Collider**2D** | **Capsule Collider** |
| 속도 | `new Vector2(x, y)` | `new Vector3(x, y, z)` |

### 2-1. Rigidbody

1. Hierarchy 에서 **Player** 를 선택합니다. (Characters_Matt 가 아니에요!)
2. Inspector 맨 아래 **Add Component** → `Rigidbody` 를 검색해서 추가합니다.
3. 아래처럼 설정합니다.

| 항목 | 값 | 이유 |
| --- | --- | --- |
| **Interpolate** | `Interpolate` | 움직임이 덜덜 떨리지 않게 해요 |
| **Constraints > Freeze Rotation** | `X` `Y` `Z` 모두 체크 | 캡슐이 데굴데굴 **넘어지지 않게** 해요 |

![Rigidbody 설정](images/week02/rigidbody.png){ width="440" }
/// caption
**Constraints** 를 펼쳐서 **Freeze Rotation** 세 칸을 모두 체크해요. (완성본 화면이라 Collision Detection 이 Continuous 인데, 기본값 Discrete 그대로 두어도 괜찮아요.)
///

!!! danger "Freeze Rotation 을 꼭 체크하세요"
    안 하면 캐릭터가 벽에 부딪히거나 모서리를 밟을 때 **옆으로 쓰러져서 굴러다녀요.**
    몸 돌리기는 4주차에 코드로 직접 할 거라서, 물리가 돌리지 못하게 잠가 둡니다.

### 2-2. Capsule Collider

1. 같은 **Player** 에 **Add Component** → `Capsule Collider` 를 추가합니다.
2. 캐릭터 몸에 딱 맞게 숫자를 넣어 줍니다.

    | 항목 | 값 |
    | --- | --- |
    | Center | `0, 0.85, 0` |
    | Radius | `0.4` |
    | Height | `1.7` |

    ![Capsule Collider 설정](images/week02/capsule_collider.png){ width="440" }
    /// caption
    Material 칸은 3번에서 채울 거예요. 지금은 비어 있어도 돼요.
    ///

3. Scene 창에서 초록색 캡슐 선이 캐릭터를 **발끝부터 머리까지** 감싸는지 확인합니다.

    ![캡슐이 캐릭터를 감싼 모습](images/week02/capsule_scene.png){ width="300" }
    /// caption
    옆에서 본 모습 : 연두색 캡슐 선이 발바닥부터 머리 위까지 감싸고 있어요.
    ///

!!! tip "캡슐이 발보다 아래로 내려가면?"
    Center 의 **Y** 를 키워서 캡슐 바닥이 발바닥과 맞게 해 주세요. 캡슐 바닥이 땅속에 있으면 캐릭터가 튀어 오르거나 떨어질 수 있어요.

---

## 3. 미끄러운 재질 만들기

캐릭터가 벽에 몸을 비비면서 움직이면 **마찰** 때문에 벽에 딱 붙어 버려요. 마찰이 0 인 재질을 만들어서 벽을 따라 **스르륵 미끄러지게** 만들어요.

1. Project 창에서 `Assets` 아래에 `Physics` 폴더를 만듭니다.
2. 폴더에서 우클릭 → **Create > Physics Material** 을 누르고 이름을 `NoFriction` 으로 정합니다.
3. 아래처럼 설정합니다.

    | 항목 | 값 |
    | --- | --- |
    | Dynamic Friction | `0` |
    | Static Friction | `0` |
    | Friction Combine | `Minimum` |

    ![NoFriction 설정](images/week02/nofriction.png){ width="440" }

4. **Player** 를 선택하고, Capsule Collider 의 **Material** 칸에 `NoFriction` 을 끌어다 놓습니다.

??? question "Dynamic 과 Static 은 뭐가 달라요?"
    - **Static Friction** : 멈춰 있는 물체를 **움직이기 시작할 때** 필요한 힘 (가만히 있는 상자를 처음 밀 때 무거운 느낌)
    - **Dynamic Friction** : 이미 **움직이고 있을 때** 받는 마찰
    - **Friction Combine = Minimum** : 두 물체가 닿으면 둘 중 **작은 마찰**을 써요. 벽이 아무리 거칠어도 우리 캐릭터는 0 이 돼요.

---

## 4. 프리팹으로 만들기

`Player` 를 **프리팹**으로 만들면 다른 씬에서도 똑같이 꺼내 쓸 수 있어요.

1. Project 창에서 `Assets` 아래에 `Prefabs` 폴더를 만듭니다.
2. Hierarchy 의 **Player** 를 `Prefabs` 폴더로 끌어다 놓습니다.
3. Hierarchy 에서 Player 가 **파란색**으로 바뀌면 성공이에요.
4. ++ctrl+s++ 로 Week01 씬을 저장합니다.

---

## 5. Arena 씬에서 시작하기

오늘은 넓은 연습용 맵에서 움직여 봐요. 맵, 장애물, 벽, 조명, 카메라가 모두 준비되어 있어요.

1. Project 창에서 `StudentAssets/Map/Scenes/Arena` 씬을 더블클릭해서 엽니다.
2. **바로** 메뉴 **File > Save As** 를 누르고, `Assets/Scenes` 폴더에 `Week02` 라는 이름으로 저장합니다.
3. `Prefabs/Player` 를 Scene 창(또는 Hierarchy)으로 끌어다 놓고 Position 을 `0, 0, 0` 으로 맞춥니다.
4. **▶ Play** 를 눌러 봅니다. 캐릭터가 바닥에 서 있고, 땅속으로 떨어지지 않으면 성공!

!!! warning "Save As 를 먼저 하는 이유"
    Arena 씬은 에셋 패키지에 들어 있는 **원본**이에요. 원본을 고치면 다음에 처음부터 다시 하고 싶을 때 깨끗한 맵이 없어져요.
    꼭 **내 씬(Week02)** 으로 저장한 다음에 작업하세요.

!!! tip "카메라는 다음 주에"
    지금 카메라는 하늘 높이 고정되어 **맵 전체**가 보여요. 캐릭터를 따라다니는 카메라는 3주차에 만들어요.

---

## 6. 입력 설정 확인하기

Unity 6 에는 **Input System** 이 들어 있어요. 키보드, 게임패드 같은 입력을 **"액션"** 이라는 이름으로 묶어서 써요.

1. Project 창에서 `Assets/InputSystem_Actions` 를 더블클릭합니다.
2. 왼쪽 **Action Maps** 에서 `Player` 를 누르면 가운데에 **Move** 가 보여요.
3. Move 를 펼치면 **WASD** 와 **방향키**, 게임패드 스틱이 연결되어 있어요.

![Input Actions 편집기](images/week02/input_actions.png)
/// caption
왼쪽 Action Maps 에서 **Player** → 가운데 **Move** → **WASD** 를 펼친 모습. 맨 위 **Project-wide Actions** 칸에 `InputSystem_Actions` 가 들어 있어야 해요.
///

!!! warning "이 설정이 비어 있으면 코드가 오류 나요"
    메뉴 **Edit > Project Settings > Input System Package** 에서 **Project-wide Actions** 칸에 `InputSystem_Actions` 가 들어 있는지 확인하세요.
    비어 있다면 Project 창의 `InputSystem_Actions` 를 끌어다 넣어 주세요.

### 지난 학기 Axes 와 비교하기

지난 학기에는 **Edit > Project Settings > Input Manager > Axes** 에서 `Horizontal`, `Vertical` 을 보고, `Input.GetAxis` 로 키를 읽었죠? 이번 학기에 쓰는 **Input System** 도 "키를 이름으로 묶어서 읽는다"는 생각은 같아요. 무엇이 달라졌는지 비교해 봐요.

=== "지난 학기 (Axes)"

    ```csharp
    // 좌우, 앞뒤를 따로따로 두 번 읽어요
    float h = Input.GetAxis("Horizontal");
    float v = Input.GetAxis("Vertical");
    ```

=== "이번 학기 (Input System)"

    ```csharp
    // "Move" 한 번에 (x, y) 가 같이 들어와요
    Vector2 input = moveAction.ReadValue<Vector2>();
    ```

| | 지난 학기 : **Axes** | 이번 학기 : **Input System** |
| --- | --- | --- |
| 설정하는 곳 | Project Settings > **Input Manager** | `InputSystem_Actions` (Project Settings > **Input System Package**) |
| 묶는 단위 | 축 하나에 **숫자 하나** (Horizontal, Vertical 따로) | 액션 하나에 **(x, y) 한 번에** (Move) |
| 코드 | `Input.GetAxis(...)` **두 번** | `moveAction.ReadValue<Vector2>()` **한 번** |
| ++w++ + ++d++ 대각선 | `(1, 1)` → 길이 **1.41** | `(0.71, 0.71)` → 길이 **1** |
| 키를 뗐을 때 | `GetAxis` 는 **서서히** 0 이 됨 (살짝 미끄러짐) | **바로** 0 이 됨 (딱 멈춤) |
| 게임패드 | 축을 따로 더 만들어야 함 | 같은 Move 에 이미 연결되어 있음 |

!!! example "직접 비교해 보기"
    **Project Settings** 창 왼쪽에서 **Input Manager** 와 **Input System Package** 를 번갈아 눌러 보세요.

    - Input Manager > Axes > **Horizontal** 을 펼치면 Positive Button 칸에 `right`, Alt Positive Button 칸에 `d` 가 **글자로** 적혀 있어요.
    - Input System Package > Player > **Move** 를 펼치면 `W` `A` `S` `D` 가 **위·아래·왼쪽·오른쪽 한 묶음**으로 들어 있어요.

    ![Input Manager 의 Horizontal 축](images/week02/input_manager_axes.png)
    /// caption
    지난 학기에 보던 Axes 화면. 맨 위 빨간 줄은 "이 프로젝트는 Input System 을 쓰도록 바뀌어서 Input Manager 는 쓰이지 않는다" 는 뜻이에요.
    ///

??? question "키를 뗐을 때 왜 느낌이 달라요?"
    Axes 의 `GetAxis` 는 **Gravity**, **Sensitivity** 설정 때문에 값이 0 → 0.3 → 0.7 → 1 처럼 **조금씩** 바뀌었어요. 그래서 키를 떼도 캐릭터가 살짝 미끄러지다 멈췄죠.
    (`GetAxisRaw` 는 이 과정 없이 바로 바뀌었어요.)

    Input System 의 Move 는 `GetAxisRaw` 처럼 **바로** 바뀌어요. 총을 쏘며 피하는 게임에서는 딱 멈추는 쪽이 조작하기 편해요.

!!! danger "이번 학기에는 `Input.` 으로 시작하는 코드를 쓰지 않아요"
    지난 학기 코드를 복사해서 `Input.GetAxis`, `Input.GetKeyDown` 같은 코드를 쓰면 Play 하자마자 이런 빨간 오류가 날 수 있어요.

    `InvalidOperationException: You are trying to read Input using the UnityEngine.Input class, ...`

    프로젝트가 **새 방식(Input System)만** 쓰도록 설정되어 있으면 옛날 방식 코드는 동작하지 않기 때문이에요. 두 방식을 섞으면 헷갈리기도 하니까, 키 입력은 꼭 **액션**으로 읽어 주세요.

---

## 7. PlayerMovement 코드 짜기

### 7-1. 스크립트 만들기

1. Project 창에서 `Assets` 아래에 `Scripts` 폴더를 만듭니다.
2. 폴더에서 우클릭 → **Create > Scripting > MonoBehaviour Script** 를 누르고 이름을 `PlayerMovement` 로 정합니다.
3. Hierarchy 의 **Player** 를 선택하고, `PlayerMovement` 스크립트를 Inspector 로 끌어다 붙입니다.

!!! warning "파일 이름 = 클래스 이름"
    파일 이름을 만들자마자 바로 `PlayerMovement` 로 적어 주세요. 나중에 이름을 바꾸면 코드 안의 이름과 달라져서 붙지 않아요.

### 7-2. 먼저 입력만 읽어 보기

스크립트를 더블클릭해서 열고, 아래처럼 바꿔 적습니다.

```csharp title="PlayerMovement.cs (1단계)" linenums="1"
using UnityEngine;
using UnityEngine.InputSystem;   // 새 입력 방식을 쓰겠다는 뜻

public class PlayerMovement : MonoBehaviour
{
    InputAction moveAction;      // "Move" 액션을 담아 둘 변수

    void Start()
    {
        // 입력 설정에서 "Move" 라는 이름의 액션을 찾아 둔다
        moveAction = InputSystem.actions.FindAction("Move");
    }

    void Update()
    {
        // 지금 눌린 방향을 (x, y) 로 읽는다
        Vector2 input = moveAction.ReadValue<Vector2>();
        Debug.Log(input);
    }
}
```

저장하고 **▶ Play** 를 누른 뒤, **Game 창을 한 번 클릭**하고 키를 눌러 보세요. Console 창에 숫자가 찍혀요.

| 누른 키 | Console 에 나오는 값 |
| --- | --- |
| 아무것도 안 누름 | `(0.00, 0.00)` |
| ++d++ | `(1.00, 0.00)` |
| ++a++ | `(-1.00, 0.00)` |
| ++w++ | `(0.00, 1.00)` |
| ++s++ | `(0.00, -1.00)` |
| ++w++ + ++d++ | `(0.71, 0.71)` ← 어? 1 이 아니네? (8번에서 알아봐요) |

### 7-3. 2D 입력을 3D 방향으로 바꾸기

키보드 입력은 **(x, y)** 두 숫자예요. 그런데 3D 에서 **y 는 하늘 방향**이라서, 그대로 쓰면 캐릭터가 **하늘로 날아가요!**
바닥 위를 걸으려면 입력의 y 를 3D 의 **z (앞뒤)** 자리에 넣어야 해요.

![2D 입력을 3D 바닥 방향으로](images/week02/input_to_3d.svg)
/// caption
입력의 y (W/S) 는 3D 에서 z (앞/뒤) 가 돼요. 하늘 방향 y 에는 0 을 넣어요.
///

### 7-4. 완성 코드

이제 `Debug.Log` 를 지우고, 실제로 움직이는 코드를 넣어요. 새로 생긴 줄을 잘 보면서 적어 주세요.

```csharp title="PlayerMovement.cs (완성)" linenums="1" hl_lines="6 8 10 15 24 25 28-38"
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerMovement : MonoBehaviour
{
    public float moveSpeed = 6f;     // 1초에 움직이는 거리 (Inspector 에서 바꿀 수 있어요)

    Rigidbody rb;                    // 물리로 움직일 몸
    InputAction moveAction;
    Vector3 moveDirection;           // 이번에 움직일 방향

    void Start()
    {
        moveAction = InputSystem.actions.FindAction("Move");
        rb = GetComponent<Rigidbody>();   // 같은 오브젝트에 붙은 Rigidbody 찾기
    }

    // Update : 매 프레임 실행 → 입력 읽기
    void Update()
    {
        Vector2 input = moveAction.ReadValue<Vector2>();

        // 입력 (x, y) → 바닥 방향 (x, 0, z)
        moveDirection = new Vector3(input.x, 0f, input.y);
        moveDirection = moveDirection.normalized;   // 길이를 1 로 맞추기 (8번 참고)
    }

    // FixedUpdate : 물리 계산할 때마다 실행 → Rigidbody 움직이기
    void FixedUpdate()
    {
        Vector3 velocity = moveDirection * moveSpeed;

        // 떨어지는 속도(중력)는 물리가 계산한 값을 그대로 둔다
        velocity.y = rb.linearVelocity.y;

        // 몸에 속도를 넣으면 물리가 알아서 움직여 준다
        rb.linearVelocity = velocity;
    }
}
```

저장하고 ▶ Play! ++w++ ++a++ ++s++ ++d++ 로 맵을 돌아다녀 보세요. 장애물에 부딪히면 멈추거나 옆으로 미끄러지면 성공이에요.

??? question "velocity.y 는 왜 따로 넣어요?"
    `moveDirection` 의 y 는 항상 0 이에요. 그대로 넣으면 매 순간 **"위아래 속도는 0!"** 이라고 덮어쓰게 돼요.
    그러면 캐릭터가 턱에서 떨어질 때 **공중에 둥둥 떠서** 천천히 내려와요.
    물리가 계산한 떨어지는 속도(`rb.linearVelocity.y`)를 그대로 다시 넣어 주면 자연스럽게 떨어져요.

??? question "Time.deltaTime 은 안 곱해요?"
    `linearVelocity` 는 **"1초에 몇 m 가는지"** 를 정하는 값이라서, 물리가 시간 계산을 알아서 해 줘요.
    지난 학기처럼 `transform.position` 을 직접 바꿀 때만 `Time.deltaTime` 을 곱해요.

!!! info "알아보기 : Update 와 FixedUpdate"
    유니티는 정해진 순서대로 함수를 불러 줘요.

    | 함수 | 언제 | 여기에 넣는 것 |
    | --- | --- | --- |
    | `Start` | 시작할 때 **한 번** | 필요한 것 찾아 두기 (`GetComponent`, `FindAction`) |
    | `FixedUpdate` | **물리 계산**할 때마다 (1초에 50번, 일정함) | Rigidbody 움직이기 |
    | `Update` | **화면을 그릴** 때마다 (컴퓨터마다 다름) | 키 입력 읽기 |
    | `LateUpdate` | 모든 Update 가 **끝난 뒤** | 카메라 따라가기 (3주차!) |

    입력은 놓치지 않게 자주 불리는 `Update` 에서 읽고, 물리는 일정하게 불리는 `FixedUpdate` 에서 움직여요.

??? note "다른 방법도 있어요 : CharacterController"
    유니티에는 캐릭터를 움직이는 방법이 하나 더 있어요. Rigidbody 대신 **Character Controller** 라는 컴포넌트를 붙이고, 그 안의 `Move` 함수로 움직이는 방법이에요.

    ```csharp
    CharacterController controller = GetComponent<CharacterController>();
    controller.Move(moveDirection * moveSpeed * Time.deltaTime);
    ```

    | | Character Controller | Rigidbody (우리 방법) |
    | --- | --- | --- |
    | 움직이는 코드 | `controller.Move(...)` | `rb.linearVelocity = ...` |
    | `Time.deltaTime` | **곱해야 해요** (위치를 직접 옮기니까) | 안 곱해요 (속도라서) |
    | 중력 | 떨어지는 속도를 **직접 계산**해서 넣어야 해요 | 물리가 알아서 해 줘요 |
    | 땅에 닿았는지 | `isGrounded` 로 쉽게 알 수 있어요 | 직접 판정해야 해요 |
    | 다른 물체와 부딪힘 | 벽에는 막히지만, **밀거나 밀리지 않아요** | 물리로 부딪히고 **밀려요** |
    | 잘 맞는 게임 | 점프가 많은 3인칭·1인칭 게임 | 물리 반응이 중요한 게임 |

    두 방법 모두 실제 게임에서 많이 써요. 우리 게임은 **점프가 없고**, 7주차부터 총알·좀비 충돌·넉백처럼 **물리로 부딪히는 일**이 많아서 Rigidbody 를 골랐어요.

    !!! warning "둘을 같이 쓰면 안 돼요"
        한 오브젝트에 Character Controller 와 Rigidbody 를 **같이 붙이면** 서로 움직이려고 싸워서 캐릭터가 이상하게 움직여요. 하나만 골라서 쓰세요.

!!! gif "GIF 자리 : 이동 테스트"
    Play 중에 WASD 로 움직이고, 차나 벽에 부딪혀 미끄러지는 모습을 녹화해서 넣어 주세요.
    파일 이름 예시 : `images/week02/move_test.gif`

---

## 8. 대각선은 왜 0.71 일까? (정규화)

7-2 에서 ++w++ + ++d++ 를 같이 누르면 `(1, 1)` 이 아니라 `(0.71, 0.71)` 이 나왔죠?

만약 오른쪽 1, 앞쪽 1 을 **그대로 더하면** 대각선 화살표의 길이는 **1.41** 이 돼요. 그러면 대각선으로 갈 때만 **41% 더 빨라지는** 이상한 게임이 돼요.

![대각선 길이 비교](images/week02/diagonal.svg)
/// caption
빨간 화살표 (1, 1) 은 길이 1.41, 초록 화살표 (0.71, 0.71) 은 길이 1. 방향은 같아요.
///

**정규화(Normalize)** 는 방향은 그대로 두고 **길이만 1 로** 맞추는 거예요. Input System 은 키보드 입력을 미리 정규화해서 주기 때문에 0.71 이 나온 거예요.

지난 학기처럼 Axes 로 `Horizontal`, `Vertical` 을 **따로** 읽으면 정말 `(1, 1)` 이 나와서, 대각선으로 1.41 배 빨리 달렸어요. 그때는 정규화를 꼭 직접 해 줘야 했어요.

??? question "Input System 이 해 주는데 왜 코드에 또 넣어요?"
    나중에 입력을 다른 방법으로 만들거나, 방향을 직접 계산할 때는 정규화가 안 되어 있을 수 있어요.
    `moveDirection.normalized` 한 줄이면 **어떤 경우에도** 빠르기가 똑같아져서, 안전하게 넣어 둡니다.

!!! example "직접 확인해 보기"
    `Start` 안에 아래 두 줄을 잠깐 넣고 Play 해 보세요. Console 에 무엇이 나오나요?
    ```csharp
    Debug.Log(new Vector3(1, 0, 1).magnitude);             // 길이 재기
    Debug.Log(new Vector3(1, 0, 1).normalized.magnitude);  // 정규화한 뒤 길이 재기
    ```
    확인했으면 두 줄은 지워 주세요.

---

## 9. 달리기 애니메이션 연결하기

지금은 캐릭터가 움직이긴 하는데 **서 있는 자세로 미끄러져요.** 1주차에 만든 Animator 의 `Speed` 에 **지금 빠르기**를 넣어 주면 달리기 동작이 나와요.

### 9-1. 스크립트 만들기

1. `Scripts` 폴더에 **MonoBehaviour Script** 를 만들고 이름을 `CharacterAnimation` 으로 정합니다.
2. 아래처럼 적습니다.

```csharp title="CharacterAnimation.cs" linenums="1"
using UnityEngine;

public class CharacterAnimation : MonoBehaviour
{
    public Animator animator;    // 모델(Characters_Matt)에 붙어 있는 Animator
    Rigidbody rb;

    void Start()
    {
        rb = GetComponent<Rigidbody>();
    }

    void Update()
    {
        // 지금 속도에서 위아래(떨어지는 속도)는 빼고 바닥 방향 빠르기만 잰다
        Vector3 v = rb.linearVelocity;
        v.y = 0f;

        // 1주차에 만든 Speed 파라미터에 빠르기를 넣는다
        animator.SetFloat("Speed", v.magnitude);
    }
}
```

### 9-2. 연결하기

1. **Player** 에 `CharacterAnimation` 을 끌어다 붙입니다.
2. Inspector 의 **Animator** 칸에 Hierarchy 의 **Characters_Matt** (Player 의 자식)를 끌어다 놓습니다.
3. ▶ Play 하고 움직여 보세요. 움직이면 달리고, 멈추면 서 있으면 성공!

!!! tip "Animator 창도 같이 켜 두세요"
    Play 중에 Characters_Matt 를 선택하고 Animator 창을 보면, 움직일 때 `Speed` 숫자가 6 근처로 올라가고 **Run** 상태에 파란 막대가 움직여요.

??? question "v.y 를 왜 0 으로 만들어요?"
    턱에서 떨어질 때는 **아래로** 빨라지잖아요. 그 빠르기까지 세면 **떨어지는 동안 제자리 달리기**를 해요.
    바닥 방향 빠르기만 재려고 y 를 빼 줍니다.

!!! warning "파라미터 이름은 대소문자까지 똑같이"
    `"Speed"` 를 `"speed"` 로 적으면 Console 에 **Parameter 'speed' does not exist** 라는 노란 경고가 떠요.

---

## 10. 프리팹에 저장하고 씬 저장하기

지금 붙인 스크립트 2개는 **이 씬의 Player 에만** 붙어 있어요. 프리팹 원본에도 넣어 줘야 다른 씬에서도 똑같이 움직여요.

1. ▶ Play 를 끕니다. (Play 중에 바꾼 건 저장되지 않아요!)
2. Hierarchy 에서 **Player** 를 선택합니다.
3. Inspector 맨 위 **Overrides** ▼ → **Apply All** 을 누릅니다.
4. ++ctrl+s++ 로 Week02 씬을 저장합니다.

!!! tip "moveSpeed 를 바꿔 보세요"
    Inspector 의 **Move Speed** 를 `3` 이나 `10` 으로 바꿔 보세요. 숫자 하나로 게임 느낌이 확 달라져요.
    마음에 드는 값을 찾았으면 **Play 를 끈 다음에** 다시 적고 Apply All 해 주세요.

---

## 문제가 생겼어요

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| Console 에 빨간 **NullReferenceException** (FindAction 줄) | 입력 설정이 비어 있음 | 6번의 Project-wide Actions 확인 |
| Console 에 빨간 **InvalidOperationException** (UnityEngine.Input) | 지난 학기 `Input.GetAxis` 코드를 씀 | 6번 비교표처럼 `moveAction.ReadValue` 로 바꾸기 |
| 키를 눌러도 반응이 없어요 | Game 창이 선택되지 않음 | Play 후 **Game 창을 한 번 클릭** |
| 키를 눌러도 안 움직여요 (Console 값은 나옴) | 스크립트가 Characters_Matt 에 붙음 | **Player** 에 붙어 있는지 확인 |
| 캐릭터가 하늘로 날아가요 | `input.y` 를 3D 의 y 자리에 넣음 | `new Vector3(input.x, 0f, input.y)` 확인 |
| 캐릭터가 쓰러져서 굴러가요 | Freeze Rotation 안 함 | Rigidbody > Constraints 에서 X Y Z 체크 |
| 땅속으로 빠져요 | Collider 가 없거나 너무 아래 | Capsule Collider 의 Center Y `0.85` 확인 |
| 벽에 닿으면 딱 붙어서 안 움직여요 | 마찰 때문 | 3번 NoFriction 재질 연결 |
| 턱에서 떨어질 때 둥둥 떠요 | `velocity.y = rb.linearVelocity.y;` 빠짐 | 7-4 코드 다시 확인 |
| 움직이는데 달리기 동작이 안 나와요 | Animator 칸이 비어 있음 | 9-2 에서 Characters_Matt 연결 |
| Console 에 **Parameter does not exist** | 파라미터 이름 오타 | `"Speed"` 대소문자 확인 |
| 멈췄는데 계속 달려요 | Run → Idle 전이 조건이 없음 | 1주차 7-4 의 ② 다시 하기 |
| 옆으로 가는데 몸은 앞만 봐요 | 아직 몸 돌리기를 안 만듦 | **정상이에요!** 4주차에 마우스 쪽을 보게 만들어요 |
| 다른 씬의 Player 는 안 움직여요 | 프리팹에 적용 안 함 | 10번 Overrides > Apply All |

---

## 도전 미션

다 끝낸 친구들은 도전해 보세요!

- [ ] **달리기 버튼** : `InputSystem_Actions` 에는 ++shift++ 키의 `Sprint` 액션도 있어요. `FindAction("Sprint")` 로 찾아서, `IsPressed()` 가 `true` 일 때 빠르기를 1.5배로 만들어 보세요.
- [ ] **가는 쪽 바라보기** : `moveDirection` 이 `Vector3.zero` 가 아닐 때 `transform.forward = moveDirection;` 을 넣어 보세요. (4주차에는 마우스 쪽을 보게 바꿀 거예요)
- [ ] **캐릭터 바꾸기** : Player 안의 Characters_Matt 를 끄고 Sam 을 넣어 보세요. 무기 정리와 Animator 연결을 하면 코드는 그대로 움직일까요?
- [ ] **무거운 캐릭터** : Rigidbody 의 **Mass** 를 바꾸면 움직임이 달라질까요? 왜 그런지 생각해 보세요.

---

## 오늘 배운 말

| 단어 | 뜻 |
| --- | --- |
| **Rigidbody** | 물체에 물리(중력, 충돌)를 적용하는 컴포넌트 |
| **Capsule Collider** | 캡슐 모양 충돌 테두리 |
| **Physics Material** | 마찰, 튕김을 정하는 재질 |
| **Input System / 액션** | 키보드·게임패드 입력을 `Move` 같은 이름으로 묶어 읽는 방법 |
| **Vector3** | x, y, z 세 숫자로 된 방향이나 위치 |
| **정규화 (Normalize)** | 방향은 그대로, 길이만 1 로 맞추기 |
| **linearVelocity** | Rigidbody 의 속도 (1초에 움직이는 거리와 방향) |
| **FixedUpdate** | 물리 계산할 때마다 불리는 함수 |
| **SetFloat** | Animator 파라미터에 숫자를 넣는 함수 |

## 다음 주 예고

다음 주에는 **나만의 맵을 꾸미고**, 캐릭터를 **졸졸 따라다니는 카메라**를 만들어요. 오늘 배운 `LateUpdate` 가 드디어 나옵니다!
