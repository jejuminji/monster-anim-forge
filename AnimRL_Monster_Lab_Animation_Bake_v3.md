# AnimRL Monster Lab: Animation Bake Pipeline v3

## 핵심 결론

목표가 "보라색 물감 튜브를 새로 만들어 저장"이라면 프로젝트의 중심은 런타임 제어가 아니라 오프라인 animation bake pipeline이다.

이 경우 RL policy가 매 프레임 게임 안에서 애니메이션을 고르는 것이 핵심이 아니다. 핵심은 기존 애니메이션 에셋들을 조합하고, 그 결과를 새 AnimSequence 같은 재사용 가능한 애니메이션 에셋으로 저장하는 것이다.

굳이 bake를 하는 이유는 명확하다.

```text
작가가 결과 클립을 미리 보고 검수/수정할 수 있다.
검수된 클립을 Montage, BlendSpace, State Machine에서 일반 애니메이션 에셋처럼 재사용할 수 있다.
런타임 layered blend, bone mask, retarget 비용을 줄이고 재생 결과를 더 결정적으로 만들 수 있다.
```

따라서 v3 트랙의 우선순위는 "실시간 정책 제어"가 아니라 "검수 가능한 재사용 애셋 제작"이다.

```text
기존 애니메이션 에셋
→ skeleton / retarget compatibility check
→ blend recipe 생성
→ pose sampling / blending / cleanup
→ quality evaluation
→ human review
→ 새 animation asset으로 bake
```

Phase 0은 작게 시작한다.

```text
기존 애니메이션 2~3개를 섞는 recipe를 만든다.
결과를 새 애니메이션 에셋으로 bake할 수 있는 metadata를 만든다.
RL은 바로 넣지 않는다.
먼저 rule-based recipe, validation metric, review workflow를 만든다.
```

---

## 목표 재정의

이전 방향:

```text
RL policy가 런타임에 AnimBP blend parameter를 출력한다.
Unreal은 매 프레임 최종 포즈를 계산한다.
새 애니메이션 에셋은 만들지 않는다.
```

새 방향:

```text
기존 애니메이션들을 오프라인에서 조합한다.
조합 결과를 새 애니메이션 에셋으로 bake한다.
게임 런타임에서는 bake된 에셋을 일반 애니메이션처럼 재생한다.
```

즉, 이 프로젝트의 산출물은 policy만이 아니라 애니메이션 에셋이다.

---

## 왜 바로 RL이 아닌가

새 애니메이션 에셋을 만들고 싶어도 Phase 0에서 바로 RL부터 시작하면 어렵다.

이유:

```text
좋은 애니메이션인지 평가하는 reward가 먼저 필요하다.
foot sliding, pose popping, timing mismatch 같은 품질 지표가 필요하다.
source clip 선택, timing, blend weight, layer mask까지 action space가 커진다.
Unreal bake pipeline이 먼저 안정화되어야 한다.
```

따라서 순서는 이게 맞다.

```text
1. Source clip metadata와 skeleton compatibility 정책 정의
2. Blend recipe schema 정의
3. Recipe validation과 placeholder metric 구현
4. Unreal에서 실제 pose sampling / bake PoC
5. Metric top-K 후보를 human review로 승인
6. 필요하면 search, evolution strategy, RL로 recipe 최적화
7. reference motion이 있으면 imitation learning 추가
```

---

## Phase 0 범위

### Phase 0에서 하는 것

```text
source animation metadata schema 정의
skeleton compatibility schema 정의
retarget profile 필요 여부 정의
blend recipe schema 정의
bone mask table schema 정의
root motion source enum 정의
2개 animation clip blend recipe 작성
upper/lower body layer blend 옵션 정의
result animation metadata 정의
recipe validation 구현
placeholder metric schema 정의
bake 후보를 json으로 기록
human review queue 형식 정의
Unreal bake 이전 mock bake pipeline 설계
```

### Phase 0에서 하지 않는 것

```text
실제 bone pose sampling
실제 foot sliding 계산
실제 pose continuity 계산
full-body physics simulation
hierarchical policy
LLM API 기반 애니메이션 생성
매 프레임 외부 API 호출
모션 캡처 imitation learning
Control Rig 복잡한 보정
완전 자동 품질 판정
```

Phase 0에서는 실제 pose 데이터가 없으므로 `foot_sliding_score`, `pose_continuity_score` 같은 진짜 시각 품질 metric을 계산하지 않는다. Phase 0의 metric은 schema와 validation 중심이며, 실제 pose 기반 metric은 Phase 2 Unreal bake proof of concept부터 계산한다.

---

## Source Animation Library

먼저 사용할 원본 애니메이션들을 태그와 skeleton 기준으로 정리한다.

```json
[
  {
    "name": "monster_idle",
    "asset_path": "/Game/Monster/Animations/monster_idle",
    "type": "idle",
    "duration": 1.2,
    "loop": true,
    "skeleton_id": "SK_Monster_A",
    "retarget_profile": null,
    "source_kind": "original",
    "generation_depth": 0,
    "tags": ["neutral", "full_body"]
  },
  {
    "name": "monster_walk_forward",
    "asset_path": "/Game/Monster/Animations/monster_walk_forward",
    "type": "locomotion",
    "duration": 0.9,
    "loop": true,
    "skeleton_id": "SK_Monster_A",
    "retarget_profile": null,
    "source_kind": "original",
    "generation_depth": 0,
    "tags": ["forward", "lower_body"]
  },
  {
    "name": "monster_attack_slash",
    "asset_path": "/Game/Monster/Animations/monster_attack_slash",
    "type": "attack",
    "duration": 0.8,
    "loop": false,
    "skeleton_id": "SK_Monster_A",
    "retarget_profile": null,
    "source_kind": "original",
    "generation_depth": 0,
    "tags": ["upper_body", "slash"]
  }
]
```

Phase 0에서는 실제 파일을 바로 다루기보다, 이 metadata schema를 먼저 고정한다.

---

## Skeleton / Retarget Policy

두 애니메이션 클립을 blend하려면 skeleton compatibility가 먼저 맞아야 한다.

기본 정책:

```text
base_clip.skeleton_id == overlay_clip.skeleton_id
→ 바로 blend 가능

base_clip.skeleton_id != overlay_clip.skeleton_id
→ retarget_profile이 명시되어 있어야 함

retarget_profile 없음
→ recipe validation 실패
```

Unreal 이전 시 `retarget_profile`은 IK Retargeter 또는 프로젝트 내부 retarget 설정을 가리킨다.

예시:

```json
{
  "name": "Manny_to_Monster_A",
  "source_skeleton_id": "SK_UE5_Manny",
  "target_skeleton_id": "SK_Monster_A",
  "ik_retargeter_asset": "/Game/Retarget/RTG_Manny_To_Monster_A"
}
```

이 정책을 넣는 이유는 단순하다. Mixamo, UE5 Manny, 마켓 몬스터 애니메이션은 rig가 다를 수 있고, 같은 프로젝트 안의 몬스터 클립끼리도 skeleton이 다르면 그대로 layered blend할 수 없다.

---

## Bone Mask Table

`layer_mask`는 단순 문자열로 끝내지 않는다. Phase 0에서는 `bone_mask_table.json` 같은 보조 schema로 Unreal 매핑을 정의한다.

예시:

```json
{
  "upper_body": {
    "type": "branch_filter",
    "filters": [
      {
        "bone": "spine_01",
        "depth": 1
      }
    ]
  },
  "full_body": {
    "type": "branch_filter",
    "filters": [
      {
        "bone": "root",
        "depth": -1
      }
    ]
  },
  "lower_body": {
    "type": "inverted_branch_filter",
    "exclude_filters": [
      {
        "bone": "spine_01",
        "depth": 1
      }
    ]
  }
}
```

Unreal의 Layered Blend per Bone은 결국 bone 이름과 depth로 동작한다. 따라서 `upper_body` 같은 enum은 반드시 bone mask table을 통해 실제 BranchFilter로 변환되어야 한다.

---

## Blend Recipe

새 애니메이션 하나를 만들기 위한 설계도를 blend recipe라고 부른다.

예시:

```json
{
  "output_name": "monster_walk_attack_slash_A",
  "duration": 0.9,
  "fps": 30,
  "base_clip": "monster_walk_forward",
  "overlay_clip": "monster_attack_slash",
  "blend_mode": "layered",
  "layer_mask": "upper_body",
  "overlay_time_scale": 1.125,
  "blend_in": 0.12,
  "blend_out": 0.18,
  "overlay_weight": 0.75,
  "root_motion_source": "base_clip",
  "allow_as_source": true,
  "generation_depth": 1
}
```

이 recipe는 "걷는 하체는 유지하고, 상체 공격을 얹은 새 애니메이션"을 만들라는 뜻이다.

### Root Motion Source

`root_motion_source`는 아래 enum 중 하나만 허용한다.

```text
base_clip
overlay_clip
both_additive
none
```

선택 기준:

```text
base_clip: 걷기/달리기 위에 상체 공격을 얹을 때 기본값
overlay_clip: dodge_back처럼 overlay의 이동이 핵심일 때 사용
both_additive: 두 클립의 root motion을 합성해야 할 때 사용, Phase 2 이후 신중하게 허용
none: 제자리 공격, 포즈 변형, root motion 제거가 필요한 경우 사용
```

이 enum이 없으면 `base_clip=idle`, `overlay_clip=dodge_back` 조합에서 dodge 이동이 사라지는 문제가 생긴다.

### Baked Clip Reuse

bake 결과는 다시 source animation library에 등록할 수 있다.

정책:

```text
allow_as_source == true인 baked clip만 다음 recipe의 source로 사용 가능
generation_depth는 최대 2로 제한
source_kind는 original 또는 baked로 기록
원본 clip과 baked clip을 구분해서 metric과 review 이력을 남김
```

이렇게 하면 composability를 얻되, bake된 결과 위에 bake를 무한히 쌓아 품질이 망가지는 문제를 막을 수 있다.

---

## Bake Pipeline

Phase 0 bake pipeline은 아래 순서로 설계한다.

```text
1. source clip metadata 로드
2. blend recipe 로드
3. skeleton compatibility check
4. skeleton이 다르면 retarget_profile 확인
5. retarget_profile이 없으면 recipe validation 실패
6. bone_mask_table에서 layer_mask 매핑 확인
7. root_motion_source enum 확인
8. output duration과 fps 결정
9. 각 frame의 normalized time 계산 규칙 정의
10. mock validation metric 계산
11. 결과 metadata 저장
12. human review queue에 후보 등록
13. Unreal bake 단계로 넘길 준비
```

Phase 2 Unreal bake pipeline은 아래 단계가 추가된다.

```text
1. base clip pose sampling
2. overlay clip pose sampling
3. retarget 적용
4. layer mask에 따라 bone별 blend 적용
5. root motion 처리
6. smoothing / cleanup 적용
7. 실제 pose 기반 quality metrics 계산
8. AnimSequence로 bake
9. Unreal preview에서 검수
```

Phase 0에서는 실제 bone pose를 만들지 않는다. Phase 0에서는 recipe, compatibility, validation, review queue가 제대로 설계되는지가 더 중요하다.

---

## Animation Asset Bake

Unreal 단계에서는 최종적으로 아래 형태의 에셋을 만드는 것이 목표다.

```text
AnimSequence: monster_walk_attack_slash_A
AnimSequence: monster_idle_turn_left_A
AnimSequence: monster_dodge_attack_recover_A
```

중요한 점:

```text
런타임 블렌딩 결과를 매번 새로 계산하는 것이 아니다.
오프라인에서 계산한 결과를 새 애니메이션 에셋으로 저장한다.
게임 런타임에서는 이 에셋을 일반 공격/회피/이동 애니메이션처럼 재생한다.
```

이 방식의 장점:

```text
작가가 clip 단위로 preview하고 승인할 수 있다.
승인된 clip을 Montage, BlendSpace, State Machine에서 재사용할 수 있다.
복잡한 runtime layered blend 비용을 줄일 수 있다.
runtime frame timing이나 network sync에 따른 blend 결과 차이를 줄일 수 있다.
```

---

## Human Review Workflow

batch generation에서 좋은 후보를 최종 선택하는 주체는 metric만이 아니다. v3 트랙은 사람이 검수할 수 있는 asset authoring workflow를 전제로 한다.

기본 흐름:

```text
1. recipe generator가 후보 N개 생성
2. validation 실패 후보 제거
3. placeholder 또는 real metric으로 후보 점수화
4. top-K 후보만 review queue에 등록
5. Unreal Editor preview에서 사람이 승인/거부/수정 요청
6. 승인된 후보만 AnimSequence asset으로 저장하거나 source library에 등록
```

review queue 예시:

```json
{
  "candidate_id": "monster_walk_attack_slash_A_003",
  "recipe_path": "recipes/monster_walk_attack_slash_A_003.json",
  "preview_asset_path": "/Game/Generated/Preview/monster_walk_attack_slash_A_003",
  "metric_summary": {
    "validation_score": 0.92,
    "duration_match_error": 0.0,
    "layer_mask_valid": true
  },
  "review_status": "pending",
  "review_notes": ""
}
```

Phase 0에서는 외부 UI를 만들지 않는다. 우선 json queue와 Unreal Editor preview를 검수 도구로 사용한다.

---

## Evaluation Metrics

새 애니메이션을 bake하려면 결과 품질을 숫자로 평가해야 한다. 다만 Phase에 따라 계산 가능한 metric이 다르다.

### Phase 0 / Phase 1 Metrics

실제 pose 데이터가 없을 때 계산 가능한 validation metric:

```text
skeleton_compatible
retarget_profile_defined
layer_mask_valid
root_motion_source_valid
duration_match_error
blend_window_valid
overlay_weight_in_range
generation_depth_valid
source_clip_exists
```

`blend_window_valid` 예시:

```text
blend_in + blend_out <= duration
overlay_time_scale > 0
0.0 <= overlay_weight <= 1.0
```

### Phase 2+ Metrics

Unreal에서 실제 pose sampling을 시작한 뒤 계산할 metric:

```text
pose_continuity_score
blend_smoothness_score
foot_sliding_score
root_motion_consistency
attack_timing_alignment
layer_conflict_score
pose_limit_violation_count
```

초기에는 완벽한 시각 품질 평가가 아니라 "명백히 망한 recipe를 걸러내는 기준"이면 충분하다. 최종 품질 판단은 metric top-K와 human review를 함께 사용한다.

---

## Phase 4 Optimization Options

최적화는 bake pipeline이 먼저 닫힌 뒤 붙인다. 이 문서에서 `Phase`는 개발 단계를 뜻하며, 문서 버전 `v3`와 구분한다.

### Phase 0~2: RL 없음

초기에는 RL을 쓰지 않는다.

```text
사람이 정한 recipe
rule-based recipe generator
간단한 random search
metric 기반 ranking
human review
```

이걸로 먼저 bake pipeline을 검증한다.

### Search 기반 최적화

recipe parameter를 여러 개 샘플링하고 metric이 좋은 후보를 고른다.

최적화 대상:

```text
overlay_weight
blend_in
blend_out
overlay_time_scale
root_motion_source
layer_mask
```

### RL 기반 Recipe Policy

RL을 쓴다면 policy는 매 프레임 포즈를 만들지 않는다. 대신 recipe를 생성하거나 조정한다.

```text
observation: source clip metadata, target animation intent, previous metric result
action: recipe parameter 선택
reward: quality metric + task fit score + review approval bonus
```

예시 action:

```json
{
  "base_clip_index": 1,
  "overlay_clip_index": 3,
  "overlay_weight": 0.72,
  "blend_in": 0.1,
  "blend_out": 0.2,
  "overlay_time_scale": 1.05,
  "root_motion_source": "overlay_clip"
}
```

### Imitation Learning

reference animation이 있다면 imitation learning을 쓸 수 있다.

```text
목표 애니메이션 또는 모션 캡처 데이터가 있다.
source clip 조합 결과가 reference motion을 최대한 따라가게 한다.
pose distance, velocity distance, foot contact timing을 loss로 둔다.
```

이 경우는 "좋은 정답 모션"이 있을 때만 의미가 있다.

---

## Action Space 재정의

런타임 control 문서의 action space:

```text
locomotion_speed
turn_direction
attack_layer_weight
dodge_intensity
```

animation bake 문서의 action space:

```text
source clip 선택
blend mode 선택
layer mask 선택
blend weight 결정
blend in/out 시간 결정
time scale 결정
root motion source 결정
cleanup strength 결정
```

이 둘은 완전히 다른 문제다.

### Runtime / Bake Naming Mapping

두 트랙이 만나는 지점에서는 이름을 명시적으로 매핑한다.

```text
attack_layer_weight
→ runtime에서 상체 공격 레이어 alpha

overlay_weight
→ offline bake에서 overlay clip alpha
```

둘 다 alpha 역할을 하지만 lifetime이 다르다. `attack_layer_weight`는 매 프레임 바뀌는 런타임 값이고, `overlay_weight`는 recipe에 저장되는 오프라인 제작 값이다.

---

## Phase 0 Success Criteria

Phase 0은 아래 조건을 만족하면 성공이다.

```text
source animation metadata schema가 있다.
skeleton_id와 retarget_profile schema가 있다.
blend recipe schema가 있다.
bone_mask_table schema가 있다.
root_motion_source enum이 있다.
최소 3개 recipe 예시가 있다.
recipe validation이 가능하다.
pose 데이터 없이 계산 가능한 validation metric이 있다.
metric 결과로 top-K 후보 순위를 매길 수 있다.
human review queue json을 만들 수 있다.
Unreal bake 단계에서 필요한 output_name, duration, fps, source clip, skeleton, layer mask, root motion, blend parameter가 모두 기록된다.
```

Unreal까지 연결한 뒤의 성공 기준:

```text
recipe 1개가 실제 AnimSequence 에셋으로 bake된다.
bake된 AnimSequence를 Unreal Editor에서 preview할 수 있다.
사람이 승인/거부 상태를 기록할 수 있다.
bake된 AnimSequence를 AnimBP 또는 Montage에서 재생할 수 있다.
원본 clip을 런타임에 다시 blend하지 않아도 같은 의도의 움직임이 나온다.
```

---

## 추천 개발 순서

### Phase 0: 문서와 schema

```text
source animation metadata
skeleton compatibility policy
retarget profile schema
blend recipe schema
bone mask table schema
root motion enum
review queue schema
validation metric 정의
```

### Phase 1: mock recipe generator

```text
rule-based recipe 생성
random recipe 생성
recipe validation
placeholder metric ranking
top-K review queue 생성
```

### Phase 2: Unreal bake proof of concept

```text
skeleton compatibility check
retarget 적용 또는 validation 거부
2개 clip을 섞은 결과를 새 AnimSequence로 저장
실제 pose 기반 metric 일부 계산
Unreal Editor preview에서 검수
AnimBP 또는 Montage에서 재생 확인
```

### Phase 3: batch generation

```text
recipe 여러 개 생성
자동 bake
metric 결과 저장
top-K 후보만 review queue에 등록
승인된 baked clip만 source library에 등록
```

### Phase 4: optimization

```text
random search
evolution strategy
RL recipe policy
imitation learning
```

---

## 최종 판단

네가 하고 싶은 것은 "RL이 매 프레임 애니메이션을 제어하는 것"보다 "기존 애니메이션들을 조합해서 새 애니메이션 에셋을 만드는 것"에 가깝다.

그래서 프로젝트 이름을 그대로 둔다면 하위 목표를 이렇게 나누는 게 맞다.

```text
AnimRL Runtime Control
→ 런타임에서 blend parameter를 제어하는 정책

AnimRL Animation Bake
→ 기존 animation clip을 조합해 새 AnimSequence를 만드는 오프라인 파이프라인
```

지금 원하는 것은 두 번째다.

Phase 0은 RL 없이 간다. 먼저 schema, skeleton compatibility, retarget policy, recipe validation, review queue를 만든다. 그 다음 Unreal bake PoC에서 실제 pose sampling과 metric을 붙인다. RL은 마지막에 "애니메이션을 직접 생성하는 모델"이 아니라 "좋은 recipe를 찾는 optimizer"로 붙인다.
