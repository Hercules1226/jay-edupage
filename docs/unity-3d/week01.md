# 1주차 · 3D 시작과 캐릭터

오늘은 3D 화면에 익숙해지고, 이번 학기 동안 쓸 **에셋을 프로젝트에 넣은 뒤**, 주인공 캐릭터가 **서 있고, 뛰고, 쓰러지는 애니메이션**을 코드 없이 완성합니다.

![1주차 완성 화면](images/week01/week01_result.png)
/// caption
오늘 수업이 끝나면 이렇게 됩니다 : 소품 사이에 SMG를 든 주인공이 서 있고, Animator로 동작을 바꿀 수 있어요.
///

!!! abstract "오늘의 목표"
    - [ ] 3D 화면을 자유롭게 둘러볼 수 있다
    - [ ] 에셋 패키지를 프로젝트에 가져올 수 있다
    - [ ] 캐릭터를 배치하고 무기를 하나만 남길 수 있다
    - [ ] Animator로 **Idle(서 있기) · Run(달리기) · Death(쓰러지기)** 를 만들 수 있다
    - [ ] Play 모드에서 파라미터를 바꿔 동작을 확인할 수 있다

??? info "수업 흐름 (120분)"
    | 시간 | 내용 |
    | --- | --- |
    | 10분 | 완성 게임 구경, 2D와 3D의 차이 |
    | 15분 | 1~2. 프로젝트 만들기, 3D 화면 조작 |
    | 15분 | 3~4. 에셋 가져오기, 레이어 설정 |
    | 15분 | 5. 소품 배치 |
    | 10분 | 6. 캐릭터 배치, 무기 정리 |
    | 35분 | 7~8. Animator 만들고 테스트 |
    | 10분 | 9. 저장, 도전 미션 |
    | 10분 | 정리, 다음 주 예고 |

---

## 0. 우리가 만들 게임

11주 뒤에는 이런 게임이 완성됩니다. 위에서 내려다보는 시점으로, 마우스로 조준해서 몰려오는 좀비를 물리치는 게임이에요.

=== "게임 화면"

    ![완성 게임 화면](images/week01/final_game.png)

=== "타이틀 화면"

    ![타이틀 화면](images/week01/title_screen.png)

### 2D와 3D, 무엇이 달라질까?

| | 2D (지난 학기) | 3D (이번 학기) |
| --- | --- | --- |
| 좌표 | X(좌우), Y(위아래) | X(좌우), **Y(높이)**, **Z(앞뒤)** |
| 바닥 위를 걷는 방향 | X, Y | **X, Z** (Y는 높이라서 쓰지 않아요) |
| 그림 | Sprite (이미지) | Mesh (입체 모델) |
| 물리 | Rigidbody**2D**, Collider**2D** | Rigidbody, Collider (2D가 빠짐) |

!!! tip "기억하기"
    3D에서 **Y는 하늘 방향**이에요. 캐릭터가 바닥 위를 걸어 다닐 때는 X와 Z만 바뀝니다.

---

## 1. 새 프로젝트 만들기

1. **Unity Hub**를 열고 **New project**를 누릅니다.
2. 템플릿에서 **Universal 3D**를 고릅니다.
3. 프로젝트 이름은 `ZombieSurvival_내이름` 처럼 적고 **Create project**를 누릅니다.

!!! warning "버전 확인"
    에디터 버전은 학원 컴퓨터와 같은 **Unity 6 (6000.5)** 를 써 주세요. 버전이 다르면 에셋이 다르게 보일 수 있어요.

---

## 2. 3D 화면 둘러보기

Scene 창에서 아래 조작을 직접 해 보세요.

| 하고 싶은 것 | 방법 |
| --- | --- |
| 둘러보기 (고개 돌리기) | 마우스 **오른쪽 버튼**을 누른 채로 움직이기 |
| 날아다니기 | 마우스 오른쪽 버튼을 누른 채로 ++w++ ++a++ ++s++ ++d++ (++q++ 아래, ++e++ 위) |
| 확대 / 축소 | 마우스 휠 |
| 물체 주위를 빙글 돌기 | ++alt++ + 마우스 왼쪽 버튼 드래그 |
| 선택한 물체로 바로 이동 | 물체를 선택하고 ++f++ |
| 이동 / 회전 / 크기 도구 | ++w++ / ++e++ / ++r++ |

!!! gif "GIF 자리 : 3D 화면 조작 시연"
    오른쪽 버튼 둘러보기 → WASD로 날아다니기 → F로 물체 찾기를 10초 정도로 녹화해서 넣어 주세요.
    파일 이름 예시 : `images/week01/scene_navigation.gif`

??? question "연습 : 큐브 만들어 보기"
    Hierarchy 창에서 우클릭 → **3D Object > Cube** 를 만들고, ++w++ ++e++ ++r++ 로 옮기고 돌리고 키워 보세요.
    Inspector의 **Transform**에서 Position의 X, Y, Z 숫자가 어떻게 바뀌는지도 확인해 보세요. 다 했으면 큐브는 지워 주세요.

---

## 3. 에셋 패키지 가져오기

이번 학기에 쓸 캐릭터, 좀비, 소품, 효과음이 한 파일에 모두 들어 있어요.

[:material-download: 에셋 패키지 받기 (약 15MB)](../assets/files/ZombieSurvival_StudentAssets.unitypackage){ .md-button .md-button--primary }

1. 위 버튼으로 파일을 받습니다.
2. 유니티 메뉴에서 **Assets > Import Package > Custom Package...** 를 누르고 받은 파일을 고릅니다.
3. 창이 뜨면 아무것도 끄지 말고 **Import**를 누릅니다.
4. Project 창에 `ZombieSurvival` 폴더가 생겼는지 확인합니다.

!!! gif "GIF 자리 : 패키지 가져오기"
    Import Package 메뉴 → 파일 선택 → Import 버튼까지 녹화해서 넣어 주세요.
    파일 이름 예시 : `images/week01/import_package.gif`

??? note "폴더 안에 뭐가 들었나요?"
    | 폴더 | 내용 | 쓰는 주차 |
    | --- | --- | --- |
    | `ThirdParty/Quaternius/Characters/FBX` | 캐릭터, 좀비, 강아지 모델 (애니메이션 포함) | 1, 6 |
    | `StudentAssets/Props` | 차, 드럼통, 바리케이드 같은 소품 | 1, 3 |
    | `StudentAssets/Map` | 기본 맵, 연습용 씬 | 2, 3 |
    | `StudentAssets/Prefabs` | 총알, 조준점, 회복약 모양 | 4, 5, 10 |
    | `StudentAssets/Effects` | 총구 불꽃, 연기 효과 | 5, 7 |
    | `StudentAssets/Audio` | 효과음 | 10 |
    | `StudentAssets/UI` | 체력바, 점수판 화면 | 9 |

    ![이번 학기에 쓰는 캐릭터와 좀비](images/week01/characters.png)
    /// caption
    왼쪽부터 주인공 후보 Matt, Lis, Sam, Shaun / 좀비 Basic, Chubby, Ribcage, Arm
    ///

---

## 4. 레이어 이름 정하기 (한 번만)

레이어는 "이 물체는 어떤 종류인지" 붙이는 이름표예요. 나중에 "바닥에만 레이저 쏘기", "좀비끼리만 부딪히기" 같은 일을 할 때 씁니다. 지금 미리 이름만 붙여 둘게요.

1. 메뉴 **Edit > Project Settings** 를 엽니다.
2. 왼쪽에서 **Tags and Layers** 를 누르고, **Layers** 를 펼칩니다.
3. 아래처럼 적어 줍니다.

| 칸 | 이름 | 언제 쓰나요? |
| --- | --- | --- |
| User Layer 6 | `Ground` | 4주차 : 마우스가 가리키는 바닥 찾기 |
| User Layer 7 | `Player` | 7주차 : 플레이어와 좀비 충돌 설정 |
| User Layer 8 | `Enemy` | 7주차 : 플레이어와 좀비 충돌 설정 |

!!! warning "칸 번호를 꼭 맞춰 주세요"
    에셋 패키지의 바닥은 이미 **6번 레이어**로 되어 있어요. 다른 칸에 적으면 4주차에 조준이 안 돼요.

---

## 5. 소품 배치하기

1. 메뉴 **File > New Scene** 에서 **Basic (URP)** 를 골라 새 씬을 만듭니다.
2. Hierarchy 창에서 우클릭 → **3D Object > Plane** 으로 바닥을 만들고, Scale을 `3, 1, 3` 으로 키웁니다.
3. `StudentAssets/Props` 폴더의 소품을 Scene 창으로 끌어다 놓습니다. 차 하나, 드럼통, 콘, 바리케이드 등 5개 이상 놓아 보세요.

!!! danger "소품 크기는 맨 위 오브젝트에서만 바꾸세요"
    소품을 펼쳐 보면 안쪽에 모델이 하나 더 들어 있어요. **안쪽 모델의 Scale은 100**으로 되어 있는데, 이걸 1로 바꾸면 크기가 1/100이 되어 **사라진 것처럼** 보여요.
    크기를 바꾸고 싶으면 Hierarchy에서 **맨 위(소품 이름)** 를 선택하고 Scale을 바꾸세요.

---

## 6. 주인공 캐릭터 배치하기

### 6-1. 캐릭터 놓기

1. `ThirdParty/Quaternius/Characters/FBX` 폴더에서 **Characters_Matt** 를 Scene 창으로 끌어다 놓습니다.
2. Inspector에서 Position을 `0, 0, 0` 으로 맞춥니다.

!!! tip "다른 캐릭터를 써도 돼요"
    Lis, Sam, Shaun 도 똑같이 쓸 수 있어요. 마음에 드는 캐릭터를 골라 보세요.

### 6-2. 무기 하나만 남기기

캐릭터 손에는 **무기 10개가 한꺼번에** 붙어 있어요. 우리 게임에서는 **SMG** 하나만 쓸 거예요.

![무기 정리 전과 후](images/week01/weapons_before_after.png)

1. Hierarchy 창에서 **Characters_Matt** 왼쪽의 작은 화살표를 ++alt++ 를 누른 채로 클릭합니다. 안쪽이 **한꺼번에 모두** 펼쳐져요.
2. 아래로 내려가다 보면 `Middle1.L` 안에 무기 10개가 모여 있어요.<br>
   `Axe` `Guitar` `Knife` `Pistol` `Rifle` `Shotgun` `SMG` `Spear` `WoodenBat_Barbed` `WoodenBat_Saw`
3. 첫 번째 무기(`Axe`)를 누르고, ++shift++ 를 누른 채 마지막 무기(`WoodenBat_Saw`)를 눌러 **10개를 모두 선택**합니다.
4. Inspector 맨 위 이름 왼쪽의 **체크 표시를 끕니다**. 무기가 모두 사라져요.
5. **SMG** 하나만 다시 선택하고 체크를 켭니다.
6. ++alt++ 를 누른 채 Characters_Matt 의 화살표를 다시 눌러 모두 접습니다.

!!! gif "GIF 자리 : 무기 정리"
    Alt+클릭으로 펼치기 → 무기 10개 선택 → 체크 끄기 → SMG 다시 켜기를 녹화해서 넣어 주세요.
    파일 이름 예시 : `images/week01/weapons_cleanup.gif`

---

## 7. Animator 만들기

**Animator Controller**는 캐릭터의 "동작 지도"예요. 어떤 동작들이 있고(**상태**), 언제 다른 동작으로 넘어가는지(**전이**)를 그림으로 정해요.

오늘 만들 지도는 이렇게 생겼어요.

![완성된 Animator](images/week01/animator_graph.png)
/// caption
Idle(주황색, 처음 동작) ↔ Run 은 서로 오가고, 어떤 상태(Any State)에서든 Death 로 넘어갈 수 있어요.
///

### 7-1. Animator Controller 만들기

1. Project 창에서 `Assets` 아래에 `Animations` 폴더를 만듭니다.
2. 그 폴더에서 우클릭 → **Create > Animation > Animator Controller** 를 누르고 이름을 `PlayerAnimator` 로 정합니다.
3. 더블클릭하면 **Animator 창**이 열립니다. (안 열리면 메뉴 **Window > Animation > Animator**)

### 7-2. 동작(상태) 3개 넣기

1. Project 창에서 **Characters_Matt** 왼쪽의 작은 화살표를 눌러 펼칩니다. 애니메이션 파일(▶ 모양 아이콘)이 여러 개 보여요.
2. 아래 3개를 Animator 창으로 하나씩 끌어다 놓습니다.

    | 끌어올 애니메이션 | 바꿀 이름 |
    | --- | --- |
    | `CharacterArmature` **\|** `Idle_Gun` | `Idle` |
    | `CharacterArmature` **\|** `Run_Gun` | `Run` |
    | `CharacterArmature` **\|** `Death` | `Death` |

3. 각 상태를 클릭하고 Inspector 맨 위에서 이름을 위 표처럼 바꿉니다.
4. **Idle**이 주황색이 아니면, Idle을 우클릭 → **Set as Layer Default State** 를 누릅니다. 주황색 상태가 게임 시작할 때 첫 동작이에요.

### 7-3. 파라미터 만들기

파라미터는 Animator에게 보내는 **신호**예요. 나중에 코드가 이 값을 바꾸면 동작이 바뀌어요.

1. Animator 창 왼쪽 위의 **Parameters** 탭을 누릅니다.
2. **+** 버튼 → **Float** 를 누르고 이름을 `Speed` 로 정합니다. (움직이는 빠르기)
3. **+** 버튼 → **Bool** 을 누르고 이름을 `Dead` 로 정합니다. (죽었는지 아닌지)

!!! warning "대소문자까지 똑같이"
    `speed` 나 `SPEED` 라고 쓰면 다른 이름이에요. 2주차 코드에서 `Speed`, `Dead` 로 부를 거예요.

### 7-4. 전이(화살표) 만들기

**① Idle → Run** (움직이기 시작하면 달리기)

1. **Idle** 을 우클릭 → **Make Transition** → **Run** 을 클릭합니다. 화살표가 생겨요.
2. 화살표를 클릭하고 Inspector에서 아래처럼 설정합니다.
    - **Has Exit Time** : 체크 끄기
    - **Settings** 를 펼쳐서 **Transition Duration** : `0.1`
    - 맨 아래 **Conditions** 의 **+** → `Speed` / `Greater` / `0.1`

![Has Exit Time 끄기](images/week01/transition_has_exit_time.png){ width="420" }
/// caption
주황색 네모 안의 **Has Exit Time** 체크를 꼭 꺼 주세요.
///

**② Run → Idle** (멈추면 서 있기)

1. **Run** 을 우클릭 → **Make Transition** → **Idle** 을 클릭합니다.
2. **Has Exit Time** 끄기, **Transition Duration** `0.1`, **Conditions** : `Speed` / `Less` / `0.1`

**③ Any State → Death** (언제든 죽으면 쓰러지기)

1. **Any State** 를 우클릭 → **Make Transition** → **Death** 를 클릭합니다.
2. **Has Exit Time** 끄기, **Conditions** : `Dead` / `true`
3. **Settings** 를 펼쳐서 **Can Transition To Self** 체크를 끕니다.

!!! gif "GIF 자리 : 전이 만들기"
    Idle 우클릭 → Make Transition → Run 클릭 → Inspector에서 Has Exit Time 끄기 → Conditions 추가까지 녹화해서 넣어 주세요.
    파일 이름 예시 : `images/week01/make_transition.gif`

??? question "왜 Has Exit Time 을 끄나요?"
    Has Exit Time 이 켜져 있으면 "지금 동작이 **끝날 때까지 기다렸다가** 넘어가기" 가 돼요.
    그러면 키를 눌러도 한참 뒤에야 뛰기 시작해서 게임이 답답해져요. 바로바로 바뀌어야 하니까 꺼 줍니다.

??? question "Can Transition To Self 는 뭔가요?"
    Any State 에는 **Death 자신도 포함**돼요. 이 체크가 켜져 있으면 쓰러지는 중에도 계속 "Death 로 가라!" 가 실행돼서
    **쓰러지는 동작이 처음부터 계속 반복**돼요. 그래서 꺼 줍니다.

### 7-5. 캐릭터에 연결하기

1. Hierarchy에서 **Characters_Matt** 를 선택합니다.
2. Inspector의 **Animator** 컴포넌트에서 **Controller** 칸에 `PlayerAnimator` 를 끌어다 놓습니다.
3. 같은 곳의 **Apply Root Motion** 체크를 끕니다.

!!! question "Apply Root Motion 은 왜 끄나요?"
    켜져 있으면 애니메이션이 캐릭터를 **직접 움직여 버려요.** 우리는 2주차에 **코드로** 움직일 거라서 꺼 둡니다.

---

## 8. Play 모드에서 테스트하기

코드 없이도 Animator 창에서 신호를 직접 바꿔서 테스트할 수 있어요.

1. 위쪽 **▶ Play** 버튼을 누릅니다.
2. Hierarchy에서 **Characters_Matt** 를 선택한 채로 **Animator 창**을 봅니다. 지금 재생 중인 상태에 파란 막대가 움직여요.
3. **Parameters** 탭에서 아래처럼 바꿔 봅니다.

| 해 볼 것 | 결과 |
| --- | --- |
| `Speed` 를 `1` 로 | 달리기 |
| `Speed` 를 `0` 으로 | 다시 서 있기 |
| `Dead` 체크 | 쓰러지기 (한 번만!) |

![Idle, Run, Death 결과](images/week01/poses.png)

!!! gif "GIF 자리 : 파라미터 테스트"
    Play 중에 Speed 값을 바꾸고, Dead 를 체크하는 장면을 녹화해서 넣어 주세요.
    파일 이름 예시 : `images/week01/parameter_test.gif`

!!! success "확인"
    Speed 를 바꾸자마자 바로 동작이 바뀌고, Dead 를 체크하면 한 번만 쓰러지면 성공이에요!

---

## 9. 저장하기

1. ▶ 버튼을 다시 눌러 Play 모드를 끕니다. (Play 중에 바꾼 건 저장되지 않아요!)
2. ++ctrl+s++ 를 누르고 `Assets/Scenes` 폴더에 `Week01` 이라는 이름으로 저장합니다.

---

## 문제가 생겼어요

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| 캐릭터가 하얗게 보여요 | 에셋이 제대로 안 들어옴 | 3번을 다시 하고, Import 창에서 아무것도 끄지 않았는지 확인 |
| 소품이 사라졌어요 | 안쪽 모델의 Scale 을 1로 바꿈 | 안쪽 모델 Scale 을 `100, 100, 100` 으로 되돌리기 |
| Speed 를 바꿔도 한참 뒤에 바뀌어요 | Has Exit Time 이 켜져 있음 | 화살표마다 Has Exit Time 끄기 |
| 쓰러지는 동작이 계속 반복돼요 | Can Transition To Self 가 켜져 있음 | Any State → Death 화살표의 Settings 에서 끄기 |
| 달리다가 멈춰 버려요 | 애니메이션 반복 설정이 꺼짐 | 선생님께 말해 주세요 (에셋 설정 문제) |
| 캐릭터가 제자리를 벗어나요 | Apply Root Motion 이 켜져 있음 | Animator 컴포넌트에서 끄기 |
| Animator 창에 아무것도 안 보여요 | 캐릭터를 선택하지 않음 | Play 중에 Hierarchy 에서 캐릭터 선택 |
| 총이 여러 개 겹쳐 보여요 | 무기 정리를 안 함 | 6-2 다시 하기 |

---

## 도전 미션

다 끝낸 친구들은 도전해 보세요!

- [ ] **캐릭터 바꾸기** : Lis, Sam, Shaun 중 하나를 꺼내서 같은 `PlayerAnimator` 를 연결해 보세요. 그대로 움직일까요?
- [ ] **무기 바꾸기** : SMG 대신 `Rifle` 이나 `Shotgun` 을 켜 보세요.
- [ ] **인사 동작 추가** : `CharacterArmature|Wave` 를 끌어와 `Wave` 상태를 만들고, Bool 파라미터 `Hello` 가 켜지면 손을 흔들게 만들어 보세요.
- [ ] **좀비 구경** : `Zombie_Basic` 을 꺼내서 어떤 애니메이션들이 있는지 펼쳐 보세요. (6주차에 쓸 거예요)

---

## 오늘 배운 말

| 단어 | 뜻 |
| --- | --- |
| **Transform** | 물체의 위치(Position), 회전(Rotation), 크기(Scale) |
| **Layer** | 물체에 붙이는 종류 이름표 |
| **Animator Controller** | 캐릭터의 동작 지도 |
| **상태 (State)** | 동작 하나 (Idle, Run, Death) |
| **전이 (Transition)** | 한 동작에서 다른 동작으로 넘어가는 화살표 |
| **파라미터 (Parameter)** | Animator 에게 보내는 신호 (Speed, Dead) |

## 다음 주 예고

다음 주에는 **WASD 키로 캐릭터를 움직이는 코드**를 짜요. 움직이는 빠르기를 오늘 만든 `Speed` 에 넣어 주면, **걸을 때 저절로 달리기 동작**이 나오게 됩니다!
