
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
- 네가 Hermes Agent나 자체 멀티에이전트 시스템을 만들고 있다면, 이 패턴을 직접 구현하는 게 맞다 (빌더/크리틱 분리 + 블라인드 비교 + 루프).
