# Gauntlet Loop v3 — 상업 프로덕션 실행 프로토콜

> **핵심 정의:** 빌더(구현)와 독립 fresh-context 크리틱(검증)을 분리하고, **실제 레퍼런스·기계적 게이트·블라인드 시각/게임플레이 감사**를 통과할 때까지 반복하는 폐쇄 품질 루프.
> **v3 업그레이드(2026-12-05 실전 회고 반영):**
> - **맹점 ① 해결 (모션 말단 기형 누락):** 등 뒤 원거리 1각도 + 픽셀 변화량(`allChanged`)만 보던 검증이 달리기 중 손목/손가락 뒤틀림을 놓쳤다 → **모캡/리타겟팅 우선 원칙 + 3각도 클로즈업 말단 해부학 감사(`G3`)** 도입.
> - **맹점 ② 해결 (원작 판타지/스킬 빈약):** 내부 문서만 보고 기본 동사 3~4개로 MVP를 축소해 원작 시그니처 기술 다양성이 빠졌다 → **Phase 0.5 도메인·원작 웹 리서치 게이트 + 헌법 6(`Fantasy Depth & Reference Fidelity`) + `G6`** 도입.

---

## 1. 6대 BLOCKING 헌법 (하나라도 위반 시 무조건 FAIL)

기능 테스트(에러 0건, 빌드 성공, FPS 정상)가 전부 PASS여도 **아래 6대 헌법 중 하나라도 위반하면 즉시 FAIL → 수정 → 재라운드**한다.

| # | 헌법 | 핵심 기준 | 위반 시 |
|---|---|---|---|
| **1** | **Anti-HTML-CSS Stink** | 생 CSS 사각 박스·ASCII/텍스트 아이콘·웹 어드민 버튼 HUD 전면 금지. 9-slice 아트 프레임 + 전용 일러스트 아이콘 + 고대비 키캡 필수 | **BLOCKING FAIL** |
| **2** | **No Static Statues & Broken Anatomy** | 차렷 미끄러짐 + **손목 꺾임·손바닥 기형적 펼쳐짐·팔꿈치/무릎 역관절·목 뒤집힘·발바닥 지면 관통** 금지. **전면 3/4 · 측면 90° · 후면 3각도 클로즈업 4프레임** 검증 필수 | **BLOCKING FAIL** |
| **3** | **Audio Is 50% of Game Feel** | 순수 오실레이터 비프음 금지. 상황별 3단 적응형 BGM + 레이어드 SFX 100% 디코드 및 전이 로그 검증 | **BLOCKING FAIL** |
| **4** | **World-Character Parity** | 캐릭터만 고퀄이고 바닥·프롭·구름·VFX·상향 시야 하단면이 저급 원시 도형/화이트아웃인 불일치 금지. 부유 지오메트리·승리 포즈 관통 0건 | **BLOCKING FAIL** |
| **5** | **First-60s Commercial Hook** | 타이틀 3초·실플레이 60초 안에 핵심 USP·손맛·클립 각도(쇼츠/틱톡 썸네일급 구도) 전달 | **BLOCKING FAIL** |
| **6** | **Fantasy Depth & Reference Fidelity** | 원작 IP·장르를 **웹 리서치 없이 3~4개 기본 동사로 축소한 '빈껍데기 MVP' 금지**. Phase 0.5 레퍼런스 매트릭스의 시그니처 기술군과 조합 창발성이 실제 플레이에서 발동·체감되어야 PASS | **BLOCKING FAIL** |

---

## 2. 실행 페이즈 (Phase 0 → Phase 4)

### Phase 0. Knowledge Load (사전 규칙 로딩)
- 6대 BLOCKING 헌법, 과거 크리틱 누적 로그(재발 방지), 영역별 파이프라인(리깅/UI/오디오) 로딩.

### Phase 0.5. Domain & Reference Research Gate (신설 — BLOCKING)
**상상으로 기획을 축소하지 않는다.** 구현 착수 전 반드시 수행:
1. **외부 웹 검색 의무화:** 원작 IP(예: 아바타 어스벤딩, 나루토 인술 등)·장르·레퍼런스 게임의 **시그니처 기술·메커니즘·조작감 사례를 웹 검색으로 전수 조사**.
2. **`Reference Skill & Fantasy Matrix` 작성:**
   - 최소 **8~12종** 시그니처 기술을 `[기술명 | 원작 연출 | 조작/물리 메커니즘 | 채택(Core/Unlock/Defer) | 제외 사유]` 표로 고정.
   - 공격·방어·이동·지형변형·제어·스킬 조합(Combo) 축에 고르게 배치.
3. **임의 MVP 축소 금지:** 핵심 판타지를 구성하는 시그니처 기술군을 근거 없이 3~4개 동사로 잘라내지 않는다.

### Phase 1. Art Bible, Motion & Asset Lock
- **3D 모델 & 애니메이션 소스 우선순위:**
  1. **1순위 — 검증된 모캡/리타겟팅 클립** (Mixamo, `Motion2MixamoRig`, `UniMate` 등 실제 인체 역학 보장).
  2. **2순위 — Blender 커스텀 키프레임 베이크** (모캡 불가 동작 한정). 반드시 **손목(`Hand`)·손가락(`Finger`) 주먹/자연 굴곡 본까지 명시 제어**.
- **엔진 투입 전 Blender 3각도 클로즈업 프리뷰 시트 (BLOCKING):** `Run` 및 핵심 공격/스킬을 **전면 3/4 · 측면 90° · 후면** 3각도 × 4프레임으로 렌더해 말단 해부학 결함 0건 확인 후 납품.
- **상향 시야 360° 마감:** 공중 부양 프롭·바위·비행체는 평평한 바닥 절단면을 남기지 말고 하단까지 스컬핑·UV 매핑 완료.
- **UI 아트 & 오디오:** 9-slice 프레임·전용 아이콘·3단 적응형 BGM·레이어드 SFX 사전 락인.

### Phase 2. Implementation & Wiring
- 시뮬레이션(`src/sim/`)과 렌더(`src/render/`) 분리, 고정 `dt` 물리, `AnimationMixer` 상태 머신, Phase 0.5 매트릭스 기반 시그니처 스킬셋·조합 상호작용 배선.
- 매 마일스톤 `tsc --noEmit && build && unit tests` 통과.

### Phase 3. Verification Gates (기계적 게이트 G1~G6 + 독립 블라인드 크리틱)

#### A. 기계적 게이트 (Deterministic Gates — 전부 PASS 필수)
1. **`G1_zeroErrors`:** 콘솔·페이지·네트워크 404 에러 0건
2. **`G2_assetsLoaded`:** GLB·텍스처·아이콘·오디오 100% 로드, `min_y == 0.0` 접지, 번들/드로우 콜/FPS 예산 준수
3. **`G3_skeletalMotionAndAnatomyAudit` (v3 강화):**
   - `Run` 및 핵심 공격/스킬 연속 4프레임(0/150/300/450ms) 포즈 변화량 검증 (`poseDelta > threshold`)
   - **등 뒤 1각도 금지 → 전면 3/4 · 측면 90° · 후면 3각도 클로즈업 스트립** 캡처 필수
4. **`G4_uiArtAudit`:** 상·하단 HUD·모달·카드 1:1 크롭 + ASCII/텍스트 아이콘 0건 검사
5. **`G5_audioDecode`:** 전체 BGM/SFX 100% 디코드 및 3단 BGM 전이 로그 검증
6. **`G6_fantasyAndSkillDepth` (v3 신설):** Phase 0.5 매트릭스의 채택 시그니처 기술 전원이 실제 헤드리스 플레이스루에서 발동·시각화·전투 효과 검증되었는지 텔레메트리 + 스킬별 전용 스크린샷으로 입증

#### B. 독립 블라인드 크리틱 (Fresh-Context Blind Critic)
- 빌더의 대화·추론·수정 로그를 **전달하지 않는 새 컨텍스트**로 스폰.
- **실제 렌더링 산출물(전체 샷 + 3각도 모션/해부학 클로즈업 + HUD 크롭 + 스킬별 증거 샷 + Phase 0.5 매트릭스 + 기계 리포트)**만 보고 **6대 BLOCKING 헌법**을 채점.
- 단 1건의 BLOCKING 결함이라도 있으면 **FAIL → 원인 수정 → 재검증 → 새 블라인드 크리틱** 루프 반복.

### Phase 4. Feedback Writeback (지식 환류 — MUST)
- 크리틱 또는 사용자 직접 플레이에서 새 결함이 나오면 누적 로그에 `[증상 | 근본 원인 | 재발 방지 규칙]`을 기록하고, 반복 패턴은 헌법·게이트로 즉시 승격한다.

---

## 3. 배경 & 생태계 레퍼런스 (원본 조사 메모 보존)

### 원본 방식
Matt Shumer가 한 것도 그냥 Claude Code에 짧은 프롬프트 하나 던지고 방치한 거야.  
서브에이전트 팬아웃, `/loop`, ultracode 같은 **Claude Code가 이미 갖고 있는 기능**을 활용한 거지, 별도의 커스텀 하네스 코드를 짠 게 아님.

### 지금 공개된 것들
GitHub에 있는 거의 모든 레포가 이런 형태다:

| 레포 | 성격 | 비고 |
|------|------|------|
| [duolahypercho/gauntlet-loop](https://github.com/duolahypercho/gauntlet-loop) | Pure prompt skill | README에 명시: **"No harness. No state machine. No helper scripts. Pure prompt."** |
| [robonuggets/gauntlet-loop](https://github.com/robonuggets/gauntlet-loop) | 프롬프트 생성 스킬 | 목표 주면 프롬프트 하나 만들어줌 |
| [NathanMaine/gauntletx](https://github.com/NathanMaine/gauntletx) | 프롬프트 생성기 | 여러 타겟(Claude Code, Codex, 로컬 모델 등)에 맞게 프롬프트 만들어줌 |
| [emernuness/gauntlet-loop-skill](https://github.com/emernuness/gauntlet-loop-skill) 등 | SKILL.md 기반 | 설치하면 에이전트가 알아서 루프 돌리게 유도 |

전부 **SKILL.md**나 프롬프트 템플릿을 설치해서 Claude Code/Codex에 넣는 방식이다.  
실제 실행(서브에이전트 스폰, 블라인드 비교, 루프)은 호스트 에이전트가 담당한다.

### 조금 더 구조가 있는 것들
- [Yash-1511/gauntlet-loop](https://github.com/Yash-1511/gauntlet-loop): 상태 저장, 증거(evidence), 재개 가능한 구조 등을 추가했다고 주장
- orchflows 쪽에 워크플로우로 패키징한 것도 있음

하지만 이것들도 “독립 실행 가능한 하네스 런타임”이라기보다는, 여전히 Claude Code/Codex 위에서 도는 스킬·워크플로우 확장에 가깝다.

### 결론
- **순수 프롬프트 + 기존 에이전트 하네스**가 본체다.
- 별도 하네스 코드를 원하면 거의 없다고 보면 되고, 지금 나와 있는 건 대부분 “프롬프트를 잘 만들어서 넣어주는 스킬”이다.
- 네가 Hermes Agent나 자체 멀티에이전트 시스템을 만들고 있다면, 이 패턴을 직접 구현하는 게 맞다 (빌더/크리틱 분리 + 블라인드 비교 + 루프 + 위 v3 6대 헌법 & G1~G6 게이트).
