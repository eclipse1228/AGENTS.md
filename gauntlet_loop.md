**Gauntlet Loop**는 2026년 7월 Matt Shumer가 만든 AI 에이전트 프롬프팅 기법이야. 게임 개발에서 특히 유명해진 방법이지.

### 핵심 아이디어
“빌더가 만들고, 별도의 냉혹한 크리틱이 실제 레퍼런스와 블라인드 비교해서 이길 때까지 루프 돌린다.”

1. **목표만 준다** (구현 방법은 안 줌).  
2. **실제 레퍼런스(바)**를 준다. 예: 최신 Call of Duty 스크린샷/영상.  
3. 리드 에이전트가 작업을 작은 단위로 쪼갠다 (텍스처, 물리, 조명, 조작감, UI 등).  
4. 각 단위마다 **빌더 서브에이전트** + **별도 크리틱 서브에이전트**(fresh context, 빌더 추론을 못 봄)가 붙는다.  
5. 크리틱은 결과물을 레퍼런스와 **블라인드 사이드바이사이드**로 비교해서 승자를 고른다. 지면 가장 큰 갭을 피드백하고 다시 만든다.  
6. 이길 때까지(또는 네가 멈출 때까지) 반복.

사용자 본인이 브레이크 역할을 한다. 루프에 고정된 라운드 제한을 두지 않는 게 포인트야.

### 어떻게 유명해졌나
Matt Shumer가 Claude Code + Opus 5로 **단 하나의 짧은 프롬프트**만 주고 방치했더니, Three.js로 약 55,000줄짜리 FPS(“Claude of Duty”)를 만들었음. 외부 에셋 없이 전부 코드로 생성. X에서 수백만 뷰를 찍고 사람들이 “가짜다”라고 해서 프롬프트랑 코드를 공개한 뒤 더 퍼졌다.

원본 프롬프트 구조는 대략 이 정도다 (세 단락 정도):

> 최신 Call of Duty 수준의 1인칭 슈터를 만들어라. 완전히 완벽하게, AAA 퀄리티로.  
> 서브에이전트를 팬아웃해서 각 부분을 따로 다루고, 각 부분에 대해 별도의 냉혹한 크리틱이 시각적으로 체크하게 해라.  
> 실제 CoD와 블라인드로 사이드바이사이드 비교해서 이길 때까지 /loop 해라. Three.js로. ultracode 써라.

이 방식으로 사람들이 카타마리 스타일, 카트 레이서, 로그라이크 등 브라우저 게임을 많이 만들었다. somethingbig.ai에 플레이 가능한 게임 모음도 있다.

### 장점과 한계
**장점**
- “AI가 만든 거 치고는 괜찮네” 수준을 넘어 실제 레퍼런스에 가까워지게 만든다.
- 주관적·시각적 작업(게임 비주얼, 조작감, 라이팅)에 특히 잘 맞음.
- 구현 디테일을 안 줘서 모델이 알아서 분해하고 오케스트레이션하게 함.

**한계 / 주의점**
- **비용이 엄청남**. 수십~수백 시간, 수억 토큰, 수백 달러 단위로 쉽게 나감.
- 제대로 된 에이전트 하니스가 필요함 (Claude Code, Codex 등 서브에이전트 + 코드 실행 + 렌더링 가능한 환경). 일반 채팅창으로는 안 됨.
- Zero-to-one 보다는 이미 어느 정도 뼈대가 있는 걸 다듬거나, 명확한 레퍼런스가 있는 경우에 훨씬 잘 작동한다는 테스트 결과가 있음.
- 크리틱이 “이겼다”고 해도 실제 재미·조작감은 사람이 플레이해봐야 함.

### 참고 자료
- 원본 설명: [somethingbig.ai/gauntlet-loop](https://somethingbig.ai/gauntlet-loop)
- Claude of Duty 레포: [github.com/mshumer/Claude-of-Duty](https://github.com/mshumer/Claude-of-Duty)
- 테스트 후기 (4번 돌려본 글): WotAI 블로그
- 여러 곳에서 스킬로 패키징해둔 것도 있음 (Claude Code `/gauntlet-loop` 같은 형태)

- **대부분 프롬프트(스킬)만 있다.** 별도의 독립적인 하네스 코드는 거의 없고, Claude Code나 Codex 같은 기존 에이전트 하네스를 그대로 쓰는 구조야.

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
