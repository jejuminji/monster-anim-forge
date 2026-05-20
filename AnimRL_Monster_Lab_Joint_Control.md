# AnimRL Monster Lab: Joint Control 확장 방향

## 핵심 결론

관절 조인트를 RL로 조절하는 것은 가능하다.  
다만 처음부터 전신 관절을 직접 제어하는 방식은 난이도가 너무 높기 때문에 추천하지 않는다.

현실적인 방향은 다음 순서다.

```text
애니메이션 블렌딩 파라미터 제어
→ AimOffset / Spine Lean 제어
→ IK Target 제어
→ Additive Joint Correction
→ 전신 Joint Control
```

즉, RL이 바로 bone rotation을 직접 조절하는 것이 아니라, Unreal Animation Blueprint / Control Rig / IK 시스템에 들어갈 고수준 제어값을 출력하도록 설계한다.

---

## 프로젝트 방향

### AnimRL Monster Lab

AnimRL Monster Lab은 RL policy가 전투 상황을 관찰하고 Unreal Animation Blueprint 또는 Control Rig에 전달할 애니메이션 제어 파라미터를 출력하는 토이프로젝트다.

초기에는 BlendSpace와 Layered Blend 값을 제어하고, 이후 AimOffset, IK Target, Additive Joint Correction으로 확장한다.

전신 관절을 직접 제어하는 physics-based motion control은 장기 목표로 둔다.

---

## 가능한 제어 레벨

### 1. Blend Parameter Control

가장 먼저 구현할 단계다.

RL policy는 애니메이션 클립을 직접 생성하지 않고, AnimBP에 들어갈 블렌딩 값을 출력한다.

예시 action:

```json
{
  "locomotion_speed": 0.8,
  "turn_direction": -0.4,
  "attack_layer_weight": 0.6,
  "dodge_intensity": 0.0
}
```

Unreal 연결 예시:

```text
locomotion_speed → BlendSpace X축
turn_direction → strafing / turn blend
attack_layer_weight → Layered Blend per Bone
dodge_intensity → dodge additive pose 또는 montage blend
```

이 단계는 v0에 적합하다.

---

### 2. AimOffset / Spine Lean Control

두 번째 단계에서는 상체 방향과 기울기를 조절한다.

예시 action:

```json
{
  "aim_yaw": 0.3,
  "aim_pitch": -0.1,
  "spine_lean": 0.2,
  "head_look_weight": 0.7
}
```

목표:

```text
플레이어를 자연스럽게 바라보기
공격 방향과 상체 방향 맞추기
회피 시 몸을 뒤로 빼는 느낌 만들기
```

이 단계부터 관절 제어 느낌이 생긴다.  
하지만 bone rotation을 직접 제어하지 않고 AimOffset, additive pose, Control Rig 변수로 넘기는 방식이 안전하다.

---

### 3. IK Target Control

세 번째 단계에서는 손, 발, 무기, 시선 타깃을 조절한다.

예시 action:

```json
{
  "right_hand_ik_offset": [0.02, 0.0, 0.1],
  "weapon_aim_offset": [0.1, -0.05, 0.0],
  "left_foot_ik_offset": [0.0, 0.0, 0.03],
  "right_foot_ik_offset": [0.0, 0.0, -0.02]
}
```

Unreal에서는 Control Rig, IK Rig, FABRIK, Two Bone IK 등과 연결할 수 있다.

목표:

```text
무기 방향 보정
손 위치 보정
발 위치 보정
공격 또는 회피 자세 보정
```

이 방식은 관절을 직접 돌리는 것보다 훨씬 안정적이다.

---

### 4. Additive Joint Correction

네 번째 단계에서는 기존 애니메이션 위에 일부 관절 보정값을 얹는다.

예시 action:

```json
{
  "spine_twist": 0.2,
  "chest_pitch": -0.1,
  "shoulder_raise": 0.4,
  "elbow_bend_offset": 0.15
}
```

이 방식은 완전한 모션 생성이 아니라 기존 애니메이션을 보정하는 방식이다.

예시:

```text
기본 공격 애니메이션 재생
+ RL이 상체 기울기, 팔 보정, 시선 방향을 조절
```

이 단계에서는 자연스러움 보상이 중요하다.

필요한 reward / penalty:

```text
+ 플레이어를 잘 바라봄
+ 공격 방향과 무기 방향이 일치함
+ 회피 자세가 자연스러움

- 관절 회전 제한 초과
- 팔/몸통 뒤틀림
- 프레임마다 덜덜거림
- 발 미끄러짐
- 자기 몸 관통
```

---

### 5. Full Body Joint Control

전신 관절을 RL이 직접 제어하는 단계다.

예시 action:

```text
pelvis_rot_x
pelvis_rot_y
spine_01_rot
spine_02_rot
neck_rot
left_shoulder_rot
left_elbow_rot
right_shoulder_rot
right_elbow_rot
left_hip_rot
left_knee_rot
right_hip_rot
right_knee_rot
...
```

이 단계는 action dimension이 수십~수백 차원으로 커진다.

문제점:

```text
학습이 매우 불안정함
보상 설계가 어렵다
물리 시뮬레이션 없이는 자세가 쉽게 망가짐
물리 시뮬레이션을 넣으면 난이도가 크게 증가함
Unreal 실시간 적용과 안정화가 어렵다
```

따라서 v0~v3에서는 하지 않는다.  
장기 목표 또는 연구용 확장으로만 둔다.

---

## 권장 개발 순서

### v0: Blend Parameter Control

RL 또는 rule-based policy가 아래 4개 값을 출력한다.

```text
locomotion_speed
turn_direction
attack_layer_weight
dodge_intensity
```

목표:

```text
전투 상황에 맞는 애니메이션 블렌딩 파라미터 출력
숫자 기반 mock environment 구현
episode metrics 출력
```

---

### v1: AimOffset / Spine Lean

v0 action에 아래 값을 추가한다.

```text
aim_yaw
aim_pitch
spine_lean
head_look_weight
```

목표:

```text
플레이어 방향 바라보기
상체 회전 보정
회피 시 몸 기울기 표현
```

---

### v2: IK Target Control

손/발/무기 타깃을 제어한다.

```text
right_hand_ik_offset
weapon_aim_offset
left_foot_ik_offset
right_foot_ik_offset
```

목표:

```text
공격 방향 보정
무기 위치 보정
발 접지 보정
```

---

### v3: Additive Joint Correction

일부 상체 관절 보정값을 제어한다.

```text
spine_twist
chest_pitch
shoulder_raise
elbow_bend_offset
```

목표:

```text
기존 애니메이션 위에 자연스러운 자세 보정 추가
공격, 회피, 피격 리액션의 표현력 강화
```

---

### v4: Physics-based Motion Control

전신 관절 또는 물리 기반 모션 제어를 실험한다.

이 단계는 DeepMimic, MuJoCo, Isaac Gym, physics-based character control 계열에 가까우므로 장기 목표로 둔다.

---

## v0 설계 원칙

v0에서는 다음을 하지 않는다.

```text
Unreal 연동
실제 애니메이션 파일 사용
Control Rig 연결
전신 joint control
bone transform 직접 제어
IK target 제어
PPO 학습부터 시작
UI 제작
LLM API 사용
DB 사용
```

v0에서 할 것:

```text
Python 기반 mock combat environment
Blend parameter action space
RandomPolicy
RuleBasedPolicy
Reward calculator
Episode logger
Metrics summary
pytest 테스트
```

---

## v0 Action Space

```python
action = {
    "locomotion_speed": 0.0,      # 0.0 ~ 1.0
    "turn_direction": 0.0,        # -1.0 ~ 1.0
    "attack_layer_weight": 0.0,   # 0.0 ~ 1.0
    "dodge_intensity": 0.0        # 0.0 ~ 1.0
}
```

---

## v0 Observation Space

```python
obs = {
    "player_distance": 5.0,
    "player_angle": 20.0,
    "monster_hp_ratio": 0.8,
    "player_hp_ratio": 1.0,
    "stamina_ratio": 0.7,

    "previous_locomotion_speed": 0.3,
    "previous_turn_direction": -0.1,
    "previous_attack_layer_weight": 0.0,
    "previous_dodge_intensity": 0.0,

    "player_is_attacking": False,
    "attack_cooldown": 0.0,
    "dodge_cooldown": 0.0,
    "was_hit_recently": False
}
```

---

## Reward 설계

좋은 보상:

```text
+ 플레이어를 바라보는 방향 유지
+ 적정 거리 유지
+ 공격 사거리 안에서 attack_layer_weight 증가
+ 플레이어 공격 타이밍에 dodge_intensity 증가
+ 부드러운 파라미터 변화
+ 공격 성공
+ 피격 회피
```

나쁜 보상:

```text
- attack_layer_weight가 높은데 사거리 밖임
- dodge_intensity가 높은데 위협 상황이 아님
- locomotion_speed가 프레임마다 크게 튐
- turn_direction이 매 프레임 좌우로 흔들림
- 플레이어에게 등을 보임
- 피격당함
- idle성 행동 반복
```

중요 지표:

```text
action_jitter
smoothness_score
bad_range_attack_count
unnecessary_dodge_count
back_facing_time
hit_count
dodge_success_count
avg_distance
episode_reward
```

---

## 핵심 문장

AnimRL Monster Lab은 RL policy가 전투 상황을 관찰하고 Unreal Animation Blueprint / Control Rig에 전달할 고수준 애니메이션 제어 파라미터를 출력하는 프로젝트다.

초기에는 직접적인 관절 제어가 아니라 BlendSpace, Layered Blend, AimOffset, IK Target 같은 엔진 친화적인 제어값을 학습 대상으로 삼는다.

전신 bone rotation을 직접 제어하는 방식은 장기 목표로 두고, v0에서는 숫자 기반 블렌딩 파라미터 샌드박스를 먼저 완성한다.
