# Monster Anim Forge

자연어 한 줄 → 기존 애니메이션 에셋 조합 → 새 AnimSequence bake → 사람 검수 → 학습 데이터 루프.

상세 설계는 [MonsterAnimForge_v4.md](MonsterAnimForge_v4.md). v1~v3은 이력용으로 같이 둔다.

## 현재 상태

설계 문서만 있는 단계. 코드/에셋/Unreal 프로젝트 없음.

## 문서

- [v1: AnimRL Monster Lab — Joint Control](AnimRL_Monster_Lab_Joint_Control.md) — 초기 RL 런타임 제어 컨셉
- [v2: Joint Control v2](AnimRL_Monster_Lab_Joint_Control_v2.md) — 런타임 제어 정교화
- [v3: Animation Bake Pipeline](AnimRL_Monster_Lab_Animation_Bake_v3.md) — recipe → AnimSequence 오프라인 bake 인프라
- [v4: Monster Anim Forge](MonsterAnimForge_v4.md) — 자연어 → recipe → bake → 검수 → 학습 루프 (현행 트랙)

## TODO

### Week 1 — Asset Foundation
- [ ] Monster animation pack 1개 구매 ($30~50)
- [ ] 30~50개 source clip 선정
- [ ] clip별 `description` 작성 (GIF 보면서 손으로, 2~3시간)
- [ ] clip별 structured motion fields 작성 (`motion_verb`, `body_region`, `root_motion_profile`, `movement_direction`, `weapon`, `start_pose`, `end_pose`, `compatible_base_types`, `intensity`)
- [ ] `forge/source_library.json` 정리
- [ ] skeleton / retarget 정책 확정
- [ ] Description Sanity Check: LLM에 5개 입력 던져 매칭 quality 확인 (4/5 이상이면 통과)

### Week 2 — LLM Generator + Mock Bake
- [ ] Claude API 호출 + system prompt 구성 (source library + motion fields + recipe schema + few-shot)
- [ ] `generate_recipe_candidates()` 구현 (입력당 후보 3~5개)
- [ ] v3 validation gate 구현 (`source_clip_exists`, `skeleton_compatible`, `layer_mask_valid`, `root_motion_source_valid`, `blend_window_valid`, `overlay_weight_in_range`, `overlay_time_scale > 0`, `generation_depth_valid`, `duration_match_error`, `compatible_base_type_valid`)
- [ ] Mock bake: candidate recipe + metadata JSON만 저장 (실제 pose 없이)
- [ ] 자연어 입력 5개로 generator → validation 흐름 검증

### Week 3 — Unreal Bake + Review Loop
- [ ] Unreal Sequencer 수동 bake 5개 → 워크플로 확정
- [ ] Bake 자동화 (Editor Utility Blueprint 또는 `unreal.AnimSequence` Python API)
- [ ] MP4 preview export 자동화 (Movie Render Queue 또는 Sequencer + ffmpeg)
- [ ] Review UI (Notion DB / 로컬 web app / JSONL 편집 중 택1)
- [ ] `quality_score` (1~5) + `reject_reasons` enum 수집
- [ ] `candidate_group_id`, `candidate_rank`, `selected_as_best` 저장
- [ ] 승인된 baked clip을 source library에 `generation_depth=1`로 등록

### 누적 / Stage 진화 (Week 3 이후)
- [ ] `forge/training_data/<date>.jsonl` 누적 (목표 200~500 sample)
- [ ] Stage 3: approved 예시를 retrieval / few-shot으로 prompt에 주입 (sample 50+)
- [ ] Stage 4: approved recipe로 SFT (sample 300+)
- [ ] Stage 5: pairwise ranking UI + RLHF/DPO (sample 500+)
- [ ] Stage 6: distillation, inference latency < 1초

## 디렉토리 계획 (v4 §파일/디렉토리 명명)

```
forge/
  source_library.json
  bone_mask_table.json
  retarget_profiles.json
  recipes/<output_name>.json
  candidate_groups/<candidate_group_id>.json
  bakes/<output_name>.uasset
  previews/<output_name>.{mp4,gif}
  reviews/queue.json
  training_data/<date>.jsonl
  retrieval_examples/approved_examples.jsonl
```

## v4 전체 통과 조건

- 자연어 입력 10개 중 70% 이상에서 후보 1개 이상 `approved` 또는 `needs_revision` (rejected-only 상태 아님)
- review 데이터 100개 누적
- 승인된 baked clip 최소 1개가 source library에 등록되어 다른 recipe의 재료로 재사용
