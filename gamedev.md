기획, 엔진 조작, 웹게임, 2D·3D 에셋, 모션, 서버 순서로 묶었고 각각 어떻게 쓰는지만 한 줄로 적었어요~ 시간은 금이니 빠르게 대부분 Claude Code·Codex·Cursor에 바로 붙는 에이전트 스킬이에요

① 기획 & 진행 관리

eremes81/game-design-ai-practice — 24년 차 게임 기획자가 쓴 Claude Code 실무서예요. 전투·밸런스·레벨 중 필요한 챕터를 골라 예제 코드를 그대로 돌려보면 됩니다

dudwns0921/claude-gamedev-kit — 게임 폴더에 플러그인을 설치하고 "아늑한 농장 게임 만들고 싶어"라고 말하면 에이전트들이 스펙→디자인→빌드 사이클을 돌려요. board 스킬로 진행 상황을 대시보드로 봅니다

OpenDCAI/GameFactory-3A — 요구사항을 주고 setting_overview.md부터 읽게 하면 이미지·3D·모션·사운드를 만들고 UE5·Unity·Godot·three.js 코드까지 짜줘요

② AI가 엔진과 툴을 직접 조작

Unity-Technologies/skills — 유니티 공식 스킬이에요. npx skills add Unity-Technologies/skills 한 줄이면 프로젝트 생성·빌드·패키지 관리를 에이전트가 맡아요

EL4CTEO/blender-skills — 블렌더 스킬 28개. 모델링·UV·리깅·베이킹·익스포트를 말로 시킬 수 있어요

scenario-labs/skills — 텍스처·스카이박스·3D 에셋을 생성하고, Blender·Maya·ZBrush·Unreal·Unity를 다루는 전문가 스킬도 들어 있어요

③ three.js 웹게임
majidmanzarpour/threejs-game-skills — 설치하고 “threejs-game-director로 만들어줘” 하면 게임플레이·그래픽·UI·사운드·검증을 알아서 나눠 맡겨요

MengTo/Skills — 전투 애니메이션, 몬스터·적 시스템, 레벨 작성, 플레이 테스트 스킬을 필요한 것만 골라 쓰는 모음

lovisdotio/video-to-game — 게임플레이 영상을 넣으면 프레임을 분석하고 에셋을 생성해서 브라우저에서 플레이되는 게임으로 만들어요 (fal API 키 필요)

viettranx/3dviz-pro-max — 아이디어 한 줄을 돌아다닐 수 있는 3D 씬으로 바꿔줘요

④ 이펙트·예제·최적화
achrefelouafi/LinearAbiltyCastingThreeJS — 텍스처 없이 GLSL 셰이더만으로 만든 롤식 스킬샷 이펙트 샌드박스. 이펙트 코드 공부하기 좋아요

boona13/mykonos-island-voxels — 14×14 격자에 클릭으로 블록을 쌓는 아이소메트릭 마을 빌더. npx serve .로 바로 띄워서 빌드 시스템 참고용으로 써요

gykim80/andrew_game_perf — /game-perf src/ --fix 한 줄로 AI가 짠 게임 코드에서 프레임 드랍 패턴 10가지를 찾아 고쳐줘요 (Three.js·PixiJS·Phaser·React)

⑤ 2D 스프라이트 & 픽셀아트

aldegad/sprite-gen — 기준 이미지 한 장으로 같은 캐릭터를 유지한 채 포즈별 투명 프레임과 엔진에서 바로 쓰는 스프라이트 시트를 뽑아줘요. 모션 루프 영상도 만들 수 있어요

handsupmin/mono-pix — AI가 만든 가짜 픽셀아트의 흐린 경계와 어긋난 격자를 진짜 픽셀 그리드로 고쳐줘요. 브라우저에서 무료로 쓰고 설치도 필요 없어요

⑥ 3D 모션 & 애니메이션

MaxLiu22/Motion2MixamoRig — 한 사람이 나오는 동작 영상(사진도 가능)을 Mixamo 캐릭터에 입혀 .glb로 내보내요. 블렌더 애드온 버전은 코딩 없이 쓸 수 있어요

Friedrich-M/UniMate — 사람·네발짐승·새·용처럼 뼈대가 달라도 텍스트 한 줄로 애니메이션을 만들어요. 내가 리깅한 GLB·FBX 모델도 넣을 수 있어요

alchaincyf/3d-vibe-coding-handbook — 이미지로 3D 모델을 만든 뒤 폴리곤 줄이기·리깅·애니메이션까지 직접 해보고 쓴 386쪽 핸드북(중국어). 문제 증상별로 찾아보는 색인이 알짜예요


게임개발 스킬+ 
https://github.com/gamedev-skills/awesome-gamedev-agent-skills

---
(추가)
cowboy76
Game Threads
11/16/26
① 기획 & 진행 관리
eremes81/game-design-ai-practice — 24년 차 게임 기획자가 쓴 Claude Code 실무서예요. 전투·밸런스·레벨 중 필요한 챕터를 골라 예제 코드를 그대로 돌려보면 됩니다
dudwns0921/claude-gamedev-kit — 게임 폴더에 플러그인을 설치하고 "아늑한 농장 게임 만들고 싶어"라고 말하면 에이전트들이 스펙→디자인→빌드 사이클을 돌려요. board 스킬로 진행 상황을 대시보드로 봅니다
OpenDCAI/GameFactory-3A — 요구사항을 주고 setting_overview.md부터 읽게 하면 이미지·3D·모션·사운드를 만들고 UE5·Unity·Godot·three.js 코드까지 짜줘요  
 
2
/
7
cowboy76
Game Threads
11/16/26
② AI가 엔진과 툴을 직접 조작
Unity-Technologies/skills — 유니티 공식 스킬이에요. npx skills add Unity-Technologies/skills 한 줄이면 프로젝트 생성·빌드·패키지 관리를 에이전트가 맡아요
EL4CTEO/blender-skills — 블렌더 스킬 28개. 모델링·UV·리깅·베이킹·익스포트를 말로 시킬 수 있어요
scenario-labs/skills — 텍스처·스카이박스·3D 에셋을 생성하고, Blender·Maya·ZBrush·Unreal·Unity를 다루는 전문가 스킬도 들어 있어요  
 
3
/
7
cowboy76
Game Threads
11/16/26
③ three.js 웹게임
majidmanzarpour/threejs-game-skills — 설치하고 “threejs-game-director로 만들어줘” 하면 게임플레이·그래픽·UI·사운드·검증을 알아서 나눠 맡겨요
MengTo/Skills — 전투 애니메이션, 몬스터·적 시스템, 레벨 작성, 플레이 테스트 스킬을 필요한 것만 골라 쓰는 모음
lovisdotio/video-to-game — 게임플레이 영상을 넣으면 프레임을 분석하고 에셋을 생성해서 브라우저에서 플레이되는 게임으로 만들어요 (fal API 키 필요)
viettranx/3dviz-pro-max — 아이디어 한 줄을 돌아다닐 수 있는 3D 씬으로 바꿔줘요  
 
4
/
7
cowboy76
Game Threads
11/16/26
④ 이펙트·예제·최적화
achrefelouafi/LinearAbiltyCastingThreeJS — 텍스처 없이 GLSL 셰이더만으로 만든 롤식 스킬샷 이펙트 샌드박스. 이펙트 코드 공부하기 좋아요
boona13/mykonos-island-voxels — 14×14 격자에 클릭으로 블록을 쌓는 아이소메트릭 마을 빌더. npx serve .로 바로 띄워서 빌드 시스템 참고용으로 써요
gykim80/andrew_game_perf — /game-perf src/ --fix 한 줄로 AI가 짠 게임 코드에서 프레임 드랍 패턴 10가지를 찾아 고쳐줘요 (Three.js·PixiJS·Phaser·React)  
 
5
/
7
cowboy76
Game Threads
11/16/26
⑤ 2D 스프라이트 & 픽셀아트
aldegad/sprite-gen — 기준 이미지 한 장으로 같은 캐릭터를 유지한 채 포즈별 투명 프레임과 엔진에서 바로 쓰는 스프라이트 시트를 뽑아줘요. 모션 루프 영상도 만들 수 있어요
handsupmin/mono-pix — AI가 만든 가짜 픽셀아트의 흐린 경계와 어긋난 격자를 진짜 픽셀 그리드로 고쳐줘요. 브라우저에서 무료로 쓰고 설치도 필요 없어요  
 
6
/
7
cowboy76
Game Threads
11/16/26
⑥ 3D 모션 & 애니메이션
MaxLiu22/Motion2MixamoRig — 한 사람이 나오는 동작 영상(사진도 가능)을 Mixamo 캐릭터에 입혀 .glb로 내보내요. 블렌더 애드온 버전은 코딩 없이 쓸 수 있어요
Friedrich-M/UniMate — 사람·네발짐승·새·용처럼 뼈대가 달라도 텍스트 한 줄로 애니메이션을 만들어요. 내가 리깅한 GLB·FBX 모델도 넣을 수 있어요
alchaincyf/3d-vibe-coding-handbook — 이미지로 3D 모델을 만든 뒤 폴리곤 줄이기·리깅·애니메이션까지 직접 해보고 쓴 386쪽 핸드북(중국어). 문제 증상별로 찾아보는 색인이 알짜예요
Motion2MixamoRig로 ATEEZ BAD 영상 만들기
혼자 게임 만드는 분들은 에셋이랑 모션만 AI한테 맡겨도 체감이 확 달라요.
써보고 괜찮았던 도구 있으면 댓글로 알려주세요 


- https://github.com/donchitos/claude-code-game-studios
- 게임개발 지식베이스 위치:   obsidian-org-knowledge/org/byeongsuko/wiki/game

---
# game vfx
1. https://github.com/MRRengi/rng-vfx :애니풍 베기, 마법, 연기 등의 형태·타이밍·밝기를 설계하고 검수합니다. Unity VFX Graph, Unreal Niagara, three.js 레퍼런스가 있습니다.
2. https://github.com/sekaikx/ForgeSkills: 피격 순간에 히트스톱, 화면 흔들림, 파티클, 파편을 조합해 타격감을 만드는 데 참고합니다.
3. https://github.com/kanaworksai-hue/effekseer-vfx-skill :Effekseer 효과를 절차적으로 만들거나 영상 프레임을 플립북으로 가공합니다. Godot과 Unity URP 재생 예제가 있습니다.
4. https://github.com/scenario-labs/skills : DCC 및 엔진 제어. Blender, Maya, ZBrush, Unreal, Unity 등 로컬에 설치된 툴과 에셋 생성 파이프라인을 에이전트 스킬로 묶어 텍스처·메시·이펙트 리소스 제작 전반을 자동화할 때 유용합니다.
