# Monster Anim Forge: 자연어 기반 애니메이션 제작 v4

## 핵심 결론

목표는 명확하다.

```text
자연어 한 줄을 입력하면
기존에 구매한 애니메이션 에셋들이 조합되어
새 AnimSequence가 bake되어 나온다.
사람이 검수하고, 승인된 결과는 다음 학습의 데이터가 된다.
```

비유로 정리하면:

```text
빨강 물감 + 파랑 물감 = 기존 마켓 애니메이션 에셋
보라색 물감 튜브 = 새 AnimSequence
매번 손으로 섞기 = 런타임 blend (v1/v2 트랙)
한 번 섞어 튜브에 담기 = 오프라인 bake (v3/v4 트랙)
"어떻게 섞을지" 결정 = LLM이 자연어 → recipe 변환
튜브에 라벨 붙이기 = 사람 검수 + 학습 데이터 누적
```

이 정체성에 맞춰 프로젝트 이름을 변경한다.

```text
이전: AnimRL Monster Lab
새 이름: Monster Anim Forge
```

이유: 핵심이 RL이 아니라 **"재료를 받아 망치질해서 새 도구를 만드는 대장간"**에 가깝다. RL은 마지막 Stage 4의 옵션일 뿐이다.

---

## 트랙 정체와 관계

```text
v1/v2: AnimRL Runtime Control   - 런타임에 blend parameter를 출력하는 RL policy
v3:    Anim Bake Pipeline        - recipe → Unreal AnimSequence 오프라인 bake 인프라
v4:    Monster Anim Forge        - 자연어 → recipe → bake → 검수 → 학습 데이터 루프
```

v4는 v3를 죽이지 않는다. v4는 v3 인프라 위에 **자연어 입력 + LLM generator + human-in-the-loop 학습 루프**를 얹은 시스템이다. v1/v2는 별도 트랙으로 살아있다.

---

## 시스템 개요

```text
사용자 자연어 입력
    │
    ▼
LLM Prompted Recipe Generator
    │  (source clip library + structured motion fields + recipe schema를 system prompt로 주입)
    ▼
Recipe Candidate JSONs (3~5개)
    │
    ▼
v3 Validation Gate
    │  (candidate별 skeleton compat, layer mask valid, root motion enum, blend window)
    ▼
Unreal Bake Pipeline (v3 Phase 2)
    │  (pose sampling → layered blend → AnimSequence asset 생성)
    ▼
Preview Export (MP4 / GIF)
    │
    ▼
Human Review (quality_score + reject_reasons)
    │
    ├─→ approved AnimSequence를 Source Library에 등록 (allow_as_source)
    └─→ (input, recipe, human_label)을 학습 데이터 JSONL로 누적
              │
              ▼
        Stage 3~4: SFT / RLHF로 자체 모델 학습 (옵션)
```

---

## v4 시작 조건과 가정

```text
마켓 monster animation pack 1개 구매 완료
한 pack 내 30~100개 source clip 선정
동일 skeleton 전제 (cross-pack retarget은 v4 범위 밖)
한 사람이 part-time으로 운영
첫 학습 데이터 0개에서 시작 (cold start)
Claude / GPT API 사용 가능
```

### v4에서 하는 것

```text
source clip 30~50개에 detail description 작성
source clip별 structured motion fields 작성
LLM(Claude API) prompted multi-candidate recipe generator
v3 validation gate 통합
Unreal Sequencer 기반 bake (수동 5개 → 자동화)
MP4 또는 GIF preview export
review UI (binary 아니라 quality_score + reject_reasons)
같은 입력에 대해 후보 3~5개 생성 후 top candidate 선택
승인 데이터 JSONL 누적
승인된 baked clip을 source library에 generation_depth 증가시켜 등록
Stage 진화 경로 정의 (LLM prompted → retrieval/few-shot → SFT → RLHF → distillation)
```

### v4에서 하지 않는 것

```text
cross-pack retarget (skeleton 호환성 며칠 잡힘)
real-time inference (런타임 정책은 v1/v2 트랙)
full-body physics simulation
첫 단계에서 자체 모델 학습 (LLM prompted부터 시작)
첫 단계에서 RLHF (review 데이터 500+ 쌓인 뒤 고려)
asset 재배포 / 외부 판매 (license 영역)
LLM 자동 video captioning (description은 사람이 직접)
```

---

## Source Library 확장 (v3 → v4)

### 추가 필드

v3 schema에 자연어 매핑과 안정적인 필터링을 위한 필드를 추가한다.

```json
{
  "name": "MM_Attack_Slash_01",
  "asset_path": "/Game/MonsterPack/Animations/MM_Attack_Slash_01",
  "type": "attack",
  "duration": 0.83,
  "loop": false,
  "skeleton_id": "SK_Monster_Pack_A",
  "retarget_profile": null,
  "source_kind": "original",
  "generation_depth": 0,
  "tags": ["upper_body", "slash"],

  "description": "horizontal slash from right shoulder using sword, upper body only, no foot movement, ~0.8s",
  "natural_language_tags": ["attack", "slash", "horizontal", "right_arm", "sword", "standing"],
  "preview_gif_path": "forge/previews/MM_Attack_Slash_01.gif",

  "motion_verb": "horizontal_slash",
  "body_region": "upper_body",
  "root_motion_profile": "none",
  "movement_direction": "stationary",
  "weapon": "sword",
  "start_pose": "standing",
  "end_pose": "standing",
  "compatible_base_types": ["idle", "walk", "strafe"],
  "intensity": "medium"
}
```

핵심은 `description`, `natural_language_tags`, structured motion fields다. 자유문장 description은 뉘앙스를 담당하고, structured field는 LLM이 clip을 안정적으로 필터링하는 기준이 된다.

### Structured Motion Fields

MVP에서 우선 고정할 필드:

```text
motion_verb              - horizontal_slash, vertical_chop, thrust, dodge_back 등
body_region              - full_body, upper_body, lower_body
root_motion_profile      - none, forward, backward, strafe_left, strafe_right, turn_in_place
movement_direction       - stationary, forward, backward, left, right
weapon                   - sword, claw, fist, none
start_pose               - standing, crouch, low_stance 등
end_pose                 - standing, crouch, low_stance 등
compatible_base_types    - idle, walk, run, strafe 등
intensity                - low, medium, high
```

이 필드가 있으면 LLM이 자연어를 바로 자유문장 검색으로만 처리하지 않고, 먼저 구조화된 후보군을 좁힌 뒤 recipe를 만들 수 있다.

### Description 작성 원칙

```text
동작 동사를 구체적으로: "attack" 대신 "horizontal slash", "vertical chop", "thrust"
신체 부위 명시: 어느 팔, 어느 발, 상체 / 하체
movement 유무: 제자리 vs 이동
duration 감각: 빠른 / 평균 / 느린
무기 / 도구: sword / claw / fist
시작·종료 자세 힌트: standing → standing, low stance → high stance
```

### 비용

```text
50개 clip 기준 사람이 GIF 보면서 description 다는 데 약 2~3시간
이 작업이 v4 전체 quality의 80%를 결정함
LLM video captioning 자동화는 quality 불안정. MVP에서는 사람이 직접
```

### Description Quality Sanity Check

description 다 작성 직후 다음 테스트를 LLM에 던진다.

```text
입력: "걷는 중에 상체로 베는 공격에 어울리는 clip 두 개를 골라"
기대 출력: "monster_walk_forward" + "MM_Attack_Slash_01"
```

LLM이 잘 고르면 description과 structured field가 충분하다. 못 고르면 description을 더 구체적으로 쓰거나 structured field를 고친다. **이게 v4 전체에서 가장 빠르고 결정적인 quality gate다.**

---

## LLM Prompted Recipe Generator

### System Prompt 구조

```text
1. 역할 정의: 너는 애니메이션 recipe 생성기다
2. 사용 가능한 source clip 목록 (name + description + duration + tags)
3. structured motion fields 목록
4. Recipe JSON schema 정의
5. 후보 3~5개 생성 규칙
6. Output rule: JSON only, schema 외 필드 금지
7. Feasibility 규칙: source가 부족하면 missing_source_kinds로 답
8. Few-shot 예시: 자연어 입력 ↔ recipe 후보 출력 5개 정도
```

### Generator API

```python
def generate_recipe_candidates(
    natural_language_input: str,
    candidate_count: int = 3,
) -> list[dict]:
    """
    사용자 자연어 입력을 받아 recipe 후보 3~5개를 반환한다.
    후보별로 strategy, feasibility_score, recipe JSON을 포함한다.
    feasibility가 낮으면 missing_source_kinds 필드를 채워 반환한다.
    """
```

단일 recipe를 바로 고정하지 않는다. 같은 입력이라도 다음처럼 여러 제작 전략이 가능하기 때문이다.

```text
walk base + upper-body slash overlay
idle base + dodge root motion overlay
walk base + full-body attack overlay
```

따라서 Stage 1부터 후보 3~5개를 생성하고, validation을 통과한 후보만 bake / preview / review로 넘긴다.

### 입출력 예시

입력:

```text
"걷는 중에 상체로 베는 공격 애니메이션 만들어줘"
```

출력:

```json
{
  "candidates": [
    {
      "candidate_id": "monster_walk_attack_slash_A_001",
      "strategy": "walk_base_upper_body_overlay",
      "output_name": "monster_walk_attack_slash_A",
      "duration": 0.9,
      "fps": 30,
      "base_clip": "monster_walk_forward",
      "overlay_clip": "MM_Attack_Slash_01",
      "blend_mode": "layered",
      "layer_mask": "upper_body",
      "overlay_time_scale": 1.08,
      "blend_in": 0.10,
      "blend_out": 0.18,
      "overlay_weight": 0.72,
      "root_motion_source": "base_clip",
      "allow_as_source": true,
      "generation_depth": 1,
      "feasibility_score": 0.95,
      "missing_source_kinds": [],
      "llm_reasoning": "걷기 base + 상체 슬래시 overlay, root motion은 걷기 유지"
    },
    {
      "candidate_id": "monster_walk_attack_slash_A_002",
      "strategy": "slower_attack_overlay",
      "output_name": "monster_walk_attack_slash_slow_A",
      "duration": 1.0,
      "fps": 30,
      "base_clip": "monster_walk_forward",
      "overlay_clip": "MM_Attack_Slash_01",
      "blend_mode": "layered",
      "layer_mask": "upper_body",
      "overlay_time_scale": 0.92,
      "blend_in": 0.14,
      "blend_out": 0.22,
      "overlay_weight": 0.68,
      "root_motion_source": "base_clip",
      "allow_as_source": true,
      "generation_depth": 1,
      "feasibility_score": 0.88,
      "missing_source_kinds": [],
      "llm_reasoning": "공격을 조금 느리게 얹어서 무게감을 준 후보"
    }
  ]
}
```

### Hallucination 대응

LLM은 다음을 할 수 있다.

```text
존재하지 않는 source clip 이름 출력
범위 밖 값 (overlay_weight = 1.5) 출력
schema에 없는 필드 추가
```

방어 전략:

```text
v3 validation gate가 마지막 방어선
candidate별 validation 실행
validation 실패 후보는 제거
유효 후보가 1개도 없으면 reason을 LLM에 다시 주고 retry (최대 2회)
2회 실패 시 사용자에게 "이 입력은 어렵다, 다시 표현해달라" 반환
```

### Feasibility 거절 케이스

source가 부족한 입력이면 generator가 거절할 수 있어야 한다.

입력 예:

```text
"왼손에 든 단검을 떨어뜨리면서 뒤로 회피"
```

출력 예:

```json
{
  "feasibility_score": 0.25,
  "missing_source_kinds": ["item_drop", "left_hand_release"],
  "llm_reasoning": "단검을 떨어뜨리는 motion이 source library에 없음"
}
```

이게 없으면 generator가 무리하게 잘못된 recipe를 만들어내고 시스템이 noisy해진다.

---

## Recipe Validation Gate (v3 계승)

LLM이 만든 recipe는 반드시 v3 validation을 통과해야 한다. 이 게이트가 살아있는 한 hallucination은 시스템에 들어오지 못한다.

검사 항목:

```text
source_clip_exists (base, overlay 둘 다)
skeleton_compatible
retarget_profile_defined (skeleton 다를 때)
layer_mask_valid (bone_mask_table lookup 성공)
root_motion_source_valid (enum 4종 중 하나)
blend_window_valid (blend_in + blend_out <= duration)
overlay_weight_in_range (0.0 ~ 1.0)
overlay_time_scale > 0
generation_depth_valid (<= 2)
duration_match_error (출력 duration이 base / overlay 어느 쪽과도 너무 어긋나지 않음)
compatible_base_type_valid (overlay가 base type과 같이 쓰일 수 있는지)
```

전부 통과해야 bake 단계로 넘어간다. 실패는 retry 또는 사용자에게 반환.

---

## Bake Pipeline (v3 Phase 2 구체화)

### MVP: 수동 5개 → 자동화

```text
1. 처음 5개 recipe는 Unreal Editor에서 사람이 수동 bake
   - Sequencer 새로 생성
   - base clip을 lower body track으로 배치
   - overlay clip을 upper body track으로 배치 (layered blend per bone)
   - blend in/out / weight / time scale 적용
   - "Bake to Anim Sequence" 메뉴 사용
   - 새 AnimSequence asset 저장

2. 수동 5개에서 워크플로 확정 후 자동화
   - Editor Utility Blueprint 또는
   - unreal.AnimSequence Python API
```

**처음부터 자동화로 가면 dead end가 많다.** 수동 5개로 워크플로를 굳히고 그걸 그대로 스크립트화하는 게 가장 빠른 길이다.

### Bake Pipeline 순서

```text
1. recipe 로드 + validation
2. skeleton compatibility check
3. base / overlay clip Unreal asset 로드
4. Sequencer 생성
5. base clip 배치
6. overlay clip 배치 + layered blend per bone 설정
7. blend in / out / weight / time scale 적용
8. root motion source 적용
9. duration 자르기
10. Sequencer → AnimSequence bake
11. 새 asset save
12. preview MP4 또는 GIF render
13. metadata 기록 (bake_metadata.json)
14. review queue 등록
```

---

## Preview Export

검수 속도가 시스템 처리량을 결정한다. **Editor 열어서 보는 건 너무 느리다.**

```text
Unreal Movie Render Queue → MP4 export
또는 Sequencer + ffmpeg → GIF
화질 720p, 30fps, 2~3초 길이
파일명: forge/previews/<output_name>.mp4
```

이 preview가 review UI에 바로 임베드되어 사람이 30초 이내에 검수할 수 있어야 한다. preview pipeline이 없으면 review가 병목이 되어 데이터가 쌓이지 않는다.

---

## Human Review

### Multi-candidate Review

Stage 1부터 같은 입력에 대해 후보 3~5개를 만든다. review UI는 후보를 나란히 보여주고 사람이 best candidate를 고를 수 있어야 한다.

```text
input_text 1개
→ recipe 후보 3~5개
→ validation 통과 후보만 preview 생성
→ 사람이 best / usable / reject를 선택
```

이 데이터는 나중에 pairwise preference로 바로 전환된다. 처음부터 완전한 RLHF UI를 만들 필요는 없지만, candidate group id와 선택 결과는 반드시 저장한다.

### Binary 금지, quality_score + reject_reasons

v3의 단순 approve / reject는 학습 신호로 너무 거칠다. 다음 두 가지를 함께 수집한다.

```json
{
  "candidate_group_id": "grp_walk_attack_slash_20260520_001",
  "candidate_id": "monster_walk_attack_slash_A_003",
  "input_text": "걷는 중에 상체로 베는 공격",
  "recipe_path": "forge/recipes/monster_walk_attack_slash_A_003.json",
  "preview_mp4_path": "forge/previews/monster_walk_attack_slash_A_003.mp4",

  "review_status": "approved",
  "candidate_rank": 1,
  "selected_as_best": true,
  "quality_score": 4,
  "reject_reasons": [],
  "review_notes": "blend_in이 살짝 짧음. 다음엔 0.14쯤?",
  "reviewer": "darcy",
  "reviewed_at": "2026-05-25T14:33:00Z"
}
```

### review_status enum

```text
pending
approved
rejected
needs_revision
```

### quality_score

```text
1 ~ 5 정수
1: 완전히 망함
3: 쓸 만함
5: 그대로 게임에 넣어도 됨
```

### reject_reasons enum

```text
wrong_clip_selection   - 잘못된 source clip을 골랐다
wrong_weight           - clip은 맞는데 weight가 별로
wrong_timing           - blend in / out 또는 time scale 문제
bad_bake_result        - recipe는 OK인데 결과가 시각적으로 망함 (foot sliding 등)
not_what_i_asked       - 입력 의도와 다른 결과
duration_off           - 길이가 의도와 맞지 않음
```

**이 카테고리가 없으면** reject 신호가 noisy해서 wrong_clip 문제인지 wrong_weight 문제인지 모델이 학습 시 구분 못한다.

### Pairwise Preference (Stage 5부터)

```text
같은 입력에 대해 generator가 3개 후보 생성
사람이 best / middle / worst로 ranking
이 데이터가 reward model 학습에 사용됨
```

Stage 1~4에서는 candidate best pick + quality_score로 충분하다. Stage 5 RLHF 들어갈 때 정식 pairwise ranking UI를 켠다.

---

## 학습 진화 경로 (Stage 1~6)

### Stage 1: LLM Prompted Generator (Day 1~)

```text
Claude API에 system prompt로 source library + structured motion fields + recipe schema 주입
첫 데이터 0개, 즉시 시작
입력당 recipe 후보 3~5개 생성
v3 validation gate가 hallucination 방어
출력 quality는 description 품질에 비례
```

### Stage 2: Data Collection (Week 1~4)

```text
review UI에서 quality_score + reject_reasons 수집
candidate_group_id, candidate_rank, selected_as_best 수집
JSONL로 누적: forge/training_data/<date>.jsonl
목표: 200 ~ 500 reviewed sample
```

각 row 형식:

```json
{
  "input_text": "...",
  "recipe": {...},
  "candidate_group_id": "...",
  "candidate_rank": 1,
  "selected_as_best": true,
  "quality_score": 4,
  "reject_reasons": [],
  "human_notes": "...",
  "timestamp": "..."
}
```

### Stage 3: Retrieval / Few-shot Prompt Improvement (Sample 50+)

```text
review 데이터가 조금 쌓이면 곧바로 fine-tune하지 않는다.
먼저 approved / high-score 예시를 검색해서 prompt에 few-shot으로 넣는다.
입력과 비슷한 과거 요청, 성공 recipe, reject reason을 같이 제공한다.
```

이 단계가 SFT보다 먼저다. 데이터가 적을 때는 fine-tune보다 retrieval + few-shot이 더 안정적이다.

예시:

```text
현재 입력: "걷는 중에 상체로 베는 공격"
검색된 예시: 과거 approved walk + slash recipe 3개
LLM prompt: source library + schema + retrieved examples + 현재 입력
```

### Stage 4: Supervised Fine-Tune (Sample 300+)

```text
approved recipe만 모방 학습
작은 transformer 또는 LLM fine-tune
평가: held-out test set에서 사람 선호 일치율
```

이 단계부터 외부 LLM API 의존도를 줄일 수 있다.

### Stage 5: RLHF / DPO (Sample 500+ pairwise)

```text
pairwise preference 데이터로 reward model 학습
recipe policy를 reward로 RL fine-tune (PPO 또는 DPO)
"AnimRL"이 진짜로 RL이 되는 지점
```

### Stage 6: Distillation (Production 정착 후)

```text
비용 절감 위해 작은 specialized model로 distill
inference latency < 1초 목표
production deployment
```

---

## MVP 3주 일정 (Part-time)

### Week 1: Asset Foundation

```text
Day 1: Monster pack 1개 구매 ($30 ~ 50)
Day 2 ~ 3: 30 ~ 50개 clip 선정 + description / structured motion fields 작성
Day 4: source_library.json 정리, skeleton / retarget 정책 확정
Day 5: Description Sanity Check (LLM에 5개 입력 던져서 매칭 quality 확인)
```

**Week 1의 80%는 description 작성이다.** 빨리 끝내려 하지 말 것.

### Week 2: LLM Generator + Mock Bake

```text
Day 1 ~ 2: Claude API + system prompt 짜기
Day 3: v3 validation gate 구현
Day 4 ~ 5: Mock bake (실제 pose 안 만들고 candidate recipe + metadata만 JSON으로 저장)
          이 단계에서 자연어 → recipe → validation 흐름 검증
```

Mock bake에서 recipe quality를 사람이 JSON 읽어서 평가 가능. 시각 검증은 Week 3.

### Week 3: Unreal 실제 Bake + Review Loop

```text
Day 1 ~ 2: Unreal Sequencer 수동 bake 5개 시도 → 워크플로 확정
Day 3: bake 자동화 스크립트 (Editor Utility 또는 Python)
Day 4: MP4 preview export 자동화
Day 5: 간단한 review UI (Notion DB / 로컬 web app / 또는 JSON + 사람 편집)
```

3주가 끝나면 진짜로 **"자연어 입력 → 새 AnimSequence" 시스템이 동작**한다.

---

## Success Criteria

### Week 1 통과 조건

```text
source_library.json에 30+ clip 등록
각 clip에 description + natural_language_tags + structured motion fields + preview_gif_path
LLM Sanity Check 5개 중 4개 이상 매칭 성공
```

### Week 2 통과 조건

```text
자연어 입력 5개에 대해 generator가 입력당 recipe 후보 3개 이상 출력
각 입력마다 validation 통과 후보가 1개 이상 존재
hallucination(범위 밖 값, 존재 않는 clip)이 validation gate에서 차단됨
recipe JSON이 v3 schema와 일치
```

### Week 3 통과 조건

```text
recipe 1개가 실제 AnimSequence asset으로 bake됨
bake된 asset을 Unreal Editor에서 재생 가능
MP4 preview가 review UI에 표시됨
사람이 quality_score + reject_reasons 기록 가능
review 결과가 JSONL로 저장됨
```

### v4 전체 통과 조건

```text
"걷는 중에 상체로 베는 공격" 같은 자연어 입력 10개 중
70% 이상이 후보 중 1개 이상 approved 또는 needs_revision (rejected만 있는 상태 아님)
review 데이터 100개 누적
승인된 baked clip 중 최소 1개가 source library에 등록되어
다른 recipe의 재료로 재사용됨
```

---

## 한계와 주의

### 1. Description 품질이 천장

LLM 자체보다 source clip description이 시스템 quality의 천장이다. description이 무성의하면 GPT-5 / Claude-Opus여도 결과는 흐릿하다.

### 2. License

마켓 asset을 bake한 결과를 같은 게임 안에서 쓰는 건 일반적으로 OK. **재배포·판매는 별도**. 토이프로젝트 범위 안에서는 무관.

### 3. Cross-pack은 v4 범위 밖

다른 pack끼리 섞으려면 IK Retargeter 설정에 며칠 잡힌다. v4는 **한 pack 안에서만** layered blend.

### 4. Generation Depth 제한

`generation_depth <= 2`. bake한 결과 위에 또 bake를 두 번 이상 쌓으면 quality cascading 손실이 누적된다. 이 ceiling을 푸는 시점은 metric이 안정된 뒤에 결정.

### 5. Stage 4 SFT는 데이터 300개 이전엔 무의미

SFT를 너무 일찍 도입하면 LLM API보다 성능이 나쁠 가능성이 높다. 300개 이상 review 데이터가 쌓이기 전까지는 Stage 1 LLM prompted와 Stage 3 retrieval / few-shot 개선을 유지한다.

### 6. Pairwise Preference UI 없으면 Stage 5 못 감

Stage 5 RLHF는 pairwise 데이터를 요구. Stage 5 도달 직전에 review UI를 ranking 형태로 업그레이드해야 한다. Stage 1 ~ 4는 candidate best pick + quality_score로 충분하다.

### 7. Bake 자동화는 수동 5개 이후

수동 5개 없이 자동화 먼저 짜면 거의 항상 dead end. 워크플로를 사람이 먼저 굳히고 스크립트화한다.

### 8. 후보를 너무 많이 만들면 review가 병목

Stage 1 기본 후보 수는 3개다. 5개 이상은 review 시간이 늘어나므로 validation 품질이 안정된 뒤에만 늘린다.

---

## 파일 / 디렉토리 명명

```text
MonsterAnimForge_v4.md
forge/
  source_library.json
  bone_mask_table.json
  retarget_profiles.json
  recipes/
    <output_name>.json
  candidate_groups/
    <candidate_group_id>.json
  bakes/
    <output_name>.uasset
  previews/
    <output_name>.mp4
    <output_name>.gif
  reviews/
    queue.json
  training_data/
    <date>.jsonl
  retrieval_examples/
    approved_examples.jsonl
```

기존 디렉토리 이름 `AnimRL-Monster-Lab`은 그대로 두어도 무방하지만, 정체성에 맞춰 `MonsterAnimForge`로 rename해도 좋다.

---

## 트랙 관계 다이어그램

```text
Monster Anim Forge (v4)         ← 자연어 입력 + LLM + 사람 검수 + 학습 루프
    │
    │ uses
    ▼
Anim Bake Pipeline (v3)         ← recipe schema + validation + Unreal bake
    │
    │ separate but coexists
    ▼
AnimRL Runtime Control (v1/v2)  ← 런타임 blend parameter 정책
```

v4는 v3 위에 얹혔고, v1 / v2는 별도 트랙으로 살아있다. 세 트랙은 서로 어긋나지 않는다.

---

## 최종 판단

너가 진짜로 하고 싶은 건 "RL로 매 프레임 관절을 흔드는 것"이 아니었다.

```text
자연어 한 줄로 새 애니메이션 에셋을 만들고
사람이 검수하고
그 데이터로 시스템이 점점 똑똑해지는 것
```

이게 v4의 정체성이고, 그래서 프로젝트 이름을 **Monster Anim Forge**로 바꾸는 게 맞다. RL은 Stage 4 옵션으로 살아있고, 시스템 정체성은 **"AI 기반 애니메이션 제작 파이프라인 + 사람 검수 루프"**다.

가장 먼저 해야 할 것은 모델도 아니고 bake 자동화도 아니다.

**Week 1의 description 작업이다.**

description 50개 잘 다는 데 2~3시간만 쓰면 시스템 quality의 80%가 그 시점에 결정된다. 거기서부터 시작한다.

범위는 작게, 가정은 정확하게, 사람이 검수하는 루프는 처음부터 살아있게.
