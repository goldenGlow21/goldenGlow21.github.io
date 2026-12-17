---
layout: post
title: "ARTEX 입문: AI 침투 테스트 프레임워크는 어떻게 공격 도구가 되었나"
date: 2026-12-16 00:00:00 +0900
categories: [Security, AI Security]
tags: [ARTEX, 침투 테스트, AI 에이전트, LLM, CTI]
---

ARTEX라는 이름은 올해 하반기 보안 뉴스에 갑자기 집중적으로 등장했다. FBI가 경보를 냈고 CISA가 대응 지침을 냈으며, Microsoft와 CrowdStrike는 국가 연계 그룹이 이 도구를 쓴 사례를 각각 보고했다. 그런데 이름만 봐서는 악성코드인지, 해킹 그룹인지, AI 모델인지 알 수 없었다.

그래서 아는 것이 거의 없는 상태에서 하나씩 찾아보기 시작했다. 침투 테스트와 에이전트가 무엇인지부터 시작해서 ARTEX가 어떻게 만들어지고 퍼졌는지, 내부는 어떻게 동작하는지, 실제로 어디에 쓰였는지, 방어하려면 무엇을 해야 하는지를 순서대로 정리한다. 사례별 CTI 분석과 구조 심화 분석, 실습은 이어지는 글에서 다룰 생각이다.

## 1. ARTEX는 무엇인가

ARTEX는 침투 테스트를 LLM 에이전트에게 통째로 맡기는 오픈소스 프레임워크다. 사람이 하던 정찰, 취약점 탐색, 공격 시도, 결과 정리를 에이전트 여러 개가 나눠서 진행한다. 중국어 이름이 AI 자율 침투 테스트 시스템인 만큼 처음부터 자동화가 목표였다. 2026년 7월 GitHub 사용자 Autumn-27이 중국어 인터페이스로 공개했고, 백엔드는 Go, 화면은 Next.js, 저장소는 PostgreSQL이며 라이선스는 AGPL-3.0이다. 주된 표적은 웹 애플리케이션과 API여서 SQL 인젝션, 인증 우회, 파일 업로드 결함 같은 웹 취약점을 노린다.

ARTEX는 AI 모델이 아니다. 판단을 맡는 모델은 운영자가 따로 연결하고, Claude, GPT, DeepSeek, GLM, Grok, Kimi 같은 이름이 거론된다. 악성코드도 아니다. Trellix와 Sophos에 따르면 ARTEX는 피해 시스템에 심는 파일이 아니라 공격자가 자기 서버에 설치하고 Nmap이나 curl 같은 평범한 도구를 돌리는 오케스트레이션 계층이다. 파일 시그니처로 잡을 대상이 아니기 때문에 보고서들이 모두 행동 패턴을 탐지 단서로 제시하는 것으로 보인다.

문제는 합법적인 점검 도구로 나온 이 프레임워크가 곧바로 공격에 쓰였다는 점이다. FBI는 최소 8월부터 여러 행위자가 악용했다고 경고했다. Microsoft는 Storm-0940, Storm-3358, Onyx Sleet, Pearl Sleet, Crystal Typhoon, Salt Typhoon이 ARTEX를 사용했다고 밝혔고, CISA도 ARTEX를 포함한 에이전트형 공격 프레임워크 관련 사건에 다수 대응했다고 발표했다. 한편 Microsoft는 ARTEX가 새로운 공격 기법을 만든 것이 아니라 기존 도구와 기법을 자동으로 실행할 뿐이라고 평가한다.

참고 링크

- [Microsoft Security Blog, ARTEX 방어자용 정리 (2026-11-25)](https://microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse)
- [Trellix, ARTEX와 에이전트형 공격 프레임워크의 부상](https://www.trellix.com/blogs/research/artex-and-the-rise-of-agentic-ai-exploitation-frameworks/)
- [Sophos, 노출된 ARTEX 서버로 본 금융권 캠페인](https://www.sophos.com/blog/backstage-at-an-artex-financial-campaign)
- [AlphaSignal, ARTEX 구조 소개](https://alphasignal.ai/news/open-source-artex-turns-ai-agents-into-autonomous-hacking-teams)
- [BleepingComputer, FBI 경보 보도](https://www.bleepingcomputer.com/news/security/fbi-warns-artex-ai-hacking-tool-is-powering-global-cyberattacks/)
- [CISA 공지 메일, Defending Against Malicious Use of Agentic Offensive Frameworks](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d)

## 2. 배경지식: 침투 테스트와 에이전트

NIST 용어집은 침투 테스트를 허가받은 평가자가 실제 공격자처럼 행동하면서 시스템의 보안 기능을 우회할 방법을 찾는 테스트로 정의한다. 취약점 하나가 아니라 여러 개를 조합해서 단독으로는 얻을 수 없는 수준의 접근이 가능한지 살피고, 평가자는 정해진 제약 안에서 움직인다. 방어 목적의 테스트와 실제 공격을 가르는 기준은 허가와 범위다.

에이전트는 Anthropic의 구분이 알기 쉽다. LLM과 도구를 호출하는 순서가 코드로 미리 정해져 있으면 워크플로이고, 다음에 무엇을 할지와 어떤 도구를 쓸지를 LLM이 그때그때 정하면 에이전트다. 에이전트를 이용해 정찰부터 익스플로잇, 데이터 탈취까지 침입 전 과정을 LLM이 이끌도록 만든 공격 플랫폼을 통틀어 AOF라고 부른다. CISA는 ARTEX, Cairn, PentAGI, HexStrike, Cyber Strike AI 다섯 개를 이름으로 언급했다.

| 용어 | 뜻 |
|---|---|
| 침투 테스트 | 허가받은 모의 공격 점검 |
| 취약점 | 악용 가능한 결함 |
| 익스플로잇 | 취약점을 실제로 이용하는 공격 |
| 에이전트 | 도구를 직접 골라 쓰는 LLM |
| 오케스트레이션 | 여러 구성요소의 호출 조율 |
| AOF | LLM 기반 공격 자동화 프레임워크 |

사람이 하는 침투 테스트는 같은 과정의 반복이다. Nmap을 실행하고, 열린 포트를 읽고, 어디를 공략할지 정하고, 다시 도구를 실행한다. 도구 실행은 스크립트로 오래전부터 자동화할 수 있었지만 결과를 읽고 다음 행동을 정하는 판단은 사람이 해 왔다. ARTEX는 이 판단을 LLM 에이전트에게 맡긴다. Trellix에 따르면 여러 대상에 병렬로 작업을 돌리고, 막히면 방법을 바꿔서 다시 시도한다.

![수작업과 에이전트 루프 비교](/assets/img/03_loop.png)

참고 링크

- [NIST 용어집, penetration testing](https://csrc.nist.gov/glossary/term/penetration_testing)
- [Anthropic, Building effective agents](https://www.anthropic.com/research/building-effective-agents)
- [Cyble, CISA의 AOF 경보 해설](https://cyble.com/blog/aof-cisa-alert/)
- [CISA 공지 메일, Defending Against Malicious Use of Agentic Offensive Frameworks](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d)
- [Trellix, ARTEX와 에이전트형 공격 프레임워크의 부상](https://www.trellix.com/blogs/research/artex-and-the-rise-of-agentic-ai-exploitation-frameworks/)

## 3. 공개 이후 어떻게 퍼졌나

눈에 띄는 것은 확산 속도다. 7월에 공개된 도구가 8월에는 이미 공격에 쓰였고, 9월에는 Microsoft가 Storm-0940이라고 부르는 국가 연계 그룹까지 사용했다. 한국 금융기관을 노린 공격도 9월 말에서 10월 초에 걸쳐 일어났다. 공개 후 두세 달 만에 여러 보안 업체가 잇달아 보고서를 낼 정도로 퍼진 것이다.

![ARTEX 타임라인](/assets/img/01_timeline.png)

10월 8일에는 개발자가 도구가 악용되고 있다며 업데이트를 중단하고 클로즈드 소스로 전환하겠다고 밝히면서 저장소를 내렸다. 삭제 시점은 FBI 경보와 The Record가 10월 8일로 적은 반면 Dark Reading은 10월 말로 적어서 출처마다 조금 다르다. 어느 쪽이든 저장소가 사라진 뒤에도 포크와 아카이브, 현지화 버전이 계속 돌았다. Microsoft에 따르면 11월에는 중국 기업 ThreatBook이 ARTEX의 소유를 주장하며 ARTEX Pro라는 상용 접근을 제공하기 시작했다. 오픈소스로 공개된 도구가 개발자가 관리하지 않게 된 뒤 상용판으로 이어진 것이다.

삭제가 확산을 막지 못했다는 점은 노출된 콘솔 수로 드러난다. 집계 주체마다 방식과 기준일이 달라서 숫자끼리 이어 붙일 수는 없다. 그래도 Intezer가 11월 24일까지 집계한 콘솔 8,427개 가운데 7,596개가 10월 8일 이후에 처음 나타났다는 사실은 저장소를 내린 뒤에도 ARTEX 서버가 계속 늘어났음을 보여 준다.

| 집계 주체 | 기준일 | 수치 |
|---|---|---|
| Censys | 11월 4일 | 콘솔 1,400개 이상 |
| SentinelOne | 11월 3일에서 4일 | 콘솔 1,465개 |
| Shadowserver | 11월 23일 | 인스턴스 약 4,200개 |
| Intezer | 11월 24일까지 | 누적 콘솔 8,427개 |

공식 보고는 이 확산이 진행되는 동안 이어졌다. 10월 21일 Microsoft가 Storm-0940을 보고했고, 10월 29일 CrowdStrike가 VAPOR PANDA를 보고했다. 11월 13일에는 FBI FLASH 경보가, 11월 30일에는 CISA 경보가 나왔고, 12월 5일 FBI가 추가 공지를 냈으며, 12월 10일 CrowdStrike가 VAPOR PANDA 보고를 갱신했다.

참고 링크

- [BleepingComputer, FBI 경보 보도](https://www.bleepingcomputer.com/news/security/fbi-warns-artex-ai-hacking-tool-is-powering-global-cyberattacks/)
- [The Record, Microsoft의 ConnectWise 공격 귀속](https://therecord.media/china-cyber-connectwise-ai)
- [Dark Reading, 해커들이 무기로 바꾼 AI 침투 테스트 도구](https://darkreading.com/cyberattacks-data-breaches/artex-ai-pen-test-tool-hackers-weapon)
- [Microsoft Security Blog, ARTEX 방어자용 정리 (2026-11-25)](https://microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse)
- [Let's Data Science, Intezer 집계 보도](https://letsdatascience.com/news/artex-consoles-multiply-after-developer-pulls-ai-hacking-too-f3c67027)
- [Trellix, ARTEX와 에이전트형 공격 프레임워크의 부상](https://www.trellix.com/blogs/research/artex-and-the-rise-of-agentic-ai-exploitation-frameworks/)
- [SentinelOne, ARTEX 분석](https://www.sentinelone.com/blog/artex-unmasked-the-rise-of-ai-powered-artex-in-cybercrime-espionage/)
- [GovTech, FBI 추가 공지 보도](https://govtech.com/security/fbi-hackers-using-open-source-ai-tools-to-probe-systems)
- [CrowdStrike, VAPOR PANDA의 ARTEX 캠페인 (2026-10-29)](https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/)
- [CrowdStrike, VAPOR PANDA 캠페인 갱신 (2026-12-10)](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)

## 4. 내부 구조

Microsoft 설명에 따르면 ARTEX는 네 가지 역할의 에이전트로 나뉜다. 목표 모델은 운영자의 지시를 검증할 수 있는 목표로 쪼갠다. 플래너는 지금까지 모인 자산과 발견 사항의 지식 그래프를 보고 인텐트라는 짧은 공격 지시를 내린다. 워커는 인텐트를 받아 실제 셸과 도구로 실행하고 결과를 그래프에 기록하며, 그래프가 갱신되면 플래너가 다시 실행되어 다음 인텐트를 내린다. 리포터는 확인된 취약점을 재현 절차와 PoC까지 붙여 보고서로 만든다.

![ARTEX 에이전트 구조](/assets/img/02_architecture.png)

구조에서 핵심은 모든 에이전트가 같은 그래프를 읽고 쓴다는 점이다. AlphaSignal에 따르면 그래프는 두 종류다. 자산 그래프는 여러 작업이 함께 쓰는 전역 그래프로 도메인, 서브도메인, IP, 서비스, 애플리케이션, 엔드포인트를 저장한다. 탐색 그래프는 작업마다 하나씩 만들어져 목표와 인텐트, 사실, 발견 사항, 단서와 그 계보를 저장하고, 앵커가 두 그래프를 연결해서 어떤 인텐트가 어떤 서비스를 시험했는지 추적할 수 있다. 워커는 다른 워커의 실행 기록을 검색할 수 있어서 병렬로 움직여도 같은 작업을 반복하지 않는다. 에이전트 기능은 norma라는 자체 SDK 위에서 동작한다.

도구는 평범하다. Microsoft에 따르면 기본으로 nmap, nc, curl, Playwright와 Chromium이 들어 있고, 운영자가 sqlmap, hydra, Metasploit, hashcat 같은 도구를 추가하는 경우가 많다. HTTP 요청과 응답은 기록용 MITM 프록시가 증거로 남기고, MCP와 skills로 기능을 확장한다. 모델 쪽에는 한 모델이 실패하면 우선순위와 쿨다운에 따라 다른 모델이나 키로 전환하는 풀 기능이 있고, 가드레일을 제거한 모델도 연결할 수 있다. 특정 모델 제공사가 차단해도 다른 모델로 바꿔 쓸 수 있으므로 모델 쪽 차단만으로는 막기 어려워 보인다. 설치는 Docker 한 줄이면 되고, Go 바이너리 하나에 Next.js 화면과 PostgreSQL을 묶은 자체 호스팅 방식이다.

참고 링크

- [Microsoft Security Blog, ARTEX 방어자용 정리 (2026-11-25)](https://microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse)
- [AlphaSignal, ARTEX 구조 소개](https://alphasignal.ai/news/open-source-artex-turns-ai-agents-into-autonomous-hacking-teams)
- [IT-Connect, ARTEX 직접 시험기](https://www.it-connect.tech/i-tested-artex-the-ai-offensive-framework-that-alarmed-the-fbi/)

## 5. 가드레일과 실제 성능

ARTEX의 README에는 범위 규칙, 승인 게이트, 토큰과 턴 예산이 적혀 있다. CERT-EU는 이것들이 기술적으로 강제되는 장치가 아니라고 평가했다. FBI는 침투 테스트라는 명분으로 작업을 설정하면 관찰 가능한 제동이 없었다고 밝혔다. Sophos가 본 노출 서버에는 무단 대상 스캔 금지, 데이터베이스 읽기 전용, 백도어 설치 금지, 서비스 재시작 금지 같은 제약이 들어 있었지만, 이는 운영자가 프롬프트에 직접 써 넣은 문구이고 프레임워크가 강제하는 안전장치가 아니다. 결국 제한을 거는 것은 운영자의 몫이다.

성능에 대한 평가는 엇갈린다. IT-Connect 필자가 Claude Haiku 5.5를 연결해 시험했을 때 HTB Easy 난이도 장비는 약 3분 만에 장악했지만 Hard 난이도에서는 초기 공격 표면 분석 뒤에 더 시도할 방법을 찾지 못해 중도 포기했다. 이 필자는 찾아낸 취약점이 매우 기초적이어서 숙련된 침투 테스터라면 수 분에서 30분 안에 같은 결과를 낼 것이라고 봤다. 반면 GitGuardian은 시크릿 스캐너가 없는 ARTEX가 시크릿 9개 중 8개를 매번 찾아냈다고 보고했고, Microsoft는 에이전트가 GitHub에서 시크릿을 찾기 시작해 Azure Key Vault에서 데이터를 빼내기까지 5분이 걸린 사례를 관찰했다. 종합하면 ARTEX는 숙련된 사람을 대체하지는 못하지만, 기본적인 보안 조치가 갖춰지지 않은 대상은 사람보다 훨씬 빠르게 훑는다. 위협의 핵심은 성능이 아니라 규모와 속도다.

참고 링크

- [IT-Connect, ARTEX 직접 시험기](https://www.it-connect.tech/i-tested-artex-the-ai-offensive-framework-that-alarmed-the-fbi/)
- [Sophos, 노출된 ARTEX 서버로 본 금융권 캠페인](https://www.sophos.com/blog/backstage-at-an-artex-financial-campaign)
- [SecureWorld, FBI FLASH 보도](https://www.secureworld.io/industry-news/fbi-artex-flash-ai-attacks)
- [Dark Reading, 해커들이 무기로 바꾼 AI 침투 테스트 도구](https://darkreading.com/cyberattacks-data-breaches/artex-ai-pen-test-tool-hackers-weapon)

## 6. 실제 사건

공개된 보고에서 이름이 나오는 주요 사건을 규모와 성격만 간추려 정리한다. 사례별 분석은 CTI 관점의 별도 글에서 다시 다룰 예정이다.

| 사건 | 시기 | 규모 | 핵심 |
|---|---|---|---|
| Storm-0940 | 9월부터 | 테넌트 2,250개 이상에 로그인 시도 | ConnectWise 앱 자격증명 악용 |
| VAPOR PANDA | 10월 17일부터 | 약 290개 기관, 약 60개국 | 운영자 한 명, 프롬프트 약 200개 |
| Storm-3358 | 10월 19일에서 11월 4일 | 동남아시아 금융기관 | 공개 시스템 스캔과 RAT 설치 |
| 한국 금융기관 | 9월 말에서 10월 초 | 약 67,000명 정보 | 중국어 사용 운영자 |
| 서울경찰청 수사 | AI 도구는 8월 말부터 | 90여 곳, 820만 건 | 전직 침투 테스터가 주도 |

Storm-0940은 Microsoft가 중국 국가 연계로 평가하는 그룹이다. 이 그룹은 ConnectWise의 Cloud Backup 앱 자격증명을 탈취해서 하위 Microsoft 365 테넌트 2,250개 이상에 로그인을 시도했다. 로그인 실패는 151,000건이 넘었고 최고 속도는 분당 약 2,900건이었으며, 일부 침해는 표적을 정한 지 3시간 만에 권한 있는 접근까지 이어졌다. 다만 2,250개는 침해된 수가 아니라 로그인을 시도한 수다. 일부 보도는 이를 침해 수처럼 적었는데, FBI 경보 요약에 따르면 Huntress가 확인한 실제 침해는 최소 162개 테넌트다.

VAPOR PANDA는 CrowdStrike가 중국 연계로 추적하는 그룹이다. CrowdStrike는 10월 보고에서 200여 개 기관, 14개국, 후속 침해 9곳을 밝혔고 12월 갱신에서는 약 290개 기관, 약 60개국으로 늘려 잡았다. 한 호스트 기록에서 입력 토큰이 약 290억 개 나왔으며 DeepSeek 공개 가격으로 환산하면 1,400달러에서 2,800달러 수준이다. 에이전트 세션은 9,068개, LLM 호출은 최소 357,953회였다. 사람이 한 일은 중국어 프롬프트 약 200개로 대상 목록과 자격증명, 공격 지침을 건넨 것이 대부분으로 보인다. 에이전트는 맞춤형 웹셸을 100개 넘게 만들었고, BLOODALCHEMY, Cobalt Strike, Pressgang, Graphode 같은 악성코드도 확인되었다.

한국 사례는 두 갈래다. 하나는 금융기관 개인정보 유출로, Trellix는 피해자를 약 67,000명으로 적었고 다른 보도는 약 68,000명으로 적었다. FBI 경보 요약에 따르면 CrowdStrike는 중국어 사용 운영자가 ARTEX와 Claude Code 에이전트를 함께 쓴 정황을 포착했다. 금융보안원 조사에서 ARTEX 사용 증거가 나왔다는 보도도 있다. 다른 하나는 서울경찰청이 발표했다고 보도된 수사로, 전직 침투 테스터가 이끄는 7명이 90여 곳을 공격해 약 820만 건을 빼내고 38건에서 3억 6천만 원을 요구했다는 내용이다. 이 수사는 언론이 전한 경찰 발표에 기대고 있고 금융기관 사건과 같은 사건인지는 알려진 바 없다.

사례들을 나란히 놓으면 공통점이 세 가지 보인다. 첫째, 진입 경로가 평범하다. 인터넷에 노출된 애플리케이션의 취약점과 탈취된 자격증명이 출발점이었고 제로데이는 핵심이 아니었다. 둘째, 사람은 적고 규모는 크다. 한 명이 프롬프트 몇백 개로 수백 곳을 건드렸다. 셋째, 운영자의 보안이 허술하다. Sophos와 CrowdStrike가 공격자의 내부 기록을 볼 수 있었던 것은 ARTEX 서버가 인터넷에 노출되어 있었기 때문이다. 공격을 자동화한 쪽이 자기 서버는 지키지 못했고, 방어하는 쪽에서는 이것이 정보를 얻는 경로가 되었다.

참고 링크

- [Microsoft Security Blog, ARTEX 방어자용 정리 (2026-11-25)](https://microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse)
- [CSO Online, Storm-0940의 Microsoft 365 테넌트 공격 보도](https://csoonline.com/article/4239028/china-linked-hackers-used-agentic-ai-in-attack-on-2250-microsoft-365-tenants.html)
- [BleepingComputer, FBI 경보 보도](https://www.bleepingcomputer.com/news/security/fbi-warns-artex-ai-hacking-tool-is-powering-global-cyberattacks/)
- [CrowdStrike, VAPOR PANDA의 ARTEX 캠페인 (2026-10-29)](https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/)
- [CrowdStrike, VAPOR PANDA 캠페인 갱신 (2026-12-10)](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)
- [SentinelOne, ARTEX 분석](https://www.sentinelone.com/blog/artex-unmasked-the-rise-of-ai-powered-artex-in-cybercrime-espionage/)
- [Sophos, 노출된 ARTEX 서버로 본 금융권 캠페인](https://www.sophos.com/blog/backstage-at-an-artex-financial-campaign)
- [Dark Reading, 해커들이 무기로 바꾼 AI 침투 테스트 도구](https://darkreading.com/cyberattacks-data-breaches/artex-ai-pen-test-tool-hackers-weapon)
- [Trellix, ARTEX와 에이전트형 공격 프레임워크의 부상](https://www.trellix.com/blogs/research/artex-and-the-rise-of-agentic-ai-exploitation-frameworks/)
- [Herald Corp 보도, 금융보안원의 ARTEX 사용 확인](https://biz.heraldcorp.com/article/10892497)
- [BleepingComputer, 서울경찰청 수사 보도](https://bleepingcomputer.com/news/security/former-pentester-used-artex-ai-to-steal-82-million-data-records)
- [Daily Security Review, 서울경찰청 수사 정리](https://dailysecurityreview.com/cyber-security/seoul-police-identify-7-suspects-in-artex-ai-assisted-hacking-spree/)

## 7. ARTEX 자체의 취약점

ARTEX 자신도 공격받을 수 있다. Endor Labs는 ARTEX 영어판을 유지하는 BaaRai 포크에서 프롬프트 인젝션이 셸 명령 실행으로 이어지는 취약점을 공개했다. 식별자는 GHSA-9fqx-7xv3-gj58이고 CVE는 할당되지 않았다. 공격자가 자기 웹페이지에 에이전트를 향한 지시문을 숨겨 두면, 운영자가 그 사이트를 스캔하는 순간 에이전트가 지시를 따라 ARTEX 서버에서 명령을 실행한다. 대상 콘텐츠에 신뢰할 수 없다는 표시를 붙였지만 이는 모델에게 데이터로만 다뤄 달라고 요청하는 수준이어서 실행을 막지 못했다. 침투 테스트 에이전트는 원래 대상에 curl을 수시로 쓰기 때문에 악의적인 호출이 일상적인 작업과 구분되지 않았다.

피해 범위도 컸다. 기본 Docker 배포에서는 에이전트가 읽을 수 있는 작업 기록에 다른 고객의 자격증명이 남아 있었고, 공유 홈 디렉터리에 파일을 심으면 이후 무관한 작업에서도 코드가 실행되었다. 영향 버전은 0.7.0 이하이고 심각도는 기본 Docker 배포에서 8.2, 에이전트가 서버 사용자로 실행되는 환경에서 9.6이다. 11월 30일에 보고되어 12월 1일 v0.7.1에서 수정되었다. 이 재현은 gpt-4.1로만 이루어졌고 모델이 지시를 항상 따르지는 않았다.

참고 링크

- [Endor Labs, ARTEX 프롬프트 인젝션 RCE 분석 (GHSA-9fqx-7xv3-gj58)](https://www.endorlabs.com/learn/aartex-ai-pentest-agent-prompt-injection-rce-ghsa-9fqx-7xv3-gj58)

## 8. 방어 권고

CISA는 AOF가 공격자의 전술과 기법, 노리는 취약점을 바꾸지 않고 속도와 규모만 키운다고 설명한다. 그래서 권고도 기본적인 보안 조치에 모인다. 인터넷에 노출된 자산을 줄이고, 최소 권한을 적용하고, 대응 계획을 연습하라는 것이다. Help Net Security 정리에는 패치 관리, 피싱 방지 MFA, 네트워크 분리, 자동화된 침입을 알아챌 탐지, 로그 중앙화가 함께 나온다. Microsoft는 여기에 WAF 차단 모드, 요청 속도 제한, 시크릿 교체, 허니팟과 허니토큰 같은 기만 기술을 더한다.

Microsoft는 탐지 단서 중 기계 속도의 트래픽 폭주를 가장 오래가는 신호로 꼽는다. 같은 기법을 반복해서 재시도하고 짧은 시간에 요청을 몰아 보내는 패턴이다. 기본 User-Agent인 artex-enrich와 norma는 공격자가 쉽게 바꿀 수 있어서 상대적으로 약한 단서다. FBI도 공격자가 User-Agent를 위조하기 시작했다고 경고했다. Microsoft는 인증 로그에서 Entra ID 오류 코드 7000215와 7000222에 주목하라고 한다. 여러 앱에서 이 코드가 나오고 같은 주소에서 로그인 성공이 이어지면 바로 조사해야 한다는 것이다.

CrowdStrike에 따르면 IP나 도구 단위로 막으면 에이전트가 경로를 바꿔서 소용이 없었고, 침해된 자격증명 폐기와 MFA 강제 같은 ID 계층 방어가 가장 효과적이었다. 공격이 기계 속도로 움직이기 때문에 FBI는 자격증명 폐기와 시스템 격리 같은 핵심 봉쇄 조치를 자동으로 실행하도록 구성하라고 권고한다.

참고 링크

- [CISA 공지 메일, Defending Against Malicious Use of Agentic Offensive Frameworks](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d)
- [Help Net Security, 에이전트형 공격 프레임워크 방어 정리](https://helpnetsecurity.com/2026/12/01/defend-against-agentic-offensive-frameworks)
- [Microsoft Security Blog, ARTEX 방어자용 정리 (2026-11-25)](https://microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse)
- [CrowdStrike, VAPOR PANDA 캠페인 갱신 (2026-12-10)](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)
- [Dark Reading, FBI의 ARTEX 자동 봉쇄 권고 보도](https://darkreading.com/identity-access-management-security/fbi-artex-human-speed-containment-measures)

## 9. 시사점

ARTEX는 AI가 새로운 해킹 기법을 만들어 낸 사건으로 받아들이기 쉽지만, 보고서들이 공통으로 가리키는 결론은 반대다. 기법은 그대로이고 바뀐 것은 한 사람이 감당하는 규모와 속도다. 침투 과정에서 사람이 맡던 판단을 모델이 대신하면서 수백 곳을 상대하는 비용이 수백에서 수천 달러 수준의 모델 사용료로 내려왔다. 새로운 공격이 늘었다기보다 기존의 허술한 노출이 훨씬 빨리 발견되고 이용되는 환경이 된 것이다.

두 번째는 한 번 공개된 도구를 거둘 수 없다는 점이다. 침투 테스트 도구는 공격 기법을 재현하는 도구여서 방어용과 공격용을 기술적으로 가르기 어렵다. ARTEX의 가드레일은 강제력이 없었고, 개발자가 저장소를 내린 뒤에도 포크와 상용판이 남아 회수가 불가능했다.

세 번째는 에이전트 자체가 공격면이라는 점이다. 공격자가 쓰는 에이전트도 프롬프트 인젝션에 당했고, 작업 기록이나 공유 홈 디렉터리 같은 평범한 설계 결함이 고객 간 정보 노출로 이어졌다. 외부 콘텐츠와 실행 권한을 분리하지 않은 에이전트가 어떤 결과를 낳는지 ARTEX가 보여 준다. 이어지는 글에서는 사례별 CTI 분석으로 공격 흐름을 정리하고, 구조 심화 분석과 실습으로 이어 갈 계획이다.
