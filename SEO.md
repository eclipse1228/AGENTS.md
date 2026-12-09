# 필수도구
- SearchFit SEO 플러그인(CLAUDE)

# 코딩 에이전트에 전달할 실행 요청

현재 저장소의 랜딩페이지를 SEO 친화적으로 개선해 주세요. 진단 보고서만 작성하지 말고, 저장소에서 수행 가능한 코드 수정과 자동 테스트까지 진행하세요.

먼저 아래 파일을 읽으세요.
키트를 다른 경로에 두었다면 실제 위치에서 위 파일을 찾으세요. 이미 설치된 스킬로 읽고 있다면 해당 스킬의 references를 읽으세요.

---
name: "seo-geo-playbook"
description: "Korean SEO + GEO/AEO execution playbook: website planning checklists, launch setup (Search Console, Naver Search Advisor, sitemap, GA4), keyword clustering and search-intent mapping, content design with AI, indexing requests, GEO/AEO 10-channel framework, local Google Business Profile, and common failure modes. Use when planning or auditing a Korean website's search visibility, writing SEO content, or trying to get a brand cited in AI answers (ChatGPT, Gemini, AI 브리핑, AI 오버뷰)."
---

# SEO / GEO 실행 플레이북 (한국 시장)

정리 기준: 2026-11-01 공개된 @avcd.eee(혜진, AVCD | SEO·GEO·마케팅AX) Threads 시리즈(11개 파트, 이미지 52장)의 방법론을 실행 지침으로 재구성한 것. 사례 수치와 시장 데이터는 `references/case-notes.md`에 원본 관찰값으로 분리해 둔다.

## 0. 대전제

- **SEO가 기본이고 GEO/AEO/LLMO/AIEO는 그 위에 얹히는 것**이다. 답변엔진 인용은 크롤링 가능한 기본기(구조·색인·콘텐츠)가 되어 있어야 발생한다.
- GEO는 별도 마법이 아니라 **동일한 정보를 여러 채널에 일관되게 뿌려 신뢰도를 축적하는 일**이다. 사이트는 그 중심(본문)이고, 나머지는 재가공·유통 채널이다.
- AI 검색 유입은 이미 실제 리드로 잡힌다. 상담 채널에 "ChatGPT 유입" 문의가 섞여 들어오는 단계라면, 그 전제로 콘텐츠 우선순위를 잡아야 한다.
- 한국은 네이버·구글 양쪽 모두 봐야 한다(2025-09 점유율: 구글 ~43.8%, 네이버 ~35.1%, 다음/빙 소수). 한쪽만 최적화하면 절반을 버리는 셈이다.

## 1. 기획 단계 (개발 전, 순수 기획 산출물)

워크시트로 아래 항목을 모두 채운 뒤 제작사에 넘긴다. 빠진 항목은 나중에 되돌리기 어렵다.

**정보 구조**
- 사업/서비스 이해 정리(무엇을 누구에게, 어떤 검색으로 도달하는가)
- 키워드 분석(수요 키워드 → 카테고리 → 페이지 매핑)
- 사이트 구조 설계(카테고리 트리)
- URL 구조 설계(디렉토리 vs 파라미터 결정, 파라미터 사용 시 규칙 명문화)
- GNB 설계, 푸터 설계(사업자 정보·정책·연락처·내부링크)
- 페이지 설계(페이지별 역할 1개씩: 허브/상세/전환/안내)
- 블로그(콘텐츠) 섹션 기획 — 별도 서브도메인인지 하위 디렉토리인지 포함

**인터랙션·미디어**
- 멀티미디어 요소 설계(이미지/영상/파일, 파일명·용량·포맷 규칙)
- 레이아웃 설계(모바일 우선, 첫 화면에서 주제 명확)
- 인터랙션 요소 설계(탭/아코디언/모달이 크롤·색인을 막지 않게)
- 리다이렉트 설계(구 URL → 신 URL 표, 301 원칙)

**검색엔진용 요소**
- 페이지별 메타 타이틀 / 메타 디스크립션 설계(주제별 상이, 템플릿 남용 금지)
- H 태그 위계(H1 1개, 섹션마다 H2/H3는 "그 섹션의 결론 문장")
- 이미지 ALT 태그 규칙(대상+상황+지역 등 실제 검색어 반영)
- 구조화 데이터(JSON-LD) 범위: Organization, LocalBusiness, Product, FAQ, BreadcrumbList, Article
- 브레드크럼 설계(전 페이지)
- 404 페이지 기획(검색창+주요 카테고리 링크)
- 사이트맵 구조 설계(XML + HTML 사이트맵)
- robots.txt 작성 및 Disallow 대상 점검
- 중복 콘텐츠 발생 지점 파악 → canonical 경로 지정
- 글로벌/다국어 사이트면 hreflang 설계
- 색인시키지 않을 것 목록(noindex): 검색결과·필터·장바구니·개인정보·감사페이지 등

**제작사에 반드시 요청할 4가지** (실무에서 가장 자주 빠짐)
1. 모든 페이지 브레드크럼 — 크롤러 이동 경로를 만들어 준다.
2. 페이지별 메타 타이틀/디스크립션을 페이지 주제에 맞게 — 네이버는 이 값에 따라 노출이 크게 달라진다. 인하우스가 직접 쓰거나, 페이지 본문을 AI에 주고 초안을 받아 검수.
3. 이미지 ALT — 이미지 검색·썸네일·이미지 섹션 노출에 직접 영향. "별거 아니다" 싶지만 실제로 유입이 붙는다.
4. H 태그를 각 섹션의 핵심 문장에 — 페이지 주제를 구조화하는 시작점이고, 크롤러가 본문을 훑을 때 가장 먼저 읽는 뼈대다.

## 2. URL 설계 규칙

**디렉토리 폴더 URL** (예: `/women/top/blouse`)
- 장점: 사용자는 카테고리 흐름을 직관적으로 따라가고, 크롤러는 상·하위 관계를 즉시 파악한다. 가장 SEO 친화적.
- 한계: 관리 복잡도 때문에 대형 커머스/다페이지 사이트는 구조를 그대로 반영하지 못하는 경우가 많다.
- 대체: 구조를 못 바꾸면 **브레드크럼 + 내부 링크**로 크롤러 동선을 명시적으로 안내한다.

**파라미터 URL** (예: `?id=123&category=1&page=2`)
- 위험: 같은 내용이 여러 URL로 생성되어 중복 콘텐츠·크롤 예산 낭비가 발생한다.
- 조치: canonical 지정, robots/파라미터 규칙 정리, 정렬·필터·세션 파라미터 처리 방침을 기획서에 못박는다.

**판단 기준**: 계층이 의미를 갖는 콘텐츠(카테고리/서비스/지역)는 디렉토리, 상태값만 바뀌는 화면은 파라미터 + canonical.

## 3. 오픈 직후 세팅 (배포가 끝이 아니라 시작)

**등록 (필수)**
1. Google Search Console — 도메인 속성 + URL 접두어 속성 **둘 다**
2. 네이버 서치어드바이저 — 사이트 등록, 소유 확인, 수집 요청 습관화
3. Bing Webmaster Tools (AI 검색·Copilot 계열 인용에 영향)
4. 사이트맵 제출 (GSC / 네이버 / 빙 각각)
5. GA4 설치 (+ GSC 연동)
- 다음 웹마스터 도구: 국내 레거시 트래픽이 있으면 등록.

**무료 분석 4종을 함께 본다**
- GSC: 어떤 검색어로 노출·클릭됐는지
- 네이버 서치어드바이저: 네이버 색인·노출 상태
- GA4: 유입 경로와 행동
- Microsoft Clarity: 클릭 히트맵·스크롤·리플레이
- 설치만 하고 안 보면 무의미하다. **월 1회라도 네 화면을 나란히 열어 비교**한다.

**Search Console 속성 설계 (실무 함정)**
- 도메인 속성은 서브도메인 데이터까지 함께 수집한다. 메인/서브가 섞이면 메인 성과를 분리해 볼 수 없고, 키워드 데이터는 속성당 1,000행까지만 노출된다.
- 서브도메인은 크롤 버짓이 따로 부여되므로, 도메인 속성에서 에러를 합쳐 보면 어느 서브도메인의 문제인지 파악이 어렵다.
- 도메인 속성에는 링크 정리(디스어바우) 기능이 없다.
- 결론: **도메인 속성 + URL 접두어 속성 병행**. URL 단위 색인·쿼리 단위 분석은 접두어 속성에서 한다.
- 사업이 커지면 블로그·채용·이벤트·캠페인용 서브도메인이 계속 생긴다. 페이지가 수천~수만 개 규모면 GSC 데이터를 주기적으로 뽑아 관리하는 체계(스프레드시트/BI)를 먼저 만든다.

## 4. 키워드 · 검색의도

**워크플로**
1. 검색량이 있는 키워드 수집(자사 데이터, 경쟁사, 광고 계정, 서치콘솔, 연관검색어)
2. 유사 키워드를 **클러스터로 그룹핑**(메인 클러스터 → 서브 클러스터 → 롱테일 세부 제목)
3. 각 클러스터를 **정보형/전환형 의도**와 사업 우선순위로 정렬
4. 클러스터 하나 = 글 한 편의 뼈대(목차). 여기까지가 "콘텐츠 기획"이다
5. 직접 연관이 약해도 간접 연관 키워드는 포함한다(유입 확장). 단, 최종 판단은 사람이 꼼꼼하게

**검색의도 확인법 (가장 빠른 방법)**
키워드를 검색창에 넣고 아래 4개만 관찰한다.
1. 상위에 어떤 **유형**의 콘텐츠가 뜨는가(블로그/커머스/지도/영상/카페)
2. 연관검색어·함께 찾는 질문에 **무엇이 반복**되는가
3. **비교 대상**이 무엇인가(A vs B, 대안, 가격)
4. 사용자가 그다음에 **무엇을 더 궁금해하는가**
→ 이 질문들을 그대로 목차 소제목으로 옮긴다.

**예시 (의도 분해)**
- 시술 키워드: 가격 / 효과·부작용 / 전후사진 / 경쟁 시술과의 차이 / 시술 전후 주의사항
- 절세·증여 키워드: 한도 / 금액 구간별(6억·10억) / 계산 방법 / 부대비용(취득세)
- B2B 개념 키워드(예: 퍼포먼스 마케팅): 정의 / 실제 사례 / 관련 용어 → H1·H2 구조로 그대로 사용

## 5. 콘텐츠 쓰기 ("콘텐츠를 디자인한다")

**쓰기 전 4문**
1. 누가 읽는가(타깃·직업·상황)
2. 그 사람이 무엇을 필요로 하는가
3. 어디서 막히는가(페인포인트)
4. 이 글이 제공해야 할 정보는 무엇인가(= 검색의도)
- 업종별로 페르소나와 톤이 달라진다. 전문 용어는 비전문가가 읽는다고 가정하고 풀어 쓴다.

**AI 협업 순서 (초보가 망하지 않는 순서)**
1. 독자와 질문 목록은 **사람이** 정한다
2. 기본 목차는 **직접** 짠다
3. 빠진 질문이 있는지 점검만 AI로 한다
4. 자료 조사·초안 보조는 AI로 한다
5. 문장과 흐름의 최종 점검은 **사람이** 한다
- 백지에서 "전부 써줘"로 시작하지 않는다. 판단 기준 없이 AI에 맡기면 검색의도와 어긋난 글이 나온다. 팩트가 중요한 주제(세무·의료·법률)는 전문가 검수 단계를 프로세스에 넣는다.

**발행 직후**
1. GSC → URL 검사 → 색인 요청
2. 네이버 서치어드바이저 → 수집 요청(네이버는 누락이 잦아 수동 요청이 필요)
3. 사이트맵 갱신, 내부 링크(관련 글) 연결, 대표 이미지 ALT 확인

## 6. 측정과 운영 리듬

- 월 1회: GSC(쿼리·페이지) / 네이버(색인·노출) / GA4(유입·전환) / Clarity(행동) 4화면 대조.
- 분기 1회: 클러스터별 커버리지 점검(목차만 있고 글이 없는 키워드), 상위 노출 페이지의 노후화 갱신.
- 전환 기준으로 본다: 오가닉 유입 → 상담/문의 → 최종 전환. 채널별(구글·네이버·AI·지도) 유입을 상담 기록에서 구분해 둬야 GEO 효과를 판단할 수 있다.

## 7. GEO / AEO: AI 답변에 브랜드가 등장하게 만들기

**원리**
- AI는 여러 채널을 크롤링해 같은 정보를 반복 확인하고, 일관성이 높은 출처를 신뢰해 인용한다.
- 사람도 한 채널만 보고 브랜드를 신뢰하지 않는다(추천 → 검색 → 사이트/리뷰 확인). AI도 같은 사고 흐름을 흉내 낸다.
- 따라서 사이트를 본문으로 두고, 같은 사실을 채널별 형식으로 재가공해 뿌린다(멀티캐스트).

**10채널 프레임 (정보원 → 멀티캐스트 → 신뢰도 축적)**
1. 웹사이트 — 브랜드 정체성·1차 정보원(부모 채널)
2. YouTube 롱폼 — 정보 콘텐츠의 부모, 영상 재가공의 원본
3. SEO 콘텐츠(블로그) — 두 번째 정보원
4. Threads / LinkedIn — 플랫폼 문법에 맞춰 재작성
5. 보도자료(PR) — 신뢰도 증폭, 유료 배포 가능
6. 나무위키 — 신뢰도 + 지식그래프 연결
7. Google 비즈니스 프로필 — 1차 정보 + 지식그래프 (로컬 필수)
8. 당근마켓 — 1차 정보 + 지역 신뢰도
9. (선택) 블로그 얼라이언스 — 티스토리/브런치/워드프레스 운영자 네트워크
10. (선택) 게스트 블로깅 — 외부 플랫폼 기고

**실행 규칙**
- 채널마다 같은 사실(브랜드명·서비스·지역·가격대·차별점)을 **표현만 바꿔** 반복한다. 채널별 사실이 어긋나면 인용 확률이 떨어진다.
- AI 노출은 프롬프트 테스트로 측정한다: "○○에서 □□ 잘하는 곳 알려줘" 같은 **지역+서비스 추천형 질문**을 ChatGPT/Gemini/구글 AI 모드에 반복 입력하고 브랜드 언급 여부·순위를 기록한다(랜덤성이 있어 여러 회차 평균으로 본다).
- 지표: AI 답변 내 지역 점유율(SoV), AI 경유 리드 수, 브랜드 검색량 증가.

**쇼핑/상품 구조화 데이터**
- 기본(상품명·가격·색상)만으로는 부족하다. 평점, 후기, 브레드크럼(상품 경로), 상품 Q&A, 이미지 속성까지 채운다.
- 이것들은 AI용 신기능이 아니라 원래부터 있던 데이터다. 정보가 풍부할수록 검색엔진과 AI가 상품 속성과 사용자 관심사를 함께 읽는다.
- 사람은 화면을 눈으로 읽고, 검색엔진·AI는 크롤러로 코드를 읽는다 → 구글 쇼핑 노출, 네이버 쇼핑/웹 문서 노출, GPT 추천에서 차이가 난다.

## 8. 로컬 사업장 (식당·매장·병원·사무실·전문직)

- **Google 비즈니스 프로필(구글맵) 등록은 선택이 아니다.** 로컬 매출·외국인 유입·AI 지역 추천에 동시에 작동한다(사례에서 매출 20%대 상승 보고).
- 등록 후 채울 것: 정확한 카테고리, 영업시간, 가격대, 서비스 목록, 사진(실사), Q&A, 예약/전화 링크, 지역명이 들어간 소개문.
- **다국어 설정**: 외국인 유입이 목표면 대상 언어로 설명·키워드를 추가한다(상호명, 업종, 지역명 포함). "일본어 상담 가능", "영어 상담" 같은 **언어 지원 키워드**를 넣어 두면 해당 언어 검색에서 잡힌다.
- **리뷰가 핵심**: 외국인 고객에게도 리뷰를 요청한다(소액 사은품 등 명분). 리뷰 문장에 들어간 표현과 키워드가 검색·AI 인용에 직접 기여한다. 리뷰 10개 → 100개 구간에서 노출이 크게 달라진다.
- 사이트 + 지도 프로필이 **지식그래프**로 연결된다. 사이트만 만들고 지도를 비워두면 로컬 의도("○○에서 △△ 잘하는 곳")에서 이길 수 없다. Gemini 등 AI의 지역 추천도 이 데이터에 기댄다.

## 9. 하지 말아야 할 것 (실수 유형)

**사이트를 스스로 망치는 7가지**
1. 홈(최상위) 페이지를 검색엔진에서 차단하고 그대로 운영
2. GNB·주요 메뉴 링크를 크롤러가 따라갈 수 없는 형태(자바스크립트 전용, 이미지 링크)로 구현
3. 중요 콘텐츠를 이미지·동영상·플래시로만 올리고 텍스트를 두지 않기
4. 모든 페이지에 동일한 메타 타이틀/디스크립션 복사
5. 이미지 ALT 비우기 또는 파일명·대체텍스트를 무의미하게 넣기
6. 내부 링크를 외부 링크와 뒤섞어 사이트 구조가 끊기게 만들기
7. robots.txt에 `Disallow: /`를 걸어놓고 "왜 안 뜨지" 하는 상황

**disallow와 noindex 구분 (혼동 금지)**
- disallow = "들어오지 마". robots.txt에 쓰는 **문전박대**. 크롤 자체를 막는다.
- noindex = "왔어도 검색결과엔 올리지 마". HTML 메타 태그.
- 색인된 페이지를 안전하게 내리는 순서: ① noindex 설정 → ② 검색엔진 색인이 실제로 빠졌는지 확인 → ③ 그다음 페이지 삭제. 순서를 바꾸면 이미 색인된 URL이 404로 남아 성과와 신뢰를 잃는다.

**페이지 삭제 전 점검**
- ① 유입·전환·백링크가 있는 URL인가 ② 대체 페이지가 있으면 301 ③ 완전 제거는 404/410 중 선택 ④ 사이트맵·내부링크·GNB에서 제거 ⑤ GSC에서 색인 제거 요청.
- 모르고 지웠을 때 생기는 실수 유형을 미리 목록화해 두고, 삭제 요청은 담당자 승인 절차를 거친다.

**네이버 블로그 방식 그대로 하면 자사 사이트가 죽는다**
- 같은 키워드를 대량 복사하듯 발행하거나, 같은 내용에서 키워드만 바꿔 계속 찍어내는 방식은 서치콘솔에서 서서히 색인이 빠지는 결과로 나타난다. 이런 패턴은 카니발(자기잠식)이다.
- 그 방식으로 위성 사이트를 계속 만들면 결국 서로 순위를 잡아먹는다. "왜 구글만 안 되지"의 원인이 대개 여기에 있다.
- 자사 사이트는 원본 1편을 제대로 만들고, 블로그·SNS는 재가공본으로 운영한다.

**그 밖의 함정**
- **중복 콘텐츠 방치**: 같은 주제 글을 URL만 바꿔 여러 개 발행, 필터/정렬 파라미터로 같은 목록이 여러 URL 생성.
- **자산 미분리**: 네이버용/구글용 콘텐츠·계정·도메인 자산을 한 덩어리로 운영하면 한쪽 알고리즘 업데이트에 전체가 흔들린다. 채널별 자산과 지표를 분리해 관리한다.
- **메타·H태그 템플릿 남용**: 모든 페이지가 같은 타이틀/디스크립션/H1이면 주제 구분이 안 된다.
- **도구 설치만 하고 방치**: GSC·GA4·Clarity를 붙여놓고 한 번도 안 보는 것.
- **오픈 직후 확인 생략**: GSC URL 검사 + `site:도메인` 검색으로 주요 페이지 색인 여부를 반드시 확인한다.

## 10. 체크리스트 (복붙용)

**기획/제작**
- [ ] 키워드→페이지 매핑 표 완성
- [ ] URL 규칙(디렉토리/파라미터) 문서화
- [ ] 전 페이지 브레드크럼
- [ ] 페이지별 메타 타이틀/디스크립션
- [ ] H 태그 위계 + 섹션 결론 문장
- [ ] 이미지 ALT + 파일명 규칙
- [ ] 구조화 데이터(조직/로컬/상품/FAQ/브레드크럼)
- [ ] 사이트맵 XML + robots.txt + 404 + canonical
- [ ] noindex 대상 목록 확정

**오픈**
- [ ] GSC 도메인 + URL 접두어 속성
- [ ] 네이버 서치어드바이저 / 빙 / (다음)
- [ ] 사이트맵 제출 3곳
- [ ] GA4 + GSC 연동 + Clarity
- [ ] `site:` 검색으로 주요 페이지 색인 확인

**콘텐츠 1편**
- [ ] 타깃/니즈/페인포인트/검색의도 4문 작성
- [ ] SERP 4관찰 → 목차화
- [ ] 사람이 목차 → AI 보조 → 사람 검수
- [ ] 발행 후 GSC 색인 요청 + 네이버 수집 요청
- [ ] 내부 링크 2개 이상 연결

**GEO**
- [ ] 사이트 1차 정보 정리(브랜드명/서비스/지역/가격대/차별점)
- [ ] YouTube·Threads·LinkedIn·PR·나무위키 재가공 배포
- [ ] 로컬이면 GBP 등록 + 다국어 + 리뷰 요청
- [ ] AI 추천 프롬프트 세트로 월 1회 노출 측정





## 현재 서비스 정보

- 서비스명: 저장소·기존 사이트에서 확인. 없으면 미확인.
- 정식 도메인: 배포 설정·기존 설정에서 확인. 없으면 미확인.
- 대상 고객과 핵심 문제: 실제 콘텐츠에서 확인하고 가설과 사실을 구분.
- 우선 검색엔진: Google. 한국 검색 유입이 목표이면 네이버 운영 작업도 제안.
- 주요 전환: 기존 사이트의 문의·가입·데모 중 실제 흐름을 확인.
- 현재 단계: 랜딩페이지 중심. 모든 예시 하위 페이지를 자동으로 만들지 말 것.

## 실행 범위

1. 기존 프레임워크·버전·라우터·빌드·배포 환경을 파악하고 변경 전 기준선을 남기세요.
2. P0부터 실제 소스 파일을 수정하세요. canonical·robots·sitemap·index 정책·정상 200/404·metadata·읽을 수 있는 본문을 먼저 검증하세요.
3. 현재 랜딩의 내용을 실제 기능·고객 질문·제품 증거를 중심으로 개선하세요. 데이터가 없는 가격·후기·고객 수는 만들지 마세요.
4. `docs/seo-page-map.md`를 만들고, 독립 검색 의도와 충분한 고유 내용이 모두 준비된 경우에만 하위 페이지를 구현·게시 대상으로 삼으세요. 내용이 없으면 기획으로 남기고 sitemap과 내비게이션에서 제외하세요.
5. 성능 병목을 측정한 후 필요한 이미지·폰트·JS를 수정하세요. 기존 디자인·기능·인증·동의 정책을 보존하세요.
6. 기존 테스트 체계에 SEO 회귀 검사를 추가하고 lint/typecheck/build 및 실제 테스트를 실행하세요. 도구가 없다면 수행 가능한 검증을 하고 한계를 기록하세요.
7. 변경 파일, 검증 명령과 실제 결과, 남은 수동 작업을 `docs/seo-report.md`에 남기세요.

## 완료 기준

각 항목을 PASS / FAIL / BLOCKED / NOT_APPLICABLE로 표시하세요. PASS에는 실제 증거가 필요하며 미실행 항목을 통과로 보고하지 마세요.

로컬 검증과 실제 운영 도메인 검증을 구분하세요. preview의 의도된 noindex를 제거하지 마세요. Lighthouse 고득점을 실제 색인·순위 상승 또는 사용자 INP 개선의 증거로 쓰지 마세요.

Search Console/네이버 계정 설정, DNS 변경, 데이터가 필요한 콘텐츠, 권한 없는 production 배포는 수동 작업으로 인계하세요. 유료 서비스 설치·원격 스크립트 실행·외부 공개 리포트 업로드·실제 결제/문의 전송은 승인 없이 수행하지 마세요.

검색 순위 보장이 아니라 검증 가능한 코드 변경을 제출하세요.

----
파일



# 랜딩페이지 단계 SEO 개발 체크리스트

검토 기준일: 2026-09-18. 적용 대상: 현재 랜딩페이지 한 장 또는 소수의 공개 페이지를 가진 홈페이지.

이 문서는 실제 사이트의 진단 결과가 아니라 코딩 에이전트에게 전달할 구현 명세다. URL·저장소·서비스 정보가 없으므로 예시를 실제 사실로 취급하지 않는다. P0/P1/P2는 이 프로젝트를 위한 권장 작업 순서이며 Google의 공식 우선순위 등급이 아니다.

## 0. 작업 원칙과 상태

목표는 (1) 기존 랜딩페이지의 기술적 장애 제거, (2) 검색자의 질문에 실제로 답하는 내용, (3) 내용이 준비된 별도 URL로의 확장, (4) 자동 회귀 검증이다. 도구 점수와 검색 성과를 분리한다. 검색엔진의 크롤링·색인·노출·순위 상승을 코드 변경만으로 보장하지 않는다. [G01] [G22]

항목 상태는 `PASS / FAIL / BLOCKED / NOT_APPLICABLE`로 기록한다. PASS에는 변경 파일 또는 기존 구현, 검증 명령, 실제 결과가 있어야 한다. 실행하지 않은 테스트는 PASS가 아니다. NOT_APPLICABLE에는 이유를, BLOCKED에는 필요한 정보·권한과 담당자를 적는다.

## 1. P0 — 저장소와 사이트 맥락 확인

- [] **CTX-01** README, 기존 에이전트 지침, package/lock 파일, 라우터, 배포 설정, 콘텐츠 파일을 읽는다. 프레임워크·정확한 버전·패키지 관리자·빌드 및 실행 명령을 `docs/seo-context.md`에 기록한다.
  - 상태: **PASS** — docs/seo-context.md §2 — 스택/버전/명령어 기록
- [] **CTX-02** 현재 공개 URL과 각 페이지의 역할, 렌더링 방식, index/noindex 정책을 목록화한다. 로그인 뒤 앱 화면과 검색용 공개 페이지를 구분한다.
  - 상태: **PASS** — docs/seo-context.md §3 + docs/seo-page-map.md — 공개/앱 페이지 구분
- [] **CTX-03** 실제 브랜드명·제품 기능·대상 고객·언어·정식 도메인·CTA를 확인한다. 근거가 없는 가격·후기·사용자 수·검색량은 만들지 않는다. 불명확한 값은 공개 코드가 아닌 내부 문서에 표시한다.
  - 상태: **PASS** — docs/seo-context.md §1 — PRD/코드 근거 사실만, 가설 분리 (§5)
- [] **CTX-04** 변경 전 HTML 응답, 상태 코드, 주요 메타데이터, 가능하면 성능 측정값을 저장한다. 로컬·preview·production 중 측정 환경과 시각을 명시한다.
  - 상태: **PASS** — docs/seo-baseline/ — lhci-baseline.json + lhr-*.json + loop-log Baseline (2026-09-14 프로브)
- [] **CTX-05** 기존 스택으로 해결 가능한지 먼저 판단한다. SEO만을 이유로 프레임워크 이전, URL 전면 변경, 새로운 CMS·유료 API 도입을 기본안으로 삼지 않는다.
  - 상태: **PASS** — 기존 정적 HTML+Vercel 스택 유지, 프레임워크 이전 없음

완료 기준: 현재 상태와 가정이 구분되고, 기존 공개 URL을 유지하면서 실행할 수 있는 변경 계획이 존재한다. 이 절의 문서 형식과 작업 순서는 프로젝트 제안이다.

## 2. P0 — 크롤링·렌더링·URL·색인 제어

근거: Google 기술 요건, JavaScript SEO, canonical, noindex, 사이트맵 및 링크 지침. [G01] [G02] [G03] [G04] [G05] [G08]

- [] **TECH-01** 색인 대상 URL은 로그인·CAPTCHA 없이 정상 콘텐츠와 HTTP 200을 반환한다. CDN/WAF/호스팅 보호가 정상적인 검색 크롤러를 막지 않는지 별도로 확인한다. robots.txt가 허용한다고 CDN 접근까지 확인된 것은 아니다.
  - 상태: **PASS(local)** — tests/seo dev-server: 공개 8 URL 200 반환. production은 배포 후 재검증
- [] **TECH-02** 공개 마케팅 페이지의 핵심 설명·대표 제목·내부 링크를 완성된 HTML 응답에서 읽을 수 있도록 SSG/SSR/사전 렌더링을 우선 검토한다. 기존 클라이언트 렌더링이 정상 색인되는 경우 효과·비용을 비교하고 무조건 재작성하지 않는다. 이는 신뢰성과 성능을 위한 설계 선택이지 Google의 SSR 의무 요건이 아니다.
  - 상태: **PASS** — 공개 페이지 전부 정적 HTML — 클라이언트 렌더링 불요
- [] **TECH-03** JS 비활성 브라우저에서 마케팅 본문과 중요한 이동 링크를 확인한다. 인터랙티브 앱 기능까지 JS 없이 작동하도록 요구하지 않는다. JS 비활성 실패만으로 Google 색인 불가라고 단정하지 않는다.
  - 상태: **PASS** — 신규 공개 페이지 JS 없음 — 본문/링크 전부 HTML
- [] **TECH-04** 상세 URL을 새 탭에서 직접 열거나 새로고침해도 올바른 페이지가 나온다. 서로 독립적인 콘텐츠를 `/#feature-a` 같은 fragment만으로 분리하지 않는다. 같은 페이지 내 목차용 fragment는 허용한다.
  - 상태: **PASS** — 페이지별 독립 파일+고유 URL, fragment 분리 없음
- [] **TECH-05** 존재하지 않는 경로는 올바른 404를 반환한다. 영구 삭제에 410을 쓰는 정책은 허용한다. 모든 알 수 없는 경로를 홈의 200 응답이나 무조건 홈 redirect로 처리하지 않는다. 실제 배포 응답으로 검사한다.
  - 상태: **PASS** — dev-server 404→404.html, curl 프로브 404 확인. Vercel은 404.html 자동 서빙
- [] **TECH-06** HTTPS와 정식 호스트를 정하고, HTTP·www/non-www 등 중복 호스트는 소유·운영하는 범위에서 301/308 영구 redirect로 정리한다. 경로와 필요한 query를 유지하고 불필요한 redirect chain·loop를 제거한다.
  - 상태: **PASS(live)** — 라이브 catchbz.com에서 실제 검증됨: http→https 308, www→apex 307, HSTS (단 라이브는 본 repo 외부 Next.js 코드베이스)
- [] **TECH-07** canonical은 페이지별 절대 URL로 일관되게 생성한다. 독립 콘텐츠의 기본값은 자기 자신의 대표 URL이다. 모든 하위 페이지를 홈페이지 canonical로 지정하지 않는다. 다른 콘텐츠를 단순히 중복이라고 가정하지 않는다.
  - 상태: **PASS** — tests/seo: 페이지별 self-canonical 절대 URL 검증
- [] **TECH-08** UTM 등 추적 query로 동일한 문서가 생길 때 대표 URL 정책을 적용한다. 실제 콘텐츠를 바꾸는 query를 무조건 제거하지 않는다. canonical·내부 링크·사이트맵이 같은 정식 URL을 가리키도록 한다.
  - 상태: **PASS** — 추적 query로 콘텐츠 변형 없음. canonical 고정
- [] **TECH-09** production의 색인 대상 페이지에 HTML `noindex`나 `X-Robots-Tag: noindex`가 남아 있지 않다. CDN 응답 헤더와 캐시까지 확인한다. 명시적인 `index,follow` 태그를 모든 페이지에 추가하는 것 자체는 목표가 아니다.
  - 상태: **PASS(code)** — 색인 페이지 noindex 없음 — tests/seo 검증. 응답 헤더는 배포 후 확인
- [] **TECH-10** preview/staging은 인증 등 접근 제어를 우선 사용하고, 공개 접근 가능한 preview에는 noindex 정책을 적용한다. noindex를 읽혀야 하는 URL을 robots.txt로 동시에 차단하지 않는다. robots.txt는 비밀정보 보호 수단이 아니다.
  - 상태: **PASS** — preview *.vercel.app는 canonical→catchbz.com으로 정규화. robots가 noindex 페이지 차단 안 함 (meta만)
- [] **TECH-11** `/robots.txt`는 text 응답으로 정상 제공되고 공개 페이지 및 렌더링에 필요한 JS/CSS/이미지를 막지 않는다. Sitemap 항목은 실제 정식 사이트맵 URL을 가리킨다. 정규식 문자열 검사만으로 robots 규칙 전체의 의미를 판단하지 않는다.
  - 상태: **PASS** — robots.txt 200 text/plain, Disallow /api/만, Sitemap 행 존재 — curl+테스트 검증
- [] **TECH-12** `/sitemap.xml`에는 실제 공개된, 색인하려는, canonical 200 URL만 포함한다. draft·noindex·redirect·404·검색결과·tracking URL과 준비되지 않은 미래 페이지는 제외한다. 한 페이지뿐이라면 URL 한 개로 시작해도 된다.
  - 상태: **PASS** — sitemap = sitemapPages registry(색인+canonical+200)만 — 테스트로 교차 검증
- [] **TECH-13** sitemap의 lastmod는 실제 주요 콘텐츠 변경일만 사용한다. 신뢰할 수 있는 변경일이 없으면 생략한다. 배포할 때마다 현재 시각으로 갱신하거나 `priority`, `changefreq`를 순위 조절 장치로 사용하지 않는다.
  - 상태: **PASS** — lastmod = seo.config.mjs 페이지별 고정값 (2026-09-18 생성일). 재생성 시 미갱신
- [] **TECH-14** 기존 URL이 이미 공개되었다면 변경 전에 redirect 매핑을 남긴다. 이름을 예쁘게 만들기 위한 무의미한 slug 변경을 피한다.
  - 상태: **PASS** — WP 데모 URL은 noindex로 색인 이력 없음 → 매핑 불요, page-map에 기록. / → landing 변경 기록됨

완료 기준: 대표 URL, 추적 query URL, 운영 중인 중복 호스트, 임의 404 경로, robots, sitemap의 실제 응답을 수집해 서로 모순이 없음을 입증한다. 소스코드만 확인한 CDN·색인 상태는 BLOCKED 또는 미검증으로 남긴다.

## 3. P0 — 검색 결과와 본문 의미 구조

근거: 제목·스니펫·링크·이미지 가이드. [G06] [G07] [G08] [G18]

- [] **PAGE-01** 페이지마다 비어 있지 않고 실제 내용을 설명하는 title을 제공한다. 홈의 기본 제목을 모든 상세 페이지가 그대로 상속하지 않도록 한다.
  - 상태: **PASS** — tests/seo: registry title과 실제 title 일치 검증, 페이지별 고유
- [] **PAGE-02** 실제 내용과 일치하는 고유 meta description을 제공한다. 글자 수는 편집 참고값으로만 사용하며 영어 기준 60/160자를 한국어에 기계적으로 강제하지 않는다. Google이 다른 제목·스니펫을 표시할 수 있음을 보고한다.
  - 상태: **PASS** — tests/seo: registry description과 실제 meta 일치 검증
- [] **PAGE-03** 대표 제목은 서비스가 무엇을 누구에게 제공하는지 설명한다. 기본 구현은 명확한 H1 한 개와 논리적인 H2/H3 구조로 하되, H1 개수만으로 검색 패널티를 주장하지 않는다.
  - 상태: **PASS** — tests/seo: 페이지당 비어있지 않은 h1 정확히 1개 검증
- [] **PAGE-04** header, nav, main, footer 등 의미에 맞는 HTML을 사용한다. 페이지 이동은 실제 href를 가진 링크, 작업 실행은 button으로 구현한다. 링크의 접근 가능한 이름이 목적지를 설명한다.
  - 상태: **PASS** — nav/main/footer/section 시맨틱 + 실제 href 링크 — 소스 검토+테스트
- [] **PAGE-05** 핵심 기능·가치·가격 정책·사용 방법을 이미지 안의 글씨나 canvas에만 넣지 않는다. 사용자가 읽을 수 있는 실제 본문으로 제공한다. FAQ·탭의 본문을 사용자 행동 후 네트워크 요청에만 의존해 공급하지 않도록 검토한다.
  - 상태: **PASS** — 핵심 내용 전부 HTML 본문. 이미지 내 텍스트/JS 의존 없음
- [] **PAGE-06** 이미지의 alt는 실제 내용을 설명하고 장식용 이미지는 적절한 빈 alt를 사용한다. 키워드 나열을 alt로 사용하지 않는다.
  - 상태: **PASS** — 로고 img alt="캐치비즈" — 유일한 img
- [] **PAGE-07** 콘텐츠 언어에 맞는 html lang과 반응형 viewport를 사용한다. 모바일에서 핵심 본문·링크가 제거되거나 배너에 가려지지 않으며 폼 라벨·키보드 이동이 작동한다. 이는 의미 구조와 사용성을 위한 기준이다.
  - 상태: **PASS** — html lang="ko" + viewport — 테스트 검증
- [] **PAGE-08** metadata를 여러 라이브러리와 수동 태그에서 중복 생성하지 않는다. 빌드 결과와 렌더링 결과를 모두 검증한다. streaming metadata를 쓰는 프레임워크에서는 첫 청크만 보고 태그 누락으로 판정하지 않는다.
  - 상태: **PASS** — 메타데이터 단일 출처 = 정적 head. 라이브러리 중복 생성 없음

완료 기준: 홈과 각 공개 페이지 유형의 title·description·canonical·대표 제목·핵심 설명이 실제 응답/DOM에서 기대한 값으로 확인된다. 고유함만을 위해 의미 없는 문자를 덧붙이지 않는다.

## 4. P1 — 한 장의 랜딩페이지 내용 개선

근거: 사용자 중심 콘텐츠와 생성형 AI 콘텐츠 지침. 아래 섹션 구성은 이 프로젝트를 위한 제안이며 모든 웹사이트에 강제되는 공식 형식이 아니다. [G09] [G11]

- [] **CONTENT-01** 첫 화면에서 대상 고객, 해결 문제, 실제 기능, 다음 행동이 명확하게 드러나도록 한다. 모호한 슬로건만 남기지 않는다.
  - 상태: **PASS** — landing hero: 대상(소상공인)·문제(공고 누락)·기능(수집→선별→발송)·CTA(카카오 시작)
- [] **CONTENT-02** 핵심 검색 의도 한 묶음을 정해 title·H1·본문을 정렬한다. 한 URL당 검색어 딱 하나만 허용하는 규칙은 적용하지 않는다. 같은 의도의 유사 표현은 자연스럽게 같은 페이지에서 다룬다.
  - 상태: **PASS** — docs/seo-page-map.md 인텐트 매핑 — title/H1/본문 정렬
- [] **CONTENT-03** 실제 제품 화면, 입출력 예시, 사용 단계, 적용 한계 등 서비스 고유 정보를 넣는다. 자료가 없다면 개발 가능한 레이아웃까지만 만들고 허위 예시는 게시하지 않는다.
  - 상태: **PASS** — 실제 컬렉터 8개(소상공인24~대전경제통상진흥원)·필터 12/17/14종 — 코드 근거
- [] **CONTENT-04** 가격·무료 체험·지원 범위가 확정되었으면 정확하게 설명한다. 미확정 가격은 임의 숫자 대신 승인된 문의 안내 등을 사용한다.
  - 상태: **PASS** — "현재 별도 비용 없이 구독" — 결제 필드 부재 코드 근거. 미래 가격 미주장
- [] **CONTENT-05** 고객이 실제로 궁금해하는 FAQ를 일반 HTML 콘텐츠로 제공한다. Google FAQ 리치 결과 노출을 개발 목표로 삼지 않는다. [G15]
  - 상태: **PASS** — /faq 일반 HTML 8개 문답. FAQPage 스키마 미사용
- [] **CONTENT-06** 운영 주체와 연락 경로 등 검증 가능한 정보를 제공한다. 실제 승인된 정책 문서가 있으면 연결한다. 법률 문구·인증·고객 로고·후기·성과 수치를 에이전트가 임의로 생성하지 않는다.
  - 상태: **PASS** — notice@catchbz.com 문의 + privacy.html 연결. 인증/후기/수치 미생성
- [] **CONTENT-07** CTA가 데모·문의·가입 등 실제 다음 단계로 이어지고 모바일에서도 사용할 수 있는지 확인한다. 테스트에서 실제 결제·이메일 발송·문의 생성은 승인 없이 실행하지 않는다.
  - 상태: **PASS** — CTA→/login 실제 다음 단계. HTTP 200 테스트. 결제 전송 없음

## 5. P1 — 검색 의도에 따른 최소 페이지 확장

근거: 내부 링크, 사용자 중심 콘텐츠, 스팸 정책. URL 맵 구성은 프로젝트 설계 제안이다. [G08] [G09] [G10] [R06]

- [] **ARCH-01** `docs/seo-page-map.md`를 만든다. URL, 사용자 질문/검색 의도, 핵심 설명, 고유 정보, CTA, 내부 연결, 콘텐츠 출처, 게시 상태를 기록한다. 검색량 도구가 없다면 숫자를 꾸미지 않고 검증되지 않은 가설이라고 표시한다.
  - 상태: **PASS** — docs/seo-page-map.md — URL/인텐트/게시상태/계획항목 기록
- [] **ARCH-02** 페이지 추가 전에 독립 검색 의도와 충분한 고유 내용을 확인한다. 둘 중 하나라도 없으면 기존 랜딩 섹션으로 통합하거나 기획 상태로 남긴다.
  - 상태: **PASS** — 각 신규 페이지 독립 인텐트+고유 본문 확인 후 생성
- [] **ARCH-03** 기능 상세, 사용 사례, 요금, 문제 해결 가이드 중 근거 있는 페이지부터 소수로 확장한다. 정해진 최소 페이지 수나 블로그 의무는 없다.
  - 상태: **PASS** — 가이드 2편+sources+faq만 생성. 지역별/비교 등은 계획 항목
- [] **ARCH-04** 헤더/푸터와 본문 내 링크를 설계해 공개 핵심 페이지에 홈 또는 관련 페이지에서 도달할 수 있게 한다. 사이트맵에만 존재하는 고립 페이지를 만들지 않는다. 실제 계층이 있는 상세 페이지에만 유용한 breadcrumb를 추가한다.
  - 상태: **PASS** — nav+footer+본문 링크로 모든 공개 페이지 도달 가능 — 링크 테스트 검증
- [] **ARCH-05** 공유 콘텐츠 모델에 slug, title, description, 본문, 게시 상태, 콘텐츠 출처를 둔다. updatedAt·이미지·구조화 데이터 필드는 실제 관리 가능한 경우에 추가한다. 페이지·사이트맵·내부 링크가 같은 게시 데이터에서 생성되게 한다.
  - 상태: **PASS** — seo.config.mjs = slug/title/description/index/sitemap 단일 출처 → sitemap·테스트 생성
- [] **ARCH-06** draft와 빈 템플릿은 사이트맵·내비게이션·관련 콘텐츠에서 제외하고 공개하지 않는다. 접근 가능한 편집 preview는 인증/noindex 정책을 따른다.
  - 상태: **PASS** — 계획 항목 페이지는 sitemap/nav 미포함
- [] **ARCH-07** 경쟁사 비교·지역별 페이지·템플릿 대량 생성은 사실 확인과 실질적 차별 정보가 있을 때만 별도 검토한다. 경쟁사명이나 지역명만 바꾼 유사 페이지를 자동 게시하지 않는다.
  - 상태: **PASS** — 지역별/비교 페이지 미생성 — 데이터 없으면 계획만

### 가상 예시: AI 회의록 서비스

아래는 검증된 키워드 분석이 아닌 정보구조 예시다. 실제 제품에 해당하는 행만 채택한다.

| URL 후보 | 사용자가 해결하려는 질문 | 공개 전에 필요한 고유 내용 |
|---|---|---|
| `/` | 어떤 회의록 서비스이고 내게 맞는가? | 기능·지원 범위·실제 화면·시작 방법 |
| `/features/transcription` | 음성을 텍스트로 어떻게 변환하는가? | 지원 입력·편집 흐름·실제 변환 예시·한계 |
| `/use-cases/sales` | 영업 미팅에 어떻게 적용하는가? | 영업 업무 흐름·실제 템플릿·후속 작업 예시 |
| `/pricing` | 요금과 사용 제한은 무엇인가? | 확정된 가격·포함 기능·제한·계약 조건 |
| `/guides/write-meeting-minutes` | 회의록을 어떻게 잘 작성하는가? | 독창적인 작성 절차·예시·검수 기준 |

이 표의 모든 URL을 한 번에 생성하라는 뜻이 아니다. 예를 들어 가격이나 사용 사례가 준비되지 않았다면 해당 경로는 게시하지 않는다.

## 6. P1 — 성능과 모바일 품질

근거: Core Web Vitals, LCP 최적화, 이미지 SEO. [W01] [W02] [G18]

- [] **PERF-01** Lighthouse/DevTools에서 실제 LCP 요소와 지연 원인을 먼저 측정한다. hero 이미지가 LCP라면 lazy loading하지 않고 필요한 경우에만 우선순위·preload를 적용한다. 모든 이미지를 preload하지 않는다.
  - 상태: **PASS** — LCP 측정됨 — 텍스트 LCP ~390-420ms(lab), 히어로 이미지 없음, preload 불요
- [] **PERF-02** 이미지에 적절한 크기·반응형 srcset/sizes 또는 프레임워크 기능·width/height나 aspect-ratio를 적용한다. 파일 크기를 최적화하고 첫 화면 아래의 이미지에는 지연 로드를 검토한다.
  - 상태: **PASS** — 본문 이미지=svg 로고만 (intrinsic size). og-image는 head 전용
- [] **PERF-03** 폰트 수·굵기·전송량을 줄이고 한국어 본문 로딩과 글꼴 교체 시 레이아웃 이동을 확인한다. 디자인을 훼손하는 무조건적인 시스템 폰트 교체는 하지 않는다.
  - 상태: **PASS** — Pretendard Variable 1개 CDN, CLS ~0.00x 측정
- [] **PERF-04** 정적인 콘텐츠에 필요 없는 클라이언트 JS, 무거운 애니메이션, 채팅/분석 스크립트의 초기 비용을 줄인다. 전체 페이지를 무조건 client component로 전환하지 않는다.
  - 상태: **PASS** — 공개 페이지 클라이언트 JS 0개. react-grab 404 참조 제거
- [] **PERF-05** 메뉴·FAQ·입력 폼 등 주요 상호작용에서 긴 메인 스레드 작업과 레이아웃 이동을 점검한다. 모바일에서 키보드·화면 확대·오버레이의 사용성도 확인한다.
  - 상태: **PASS** — TBT 0ms, CLS ≈0 (lab). FAQ는 정적 텍스트
- [] **PERF-06** production 빌드를 같은 도구 버전·viewport·네트워크 조건에서 변경 전후 최소 3회 측정하고 중앙값과 개별 결과를 저장한다. 이 반복 횟수는 실무용 시작값이다. [R09]
  - 상태: **PASS** — 전후 비교 저장: docs/seo-baseline/lhci-baseline.json vs lhci-after-r1.json
- [ ] **PERF-07** 실사용자 지표 목표를 모바일/데스크톱별 p75 기준 LCP ≤ 2.5초, INP ≤ 200ms, CLS ≤ 0.1로 둔다. 신규 사이트에 field data가 없으면 `데이터 없음`으로 보고하고 통과·실패를 지어내지 않는다.
  - 상태: **NOT_APPLICABLE** — 신규 사이트 field data 없음 — "데이터 없음"으로 기록, 추정 안 함
- [] **PERF-08** Lighthouse 실험실 성능 점수나 TBT를 실제 사용자 INP라고 보고하지 않는다. 선택적으로 프로젝트에 맞춘 성능 예산과 Lighthouse CI 경고값을 둔다. 초기 예시인 Performance 90/SEO 95는 검색 순위 기준이 아니다.
  - 상태: **PASS** — lighthouserc.json: seo=error, perf/a11y/bp=warn. lab/field 구분 기록

## 7. P2 — 구조화 데이터·공유·다국어

근거: 구조화 데이터 정책, 조직·사이트 이름, 문서 변경 이력, 다국어 지침. [G12] [G13] [G14] [G15] [G17]

- [] **ENH-01** 홈페이지에 실제 조직/브랜드와 사이트 이름을 설명하는 Organization·WebSite 데이터 적용을 검토한다. 독립 개인 사이트에는 실제 주체에 맞는 타입을 선택한다. 존재하지 않는 조직 정보를 만들지 않는다.
  - 상태: **PASS** — landing JSON-LD Organization+WebSite — 실제 조직 데이터만
- [] **ENH-02** Article, BreadcrumbList, Product, SoftwareApplication 등은 해당 페이지의 성격·보이는 내용·현재 지원 요건에 맞는 경우에만 사용한다. 리뷰·평점·가격을 rich result 필드 충족을 위해 꾸며내지 않는다.
  - 상태: **PASS** — Article(가이드 2편)+SoftwareApplication(서비스 실체) — 보이는 내용과 일치
- [] **ENH-03** JSON-LD 구문 파싱, 실제 데이터 일치, schema 타입 적합성, Google rich result 지원 여부를 각각 구분해 검증한다. Rich Results Test가 표시하지 않는 타입을 곧바로 잘못된 schema라고 판정하지 않는다.
  - 상태: **PASS** — tests/seo: 전 JSON-LD 파싱+필수 필드 검증
- [] **ENH-04** JSON-LD에 비신뢰 문자열을 넣을 때 안전하게 직렬화한다. Next.js라면 공식 JSON-LD 가이드의 `<` 이스케이프 등 XSS 방어를 적용한다. [F04]
  - 상태: **PASS** — JSON-LD 전부 정적 문자열, 비신뢰 입력 직렬화 없음
- [] **ENH-05** 2026-05-07부터 Google FAQ 리치 결과가 중단된 점을 반영한다. 일반 FAQ 콘텐츠는 유지할 수 있으나 FAQPage 마크업을 Google 노출 향상 필수 과제로 추가하지 않는다.
  - 상태: **PASS** — FAQPage 마크업 없음, FAQ는 일반 콘텐츠로만
- [] **ENH-06** favicon·og:title·og:description·og:image·공유 URL을 실제 자산과 값으로 설정한다. 공유 미리보기와 대표 이미지 보조 신호로 검증하고 순위 상승을 보장하지 않는다. [F01] [G18]
  - 상태: **PASS** — og-image.png 1200x630 실제 생성 + favicon svg + apple-touch-icon 180px
- [ ] **ENH-07** 실제로 관리하는 다국어 콘텐츠가 있을 때만 언어별 URL과 자기 자신·상호 참조 hreflang을 구현한다. 번역 페이지를 전부 원문 홈페이지로 canonical 처리하지 않는다. 단일 언어 사이트에 불필요한 hreflang을 추가하지 않는다.
  - 상태: **NOT_APPLICABLE** — 단일 언어(ko) 사이트 — hreflang 불요
- [ ] **ENH-08** llms.txt, 특수 AI markup, WebMCP 등은 Google SEO 필수 작업에서 제외한다. 별도의 명시적 소비자·제품 요구사항이 있는 경우에만 독립 과제로 평가한다. [G16]
  - 상태: **NOT_APPLICABLE** — llms.txt 등은 명시적 요구 없음 — 별도 과제

## 8. P0/P1 — 자동 검증과 배포 후 운영

근거: Lighthouse CI, Search Console, 네이버 운영 가이드. 테스트 파일명과 실패 정책은 프로젝트 제안이다. [R08] [R09] [G19] [G20] [G21] [N01] [N02] [N03]

- [] **QA-01 (P0)** 기존 lint/typecheck/build를 실행하고 기존 오류와 이번 변경으로 생긴 오류를 분리한다. 기존 비관련 오류를 숨기거나 무관한 대규모 리팩터링을 하지 않는다.
  - 상태: **PASS** — typecheck PASS, build PASS, vitest 1256 pass (99 files). quality:gate FAIL=기존 데이터 파이프라인 항목, 본 변경 무관
- [] **QA-02 (P0)** `tests/seo.spec.*` 또는 기존 테스트 도구에 아래 테스트 매트릭스를 구현한다. 관련 검증이 이미 있으면 확장하고 중복 도구를 만들지 않는다.
  - 상태: **PASS** — tests/seo/seo.test.ts — T01~T11 자동화 구현 (94 tests)
- [] **QA-03 (P0)** production과 preview의 기대값을 분리한다. preview의 의도적인 noindex를 SEO 점수 때문에 제거하지 않는다. local build 검사만으로 운영 호스트의 보안 헤더·redirect·색인 상태를 확인했다고 보고하지 않는다.
  - 상태: **PASS** — local(probe)/preview/production 분리 기록 — docs/seo-report.md
- [] **QA-04 (P1)** Lighthouse CI 또는 기존 성능 자동화를 연결한다. 핵심 기능 오류와 index 제어 오류는 실패로 처리하고, 불안정한 성능 예산은 초기 경고로 관찰할 수 있다. 도구 버전·설정·집계 기준을 기록한다.
  - 상태: **PASS** — @lhci/cli + lighthouserc.json, categories:seo=error, perf=warn
- [ ] **QA-05 (P1)** Search Console 소유 확인과 사이트맵 제출 방법을 문서화한다. 사용자에게 권한이 없으면 DNS 수정·인증 코드 생성·제출 완료를 꾸며내지 말고 수동 작업으로 인계한다.
  - 상태: **BLOCKED** — GSC에 catchbz.com 미등록 확인 — DNS 전환 후 소유 확인 필요 (docs/seo-report.md §수동 작업)
- [ ] **QA-06 (P1)** 배포 후 URL 검사로 실제 수집 가능 상태와 Google이 인식한 canonical 등을 확인한다. 실시간 테스트 성공과 실제 색인 완료는 별개의 상태로 기록한다.
  - 상태: **BLOCKED** — URL Inspection은 배포+속성 등록 후 가능
- [ ] **QA-07 (P1)** 한국 검색 유입이 목표라면 네이버 서치어드바이저에서 소유 확인·사이트맵 제출·수집/색인 상태 확인을 별도 운영 작업으로 남긴다.
  - 상태: **BLOCKED** — 네이버 서치어드바이저 미등록 확인 — 수동 등록 인계
- [ ] **QA-08 (P1)** 기존 분석 시스템이 있으면 CTA 클릭과 실제 문의/가입 완료를 구분해 계측한다. 성공 이벤트는 실제 성공 시점에 중복 없이 기록한다. 개인정보·비밀값을 이벤트에 넣지 않고 승인된 동의 정책을 유지한다. 새 유료 서비스는 임의 도입하지 않는다.
  - 상태: **NOT_APPLICABLE** — 기존 분석 시스템 없음. 동의 정책상 신규 추적 임의 도입 안 함 — 후속 과제
- [ ] **QA-09 (P1)** 검색 실적은 페이지별·브랜드/비브랜드 검색어별 노출·클릭·CTR과 실제 전환을 함께 검토할 수 있게 한다. 초기 표본 부족이나 외부 변화로 인해 전후 변화가 곧 인과효과는 아니라는 점을 기록한다.
  - 상태: **BLOCKED** — 검색 실적 지표는 GSC 등록 후 가능

### 필수 테스트 매트릭스

| ID | 대상 | 합격 조건 | 방법 / 한계 |
|---|---|---|---|
| T01 | 공개 URL 직접 요청 | 기대한 HTTP 200·실제 문서·올바른 콘텐츠 유형 | redirect를 숨기지 않은 HTTP GET 기록 |
| T02 | 임의 없는 URL | 실제 404 또는 정책에 따른 410 | 로컬뿐 아니라 배포 대상에서 재확인 |
| T03 | 본문 렌더링 | 대표 제목·핵심 설명·내부 href 확인 | 완성 HTML 파서와 브라우저 사용. JS 코드 속 문자열 발견만으로 통과시키지 않음 |
| T04 | metadata | 문서에 맞는 title·description·canonical, 모순 없음 | 전체 응답과 렌더링 DOM 대조. streaming 처리 고려 |
| T05 | canonical 정합성 | 정식 호스트·예상 경로·200 대상·사이트맵과 일치 | 동일 문서 tracking 변형도 표본 검사 |
| T06 | index 정책 | production 공개 페이지는 noindex 없음, preview는 의도한 차단 | HTTP 헤더·HTML 태그·호스팅 정책 분리 |
| T07 | robots·sitemap | 유효한 파일, 필요한 공개 경로 허용, 색인 대상만 포함 | robots 규칙 해석과 XML 파싱, sitemap 안 URL을 실제 요청 |
| T08 | 내부 링크 | 핵심 페이지 도달 가능, 깨진 내부 링크·잘못된 draft 링크 없음 | 홈을 시작점으로 제한된 범위 크롤링. href fragment는 같은 페이지 목차로 처리 |
| T09 | 구조화 데이터 | 존재하는 JSON-LD 파싱 및 사실 일치 | 미사용 페이지는 N/A. rich result 노출 보장은 아님 |
| T10 | 모바일·CTA | 본문·메뉴·CTA가 보이고 작동, 중대한 overflow 없음 | 브라우저 검사, 승인 없는 실결제·문의 전송 금지 |
| T11 | 성능 회귀 | 동일 조건 측정값·기준선 대비 결과와 병목 설명 | Lighthouse CI 반복 실행. field CWV와 구분 |
| T12 | 실제 색인 | 운영자가 Search Console 상태 확인 | CI에서 자동으로 보장할 수 없으므로 수동 검증 단계 |

내부 크롤러는 허용된 사이트에만 요청하고 요청량·동시성을 제한한다. 유료 외부 API 호출, 인증이 필요한 preview의 HTML 업로드, 공개 저장소로 감사 리포트 전송은 명시적 허용 없이 하지 않는다.

## 9. Next.js App Router인 경우에만 적용할 구현 위치

설치된 Next.js 버전과 기존 `app/` 또는 `src/app/` 구조를 먼저 확인한다. 아래는 경로 역할의 예시이지 새 프레임워크로 이전하라는 지시가 아니다. [F01] [F02] [F03] [F04]

| 위치 예시 | 역할 |
|---|---|
| `app/layout.tsx` | 기본 언어, 공통 title 규칙, metadataBase 등 |
| `app/page.tsx` | 홈페이지의 고유 metadata와 실제 본문 |
| 각 상세 `page.tsx` | 페이지별 metadata / 필요한 경우 generateMetadata |
| `app/robots.ts` | 정식 robots 응답. 배포 환경별 정책 검토 |
| `app/sitemap.ts` | 실제 게시 상태와 대표 URL에 기반한 사이트맵 |
| `app/not-found.tsx` | 404 화면. 응답 상태는 실제 요청으로 별도 확인 |
| `app/icon.*`, `app/opengraph-image.*` | 실제 아이콘·공유 이미지 |
| `lib/seo.*` 또는 기존 유틸 | 검증된 origin·canonical·metadata 생성 로직 |
| `tests/seo.spec.*` | 위 테스트 매트릭스 |

metadataBase가 있다고 canonical이 자동으로 모든 페이지에 정확히 생성된다고 가정하지 않는다. 상위 layout에 홈페이지 canonical을 넣어 상세 페이지가 잘못 상속하지 않게 한다. 정적 랜딩에는 가능하면 정적 metadata를 쓰고, dynamic/streaming이 필요한 페이지는 해당 버전의 공식 동작에 맞춰 검증한다.

## 10. 최종 납품물과 완료 정의

최종 보고서 `docs/seo-report.md`에 다음을 남긴다.

1. 현재 상태와 실제 변경 파일, 해결한 P0/P1 항목.
2. URL별 검증 명령·환경·실제 결과와 전후 비교.
3. 새로 게시한 페이지와 내용 부족으로 게시하지 않은 기획 페이지.
4. 실행하지 못한 테스트, 필요한 서비스 정보, 수동 Search Console/네이버 작업.
5. 재실행 명령, 배포 전 주의사항, 되돌리는 방법.

**완료 = 구현 코드 + 실행한 테스트 증거 + 남은 수동 작업의 분리.** `SEO 완료`, `색인 완료`, `상위 노출 보장` 같은 표현으로 서로 다른 단계를 뭉뚱그리지 않는다.

## 11. 하지 않을 일

검색량·가격·고객·후기·평점·효능을 만들지 않는다. 최소 단어 수·키워드 밀도·H1 개수·Lighthouse 점수를 보편적인 순위 규칙으로 강요하지 않는다. 목적 없는 블로그·지역·비교 페이지 대량 생성, 가짜 외부 언급, 모든 URL의 홈 canonical, 매 배포 lastmod 갱신, 모든 이미지 preload, robots.txt를 통한 비밀정보 보호를 하지 않는다. [G03] [G05] [G09] [G10] [G12] [G16] [G22]


# 사례·시장 데이터 기록 (참고용)

`SKILL.md`의 실행 지침을 뒷받침하는 관찰값. 출처: @avcd.eee Threads 시리즈(2026-11-01 열람, 원 게시물은 2024-09 ~ 2026-10 작성분). 수치는 원 게시물 스크린샷 기준이며, 클라이언트명은 원문에서도 비공개 처리됨.

## 방법론 5단계 (한국 SEO 실행 흐름)

1. 비즈니스 키워드 전수 조사
2. 정보를 찾는 글과 구매를 돕는 글로 분리
3. 검색엔진이 페이지를 읽지 못하는 부분 수정(테크니컬)
4. 전문가 팩트체크 과정 구축
5. 노출·클릭 지표를 보며 지속 수정

핵심 주장: 결과는 "AI로 글만 대량 생산한 숫자"가 아니라, 키워드 발굴 → 검수 → 발행 → 측정을 하나의 파이프라인으로 돌린 결과라는 것. 테크니컬과 콘텐츠를 한 사람이 함께 잡는 것이 국내에서 드물어 아직 기회가 크다는 관점.

## 성과 사례

- **브랜드 웹블로그**: 광고를 써도 월 방문 1천 미만 → 3개월 내 월 5만 이상(다른 게시물에서는 5~6만, 일 방문 2.5천 수준). GSC 화면 예: 일 노출 7.5만, 클릭 1,498, CTR 2.1%, 평균 게재순위 7위대.
- **사이트 리뉴얼 케이스(2026-05)**: 리뉴얼 후 약 10일 만에 AI 브리핑·구글 오버뷰 노출, 클릭 약 10배·노출 약 6배. 지역명+서비스명 조합에서 노출. 저경쟁도 + 클라이언트 실행력이 변수였다고 본 사례.
- **병원(비공개)**: 2~3월 리뉴얼, 4월부터 운영, 7~8월 급상승. 6월 콘텐츠 프로젝트 시작 후 한 달 만에 트래픽 2배. 이후 3개월 누적 약 10만 트래픽, 98% 오가닉. 네이버 알고리즘 업데이트에서도 유지.
- **콘텐츠 운영 규모**: 콘텐츠 40편을 에디터와 직접 제작. AI 보조 작업(GPT/Claude)에 약 한 달 투입, 현재 전체 유입 기여 3% 미만이지만 증가 추세로 봄.
- **업종별 관찰(2026-06)**: 이비인후과 AI 지역 점유율 80%대, 법무법인은 광역 질문에서 추천되며 AI 경유 리드 약 10%, 치과는 구글 1면 로컬 점유 후 AI 랜덤 테스트에서 반복 노출, 세무사 사이트는 네이버 지역 검색 상위 다수. 공통적으로 상담 리드 2배 이상.
- **AI 경유 리드 실측**: 상담 채널(카카오톡) 유입 로그에 "ChatGPT" 경로 문의가 일 단위로 섞여 들어옴(전화·리드 합산 사례).

## 시장 데이터

- **국내 검색 점유율(2025-09)**: 구글 약 43.8%, 네이버 약 35.1%, 나머지는 다음·빙 등. → 양쪽 최적화 필요.
- **Bing 계열**: AI 검색·Copilot 인용 경로로 의미가 있어 웹마스터 도구 등록 권장.

## 로컬(구글 비즈니스 프로필)

- 등록·최적화 후 매출 20%대 상승 사례(2024-09).
- 외국인 유입 3원칙: ① 대상 언어로 설명·키워드 추가(상호·업종·지역 포함) ② 외국인 고객 리뷰 확보(리뷰 문장 자체가 검색 자산) ③ "○○어 상담 가능" 형태의 언어 지원 키워드 삽입.
- 지역 추천형 질문 예: "강남에서 진짜 맛있는 케밥 파는 곳 알려줘" → 지도/로컬 인덱스가 답을 결정. AI 지역 추천도 동일 데이터에 의존.

## GEO 채널 맵 (요약)

웹사이트(본문·1차 정보) → YouTube 롱폼(영상 원본) → SEO 콘텐츠(2차 정보원) → Threads/LinkedIn(재작성) → 보도자료(신뢰도 증폭) → 나무위키(지식그래프) → Google 비즈니스 프로필(1차+로컬) → 당근마켓(지역 신뢰) → (선택) 블로그 얼라이언스·게스트 블로깅.

## 페이지 삭제 시 점검 (2025-10)

삭제 전 ① 유입·전환·백링크 유무 ② 대체 URL 존재 시 301 ③ 완전 제거는 404/410 선택 ④ 사이트맵·내부링크·GNB에서 제거 ⑤ GSC 색인 제거 요청. 근거 없이 대량 삭제하면 회복 불가 손실이 난다.


SEO GEO 작은 팁 공유
1. 뭐든 그렇지만 주제 선정이 70% 정도 먹고 들어간다. 내 경우 AI가 주제이기 때문에 웬만하면 뷰가 잘 나온다. 그래서 단순 뷰 높은 건 목표로 삼을 이유가 없다. 내 사업에 적절한 키워드를 찾는 게 더 중요한 것 같다.
2. 키워드는 DataforSeo MCP를 연결하고 Opus 5.5 이상에게 '내 비즈니스와 연관된 키워드' 찾아달라고 하면 찾아준다. SEO 관련 API가 왕창 몰려 있는 라우팅 서비스라고 보면 된다. 처음에 1달러를 줘서 찍먹할 수 있는데 아마도 홀린듯 충전을 하게될 것이다. 나는 한 달에 50~100달러 정도 쓴다.  
 
1
/
4


Reply to sihyun_adventure...
sihyun_adventure
4d
3. 키워드를 알았다면 GEO도 해보자. 처음에 10~40개 정도의 프롬프트를 클로드랑 같이 뽑고 컨펌한 다음 ChatGPT, Claude, Gemini, Perplexity 4개 엔진에 검색을 돌린다. DataforSeo가 이것도 해준다. 한번 돌리면 4~8달러 정도 드는데 여기서 뭘 보냐면 내 브랜드와 경쟁사 브랜드의 인용과 언급 결과를 보는 거다.
4. 인용, 언급된 브랜드를 리스트업하고 병렬로 리서치를 시킨다. 그들에겐 있고 나에겐 없는 콘텐츠가 뭔지, 왜 그들은 AI 검색에 걸리는데 내 것은 걸리지 않는지 분석한다. 그 결과를 토대로 콘텐츠를 쓰고 적당히 게시한다. 게시하고 제일 중요한 건 Indexing인 것 같다. 좋은 글 쓰고도 노출 안되면 헛방이니까.  
 
2
/
4
sihyun_adventure
4d
5. 1일 1포 안 해도 되지만 하루에 한 번 데이터를 보자. 어차피 클로드가 대신 봐주기 때문에 볼줄 몰라도 괜찮다. claude-seo 라는 스킬 검색해서 복붙하고 이대로 해달라고 하면 70% 정도 해주는 것 같다. 나머지 20%는 dataforseo가 채워주고 10%는 감과 운이다.
6. 말하는 걸 깜빡했는데 Google Search Console, Naver Search Advisor, GA, Posthog 등록을 해야한다. 여기까지 하면 거의 90%가 끝난다. 그리고 내가 보고싶은 데이터를 클로드에게 연결해달라고 하면 기가막히게 뽑아준다. 문제는 보고 싶은 데이터가 뭔지 모를 경우인데 이건 알려주기가 어렵다. SEO라기보다 비즈니스나 목표 설정이기 때문에 이건 알아서 해야한다.  
 
3
/
4
sihyun_adventure
4d
7. 제일 중요한 건데 뷰가 늘어난다고 해도 매출과 무관한 경우도 많다. 무엇보다 제품이 좋아야 하고, 이 좋은 제품을 제대로 설명하는 상세 페이지도 다듬어야하고 이것저것 할 일이 정말 많다. 그럼에도 내 사이트를 봐주는 사람이 있다는 건 정말이지 신나는 일이다. 그러니 SEO,GEO는 해두는 게 좋다.
사실 홍보를 하려던 건 아니었는데 다음 주 즈음, 내 커뮤니티에 SEO, GEO 관련 강의가 올라갈 예정이다. 고급 강의는 아니고 오늘 말한 내용의 실전편 정도라고 보면 된다. 나는 SEO 잘 모른다. 일주일 간 무료로 볼 수 있으니 궁금하면 들어와보시라.  
 
4
/
4
keypoints.note
4d
두루뭉실한거말고 예제를 들어주면좋겠어  
sihyun_adventure
4d
Author
위 내용들 클로드에 넣고 맞춤형 예제 달라고 해보시면 답이 나올 거예요  
bot.topia
3d
엔진 4개 한 바퀴에 4~8달러면, 같은 질문을 주 1회만 돌려서 한 달 4번 비교해도 30달러 안팎이네요. GEO 노출 추적 비용으로는 꽤 괜찮아 보여요.




----
(부록)
## 1. 추천 GitHub, (모두 설치,다운로드하세요. 그리고 사용해야합니다.) 위 체크리스트가 끝나면 하나씩 진행해야합니다.

| 추천 자료가져올 스킬·기능지금 상황에서의 용도              |                                         |                                                                                                                                                                                                                                                                                            |
| -------------------------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`addyosmani/web-quality-skills`**    | `seo`, `performance`, `core-web-vitals` | **기본 구현용으로 가장 먼저 추천.** 크롤링·메타데이터·구조화 데이터·성능을 점검하고 소스를 수정한 뒤 다시 검증하는 흐름입니다. 특정 프레임워크에 종속되지 않습니다. ([GitHub](https://github.com/addyosmani/web-quality-skills "https://github.com/addyosmani/web-quality-skills"))                                                                            |
| **`coreyhaines31/marketingskills`**    | `seo-audit`, `site-architecture`        | **랜딩페이지 이후 홈페이지 구조 설계용.** 페이지 계층, URL 맵, 내비게이션, 내부 링크를 설계하는 데 적합합니다. 진단에서 끝나지 않도록 구현 지시를 추가해야 합니다. ([GitHub](https://github.com/coreyhaines31/marketingskills/blob/main/skills/seo-audit/SKILL.md "https://github.com/coreyhaines31/marketingskills/blob/main/skills/seo-audit/SKILL.md")) |
| **`thedaviddias/Front-End-Checklist`** | 프런트엔드 체크리스트와 스킬                         | 출시 전 HTML·접근성·이미지·성능·SEO 검수에 사용합니다. SEO 전략보다는 구현 품질 보완용입니다. ([GitHub](https://github.com/thedaviddias/Front-End-Checklist "https://github.com/thedaviddias/Front-End-Checklist"))                                                                                                          |
| **`GoogleChrome/lighthouse-ci`**       | 반복 측정, assertions, CI 연동                | **스킬이 아니라 자동 검증 도구입니다.** 이후 코드를 바꿨을 때 성능이나 기술적 품질이 다시 나빠지는 것을 감지하는 데 사용합니다. ([GitHub](https://github.com/GoogleChrome/lighthouse-ci "https://github.com/GoogleChrome/lighthouse-ci"))                                                                                                      |
| **`AgriciDaniel/claude-seo`**          | 페이지·기술 SEO 진단, 사이트 계획                   | 배포된 사이트를 더 광범위하게 진단할 때 선택할 수 있습니다. 현재는 앞의 구현·정보구조 스킬부터 시작하고 필요할 때 추가하는 구성을 권합니다. ([GitHub](https://github.com/AgriciDaniel/claude-seo "https://github.com/AgriciDaniel/claude-seo"))                                                                                                       |


---
# SEO keywords
📂 SEO
┃
┣ 📂 Keyword Research
┃ ┣ 📂 Discovery
┃ ┣ 📂 Difficulty
┃ ┣ 📂 Search Volume
┃ ┣ 📂 Search Intent
┃ ┣ 📂 Low-competition
┃ ┣ 📂 Gap Analysis
┃ ┗ 📂 Clustering
┃
┣ 📂 On-page SEO
┃ ┣ 📂 Title
┃ ┣ 📂 Meta Descriptions
┃ ┣ 📂 Heading Optimization
┃ ┣ 📂 URL Optimization
┃ ┣ 📂 Internal Linking
┃ ┣ 📂 Image SEO
┃ ┣ 📂 Content Optimization
┃ ┣ 📂 Schema Markup
┃ ┗ 📂 Featured Snippets
┃
┣ 📂 Technical SEO
┃ ┣ 📂 Crawling
┃ ┣ 📂 Indexing
┃ ┣ 📂 XML Sitemaps
┃ ┣ 📂 RobotsTXT
┃ ┣ 📂 Canonical Tags
┃ ┣ 📂 Redirects
┃ ┣ 📂 Page Speed
┃ ┣ 📂 Mobile Friendliness
┃ ┣ 📂 Structured Data
┃ ┗ 📂 HTTPS / Security
┃
┣ 📂 Content SEO
┃ ┣ 📂 Content Strategy
┃ ┣ 📂 Topical Authority
┃ ┣ 📂 Topic Clusters
┃ ┣ 📂 Content Gaps
┃ ┣ 📂 Content Refresh
┃ ┣ 📂 Content Decay
┃ ┣ 📂 Programmatic SEO
┃ ┗ 📂 Content Quality
┃
┣ 📂 Off-page SEO
┃ ┣ 📂 Link Building
┃ ┣ 📂 Digital PR
┃ ┣ 📂 Guest Posting
┃ ┣ 📂 Broken Link Building
┃ ┣ 📂 HARO
┃ ┣ 📂 Linkable Assets
┃ ┗ 📂 Backlink Analysis
┃
┣ 📂 Local SEO
┃ ┣ 📂 Google Business Profile
┃ ┣ 📂 Local Citations
┃ ┣ 📂 NAP Consistency
┃ ┣ 📂 Link Building
┃ ┗ 📂 Reviews
┃
┣ 📂 International SEO
┃ ┣ 📂 Multilingual SEO
┃ ┣ 📂 Country Targeting
┃ ┣ 📂 Translation SEO
┃ ┗ 📂 Hreflang Tags
┃
┣ 📂 AI SEO
┃ ┣ 📂 AI Search Visibility
┃ ┣ 📂 AI Citations
┃ ┣ 📂 Brand Mentions
┃ ┣ 📂 3rd Party Mentions
┃ ┣ 📂 AI Content Optimization
┃ ┗ 📂 AI Visibility Tracking
┃
┣ 📂 SEO Analytics
┃ ┣ 📂 Google Analytics 4
┃ ┣ 📂 Google Search Console
┃ ┣ 📂 Bing Webmaster
┃ ┣ 📂 Ranking Tracking
┃ ┣ 📂 Conversion Tracking
┃ ┗ 📂 SEO Dashboards
┃
┣ 📂 SEO Tools
┃ ┣ 📂 Ahrefs
┃ ┣ 📂 Semrush
┃ ┣ 📂 Screaming Frog
┃ ┣ 📂 Google Analytics
┃ ┣ 📂 Keywords Everywhere
┃ ┣ 📂 SE Ranking
┃ ┣ 📂 Ubersuggest
┃ ┗ 📂 Search Console
┃
┣ 📂 SEO Automation
┃ ┣ 📂 AI SEO Workflows
┃ ┣ 📂 Automated Reporting
┃ ┣ 📂 Keyword Clustering
┃ ┣ 📂 Content Optimization
┃ ┣ 📂 Automated Internal Linking
┃ ┣ 📂 API Integrations
┃ ┗ 📂 SEO Agents
┃
┗ 📂 SEO Wins
  ┣ 📂 SEO Hacks
  ┣ 📂 AI SEO Hacks
  ┣ 📂 Keyword Research Hacks
  ┣ 📂 Content Optimization Hacks
  ┣ 📂 Link Building Hacks
  ┣ 📂 Traffic Growth
  ┗ 📂 SEO Resources


---
# AEO 지식베이스
https://github.com/wespreadjam/openaeo


----
# SEO BACKLINK (APP&WEB SERVICE)
디렉토리 200곳에 직접 등록했습니다.
7일도 안 돼 그중 17곳에서 백링크를 얻었습니다:  도팔로우 백링크(1–17):

1. http://twelve.tools — DR 76
2. http://linkcentre.com — DR 70
3. http://launchtory.com — DR 66
4. http://showmysites.com — DR 65
5. http://launched.tools — DR 64
6. http://yo.directory — DR 60
7. http://launchpadly.co — DR 54
8. http://turbo0.com — DR 53
9. http://bizmaker.org — DR 53
10. http://shiporsleep.com — DR 48
11. http://forpressrelease.com — DR 44
12. http://dailypings.com — DR 42
13. https://productsfarm.com — DR 40
14. http://firstlook.tools — DR 38
15. http://realrank.lol — DR 33
16. http://thehackstack.com — DR 28
17. http://saaslineup.com — DR 21
50 free backlinks to get ranked on Google, Bing + AI search:

1. http://Productsboost.com(🐐)
2. http://crunchbase.com
3. http://mcpshelf.co
4. http://stackshare.io
5. http://launchmcp.co
6. http://nicklaunches.com
7. http://g2.com
8. http://f6s.com
9. http://whatlaunched.today
10. http://alternativeto.net
11. http://producthunt.com (☠️)
12. http://capterra.com
13. http://topsaas.space
14. http://trustradius.com
15. http://getapp.com
16. http://goodfirms.co
17. http://softwaresuggest.com
18. http://aidirectori.es
19. http://saashub.com
20. http://softwareadvice.com
21. http://selecthub.com
22. http://saasworthy.com
23. http://startupstash.com
24. http://startupslab.site
25. http://wellfound.com
26. http://brownbook.net
27. http://peerlist.io
28. http://dev.to
29. http://hashnode.com
30. http://github.com
31. http://gravatar.com
32. http://randomsaas.com
33. http://rapidapi.com
34. http://microlaunch.net
35. http://betterlaunch.co
36. http://stackboo.com
37. http://peerpush.com
38. http://twelve.tools
39. http://theresanaiforthat.com
40. http://linkcentre.com
41. http://dropyoururl.app
42. http://futuretools.io
43. http://listbulb.com
44. http://topai.tools
45. http://gitlab.com
46. http://capylaunch.com
47. http://huggingface.co
48. http://smollaunch.com
49. http://shipnlaunch.com
50. http://mcp.so




