# 시댄스 제작 가이드

**무엇을 보게 할지 정하고, 그 순간에 맞춰 카메라를 둔다.**  
한 장면을 떠올리는 단계부터 프롬프트 작성, 다음 클립 연결, 실패한 장면 수정까지 한 문서에서 진행한다. 별도 프로그램이나 노트 보관함 없이 읽을 수 있다.

[바로 쓰는 지시문](#start) · [장면 설계](#plan) · [참조 배정](#refs) · [프롬프트 문법](#write) · [카메라와 빛](#camera) · [촬영 질감](#looks) · [특수 연출](#recipes) · [완성 예문](#examples) · [검수와 수정](#review)

이 글은 개인 연출 노트에서 반복해서 쓰던 판단 기준을 정리한 것이다. 시간과 분량은 작업 예시다. 실제로 쓸 수 있는 길이와 입력 방식은 선택한 제작 화면에서 확인한다. 아래 예문은 설명을 위해 새로 썼다.

<a name="start"></a>
## 바로 쓰는 지시문

아래 문단을 복사한 뒤 마지막 줄에 만들고 싶은 장면을 한두 문장으로 적는다.

```text
너는 영상 연출자다. 내가 말한 장면을 시댄스용 프롬프트 한 편으로 완성해 줘.
관객이 처음 볼 것과 마지막에 알아챌 것을 정해. 원테이크와 멀티컷 중 장면에 맞는 하나를 골라.
참조가 있으면 지정한 역할과 첫 구도를 지켜. 시점 높이, 화면에서 잘리는 위치, 빛이 오는 쪽과 소품 상태를 정해.
시간 구간마다 카메라를 먼저 설명하고 다음 문장에 주된 행동 하나를 써. 그 행동으로 달라지는 물체, 빛이나 소리를 이어 줘.
감정을 눈길, 손의 멈춤, 체중 이동처럼 화면에 보이는 단서로 바꿔. 끝에 남는 구도와 움직임까지 정해.
설명은 한국어, 생성용 본문은 기본 영어로 써. 한국어 대사는 원문을 유지해. 대안 나열 없이 복사할 완성문 하나를 줘.
여러 클립이면 공통 조건을 각각에 넣어 따로 써도 되게 해. 수정할 때는 마지막 채택본에서 지적한 부분만 바꿔.
전체 시간이 맞는지, 화면 밖 동작을 요구하지 않는지, 카메라와 참조가 충돌하지 않는지 확인한 뒤 답해.
장면 — 여기부터 내 요청을 적는다.
```

**처음 시도한다면**　“새벽 세탁소. 기다리던 사람이 온 줄 알고 문 쪽을 보는 순간만 6초, 대사 없이.” 이 정도로 시작해도 된다. [완성 예문 A](#example-a)에서 한 줄이 어떻게 6초가 되는지 볼 수 있다.

| 지금 하려는 일 | 먼저 볼 곳 |
|---|---|
| 이미지 한 장을 움직이기 | [첫 화면을 보존하는 법](#refs) → [원테이크](#single) |
| 인물 둘의 대화와 리액션 | [멀티컷](#multi) → [대화 예문](#example-b) |
| 여러 클립에서 같은 인물과 제품 유지 | [참조 역할표](#refs) → [연결 예문](#example-c) |
| 댄스·루프·합성·그림체 변환 | [장면별 제작법](#recipes) → [변주 예문](#example-d) |
| 잘 나온 결과의 일부만 고치기 | [처음 틀어진 지점 찾기](#review) |

<a name="plan"></a>
## 1. 한 장면을 설계하는 순서

### 처음과 끝을 한 줄로 잇는다

“여자가 기뻐한다”라고 쓰면 표정과 동작을 전부 새로 결정해야 한다. “문종이 울리자 접던 수건의 모서리를 맞추지 못한 채 고개를 든다”라고 쓰면 타이밍과 행동, 남는 흔적이 동시에 정해진다.

| 결정할 것 | 세탁소 예시 |
|---|---|
| 시작 화면 | 접던 수건 위에 두 손. 창문에 비친 문이 오른쪽에 있다. |
| 관객이 알아챌 것 | 기다리던 방문객을 반긴다. 방문객은 화면 밖에 둔다. |
| 변화의 계기 | 문종 소리 뒤로 바깥빛이 테이블에 길게 번진다. |
| 주된 행동 | 손이 멎고 시선이 오른쪽으로 올라간다. |
| 끝에 남길 것 | 입꼬리가 겨우 올라온다. 어긋난 수건 모서리가 화면 아래 남는다. |

**결정 순서**　피사체와 행동 → 장소와 거리 → 카메라 위치와 이동 → 광원과 그림자 → 촬영 질감 → 필요한 소리. 여러 장면이면 먼저 클립 경계를 정한다. 장면을 고른 뒤 각 시간 구간을 쓸 때는 카메라부터 시작한다.

### 한 번에 찍을지, 잘라 보여 줄지

- **원테이크**는 손이 닿는 순간, 뒤늦게 바뀌는 표정, 끊기지 않는 이동처럼 과정 자체가 중요할 때 쓴다. 같은 시점에서 시간만 나눈다.
- **멀티컷**은 넓은 공간, 아주 작은 단서, 그걸 본 사람의 반응처럼 관객이 새 위치에서 봐야 할 정보가 있을 때 쓴다. 각 컷이 보여 줄 새 정보를 한 가지로 정한다.
- **별도 클립**은 장소나 인물이 바뀌거나 한 부분만 다시 뽑아야 할 때 쓴다. 한 클립이 실패해도 채택한 다른 장면을 보존할 수 있다.

| 연습 길이 | 시간 배분 | 화면에서 일어나는 일 |
|---|---|---|
| 4초 인서트 | 1 + 2 + 1초 | 손가락이 걸림 → 고리가 당겨짐 → 금속이 살짝 떨림 |
| 6초 반응 | 2 + 2 + 2초 | 일상 동작 → 계기 → 표정이 남음 |
| 10초 대화 | 3 + 2 + 5초 | 말하는 사람 → 단서 → 듣는 사람의 선택 |
| 15초 긴 호흡 | 3 + 3 + 3 + 6초 | 위치 설명 → 접근 → 접촉 → 변화와 여운 |

시간 구간이 바뀌어도 원테이크에서는 카메라 위치가 이어진다. 한 구간에 고개 돌리기, 일어서기, 문 열기, 바깥으로 달리기가 몰렸다면 가장 중요한 접점에서 나눈다.

### 콘티부터 필요할 때

한 칸에 한 순간만 그린다. 4개 장면은 2 × 2, 6개는 3 × 2처럼 순서가 바로 보이는 배열을 쓴다. 칸에는 **시간, 숏 크기, 그림, 동작 한 줄, 다음 칸으로 이어질 단서**를 적는다. 생성용 본문과 콘티의 번호·라벨은 분리한다.

구도가 어렵다면 회색 도형으로 인물의 머리와 몸, 소품, 바닥을 먼저 잡는다. 시선이 향하는 점과 손이 닿을 점을 표시한다. 시작과 도착 자세 두 장을 나란히 보면 팔이 몸을 관통하거나 카메라가 갑자기 반대편으로 넘어가는 구간을 일찍 발견할 수 있다.

<a name="refs"></a>
## 2. 참조에 맡길 역할을 나눈다

참조를 붙이기 전에 **어느 특징을 가져와야 하는지** 한 줄씩 정한다. 아래 번호는 제작 메모용이다. 실제 입력창에서는 사용 중인 도구가 지정한 참조 이름에 대응시킨다.

| 참조 | 가져올 것 | 다른 자료와 충돌할 때 |
|---|---|---|
| 이미지 1 · 인물 | 눈매, 헤어 윤곽, 체형 | 피부에 섞인 필름 입자나 배경은 촬영 질감에 넘긴다. |
| 이미지 2 · 의상과 소품 | 재질, 단추, 손잡이 위치, 수량 | 사람이 달라도 의상과 소품의 형태만 받는다. |
| 이미지 3 · 시작 프레임 | 인물 크기, 잘리는 위치, 시점, 배경 기준점 | 여기에서 출발할 수 있는 이동만 지시한다. |
| 영상 1 · 움직임 | 자세 변화, 박자, 이동 경로 | 상체만 담은 자료라면 발의 동작과 바닥 전체를 요구하지 않는다. |
| 이미지 4 · 화풍 | 선의 굵기, 명암 단계, 질감 | 인물의 자세나 배치까지 따라가지 않게 적용 대상을 적는다. |

**여러 클립의 번호는 계속 유지한다.** 특정 인물이 빠진 장면에서도 그 번호를 다른 사람에게 넘기지 않는다. 실제 도구가 업로드 순서에 따라 번호를 다시 매기면 제작 메모와 화면의 대응표를 갱신한다. 입력하지 않은 참조를 본문에서 호출하지 않는다.

### 자주 생기는 충돌 세 가지

1. **첫 그림과 움직임의 거리가 다르다.** 첫 그림이 얼굴 클로즈업이고 동작 자료가 전신이면 어느 쪽의 구도를 따를지 정한다. 안무가 중요하면 시작 그림을 동작 자료의 거리로 다시 잡는다.
2. **뎁스 영상에 보이지 않는 것을 주문했다.** 뎁스는 자세 외에 거리와 프레이밍 단서도 준다. 첫 장·중간·끝을 보고 실제 재생 시간과 잘리는 위치를 확인한다. 허리 위 숏에 넓은 광장과 발밑의 물보라까지 요구하면 주된 안무가 작아질 수 있다.
3. **그림체만 바꾸는데 동작까지 바뀐다.** 원본 영상에 타이밍·이동·카메라를 맡기고 목표 이미지에는 선과 색을 맡긴다. 충돌이 남으면 원본의 첫 자세를 목표 화풍으로 맞춘 기준 그림부터 검토한다.

**다음 클립 연결**　그대로 이어지는 동작이면 직전 끝 프레임에서 손 위치·몸의 속도·이동 방향을 적는다. 새 거리에서 이어진다면 기존 컷 중 높이와 각도가 가장 가까운 프레임을 구도 기준으로 쓴다. 걷는 사람은 다음 클립의 첫 순간에도 이미 체중을 옮기는 중이어야 한다. 장소가 바뀐다면 앞 컷의 출발 동작과 다음 컷의 도착 반응을 맞춘다.


<a name="write"></a>
## 3. 복사할 본문을 쓴다

**공통 조건**은 장면마다 같은 문장으로 반복한다. **시간 구간**에는 그때 바뀌는 것만 넣는다. 한 구간을 “카메라가 어디서 본다. 인물이 무엇을 한다. 주변이 어떻게 반응한다.”의 세 문장으로 쓰면 카메라의 움직임과 인물의 움직임이 분리된다.

<a name="single"></a>
### 원테이크 틀

```text
[Duration] seconds, [aspect ratio]. One continuous shot.
[Subject and setting]. [Camera height, crop and two spatial anchors].
[Direction and softness of light]. [Color and capture texture].

0–[a]s. [Starting view]. [Action already in progress]. [Small physical response].
[a]–[b]s. [Camera holds or makes one motivated move]. [Main change]. [Visible consequence].
[b]–[end]s. [Arrival framing]. [Residual gesture]. [What remains in frame].

Sound. [Room tone]. [One timed sound that matters].
```

연속성이 특히 중요할 때만 `No cuts. No scene transitions.`를 첫 선언에 덧붙인다. 나머지는 원하는 상태를 직접 쓴다. 예를 들어 “카메라가 뒤로 빠지지 않게”는 `The lower edge stays just below her elbows throughout.`처럼 프레임 경계로 정한다.

<a name="multi"></a>
### 멀티컷 틀

```text
[Duration] seconds, [aspect ratio]. [Visual treatment shared by all shots].
[Who stands on each side, their eyelines, the fixed light source and prop state].

Shot 1, 0–[a]s. [Height and framing]. [Setup action]. [Exit cue].
Shot 2, [a]–[b]s. [New camera position and scale]. [Detail revealed]. [Cut cue].
Shot 3, [b]–[end]s. [Reaction framing on the same side of the axis]. [Choice and settling motion].

Sound. [Sound that bridges the cut and the moment it ends].
```

컷이 바뀔 이유가 있어야 한다. 같은 크기의 비슷한 숏을 반복하기 전에 위치·정보·감정 중 무엇이 달라지는지 본다. 원테이크 선언을 이 형식에 넣지 않는다. 두 형식 모두 마지막 줄에 관성적으로 `CUT`을 붙이거나 정지 화면을 요구하지 않는다.

### 길이를 줄이는 순서

긴 본문은 공백과 줄바꿈을 포함해 **4,000자 안쪽**을 편집 기준으로 삼는다. 짧은 클립은 필요한 만큼만 쓴다. 입력창이 바이트를 센다면 UTF-8 바이트 수도 별도로 확인한다.

중복 형용사 → 막연한 품질 수식어 → 이미 참조에 보이는 배경 나열 → 두 번째 카메라 이동 → 보조 동작 → 추상적인 감정 설명 순으로 덜어낸다. **시간, 주인공, 손의 접점, 참조의 역할, 광원 방향, 도착 구도**는 끝까지 남긴다.

<a name="camera"></a>
## 4. 시점과 빛으로 감정을 만든다

### 렌즈 숫자를 쓰기 전에

카메라의 높이, 피사체와의 거리, 프레임이 몸을 자르는 위치, 움직이지 않는 배경 기준점 두 개를 정한다. “50mm”만으로는 카메라가 어디 놓였는지 알 수 없다.

| 관객이 느낄 것 | 시점과 크기 | 움직임을 어디까지 줄까 |
|---|---|---|
| 눈앞에서 나를 알아보는 순간 | 상대의 눈높이, 얼굴 가까이 | 초점이 옮겨가고 눈꺼풀이 잠깐 멎는 정도 |
| 말하기 전에 망설임 | 가슴 위 미디엄, 손이 화면 아래 걸림 | 상체가 조금 기울고 손이 물건을 다시 놓음 |
| 인물이 공간에 눌리는 느낌 | 높은 위치에서 내려다보고 바닥 여백을 크게 | 한 걸음 뒤로 물러날 때 빈자리가 커짐 |
| 등장하는 순간의 존재감 | 허리 아래에서 올려다보고 뒤쪽 수직선을 남김 | 프레임을 가리던 앞 물체가 비켜 인물이 드러남 |
| 몸 전체의 리듬 | 발끝과 머리 위 여유가 있는 와이드 | 발이 닿고 체중이 실리는 순간까지 보임 |
| 제품의 실제 사용감 | 접점 높이의 근접 숏, 모서리를 기준점으로 | 누름, 변형, 복원이 한 순서로 읽힘 |

**주관 시점**에서는 누구의 눈인지와 앉았는지 서 있는지를 함께 쓴다. **두 사람의 대화**에서는 A가 화면 왼쪽에서 오른쪽을 보고 B는 반대로 본다. 둘을 잇는 선의 한쪽에서만 촬영한다. 축을 넘으려면 이동 과정이나 새 위치를 알려 주는 넓은 화면을 먼저 둔다.

### 카메라 이동을 고르는 질문

| 필요한 변화 | 방법 | 도착할 곳 |
|---|---|---|
| 손의 결정을 크게 읽혀야 한다 | 천천히 접근 | 손끝과 물체의 접점이 화면 중앙을 차지한다. |
| 뒤늦게 공간의 의미를 밝혀야 한다 | 서서히 후퇴 | 처음에는 안 보이던 빈 의자가 프레임에 들어온다. |
| 사람이 움직여도 거리를 지켜야 한다 | 나란히 따라가기 | 인물 크기는 같고 앞뒤 배경의 속도만 달라진다. |
| 같은 자리에서 정보의 우선순위만 바뀐다 | 고정 후 초점 이동 | 가까운 손에서 멀리 있는 반응으로 선명도가 옮겨간다. |
| 관객이 먼저 단서를 발견해야 한다 | 고정 | 인물보다 앞서 유리 반사에 변화가 보인다. |

### 광원 하나를 정한 뒤 나머지를 맞춘다

- **노을 역광**　낮은 해를 인물 뒤 한쪽에 둔다. 머리카락 가장자리만 따뜻하게 뜨고 얼굴 앞은 하늘 반사광으로 읽힌다.
- **한낮의 강한 햇빛**　바닥 그림자는 짧고 윤곽이 또렷하다. 밝은 벽이 턱 아래로 약한 빛을 돌려준다.
- **얇은 틈새 빛**　문틈에서 나온 한 줄기가 눈을 스치고 반대 뺨은 어둠에 남는다. 몸이 움직일 때 빛의 띠는 공간에 고정한다.
- **부드러운 인물 조명**　카메라 한쪽의 넓은 면광원이 이마에서 뺨으로 이어진다. 반대편 명암과 작은 피부 결을 남긴다.
- **비 오는 야간**　멀리 있는 간판 색과 젖은 바닥의 반사를 맞춘다. 지나가는 물체가 빛을 가릴 때만 밝기가 변한다.
- **제품 촬영**　유광 재질은 반사 띠의 폭과 이동을, 무광 재질은 표면의 밝기 차를, 유리는 양쪽 가장자리와 배경이 굴절되는 위치를 정한다.

<a name="looks"></a>
## 5. 같은 장면의 촬영 질감만 바꾸는 법

아래에서 한 줄을 골라 기존 촬영 문장과 교체한다. **질감만 비교할 때는** 인물·동작·시간·카메라와 광원을 고정한다. 마지막 열에 이동이나 조명이 적혀 있다면 기존 장면과 맞는 경우에만 그 예문을 쓴다. 각 문장은 새로 쓴 예시다.

| 원하는 질감 | 본문에 넣을 한 줄 | 함께 고려할 요소 |
|---|---|---|
| 16mm 광고 | Fine grain moves over warm midtones, with a soft glow along the brightest edges of the glass. | 필름 입자와 밝은 윤곽 |
| 관찰 다큐 | The operator finds the subject a fraction late and settles into a quiet shoulder-height frame. | 뒤따라가는 카메라 |
| 정돈된 35mm 드라마 | The face stays finely resolved as the background falls into restrained, rounded highlights. | 초점 범위 |
| 옛 가정용 캠코더 | A small exposure step follows the turn toward the window, and bright reds bleed slightly at their edges. | 자동 노출 변화 |
| 소형 디지털카메라 | Direct flash catches the near cheek and fingers while the back wall drops quickly into shadow. | 직접 플래시 |
| 휴대폰으로 찍은 야간 공연 | A passing stage light briefly clips the cheek; the performer stays readable against the moving crowd. | 무대 조명과 노출 |
| 셔터가 느린 스냅 | The face settles into focus just as the moving sleeve leaves a short translucent trail. | 움직임에 따른 잔상 |
| 즉흥적인 일상 기록 | A nearby shoulder clips the edge of the frame and the operator makes one small correction. | 가림과 재구도 |
| 밝은 여름 콜라주 | Sunlit whites and cool open shadows carry across cuts linked by the same patch of yellow. | 컷 연결과 색 |
| 필름 뷰티 | A broad highlight rolls gently across the cheek, leaving fine skin texture in the half-light. | 넓은 광원 |
| 거친 산업 공간 | Cool overhead strips break into narrow reflections along rubbed metal and painted concrete. | 천장 조명과 반사 |
| 무대 직캠 | The view rises just above the audience and follows the performer in one restrained arc. | 높은 시점과 추적 |

**실사 얼굴 점검**　눈동자와 반사광의 위치, 눈을 깜박이는 순간, 입꼬리 좌우 차이, 턱과 목의 연결, 잔머리의 경계가 시간에 따라 어떻게 변하는지 본다. 피부가 매끈하게 떠 보이면 과도한 수식어부터 덜고 뺨의 중간 밝기와 그림자 경계를 다시 쓴다.


<a name="recipes"></a>
## 6. 장면별 제작법

### 음악에 맞춘 안무

박자 하나의 길이는 `60 ÷ BPM`초다. 120 BPM이면 한 박은 0.5초, 4박은 2초다. 매 박을 새 컷으로 만들기 전에 4박의 동작을 한 문장으로 묶는다. 첫 화면에서 이미 움직이게 하고, 준비 → 체중 이동 → 강조 → 반동이 이어지게 한다. 손목의 강조와 큰 카메라 회전이 겹치면 둘 중 하나를 약하게 한다.

### 거의 정지한 뮤직비디오

인물은 호흡과 시선만, 주변에서는 커튼이나 물결 하나만 움직인다. 카메라를 매우 느리게 옮길 때에는 가까운 물체와 먼 배경의 겹침이 조금 달라지도록 한다. 컷이 멎어 보이면 표정을 크게 만들기 전에 바람이나 광원의 미세한 변화를 넣는다.

### 끊김 없는 반복

도입과 반복 구간을 따로 설계한다. 반복은 동작이 방향을 바꾸는 순간에서 시작하면 양 끝을 맞추기 쉽다. 첫 프레임과 끝 프레임의 위치에 더해 속도, 배경 밝기, 머리카락과 그림자의 위상까지 본다. 세 번 연속 재생해 이음매를 찾는다. 같은 프레임이 두 번 걸리면 편집에서 겹친 한 장을 정리한다.

### 실사와 그림을 한 화면에 놓기

실제 공간에는 카메라·광원·그림자 규칙을 준다. 그림 캐릭터에는 선의 두께·색면·표정 변화 규칙을 따로 준다. 유리컵 뒤를 지날 때 캐릭터가 가려지는 순서, 바닥에 닿을 때 생기는 작은 그림자처럼 둘의 접점을 한 가지 넣는다. 화면 전체가 만화풍으로 바뀌면 그림체를 적용할 대상을 문장의 주어로 다시 쓴다.

### 손그림 효과와 전환

| 효과 | 시작 신호 | 사라지는 조건 |
|---|---|---|
| 손끝 잉크선 | 손이 탁자를 스침 | 손이 떨어진 뒤 꼬리부터 짧아짐 |
| 같은 모양으로 컷 잇기 | 원형 컵이 화면 중앙을 채움 | 다음 장면에서 같은 위치의 둥근 창으로 바뀜 |
| 가림 전환 | 가까운 물체가 렌즈를 채움 | 다음 장면에서 같은 방향으로 빠져나감 |
| 낮은 시점에서 위로 재구도 | 신발이 멎음 | 시선이 닿는 높이에서 카메라도 멎음 |
| 짧은 몽타주 | 박자에 맞춰 재질이나 동작 하나씩 교대 | 가장 중요한 접점에서 길게 머묾 |

### 여러 사람과 대사

말을 하는 사람, 그 말을 듣는 사람, 배경 인물의 행동량을 구분한다. 배경에는 숨과 작은 자세 변화만 둔다. 반응할 한 명과 그 순간을 지정한다. 대사는 말하는 사람과 화면 안팎을 표시하고, 입을 맞출 구간과 듣는 사람의 침묵을 분리한다. 한국어 대사가 있으면 먼저 소리 내어 읽어 길이를 잡는다.

### 시리즈와 광고

제품의 개수, 액체의 높이, 상표가 향한 방향, 누가 어느 손으로 잡았는지를 매 클립 시작 전에 대조한다. 장점은 “좋다”라는 단어 대신 수증기가 맺히는 위치, 표면이 복원되는 시간, 빛이 통과하는 모양으로 보여 준다. 후반 문구가 들어갈 자리는 처음부터 비운다. 편집할 때 연결할 수 있도록 마지막 동작 다음에 짧은 여운을 남긴다.

<a name="examples"></a>
## 7. 바로 복사하는 완성 예문

<a name="example-a"></a>
### A · 6초 원테이크 — 세탁소 문종

한 번의 시선 변화만으로 방문객을 짐작하게 한다. 프레임에 수건이 끝까지 남아야 한다.

```text
Six seconds, 16:9, one continuous shot. A quiet laundromat before sunrise.
At standing eye level, frame an adult attendant from the waist up. A folded towel touches the bottom edge. The entrance is reflected in the window at screen right. Cool dawn light meets a warm strip of light above the folding table.

0–2s. The camera holds. She is already lining up two corners of a white towel. The cotton slides softly over the table.
2–4s. The framing stays level. A door chime rings once. Her fingertips stop a little short of the corner as a band of blue light crosses the towel.
4–6s. Stay with the same view. Her eyes lift toward screen right. A small smile forms, with the uneven corners still visible below her hands.

Sound. A low dryer hum continues under the single door chime.
```

<a name="example-b"></a>
### B · 10초 멀티컷 — 어느 쪽으로 갈까

두 사람의 화면 좌우를 유지하면서 지도와 표정을 번갈아 보여 준다.

```text
Ten seconds, 16:9, three shots in a quiet station café. Two adults sit across a narrow table. The woman in olive stays screen left looking right. The man in navy stays screen right looking left. A single folded map lies between them. Morning light comes from the windows on the left.

Shot 1, 0–3s. Eye-level medium shot over his near shoulder. She looks up from the map and says softly in Korean, “바다 보러 갈래?” Her index finger rests on the fold.
Shot 2, 3–5s. Close insert from the same side of the table. Her fingertip opens the fold, revealing a blue coastline. The paper springs up at the edge.
Shot 3, 5–10s. A tight reverse angle stays on his side of the frame, with her sleeve soft at the left edge. His eyes travel from the map back to her. He smiles and answers in Korean, “지금 가자.” He reaches for his coat.

Sound. The rustle of paper trails into the last shot. Distant station ambience stays soft beneath both voices.
```

<a name="example-c"></a>
### C · 두 클립 연결 — 유리컵의 물결

각각 따로 복사해도 컵·빛·배경과 손의 위치가 전달되도록 공통 문장을 반복했다. 클립 A의 끝 프레임을 클립 B의 구도 기준으로 삼는다.

**클립 A · 5초**

```text
Five seconds, 4:5, one continuous tabletop shot.
One straight-sided clear glass, half full of water, sits on a dark oak table. A narrow window on the left makes a white stripe on the glass. A blue tile seam stands just to its right. From just above the rim, the camera looks slightly down at the water surface.

0–2s. Hold the glass at center. An adult's right hand enters from screen right, a round ice cube held just above the rim.
2–5s. Keep the rim at the same height. The fingers release the cube. It breaks the surface and the first ring widens toward the glass wall. The fingers are still visible above the right edge of the rim.

Sound. One clean clink over a quiet room tone.
```

**클립 B · 5초**

```text
Five seconds, 4:5, one continuous tabletop shot.
One straight-sided clear glass, half full of water, sits on a dark oak table. A narrow window on the left makes a white stripe on the glass. A blue tile seam stands just to its right. From just above the rim, the camera looks slightly down at the water surface.

0–2s. Open on the ring already spreading from a single round ice cube. The right hand is withdrawing to screen right. The ring reaches the glass wall.
2–5s. Ease forward until the rim nearly spans the frame. The cube rocks once and settles. The reflected stripe straightens as the water grows still.

Sound. The last trace of the clink fades into quiet room tone.
```

<a name="example-d"></a>
### D · 8초 댄스 — 어깨에서 손목까지

120 BPM, 16박을 네 구간으로 묶는다. 상체 동작을 읽을 수 있는 거리를 유지한다.

```text
Eight seconds, vertical 9:16, one continuous rehearsal take at 120 BPM.
An adult dancer in a loose blue shirt is framed from the hips up against a warm gray wall. The camera stays at chest height. Soft side light draws a narrow highlight along the sleeve.

0–2s, beats 1–4. Hold the frame. The dancer is already shifting weight, letting one shoulder rise and drop on beat four.
2–4s, beats 5–8. Follow the torso slightly to the right. The elbow carries the motion outward, with the cuff trailing behind.
4–6s, beats 9–12. Keep the same crop. The wrist completes the arc and stops on beat twelve. The fabric continues for a fraction of a beat.
6–8s, beats 13–16. Settle back to center. The dancer draws the hand in and lands the final accent with a small lift of the chin.
```

### E · 4초 루프 — 작업실의 추

출발점과 도착점에 더해 방향이 바뀌는 순간의 속도까지 지정한다.

```text
Four seconds, 1:1. A locked close view of a small brass pendulum in a sunlit workshop. The pivot stays at top center. A fixed patch of warm light falls on the pale wall.

0–2s. Begin at the left turning point, momentarily still. The pendulum accelerates through center, slows toward the right, then returns to the same left turning point.
2–4s. Repeat the same full swing at the same amplitude. The shadow follows the brass weight across the wall. End at the left turning point, at the same instant of stillness as the opening.
```

### F · 6초 합성 — 종이 새와 실제 책상

```text
Six seconds, 16:9. One continuous view of a real wooden desk seen from slightly above. A ceramic pot stands at the center. Afternoon light comes from screen left. The desk, pot and shadows keep their photographic texture.

0–2s. The camera holds. A small hand-drawn paper bird with a thin ink outline and flat ochre wings takes two hops toward the pot.
2–4s. Hold the same angle. The bird passes behind the pot. Its tail disappears at the left edge and its beak peeks out at the right.
4–6s. Stay close. The bird steps into the light and folds its wings. A small soft shadow settles under its feet. The ink outline belongs to the bird alone.
```


<a name="review"></a>
## 8. 검수하고 한 가지만 고친다

**재생 1회차**에는 소리를 꺼서 시선과 동작이 읽히는지 본다. **2회차**에는 소리를 켜고 계기와 반응의 순서를 본다. **3회차**에는 처음 어긋난 순간에서 멈춰 직전 화면과 비교한다.

| 증상 | 첫 번째 수정 | 남겨 둘 것 |
|---|---|---|
| 얼굴이 작아지고 배경이 커진다 | 하반신·바닥 묘사를 덜고 화면 아래쪽이 어디서 잘리는지 명시 | 인물과 시선 |
| 원테이크 도중 다른 장면이 끼어든다 | 숏 전환 표현을 걷고 다음 구간을 앞 구간의 도착 위치에서 시작 | 사건의 순서 |
| 인물 둘이 자리를 바꾼다 | 좌우와 시선 방향, 카메라가 머무는 축을 다시 적기 | 대사와 표정 |
| 카메라가 빙글 돌고 행동이 잘 안 보인다 | 가장 중요한 접촉 순간만 카메라 고정 | 동작의 속도와 크기 |
| 두 번째 클립이 정지 상태로 시작한다 | 첫 문장에 이미 진행 중인 속도·몸의 기울기·물체 상태를 적기 | 직전 도착 구도 |
| 얼굴이나 옷이 컷마다 달라진다 | 참조 번호와 공통 문장을 한 쌍씩 대조 | 이미 채택한 클립 |
| 손짓이 자꾸 끊긴다 | 짧은 동작 여러 개를 준비·접촉·반동으로 묶기 | 음악의 강조 박자 |
| 밤 장면에서 얼굴만 떠 보인다 | 광원 위치와 표면에서 돌아오는 약한 빛을 연결 | 인물의 표정과 거리 |
| 루프의 이음매가 튄다 | 첫 장과 끝 장에서 방향·속도·밝기를 한 항목씩 비교 | 카메라와 반복 길이 |
| 수정할수록 원래 느낌이 사라진다 | 마지막 채택본을 다시 열고 지적받은 문장만 교체 | 나머지 문장 전부 |

### 한 문장을 고친 예

**증상**　세탁소 장면의 끝에서 표정만 크게 잡혀 수건이 사라진다.

**교체할 구간**　마지막 2초만 아래 문장으로 바꾼다. 앞선 시간 구간과 소리는 그대로 둔다.

```text
4–6s. Keep both hands and the uneven towel corners in the lower third. Her gaze lifts toward screen right, and a restrained smile reaches her eyes while her fingertips stay in place.
```

**판정**　마지막 프레임에 두 손과 수건이 보이고 시선 변화도 읽히면 채택한다. 그다음에만 다른 변수로 넘어간다.

### 전달 직전 12항목

| 화면 | 인물과 동작 | 시간과 전달 |
|---|---|---|
| □ 형식과 화면비 | □ 피부·재질의 연속성 | □ 컷 사이 위치와 방향 |
| □ 촬영 질감 | □ 연기의 계기와 반응 | □ 시간 합계와 입력 길이 |
| □ 광원과 그림자 | □ 물리적 접촉과 반동 | □ 대사·환경음·효과음 |
| □ 색과 밝기의 기준 | □ 인물 크기와 여백 | □ 카메라 출발과 도착 |

**수정 메모**는 다섯 줄만 남긴다. 대화 전체나 원본 파일을 붙일 필요가 없다.

```text
채택한 버전  A
보존할 것    문종과 시선 타이밍
첫 오류      마지막 2초에 수건이 사라짐
이번 변경    아래쪽 프레임 경계를 손 위치로 지정
다음 확인    두 손과 표정이 한 화면에 남는가
```

공개 기법과 가상의 연습 장면으로 작성한 제작 지침이다. 실제 프로젝트에 적용할 때는 사용 권한이 확인된 자료와 승인된 작업 환경을 쓴다. 참조 원본, 개인 작업 기록, 계정 정보는 이 문서에 추가하지 않는다.
