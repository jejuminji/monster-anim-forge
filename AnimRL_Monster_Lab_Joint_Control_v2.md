# AnimRL Monster Lab: Joint Control v2

## 핵심 결론

AnimRL Monster Lab의 v0는 여전히 작게 시작한다.

v0의 action space는 아래 4차원 Blend Parameter만 사용한다.

```text
locomotion_speed
turn_direction
attack_layer_weight
dodge_intensity
```

다만 v0 mock environment는 단순 숫자 게임으로 끝내지 않는다. Unreal Animation Blueprint로 옮길 때 깨질 가능성이 높은 요소를 미리 가정에 넣는다.

v0 mock environment에 반드시 포함할 요소:

```text
animation_state
anim_phase
action_latency
blend_smoothing
reward_weights
success_criteria
```

즉, 범위는 작게 유지하되 가정은 정확하게 둔다. v0에서 hierarchical policy, IK, Control Rig, full-body joint control까지 확장하지 않는다.

---

## 프로젝트 목표

AnimRL Monster Lab은 RL policy가 전투 상황을 관찰하고 Unreal Animation Blueprint 또는 Control Rig에 전달할 애니메이션 제어 파라미터를 출력하는 토이프로젝트다.

초기 목표는 직접적인 관절 제어가 아니다. v0에서는 BlendSpace와 Layered Blend에 들어갈 고수준 파라미터를 학습 또는 규칙 기반으로 제어한다.

장기적으로는 아래 순서로 확장한다.

```text
Blend Parameter Control
→ AimOffset / Spine Lean Control
→ IK Target Control
→ Additive Joint Correction
→ Physics-based Full Body Joint Control
```

---

## v0 범위 고정

### v0에서 하는 것

```text
Python 기반 mock combat environment
4D blend parameter action space
animation state machine mock
animation phase progression
1~N frame action latency
blend smoothing
reward calculator
episode logger
metrics summary
RandomPolicy
RuleBasedPolicy
pytest 테스트
```

### v0에서 하지 않는 것

```text
Unreal 연동
실제 애니메이션 파일 사용
Control Rig 연결
IK target 제어
AimOffset 제어
full-body joint control
bone transform 직접 제어
hierarchical policy
PPO 학습부터 시작
UI 제작
LLM API 사용
DB 사용
```

---

## 1. Sim-to-Engine Gap Assumptions

v0 mock environment는 Unreal을 완전히 재현하지 않는다. 대신 Unreal로 이전할 때 중요한 차이를 명시적으로 가정한다.

### 기본 가정

```text
mock env의 animation_state는 Unreal AnimBP state machine의 축약 모델이다.
mock env의 anim_phase는 montage 또는 state 내부 normalized time의 축약 모델이다.
mock env의 action output은 Unreal 변수에 바로 들어가는 값이 아니라 smoothing과 latency를 거친 목표값이다.
mock env의 reward는 실제 시각적 품질을 직접 평가하지 않고, 전투 상황과 애니메이션 파라미터의 정합성을 평가한다.
```

### Unreal 이전 시 깨질 수 있는 부분

```text
실제 애니메이션 클립 길이와 mock duration 불일치
root motion 유무 차이
AnimBP transition rule과 mock state transition 차이
montage notify timing과 mock hit window 차이
blend curve가 선형이 아닐 가능성
프레임레이트 변동에 따른 smoothing 결과 차이
입력 지연 또는 network replication 지연
```

### v0에서 방어할 방법

```text
phase 기반 timing을 모든 공격/회피 판정에 사용한다.
raw action과 smoothed action을 분리해서 기록한다.
latency queue를 넣어 action이 즉시 반영되지 않게 한다.
reward weight를 설정 파일 또는 dataclass로 분리한다.
success criteria를 숫자로 고정해서 실험 통과 여부를 판단한다.
```

---

## 2. Animation Timing Model

v0는 실제 애니메이션 파일을 사용하지 않지만, 애니메이션 시간 개념은 반드시 포함한다.

### Fixed Step

기본 simulation step은 30 FPS로 둔다.

```python
dt = 1.0 / 30.0
```

30 FPS를 기본값으로 두는 이유는 빠르게 실험하기 쉽고, AnimBP 변수 업데이트 주기를 단순화하기 좋기 때문이다. 나중에 60 FPS로 바꾸더라도 reward와 smoothing이 dt 기반이면 이전이 쉽다.

### Animation State

v0의 animation_state는 최소한 아래 값을 가진다.

```text
idle
move
attack
dodge
hit_react
```

state는 action과 combat event에 의해 전환된다.

예시:

```text
attack_layer_weight >= attack_threshold && attack_cooldown == 0
→ attack

dodge_intensity >= dodge_threshold && dodge_cooldown == 0
→ dodge

was_hit_recently == true
→ hit_react
```

### Animation Phase

anim_phase는 현재 animation_state 내부의 진행률이다.

```python
anim_phase = elapsed_state_time / state_duration
anim_phase = min(anim_phase, 1.0)
```

반복 상태인 `idle`, `move`는 1.0에 도달하면 0.0으로 wrap한다.

일회성 상태인 `attack`, `dodge`, `hit_react`는 1.0에 도달하면 다음 상태로 전환한다.

### Phase Windows

공격과 회피 판정은 phase window를 사용한다.

```python
attack_active_window = (0.35, 0.60)
dodge_invulnerable_window = (0.15, 0.45)
hit_react_lock_window = (0.0, 0.70)
```

정책은 단순히 공격/회피 값을 높이는 것이 아니라, 올바른 phase에서 의미 있는 행동을 만들도록 평가된다.

---

## 3. Action Space Evolution Strategy

action space는 한 번에 키우지 않는다. 각 단계가 독립적으로 성공 기준을 만족한 뒤 다음 단계로 넘어간다.

### v0: Blend Parameter Control

```text
locomotion_speed
turn_direction
attack_layer_weight
dodge_intensity
```

목표:

```text
전투 거리와 각도에 맞춰 이동/회전/공격/회피 blend 값을 안정적으로 출력한다.
animation_state와 anim_phase가 들어간 mock env에서 의미 있는 episode reward를 만든다.
```

### v1: AimOffset / Spine Lean Control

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

### v2: IK Target Control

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

### v3: Additive Joint Correction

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

### v4: Physics-based Full Body Joint Control

전신 관절 또는 물리 기반 모션 제어는 장기 목표로 둔다.

이 단계는 DeepMimic, MuJoCo, Isaac Gym, physics-based character control 계열에 가까우며 v0~v3의 성공 기준과 별개로 다룬다.

---

## 4. Required Animation Observations

v0 observation은 combat state뿐 아니라 animation state도 포함해야 한다.

### Combat Observations

```python
combat_obs = {
    "player_distance": 5.0,
    "player_angle": 20.0,
    "monster_hp_ratio": 0.8,
    "player_hp_ratio": 1.0,
    "stamina_ratio": 0.7,
    "player_is_attacking": False,
    "player_attack_phase": 0.0,
    "attack_cooldown": 0.0,
    "dodge_cooldown": 0.0,
    "was_hit_recently": False,
}
```

### Animation Observations

```python
animation_obs = {
    "animation_state": "move",
    "anim_phase": 0.42,
    "state_elapsed_time": 0.28,
    "state_duration": 0.67,
    "is_in_attack_window": False,
    "is_in_dodge_window": False,
    "is_transition_locked": False,
}
```

### Previous Action Observations

```python
previous_action_obs = {
    "previous_locomotion_speed": 0.3,
    "previous_turn_direction": -0.1,
    "previous_attack_layer_weight": 0.0,
    "previous_dodge_intensity": 0.0,
    "smoothed_locomotion_speed": 0.28,
    "smoothed_turn_direction": -0.08,
    "smoothed_attack_layer_weight": 0.0,
    "smoothed_dodge_intensity": 0.0,
}
```

정책 입력에는 최소한 `animation_state`, `anim_phase`, `is_transition_locked`, `smoothed_*` 값이 들어가야 한다. 그래야 정책이 현재 애니메이션 타이밍을 무시하고 매 프레임 값을 흔드는 문제를 줄일 수 있다.

---

## 5. Reward Weighting Policy

reward는 항목별 가중치를 분리해서 관리한다. v0에서는 reward 값을 코드에 흩뿌리지 않는다.

### 기본 구조

```python
reward_weights = {
    "face_player": 0.20,
    "keep_optimal_distance": 0.20,
    "attack_when_in_range": 0.25,
    "dodge_when_threatened": 0.25,
    "smooth_action": 0.15,
    "successful_attack": 0.50,
    "successful_dodge": 0.50,
    "bad_range_attack": -0.35,
    "unnecessary_dodge": -0.25,
    "back_facing": -0.30,
    "got_hit": -0.60,
    "idle_loop": -0.20,
}
```

### 정책

```text
성공/실패 이벤트 보상은 크지만 드물게 발생한다.
매 step reward는 작지만 꾸준히 방향을 잡아준다.
smoothness 보상은 너무 크게 두지 않는다. 너무 크면 정책이 아무것도 하지 않는 쪽으로 수렴할 수 있다.
공격과 회피는 상황 조건을 만족할 때만 보상한다.
reward weight는 실험 로그에 함께 저장한다.
```

### v0 Reward Terms

좋은 보상:

```text
플레이어를 바라보는 방향 유지
적정 거리 유지
공격 사거리 안에서 attack_layer_weight 증가
플레이어 공격 타이밍에 dodge_intensity 증가
부드러운 파라미터 변화
공격 성공
피격 회피
```

나쁜 보상:

```text
attack_layer_weight가 높은데 사거리 밖임
dodge_intensity가 높은데 위협 상황이 아님
locomotion_speed가 프레임마다 크게 튐
turn_direction이 매 프레임 좌우로 흔들림
플레이어에게 등을 보임
피격당함
idle성 행동 반복
```

---

## 6. v0 Success Criteria

v0는 "돌아간다"가 아니라 숫자로 통과 여부를 판단한다.

### 최소 통과 기준

RuleBasedPolicy 기준 100 episode 평가에서 아래 조건을 만족해야 한다.

```text
avg_episode_reward > 0.0
avg_distance가 optimal_distance 범위에 60% 이상 머무름
bad_range_attack_count 평균 1.0 이하
unnecessary_dodge_count 평균 2.0 이하
back_facing_time_ratio 평균 0.20 이하
action_jitter 평균 baseline RandomPolicy 대비 30% 이상 감소
hit_count 평균 RandomPolicy 대비 20% 이상 감소
```

### 구현 완료 기준

```text
환경 reset/step API가 있다.
observation dict가 combat, animation, previous action 정보를 포함한다.
action latency가 테스트된다.
blend smoothing이 테스트된다.
animation_state transition이 테스트된다.
anim_phase progression이 테스트된다.
reward weight 변경이 reward 결과에 반영되는 테스트가 있다.
episode metrics가 dict 또는 json으로 출력된다.
RandomPolicy와 RuleBasedPolicy 결과를 비교할 수 있다.
```

---

## 7. Unreal Export / Transfer Strategy

v0에서는 Unreal을 붙이지 않지만, 나중에 옮길 수 있는 이름과 단위를 유지한다.

### 변수 이름 유지

mock env의 action key는 Unreal AnimBP 변수명 후보와 동일하게 둔다.

```text
locomotion_speed
turn_direction
attack_layer_weight
dodge_intensity
```

Unreal 이전 시 매핑:

```text
locomotion_speed → BlendSpace speed axis 또는 normalized speed 변수
turn_direction → strafing direction 또는 turn-in-place blend 변수
attack_layer_weight → Layered Blend per Bone alpha
dodge_intensity → dodge additive pose alpha 또는 montage blend alpha
```

### Export Format

v0 episode log는 나중에 Unreal 디버그 재생에 쓸 수 있도록 step 단위로 저장한다.

```json
{
  "step": 12,
  "time": 0.4,
  "observation": {},
  "raw_action": {},
  "smoothed_action": {},
  "animation_state": "attack",
  "anim_phase": 0.46,
  "reward_terms": {},
  "total_reward": 0.31
}
```

### Transfer Rule

```text
Unreal에 처음 연결할 때는 학습 policy가 아니라 RuleBasedPolicy replay부터 붙인다.
mock env의 smoothed_action을 Unreal 변수에 넣는다.
Unreal에서는 추가 smoothing을 최소화하거나 mock smoothing과 동일한 계수로 맞춘다.
AnimBP transition rule이 mock state transition과 다르면 문서에 차이를 기록한다.
실제 montage notify timing을 측정한 뒤 phase window를 조정한다.
```

---

## 8. Action Unit & Scaling Convention

v0 action은 normalized value로 고정한다. 정책은 엔진 단위나 degree를 직접 출력하지 않는다.

### v0 Action Schema

```python
action = {
    "locomotion_speed": 0.0,      # 0.0 ~ 1.0
    "turn_direction": 0.0,        # -1.0 ~ 1.0
    "attack_layer_weight": 0.0,   # 0.0 ~ 1.0
    "dodge_intensity": 0.0,       # 0.0 ~ 1.0
}
```

### Unit Rules

```text
locomotion_speed는 normalized speed다. 0.0은 정지, 1.0은 v0 기준 최대 이동 의도다.
turn_direction은 normalized direction이다. -1.0은 왼쪽, 0.0은 정면, 1.0은 오른쪽이다.
attack_layer_weight는 alpha다. 0.0은 공격 레이어 없음, 1.0은 공격 레이어 최대 반영이다.
dodge_intensity는 alpha다. 0.0은 회피 없음, 1.0은 회피 레이어 최대 반영이다.
```

### Clamping

모든 action은 env.step 내부에서 clamp한다.

```python
locomotion_speed = clamp(locomotion_speed, 0.0, 1.0)
turn_direction = clamp(turn_direction, -1.0, 1.0)
attack_layer_weight = clamp(attack_layer_weight, 0.0, 1.0)
dodge_intensity = clamp(dodge_intensity, 0.0, 1.0)
```

### Smoothing

raw action은 바로 적용하지 않는다. smoothed action을 실제 animation parameter로 사용한다.

```python
smoothed = previous_smoothed + smoothing_alpha * (target - previous_smoothed)
```

기본값:

```python
smoothing_alpha = 0.25
```

나중에 Unreal로 이전할 때는 이 값을 AnimBP의 interpolation speed와 대응시킨다.

### Latency

action은 기본 1 frame latency를 가진다.

```text
policy output at step t
→ latency queue
→ applied action at step t + 1
→ smoothing
→ animation parameter update
```

이 가정을 넣는 이유는 실제 엔진에서도 policy inference, game thread update, animation update 사이에 지연이 생기기 때문이다.

---

## v0 Environment API 초안

Claude Code로 구현할 때는 아래 형태를 기준으로 삼는다.

```python
class MonsterLabEnv:
    def reset(self, seed: int | None = None) -> dict:
        ...

    def step(self, action: dict) -> tuple[dict, float, bool, dict]:
        ...
```

`step()` 내부 순서:

```text
1. raw action clamp
2. latency queue push/pop
3. blend smoothing 적용
4. combat simulation update
5. animation_state transition update
6. anim_phase update
7. reward 계산
8. metrics 누적
9. next observation 생성
```

---

## v0 Metrics

episode summary에는 최소한 아래 지표를 포함한다.

```text
episode_reward
episode_length
avg_distance
optimal_distance_ratio
action_jitter
smoothness_score
bad_range_attack_count
unnecessary_dodge_count
back_facing_time
back_facing_time_ratio
hit_count
dodge_success_count
attack_success_count
state_transition_count
avg_attack_phase_on_hit
avg_dodge_phase_on_success
```

---

## 최종 판단

v0는 4차원 Blend Parameter만 제어한다.

하지만 v0 mock env 안에는 애니메이션 구현으로 이전할 때 필요한 핵심 가정을 넣는다.

```text
animation_state
anim_phase
latency
blend smoothing
reward weights
success criteria
```

이 방향이면 프로젝트는 단순한 아이디어 문서가 아니라 Claude Code가 구현 가능한 RL 샌드박스 설계 문서가 된다.

범위는 작게, 가정은 정확하게.
