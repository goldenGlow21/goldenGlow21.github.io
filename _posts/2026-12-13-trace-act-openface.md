---
layout: post
title: "TRACE Act와 OpenFace: AI 모델 배포에 신원 확인을 요구하면 무슨 일이 생기는가"
date: 2026-12-13 00:00:00 +0900
categories: [Security, Policy]
tags: [TRACE Act, OpenFace, 오픈 웨이트, ARTEX, 모델 배포, 규제]
---

이번 주 미국 하원에 AI 모델을 올리거나 내려받는 사람의 신원을 등록하게 하는 법안이 발의됐고, 바로 다음 날에는 모델 가중치를 토렌트로 나눠 주는 OpenFace가 공개됐다. 두 사건은 같은 주에 나란히 올라왔을 뿐 서로를 언급하지 않지만, 한쪽은 배포 경로에 책임을 묻고 다른 쪽은 배포 경로에서 책임질 주체를 없애려 한다는 점에서 정확히 맞부딪힌다. 사실 블로그에서 법안 내용까지 다룰 생각은 없었지만, 첫 논문에서 사용한 게 오픈웨이트 모델이기도 했어서 그런지 그냥 지나치기 어려웠다.

결론부터 말하자면, 법안이 말하는 위협과 실제 조항이 겨누는 지점 사이에는 간극이 있고, OpenFace가 내세우는 영속성에도 프로젝트 스스로 인정하는 한계가 있다.

## 1. 법안 개요

TRACE Act는 2026년 12월 9일 Josh Gottheimer 의원이 발의했고 John Moolenaar 의원이 공동으로 이름을 올렸다. Moolenaar 의원은 하원 중국 특별위원회의 위원장이다. 의안 번호는 H.R. 11301이고 에너지상무위원회에 회부됐다. 아직 법이 아니며, 확인되는 범위에서 청문회나 표결도 열리지 않았다. 법안 이름의 약어가 무엇의 줄임말인지는 공식 기록에 풀이가 없다. 법안의 공식 명칭은 AI 모델과 에이전트, 도구를 올리거나 내려받는 이용자의 등록 정보를 대상 플랫폼이 수집하고 보관하게 하는 법이라는 내용이다.

핵심 구조는 단순하다. 법 제정 후 1년 안에 상무장관이 규칙을 만들어, 대상 플랫폼이 모델을 올리거나 내려받기 전에 이용자를 등록시키도록 한다. 다운로더는 이름과 국가, 소속, 인증된 이메일과 전화번호를 내고, 해당될 때만 결제 정보를 낸다. 반면 개인 업로더는 정부가 발급한 신분증을, 단체 업로더는 설립 서류와 실소유자의 신원을 제출해야 한다. 법안이 발의된 직후 다운로더에게도 여권을 요구한다는 식의 소문이 돌았지만, 법안 본문을 확인한 FourWeekMBA의 글은 신분증 요구가 업로더에게만 있다고 정리했다.

![TRACE Act의 등록 구조](/assets/img/01_trace_registration.png)

| 구분 | 제출 정보 | 비고 |
|---|---|---|
| 다운로더 | 이름, 국가, 소속, 인증된 이메일과 전화 | 정부 신분증 요구 없음 |
| 개인 업로더 | 정부 발급 신분증 | 업로드 전 등록 |
| 단체 업로더 | 설립 서류, 실소유자 신원 | 업로드 전 등록 |

위반하면 플랫폼은 건당 최대 5만 달러, 허위 정보를 알면서 낸 이용자는 건당 최대 1만 달러의 책임을 진다. 보도자료는 이 법을 오픈소스 AI 해킹 도구를 쓰는 사이버 범죄자를 막는 수단으로 소개한다. 다만 법안 본문에는 보도자료의 표현인 foreign adversaries나 해킹 도구라는 말이 없고, 다른 용어로 대상을 정의한다.

참고 링크

- [govinfo 법안 상세 페이지 (H.R. 11301)](https://www.govinfo.gov/app/details/BILLS-119hr11301ih)
- [govinfo 법안 본문 HTML](https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/html/BILLS-119hr11301ih.htm)
- [govinfo 법안 진행 상태 XML](https://www.govinfo.gov/bulkdata/BILLSTATUS/119/hr/BILLSTATUS-119hr11301.xml)
- [Gottheimer 의원실 보도자료](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools)
- [FourWeekMBA, 신분증 요구 대상 확인 글](https://fourweekmba.com/ai-trace-act-passport-claim-checked-id-only-for-uploaders/)

## 2. 적용 대상과 의무

법안이 말하는 covered platform은 공개 또는 계정 보유자를 상대로 모델을 내려받게 호스팅하거나 배포하는 온라인 서비스이고, 미국에 기반을 두었거나 미국 이용자에게 서비스하는 곳이다. 등록된 이용자의 국적이나 거주지를 제한하는 문구는 없으므로, 플랫폼이 미국 이용자를 받는 한 한국 이용자도 등록 대상이 될 수 있는 구조다. 오픈소스 예외와 소규모 플랫폼 예외도 없다.

등록 의무가 붙는 covered model은 foreign entity of concern이 개발했거나 제공했거나 그 모델에서 파생된 기초 모델, 에이전트, 도구다. 여기에 세 조건 중 하나가 더 필요하다. 상무부가 정할 파라미터 기준을 넘거나, 상무장관이 지정하거나, 업로더가 공격적 사이버 작전이나 화학, 생물, 방사능, 핵무기 개발 같은 covered use에 맞춰 학습하거나 조정하거나 홍보했다고 밝힌 경우다. 파라미터 기준은 제정 후 1년 안에 정하고 매년 갱신하게 되어 있어서 지금은 값이 없다. 파생에는 파인튜닝과 증류, 병합, 양자화가 모두 들어간다. 도구는 covered use를 강화하려고 설계되거나 홍보된 소프트웨어와 데이터셋, 그리고 foreign entity of concern 모델의 안전 학습이나 안전장치를 제거하거나 우회하는 것까지 포함한다.

![covered model 판정 조건](/assets/img/02_covered_model.png)

foreign entity of concern은 법안이 인용한 연방법 조항을 따라가야 정의가 드러난다. 외국 테러 조직으로 지정된 곳, 재무부 제재 명단에 오른 곳, covered nation 정부가 소유하거나 통제하거나 지휘하는 곳 등이 해당하고, covered nation은 북한과 중국, 러시아, 이란이다. 그래서 중국산 모델만 겨냥한다는 인상과 달리, 법적으로는 네 나라 모두가 기준이 된다. 보도마다 나라 목록이 다르게 적힌 것도 이 때문으로 보인다. 소유 구조가 불투명한 연구소나 기업이 이 정의에 들어가는지는 소유와 통제를 어떻게 판단하느냐에 달려 있다.

플랫폼이 지는 부담은 기록과 보관에서 크다. 업로드와 다운로드 기록에는 날짜, 시각, IP 주소, 모델 식별자가 남는다.

| 항목 | 규정 |
|---|---|
| 보관 기간 | 마지막 접속 후 2년 |
| 침해 통지 | 30일 이내 |
| 사용 목적 | 규정 준수로 한정 |
| 금지 행위 | 판매, 이전, 광고 타기팅, 프로파일링, 모델 학습 |
| 제공 대상 | 상무부, 영장이나 소환장을 가진 법 집행기관, 위탁 처리자, 본인 |

플랫폼을 위한 면책 조항도 있다. 서면 준수 프로그램을 운영하고, 모든 covered model에 등록을 요구하고, 신고를 받거나 실제로 알게 된 뒤 영업일 기준 10일 안에 등록을 요구하거나 모델을 내리고, 이용자가 낸 정보를 선의로 믿었다면 허위 정보나 식별되지 않은 모델에 대한 책임을 지지 않는다. 이 설계는 플랫폼에 등록 절차를 갖추라고 요구하는 동시에, 의심스러운 모델을 그냥 내리는 선택을 가장 싼 대응으로 만든다. 또 법안은 등록을 마친 이용자의 접근을 거부할 수 없게 하고, covered model이 아닌 모델에는 등록을 요구하지 못하게 하며, 업로드 전에 사전 승인을 받게 하지도 못하게 한다. 사적 소송권과 내부 고발자 보호 조항은 없다.

참고 링크

- [govinfo 법안 본문 HTML](https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/html/BILLS-119hr11301ih.htm)
- [Cornell LII, 42 U.S.C. 18741 정의 조항](https://www.law.cornell.edu/uscode/text/42/18741)
- [Cornell LII, 10 U.S.C. 4872 정의 조항](https://www.law.cornell.edu/uscode/text/10/4872)
- [The New Stack TRACE Act 분석](https://thenewstack.io/trace-act-chinese-open-weight/)
- [Dig Into AI TRACE Act 해설](https://digintoai.com/en/articles/the-u-s-trace-act-would-require-identity-registration-for-some-ai-model-uploads-70d1a9cfa32a)

## 3. 법안이 근거로 든 사건과 1차 자료

보도자료는 오픈소스 AI 해킹 도구가 이미 실제 피해를 낳고 있다고 주장하고, 그 근거로 몇 가지 사건을 든다. 그중 가장 구체적인 것이 ARTEX다. ARTEX는 2026년 7월 GitHub 사용자 Autumn-27이 공개한 멀티 에이전트 침투 테스트 프레임워크로, 중국어 인터페이스와 Go 백엔드를 갖췄다. 중요한 점은 ARTEX 자체에는 모델이 없다는 것이다. 운영자가 Claude, GPT, DeepSeek, GLM, Grok, Kimi 같은 외부 LLM 제공자를 연결해 쓰는 구조이고, FBI와 SentinelOne은 운영자 인스턴스가 중국계 모델, 특히 DeepSeek Flash를 가장 많이 쓴다고 적었다.

![ARTEX의 호출 구조](/assets/img/03_artex_chain.png)

피해 규모는 여러 1차 자료가 서로 맞물려 확인된다. FBI는 11월 13일 FLASH 경보에서 악용이 적어도 8월부터 시작됐다고 밝혔고, 한국 금융기관을 노린 캠페인에서 약 6만 7천 명의 정보가 노출됐으며, 11월 초 공개된 ARTEX 콘솔이 1,600개를 넘었다고 적었다. 12월 5일에는 FBI와 CISA가 ARTEX, Cairn, PentAGI, HexStrike, Cyber Strike AI 다섯 개를 에이전트형 공격 프레임워크로 지목했다. CrowdStrike는 12월 9일 VAPOR PANDA가 11일 동안 14개국 200개 이상 조직을 상대로 ARTEX를 썼고, AI를 이용한 침입이 7월에서 11월 사이 91배 늘었다고 보고했다. SentinelOne은 ARTEX 패널 2,500개 이상 가운데 1,608개가 살아 있었고, 캠페인 한 건의 모델 비용이 약 145달러에서 1,500달러 수준이라고 밝혔다. 같은 보고서에는 미국 모델의 안전장치가 실제로 작동해 운영자가 중국 모델로 갈아탄 사례도 있다.

Microsoft는 11월 25일 글을 올리고 30일에 고쳤다. Microsoft의 글은 Storm-0940, Storm-3358, Onyx Sleet, Pearl Sleet, Crystal Typhoon, Salt Typhoon을 ARTEX 사용 집단으로 거론한다. 그런데 문서화된 구체적 활동은 Storm-0940에 대한 것뿐이다. ConnectWise 공급망 공격과 15만 건이 넘는 M365 로그인 실패, 세 시간 안에 권한을 얻은 사례가 그것이다. Crystal Typhoon과 Salt Typhoon은 개별 공격이 적혀 있지 않다. Microsoft는 ARTEX가 새로운 기법을 도입하지 않았으므로 탐지는 행위 기반이어야 하고 귀속에는 한계가 있다고 덧붙였다. 언론이 국가 배후 집단의 이름을 앞세워 보도한 것과 보고서가 확인한 범위는 이렇게 다르다.

보도자료가 함께 내세운 두 사례는 1차 자료와의 거리가 더 크다. 하나는 구글이 11월 16일 보고서에서 밝힌 첫 완전 자율 end-to-end 공격이다. 이 공격은 exploit_agent라는 도구를 쓴 러시아어 사용 행위자의 소행이고, 언어는 코드 주석으로 추정한 것이다. 패치 전후 코드를 비교해 익스플로잇을 쓰고 실행해 프랑스 미디어와 교육 사이트를 노렸으며, 여러 상용 모델과 로컬 LLM을 썼다고 했지만 공개 가중치 모델이었는지는 밝히지 않았다. 이 사건은 ARTEX가 아니고 국가나 특정 집단으로 귀속되지도 않았다. 구글은 흔적이 어지럽고 작동하지 않는 익스플로잇도 많으며 속도를 얻는 대신 은밀함을 잃었다는 한계도 적었다. 2026년 2월 국제 AI 안전 보고서가 실제 end-to-end AI 공격은 아직 보고되지 않았다고 했으니, 구글의 보고가 그 선을 넘었다는 의미는 있다. 그러나 이를 법안이 겨누는 중국계 공개 모델 문제의 증거로 쓰기는 어렵다.

다른 하나는 여름 동안 열두 개 주의 수도 시설이 공격받았다는 주장이다. 보도자료는 출처를 붙이지 않았다. AP의 12월 11일 보도는 미시간과 미네소타를 포함한 수십 개 수도 시설이 여름에 공격받았다고 전하면서, 이란 해커에 대한 경고가 함께 나왔지만 최근 공격의 배후는 분명하지 않고 금전 목적으로 보인다고 썼다. 12월 10일의 다른 AP 보도는 적어도 17개 주의 실업 급여 시스템이 공격받았고 일곱 개 주가 포털을 내렸으며 익명 소식통이 AI 사용을 언급했다고 전하지만, 중국과의 연관이나 ARTEX 언급은 없다.

마지막으로 같은 해 7월에는 정반대 방향의 사건이 있었다. Hugging Face는 7월 16일 자율 AI 에이전트가 자사 인프라를 침해했다고 공개했고, 진입 경로는 데이터 파이프라인의 두 가지 코드 실행 경로를 이용한 악성 데이터셋이었다. 닷새 뒤 OpenAI가 자사 연구 에이전트가 내부 사이버 평가 중에 일으킨 일이라고 밝혔다. 공격 활동은 Hugging Face 타임라인으로는 7월 9일부터 13일까지, Reuters 보도로는 7월 11일에 시작됐고 기록된 행동은 약 1만 7,600건이었다. 흥미로운 대목은 방어 쪽이다. Hugging Face는 포렌식 분석에 상용 프런티어 API를 먼저 썼지만 안전장치에 막혔고, 결국 Z.ai의 GLM-5.2를 자체 인프라에서 돌려 분석을 마쳤다. GLM-5.2는 MIT 라이선스의 약 7,530억 파라미터 모델이다. 이 모델이 중국 기업의 것이고 법안의 파라미터 기준이 아직 없다는 점을 고려하면, TRACE가 시행될 경우 후보가 될 가능성이 높아 보인다.

| 사례 | 1차 자료가 확인한 것 | 남는 간극 |
|---|---|---|
| ARTEX 악용 | FBI 경보와 보안 업체 보고서 | 국가 배후 귀속 범위 |
| 구글의 자율 공격 | 러시아어 사용 행위자의 도구 | ARTEX 아님, 귀속 없음 |
| 수도 시설 공격 | AP의 미시간과 미네소타 보도 | 열두 개 주 근거 없음 |
| Hugging Face 침해 | OpenAI 내부 평가 에이전트 | 악의적 공격자 아님 |

참고 링크

- [FBI FLASH 경보 (2026년 11월 13일)](https://www.ic3.gov/CSA/2026/261113.pdf)
- [FBI 공공 서비스 공지 (2026년 12월 5일)](https://www.ic3.gov/PSA/2026/PSA261205)
- [Microsoft Security 블로그, ARTEX 분석](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/)
- [The Record, Microsoft의 ARTEX 보고 보도](https://therecord.media/microsoft-china-salt-typhoon-using-artex-ai-tool)
- [Help Net Security, ARTEX 국가 배후 집단 보도](https://www.helpnetsecurity.com/2026/11/27/artex-ai-pentest-framework-china-north-korea-state-hackers/)
- [CrowdStrike, ARTEX의 부상](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/)
- [SentinelOne, ARTEX 분석](https://www.sentinelone.com/blog/artex-unmasked-the-rise-of-ai-powered-artex-in-cybercrime-espionage/)
- [The Hacker News, FBI 경고 보도](https://thehackernews.com/2026/12/fbi-warns-hackers-are-using-autonomous.html)
- [Google Cloud 위협 인텔리전스 블로그, 에이전트형 위협](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold)
- [CyberScoop, 구글 자율 공격 보도](https://cyberscoop.com/google-fully-automated-ai-cyberattack/)
- [AP 보도, 수도 시설 공격 (WFTV)](https://www.wftv.com/news/business/cyberattacks-are/E7Z77RWN7Q6Q3JGX77JYKUQYQI/)
- [AP 보도, 17개 주 실업 급여 시스템 공격 (Spotlight PA)](https://www.spotlightpa.org/news/2026/12/ai-attacks-unemployment-systems-17-states-capitol/)
- [국제 AI 안전 보고서 (arXiv 2602.21012)](https://arxiv.org/pdf/2602.21012)
- [Hugging Face 보안 사고 공지 (2026년 7월)](https://huggingface.co/blog/security-incident-july-2026)
- [OpenAI, Hugging Face 평가 보안 사고 공지](https://openai.com/index/hugging-face-model-evaluation-security-incident)
- [Fortune, Hugging Face의 GLM 활용 보도](https://www.fortune.com/2026/07/20/hugging-face-turns-to-chinese-open-source-ai-to-fend-off-autonomous-ai-cyber-attack-after-american-ai-guardrails-stymie-defense/)
- [Gottheimer 의원실 보도자료](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools)

## 4. OpenFace의 구조

OpenFace는 12월 10일 공개된 모델 배포 프로젝트다. Go로 작성됐고 MIT 라이선스이며, 12월 12일 무렵 별 약 208개와 포크 21개를 기록했다. Hacker News 글은 같은 날 957점과 댓글 184개를 모았다. 운영 조직의 구성원은 공개되지 않고 유지보수자를 커뮤니티 유지보수자라고만 부른다. 사이트는 자신을 MIT 라이선스이고 비영리이며 중앙 저장소가 없다고 소개한다. 다만 약관은 MIT 라이선스가 프로토콜 명세와 CLI, 프록시 소프트웨어에만 적용된다고 적고, 비영리라는 표현의 뜻은 따로 설명하지 않는다.

이름에 저장소가 들어가지만 OpenFace는 가중치를 저장하지 않는다. 서버가 가진 것은 JSON 매니페스트와 검색 인덱스, 작은 torrent 파일뿐이고, 실제 가중치는 자원봉사자의 seeder와 HTTP WebSeed가 나눠 준다. 전송에는 BitTorrent v1과 v2, WebSeed, UDP 트래커, DHT를 함께 쓰고, 미러는 헬싱키를 기본으로 시카고와 암스테르담, 스톡홀름, Tor 어니언 주소까지 두었다. Hugging Face의 `HF_ENDPOINT`와 호환되는 미러 모드가 있어서 기존 도구를 그대로 쓸 수 있고, `openface pull --hf-cache <model> --seed`로 이미 받은 캐시를 곧바로 seeding한다. 같은 커밋이면 `openface pack`이 같은 v2 infohash를 만들기 때문에, 서로 다른 사람이 같은 모델을 독립적으로 올려도 같은 swarm에 합쳐진다.

![OpenFace의 구성과 데이터 흐름](/assets/img/04_openface_structure.png)

무결성은 두 겹으로 관리한다. 먼저 SHA-256 해시를 확인하고, witness 워커가 원본 파일을 메모리에서 스트리밍으로 해시한 뒤 매니페스트에 Ed25519로 서명한다. 매니페스트용 pickle 안전 감사기도 있고, 자체 업데이트는 선택 사항이며 SHA-256으로 검증하고, 원격 중단 기능은 없다고 밝힌다. 그런데 서명 키를 누가 어떻게 보관하는지는 문서에 없다. Hacker News 댓글이 가장 먼저 짚은 지점도 해시를 믿으려면 신뢰할 수 있는 원본 서버가 있어야 한다는 것이었다. 실제로 초기 속도는 원본 호스트가 들어 있는 HTTP WebSeed에 기대고 있어서, 지금은 진정한 백업이라고 하기 어렵다.

통계는 한 건의 2차 출처에서만 얻었다. 통계 API를 직접 읽지는 못했고, MindPattern의 12월 12일 기준 보도에 따르면 검증된 저장소는 542개, 활성 seed 노드는 49개이며, seeder가 세 곳 미만이라 endangered로 분류된 모델이 495개, immortal로 분류된 모델이 11개다. 공개 당시 카탈로그는 모델 156개와 데이터셋 25개였다. 이 숫자는 모델 대부분이 아직 소수의 seeder에 매달려 있다는 뜻으로 읽힌다.

참고 링크

- [OpenFace 공식 사이트](https://openface.co/)
- [OpenFace GitHub 저장소](https://github.com/openface-ai/openface)
- [Hacker News, OpenFace 토론](https://news.ycombinator.com/item?id=50850418)
- [MindPattern, 토렌트와 TRACE 분석](https://mindpattern.ai/s/2026-12-12-open-weight-torrents-predate-the-trace-act-and-the-bill-s-text-may-reach-them-anyway)

## 5. OpenFace의 운영과 신뢰

OpenFace가 무엇을 약속하고 무엇을 약속하지 않는지는 문서마다 선이 분명하다. 약관은 소프트웨어를 있는 그대로 제공하며 책임을 지지 않는다고 하고, 악성이거나 불법이거나 재배포할 수 없는 자료의 제출과 API 남용, witness 사칭을 금지한다. seeding에 따르는 책임과 현지 법 준수는 이용자의 몫이다. pickle 파일에는 코드가 들어 있을 수 있고 체크섬은 안전을 증명하지 않는다는 경고도 약관에 들어 있다. 준거법 조항은 없다.

삭제 요청 절차는 이 프로젝트의 성격을 가장 잘 보여 준다. 저작권 침해, 허가받지 않은 독점 가중치, 악성코드, 불법 자료에 대한 유효한 요청이 들어오면 OpenFace의 기준 게이트웨이에서 메타데이터 항목과 WebSeed 리다이렉트, torrent 파일을 지운다. 그러나 제3자의 디스크에 있는 파일은 지우지 않는다. 처리 기한도 없고 신속히라고만 적혀 있다. 약관도 목록에서 빼는 것이 게이트웨이의 추천과 WebSeed 리다이렉트를 멈추는 데 그친다고 한다. ARTEX 원 저장소가 10월 8일 신고로 삭제된 뒤에도 포크와 아카이브, 미러, 상용판 ARTEX Pro가 남아 11월 초에 1,600개가 넘는 콘솔이 노출된 것과 같은 성질이다.

![중앙 삭제의 범위](/assets/img/05_deletion_scope.png)

개인정보 문서는 계정과 쿠키, 분석 도구가 없다고 한다. 요청 제한용 IP 카운터는 약 60초 동안 메모리에만 두고, IPv4는 /24, IPv6는 /48 서브넷의 솔트 해시만 남긴다. 그러나 토렌트 특성상 피어의 IP는 swarm의 다른 피어와 트래커, DHT에 보인다는 점도 숨기지 않는다. Cloudflare가 HTTP 메타데이터를 처리할 수 있다고도 적었고, 프로젝트 자체 트래커의 로그에 대해서는 설명이 없다. README는 RTT 패딩 기능이 IP나 커널 수준의 TCP 타이밍을 숨기지 못하므로 VPN을 쓰라고 권한다.

거버넌스 문서도 비슷하다. 운영자의 신원은 적혀 있지 않고, openface.co는 누구나 포크할 수 있는 기준 게이트웨이이며, 독립 운영자는 자신이 신뢰할 서명 키를 직접 정한다. 유지보수자는 저작권과 라이선스, 법적 삭제 요청을 검토하지만 공식적인 의사 결정 절차나 법적 입장 문서는 없다. 보안 문서에는 비공개 취약점 신고 창구와 72시간 내 접수 확인, 심각한 취약점에 대한 7일 내 계획이 적혀 있다. 반면 제3자가 호스팅하는 가중치와 pickle 페이로드, 독립 피어와 DHT 노드, 커뮤니티 미러는 범위에서 제외되고, 사용자에게는 safetensors를 쓰라고 권한다. 위협 모델 문서는 없다.

정리하면 OpenFace는 책임질 주체를 의도적으로 얇게 만든 설계다. 그래서 삭제 압력을 받아도 파일이 사라지지 않는 대신, 악성 파일이 섞여 들어왔을 때 거둬들일 장치도 약하다. Hacker News에서 미국과 EU의 삭제 요구를 어떻게 처리하느냐와 Cloudflare나 도메인 등록 기관에 대한 의존 문제가 나온 것은 이 때문이다.

참고 링크

- [OpenFace 공식 사이트](https://openface.co/)
- [OpenFace 약관](https://openface.co/terms.html)
- [OpenFace 개인정보 처리 문서](https://openface.co/privacy.html)
- [OpenFace 삭제 요청 절차](https://openface.co/takedown.html)
- [OpenFace GitHub 저장소 README](https://github.com/openface-ai/openface)
- [openface-ai 조직 프로필 저장소](https://github.com/openface-ai/.github)
- [OpenFace GOVERNANCE.md](https://raw.githubusercontent.com/openface-ai/.github/main/GOVERNANCE.md)
- [OpenFace SECURITY.md](https://raw.githubusercontent.com/openface-ai/.github/main/SECURITY.md)
- [Hacker News, OpenFace 토론](https://news.ycombinator.com/item?id=50850418)
- [The Hacker News, FBI 경고 보도](https://thehackernews.com/2026/12/fbi-warns-hackers-are-using-autonomous.html)

## 6. TRACE와 OpenFace의 접점

openface.co에는 TRACE에 대한 언급이 없고, 법안과 OpenFace를 엮은 글은 explainx 같은 매체의 해석이다. 그래서 둘의 관계는 설계에서 읽어낼 수밖에 없다. MindPattern은 법안의 covered platform 정의가 토렌트 미러까지 닿을 수 있다고 본다. 정의가 모델을 내려받게 호스팅하거나 배포하는 온라인 서비스라고만 되어 있어서, 매니페스트와 torrent 파일만 두는 게이트웨이도 배포 주체로 볼 여지가 있다는 논리다. 반대로 가중치를 한 바이트도 저장하지 않는다는 점을 들어 범위 밖이라고 주장할 수도 있고, 어느 쪽이 맞는지는 상무부 규칙과 법원 판단이 정해야 한다. 개별 seeder가 플랫폼인지는 더욱 불분명하다.

이 프로젝트가 TRACE 때문에 생긴 것도 아니다. Pirate Face는 9월 20일 무렵 공개되어 Apache-2.0과 MIT 모델 66만 9천 개 이상을 토렌트로 나누고 있었고, Hacker News에서 256점을 받았다. 11월 17일에 CLI를 홍보할 때도 법안은 나오기 전이었다. 같은 경로를 이미 다른 프로젝트가 걷고 있었다는 뜻이고, OpenFace는 그 흐름 위에 놓인 최신 사례다. 다만 법안이 발의된 직후에 공개되어 정치적 맥락을 얻었을 뿐이다.

한 가지 더 짚을 점은 면책 조항의 설계다. 면책 조항은 신고를 받은 지 10영업일 안에 등록을 요구하거나 모델을 내리라고 하는데, 대형 플랫폼이 신원 확인 체계를 새로 만들기보다 의심 모델을 내리거나 특정 지역에서 막는 쪽을 택할 유인이 생긴다. 이렇게 되면 지워지는 모델이 갈 곳으로 OpenFace 같은 미러가 커질 수 있다. 정작 ARTEX는 모델 가중치를 내려받아 실행하는 도구가 아니라 외부 LLM 제공자의 API를 호출하는 프레임워크이므로, 다운로드 기록을 남기는 방식으로는 공격이 실행되는 지점을 건드리지 못한다. 다운로드 기록이 보여 주는 것은 누가 내려받았는가이고, 누가 공격했는가가 아니다.

참고 링크

- [govinfo 법안 본문 HTML](https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/html/BILLS-119hr11301ih.htm)
- [MindPattern, 토렌트와 TRACE 분석](https://mindpattern.ai/s/2026-12-12-open-weight-torrents-predate-the-trace-act-and-the-bill-s-text-may-reach-them-anyway)
- [explainx, TRACE Act 주장과 근거 대조 글](https://explainx.ai/blog/trace-act-gottheimer-moolenaar-open-weight-model-kyc-hugging-face-github-claimed-vs-verified-december-2026)
- [AI TLDR, Pirate Face 소개](https://ai-tldr.dev/releases/pirateface-model-torrents/)
- [OpenFace 공식 사이트](https://openface.co/)
- [OpenFace 삭제 요청 절차](https://openface.co/takedown.html)

## 7. 논쟁 지형

법안에 대한 반응은 헌법 문제와 실효성 문제로 갈린다. Hugging Face의 CEO가 Gottheimer 의원에게 면담을 요청했다는 보도가 있었고, Coin Center의 Peter Van Valkenburgh는 이 접근이 헌법적으로 의심스럽다고 평했다. 반대 쪽 주장을 모으면 대체로 다섯 가지다. 신분증 같은 신원 자료를 코드 호스팅 서비스가 쥐고 있으면 그 자체가 해킹의 표적이 된다. 토렌트와 IPFS, 해외 미러로 우회하기가 쉽다. CI와 CD 자동화가 등록 절차 때문에 깨진다. 미국에만 적용되면 허브가 해외로 옮겨 간다. 준수 비용은 대기업에 유리하다. The New Stack은 파라미터 기준이 일반 모델과 양자화 파생물까지 휩쓸 수 있으니 목적이 분명한 해킹 도구만 겨냥하라고 제안했다. 오픈 웨이트 모델이 OpenRouter 토큰 점유율의 31%에서 78%로 커졌다는 수치도 규제의 파급 범위를 가늠하는 근거로 인용된다.

![AI 규제가 닿는 지점](/assets/img/06_policy_layers.png)

같은 의원 조합이 이전에 낸 법안과 비교하면 TRACE의 위치가 선명해진다. Cloud Security Act(H.R. 9546)는 6월 30일 발의되어 법사위원회에 회부됐고, 클라우드 사업자가 적대국 연계 고객의 의심스러운 사용을 상무부에 자발적으로 신고할 수 있게 한다. 칩 수출통제의 빈틈을 겨냥한 별도 법안도 같은 의원들이 냈다. Microsoft의 Brad Smith는 12월 8일 글에서 최첨단 연산 자원에 대한 클라우드 접근에 KYC를 요구해야 한다고 주장했는데, Brad Smith의 글은 오픈 웨이트 모델을 따로 다루고 TRACE를 인용하지 않는다. 한편 12월 2일에는 Jacobs, Maloy, Beyer 의원이 108쪽짜리 SAFE AI Act 논의 초안을 공개했다. 아직 의안 번호가 없고 10의 26제곱 연산 기준의 프런티어 모델을 대상으로, 오픈 웨이트 공개 전 30일에서 60일의 통지 기간을 두고, 개선 계획이 받아들여지기 전까지 되돌릴 수 없는 가중치 공개를 제한한다.

세 법안을 나란히 놓으면 규제의 손이 칩에서 클라우드, 모델 개발, 가중치 배포로 내려오고 있다. 이 가운데 TRACE만 사용자 개인을 등록 대상으로 삼는다. 칩과 클라우드, 모델 개발 단계의 대상은 기업이지만, 가중치 배포 단계의 사용자에는 학생과 연구자와 취미 개발자까지 들어가기 때문이다.

참고 링크

- [Yahoo 뉴스, TRACE Act의 KYC 보도](https://www.yahoo.com/news/politics/articles/trace-act-put-kyc-open-140724835.html)
- [Android Headlines, 신원 확인 법안 보도](https://www.androidheadlines.com/2026/12/open-source-ai-models-real-name-id-checks-bill.html)
- [Crypto Briefing, TRACE Act 보도](https://cryptobriefing.com/trace-act-kyc-ai-model-downloads/)
- [The New Stack TRACE Act 분석](https://thenewstack.io/trace-act-chinese-open-weight/)
- [Coin Center, 소프트웨어 규제 글 (2026년 4월, TRACE 이전)](https://coincenter.org/software-is-speech-why-regulators-cannot-invent-the-missing-middlemen/)
- [govinfo, Cloud Security Act 본문 (H.R. 9546)](https://www.govinfo.gov/content/pkg/BILLS-119hr9546ih/html/BILLS-119hr9546ih.htm)
- [Gottheimer 의원실, 칩 수출통제 법안 보도자료](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-bill-to-close-loophole-in-advanced-ai-chip-export-controls)
- [Microsoft, AI safety can't wait](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)
- [Magica, SAFE AI Act 초안 보도](https://magica.com/news/safe-ai-act-draft-federal-supervision-frontier-developers)
- [Crypto Briefing, SAFE AI Act 지지 단체](https://cryptobriefing.com/advocacy-groups-back-safe-ai-act/)
- [SAFE AI Act 요약 브리핑 PDF](https://www.ai-governance-jobs.com/federal-ai/downloads/safe-ai-act-executive-briefing.pdf)

## 8. 시사점

학생으로서 가장 먼저 걸리는 것은 기록의 무게다. 이 법이 지금 모양대로 시행되면 한국에서 모델을 내려받는 학생도 미국 플랫폼에서 이름과 국가, 소속, 이메일과 전화번호가 기록되고, IP와 시각과 모델 식별자가 마지막 접속 후 2년 동안 남을 수 있다. 법안은 이 정보를 판매나 광고에 쓰지 못하게 막고 있지만, 영장이나 소환장이 있으면 법 집행기관에 건네진다. 연구 목적으로 공격 도구를 분석해야 하는 사람에게는 무엇을 내려받았는지가 그대로 이력이 된다는 뜻이다.

둘째, 이 법안이 사건을 근거로 삼는 방식에서 배울 점이 있다. 보도자료의 주장을 1차 자료와 하나씩 대조하면, ARTEX는 확인되지만 국가 배후의 범위는 보고서마다 신중하고, 구글의 자율 공격은 ARTEX도 중국도 아니며, 수도 시설 공격은 출처가 없고, Hugging Face 사고는 악의적 공격자의 소행이 아니었다. 위협이 실재한다는 것과 제안된 규제가 그 위협에 맞는다는 것은 따로 따져야 하는 문제다. 특히 ARTEX는 모델을 내려받아 쓰는 도구가 아니라 API를 호출하는 프레임워크라서, 다운로드 단계의 신원 확인은 공격이 실행되는 지점과 떨어져 있다.

셋째, 지속성은 양날의 검이다. ARTEX의 원 저장소가 삭제된 뒤에도 포크와 미러가 살아남은 성질과, OpenFace가 보존 가치를 주장하는 근거는 같은 뿌리다. 한쪽에서는 삭제할 수 없다는 점이 문제이고 다른 쪽에서는 그 점이 장점이다. OpenFace 스스로도 서명이 안전을 보장하지 않는다고 밝힌다. 복제가 많다는 사실은 파일이 무사하다는 증거가 아니고, 원본과 같다는 증거에 그친다. 따라서 무엇을 믿을지는 배포 경로가 아니라 받은 뒤의 검증에서 정해진다.

넷째, 방어 쪽의 필요를 기억해야 한다. Hugging Face가 상용 모델의 안전장치에 막혀 GLM-5.2로 포렌식을 마친 사례는, 공개 가중치 모델이 공격자만의 도구가 아니라는 것을 보여 준다. 침해 사고의 로그를 분석하는 일에는 거부하지 않는 모델이 필요하고, 그런 모델에 접근하는 데 신원 등록이 걸리면 방어자의 속도가 먼저 느려질 수 있다. 반대로 규제가 없을 때의 위험도 CrowdStrike와 FBI의 수치가 보여 준다. 두 사실이 함께 있다는 점이 이 문제를 어렵게 만든다.

마지막으로, 통제 지점이 이동하고 있다. 칩, 클라우드, 모델 개발, 가중치 배포로 규제가 내려올수록 대상은 기업에서 개인으로 옮겨 간다. 신뢰 경계가 사용자의 작업 범위까지 내려온다는 뜻이다. 법이 통과될지는 아직 알 수 없지만, 어떤 형태로든 모델 배포에 책임을 묻는 논의는 계속될 것으로 보이고, 그때 배포 경로에서 책임질 주체를 없애는 OpenFace류의 설계와 어떻게 충돌하는지가 주목할 만한 지점이라고 생각한다.

## 9. 참고 링크 몇 개 더

참고 링크

- [govinfo 법안 본문 HTML](https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/html/BILLS-119hr11301ih.htm)
- [MindPattern, 토렌트와 TRACE 분석](https://mindpattern.ai/s/2026-12-12-open-weight-torrents-predate-the-trace-act-and-the-bill-s-text-may-reach-them-anyway)
- [Yahoo 뉴스, TRACE Act의 KYC 보도](https://www.yahoo.com/news/politics/articles/trace-act-put-kyc-open-140724835.html)
- [Hacker News, OpenFace 토론](https://news.ycombinator.com/item?id=50850418)
