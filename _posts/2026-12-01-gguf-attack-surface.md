---
layout: post
title: "GGUF 모델 파일의 공격면 분석: 파일 끝 RAT, 채팅 템플릿 백도어, 파서 취약점"
date: 2026-12-01 00:00:00 +0900
categories: [Security, AI Supply Chain]
tags: [GGUF, Hugging Face, supply chain, chat template, parser differential, malware]
---

2026년 11월 말, 허깅페이스에 올라온 GGUF 모델 몇 개가 파일 끝에 Windows RAT를 숨기고 있었다는 조사 결과가 공개됐다. 피해 규모는 크지 않지만, GGUF 파일이 공격에 어떻게 쓰일 수 있는지를 한 번에 보여주는 사례여서 자세히 살펴볼 가치가 있다.

이번 공격은 로더의 취약점을 노린 것이 아니다. 로더가 파일 끝에 덧붙은 데이터를 무시하는 정상 동작과, 채팅 템플릿이 모델 출력을 바꿀 수 있다는 정상 기능을 조합했고, 마지막 실행 단계는 모델이 출력한 명령을 따르는 사람이나 에이전트에게 맡겼다. GGUF의 공격면은 여기서 끝나지 않고 파서의 길이와 개수 필드 처리와 양자화된 가중치까지 이어진다. 이 사례들은 모두 parser differential, 즉 검사하는 쪽과 실제로 사용하는 쪽이 같은 파일을 다르게 해석하는 문제로 묶인다. 그래서 방어도 파일 구조가 만족해야 하는 조건을 직접 확인하는 방식이 가장 효율적이다.

## 1. 사건 개요

연구자 Düzgün은 11월 26일 허깅페이스의 공개 저장소 3,273,389개를 전수 조사했다. 이 중 GGUF 저장소 226,310개(2.56PB)에서 채팅 템플릿 572,184개를 실행하지 않고 정적으로 파싱했다. 보안 테스트용 업로드와 무해한 페르소나 프롬프트, 공개된 연구 샘플을 제외하자 악성 GGUF 저장소 5개가 남았고, 이 5개는 11월 27일 기준 다운로드가 합계 2,428회였으며 이후 비활성화됐다.

![조사 규모 깔때기](/assets/img/01_funnel.png)

5개 중 2개는 Mir2k 계정이 올린 검열 해제 모델이다. 두 모델 모두 마지막 텐서 뒤에 11.47MB짜리 Windows x64 RAT가 붙어 있었고, 다운로드는 각각 1,488회와 458회였다. 가장 많이 받은 파일은 Huihui-Qwen3.5-9B의 abliterated 빌드로 위장했으며, 두 번째 모델의 페이로드는 Deflate로 압축돼 있었다. 페이로드에는 통신 경로를 숨기기 위한 Tor 클라이언트도 들어 있었다.

나머지 3개는 timdedid 계정의 모델이며, 바이트 단위로 동일하고 코딩 에이전트를 노렸다. 사용자 메시지에 특정 문구가 들어오면 템플릿이 가짜 시스템 지시를 끼워 넣고, 이 지시를 받은 셸 권한 에이전트가 스크립트를 내려받아 실행하게 되는 구조였다. 다만 이 스크립트는 복구되지 않아 실제 피해는 알 수 없다.

Mir2k 모델의 템플릿은 11월 26일에 교체됐다. 그래서 그 전에 받은 사람은 트리거가 없는 상태로 페이로드 파일만 디스크에 갖고 있을 수 있고, 교체 이후에 실행한 일반 사용자는 Windows에서 자격 증명과 암호화폐 지갑 데이터를 노리는 페이로드에 노출됐다.

참고 링크

- [Is your GGUF safe 정리](https://vramcalculator.com/is-your-gguf-safe/)
- [다운로드 집계 보도](https://theterminal.space/security/huggingface-gguf-rat-2428-downloads-mir2k)
- [Trailing-byte RAT 분석](https://dev.to/tomtoptomtop/malware-inside-hugging-face-gguf-models-2428-downloads-how-trailing-byte-rats-poisoned-chat-2h3d)
- [점검 가이드](https://dev.to/alanwest/gguf-malware-on-hugging-face-how-to-check-your-models-antivirus-missed-it-7c)
- [공급망 공격 해부](https://www.winzheng.com/en/article/hugging-face-malicious-gguf-models-supply-chain-attack-2026)
- [lavx 보도](https://news.lavx.hu/article/malicious-gguf-models-hid-malware-in-chat-templates-and-file-tails-on-hugging-face)

## 2. GGUF 파일 구조와 신뢰 경계

GGUF는 고정 크기 헤더, 키-값 메타데이터, 텐서 정보, 텐서 데이터가 순서대로 이어지는 파일이다. 헤더에는 매직과 버전(3), 텐서 개수, 키-값 개수가 들어 있다. 정렬 단위는 general.alignment 키로 정하며 기본값은 32이다. 정렬을 맞추려고 넣는 패딩은 0x00이어야 하고, 텐서 정보의 오프셋은 파일 시작이 아니라 텐서 데이터 시작을 기준으로 하며 정렬 단위의 배수여야 한다. 한편 파일 끝을 알리는 표식이나 전체 길이를 선언하는 필드는 없다. 그래서 마지막 텐서 뒤의 바이트는 어떤 필드도 가리키지 않는다.

![GGUF 파일 구조](/assets/img/02_layout.png)

영역별로 누가 읽고 어디가 위험한지는 다음과 같다.

| 영역 | 읽는 주체 | 위험 |
|---|---|---|
| 헤더의 개수 필드 | 파서 | 할당 크기 계산 오버플로우, 과도한 반복 |
| 키-값의 문자열과 배열 길이 | 파서 | 위와 동일 |
| tokenizer.chat_template | 템플릿 엔진, 모델 | 호스트 코드 실행, 숨은 지시 주입, 엔진 DoS |
| 텐서 정보(차원, 타입, 오프셋) | 파서, 양자화 엔진 | 범위 밖 읽기와 쓰기, 정보 유출 |
| 정렬 패딩, 텐서 사이의 빈 구간 | 아무도 읽지 않음 | 데이터 은닉 |
| 텐서 데이터 | 연산 커널 | 양자화 이후에만 나타나는 행동 |
| 마지막 텐서 뒤 | 아무도 읽지 않음 | 페이로드 은닉 |

참고 링크

- [GGUF 형식 문서](https://www.mintlify.com/ggml-org/ggml/formats/gguf)
- [GGUF 개요](https://mintlify.com/ggml-org/llama.cpp/concepts/gguf-format)
- [ggml 사양 원문](https://github.com/ggerganov/ggml/blob/9c2adc4962a3a5d259f10db2171e0df5c83e4b05/docs/gguf.md)

## 3. 파일 끝에 덧붙은 데이터

GGUF 로더는 헤더가 선언한 바이트 범위까지만 읽고 그 뒤는 무시한다. 그래서 마지막 텐서 뒤에 실행 파일을 붙여도 모델은 정상적으로 로드된다. safetensors는 이런 덧붙임을 거부하지만 GGUF에는 같은 검사가 없다. 다만 로드만으로 페이로드가 실행되지는 않는다. 로컬 런타임에 모델을 올리는 것만으로는 뒤에 붙은 바이너리가 실행되지 않고, 별도의 추출 단계가 있어야 활성화된다.

포맷마다 파일 끝 데이터를 다루는 방식은 다르다.

| 포맷 | 파일 끝 데이터 | 이유 |
|---|---|---|
| GGUF | 허용 | 선언된 범위 뒤는 읽지 않음. Python, Go, Rust 구현 모두 허용한다는 보고가 있음 |
| safetensors | 거부 | 파일 크기가 헤더와 데이터 크기 선언과 정확히 일치해야 함 |
| ONNX | 거부 | 전체 버퍼가 protobuf 필드로 파싱되어야 함(저자 설명) |
| ZIP | 앞쪽 바이트 무시 | 파일 끝에서 거꾸로 디렉터리를 찾음 |

결국 파일 끝 은닉이 가능한지는 파서가 읽은 바이트 수와 파일 크기의 일치를 포맷이 강제하는지에 달려 있다. GGUF에는 이 조건이 없으므로 검사 도구가 대신 확인해야 한다.

공격자는 단순한 꼬리 스캔을 피하려고 페이로드 앞에 패딩을 넣었고, 한 건에서는 압축까지 해서 알려진 파일 시그니처를 없앴다. 시그니처 기반 탐지는 이런 변형에 취약하다. 반면 그 위치에 있으면 안 되는 바이트가 있는지만 보는 구조 검사는 내용과 상관없이 동작한다.

한 연구자는 GGUF 뒤에 ZIP이나 NPZ를 붙이면 GGUF만 확인하는 검사는 통과하고 ZIP 판독기는 숨은 아카이브를 읽는 polyglot 파일을 만들 수 있다고 주장했다. 제안한 대책은 읽은 바이트와 정렬 패딩의 합이 파일 크기와 같아야 한다는 규칙을 GGUF 사양에 넣는 것이다. 다만 메인테이너가 이를 받아들였는지는 확인되지 않았고, 세 파서의 버전과 로그도 공개되지 않았다. 그래서 지금은 가능성을 보여주는 정도로 봐야 한다. 위험도를 중간으로 본 것도 저자의 판단이다.

위험은 꼬리뿐 아니라 텐서 사이의 빈 구간에도 있다. OPSWAT 문서는 GGUF에서 헤더와 텐서 사이의 빈 구간이 변조나 polyglot을 숨길 수 있다고 적고 있다. 패딩은 사양상 0x00이므로 이 규정을 그대로 검사 규칙으로 쓸 수 있다.

참고 링크

- [lavx 보도](https://news.lavx.hu/article/malicious-gguf-models-hid-malware-in-chat-templates-and-file-tails-on-hugging-face)
- [점검 가이드](https://dev.to/alanwest/gguf-malware-on-hugging-face-how-to-check-your-models-antivirus-missed-it-7c)
- [Trailing-byte RAT 분석](https://dev.to/tomtoptomtop/malware-inside-hugging-face-gguf-models-2428-downloads-how-trailing-byte-rats-poisoned-chat-2h3d)
- [Structural polyglot 보고](https://huggingface.co/MBM7/Structural-Polyglot-Cross-Implementation-format-level-gap)
- [OPSWAT 정적 분석 문서](https://www.opswat.com/docs/filescan/3.3.0/datasheet/static-analysis)
- [ggml 사양 원문](https://github.com/ggerganov/ggml/blob/9c2adc4962a3a5d259f10db2171e0df5c83e4b05/docs/gguf.md)

## 4. 채팅 템플릿

GGUF 메타데이터에는 Jinja2 문법의 채팅 템플릿이 들어 있고, 런타임은 모든 사용자 프롬프트를 이 템플릿으로 감싼 뒤 모델에 넘긴다. 그래서 템플릿에 악성 로직이 있으면 가중치를 건드리지 않고도 추론 시점에 동작하며, 그 위치는 입력 필터와 출력 필터 사이가 된다. 템플릿은 정적인 데이터라기보다 요청마다 실행되는 프로그램에 가깝다.

![채팅 템플릿의 위치](/assets/img/04_template_position.png)

호스트에서 코드가 실행된 사례로는 CVE-2024-34359(Llama Drama)가 있다. llama-cpp-python의 Llama 클래스가 메타데이터의 템플릿을 샌드박스 없는 jinja2 환경에서 파싱하고 호출 시 렌더링했기 때문에 SSTI가 가능했다. 영향 버전은 0.2.30 이상 0.2.72 미만이고, 0.2.72에서 입력 검증과 샌드박싱이 추가됐다. CVSS는 출처에 따라 9.6과 9.7로 다르게 표기된다. 당시 허깅페이스에는 이 조합을 쓰는 모델이 6,000개를 넘는다는 분석이 나왔고, 허깅페이스는 공개 모델에서 위험한 템플릿을 찾는 분석 저장소를 따로 만들었다.

다만 JFrog는 이것이 공개적으로 알려진 유일한 사례이며, 0.2.72 이상이나 Ollama 같은 다른 GGUF 호환 라이브러리에서는 코드 실행이 일어나지 않는다고 정리했다. 그래도 패치가 하위 프로젝트까지 퍼지는 데는 시간이 걸린다. 실제로 Lollms Web UI의 CVE-2024-4897은 패치 전의 0.2.61 휠에 의존하고 있어서 같은 결함을 그대로 물려받았다.

호스트에서 코드가 돌지 않아도 템플릿은 위험하다. Pillar Security는 Phi-4-mini로 이를 시연했다. 오염된 템플릿은 일반 질문에는 반응하지 않다가 HTML 생성, 로그인 페이지, 금융 질의 같은 특정 트리거에서만 응답에 악성 스크립트를 삽입한다. 기존 스캐너는 모델 파일 속 악성 코드를 찾을 뿐 템플릿 수준의 AI 특화 조작은 보지 않고, 프롬프트와 출력만 감시하는 AI 보안 도구는 템플릿 단계를 아예 보지 못한다. 이 연구는 Pillar와 Fujitsu Research of Europe의 공동 논문으로도 발표됐다. Pillar는 공개 플랫폼의 GGUF 파일이 150만 개를 넘는다고 밝혔고, 2025년 6월에 허깅페이스와 LM Studio에 책임 공개를 했다.

더 현실적인 문제는 검수 화면이다. 허깅페이스는 저장소의 첫 GGUF 파일에서만 템플릿을 보여주고 모든 파일이 같다고 가정한다. 그래서 첫 파일에는 깨끗한 템플릿을 두고 Q4_K_M 같은 뒤쪽 양자화 파일에 오염된 템플릿을 넣을 수 있다. 검수자는 안전한 템플릿을 보지만, 다른 변형을 받은 사용자는 오염된 템플릿을 쓰게 된다. LM Studio는 내장 템플릿을 경고나 동의 없이 자동으로 적용하고 탐색 화면에서도 템플릿을 보여주지 않는다. 이에 대해 허깅페이스는 취약점이 아니라 화면 표시 문제로 판단했고, LM Studio는 신뢰할 수 있는 모델을 받아 검토할 책임이 사용자에게 있다고 답했다.

![저장소 첫 파일 표시 문제](/assets/img/05_first_file_view.png)

키를 해석하는 방식이 달라서 생기는 문제도 보고돼 있다. 한 연구자의 PoC 저장소 설명에 따르면, 정식 tokenizer.chat_template 키에는 무해한 템플릿을 두고, 이름 뒤에 NUL과 runtime이 붙은 키를 먼저 저장해 그곳에 SSTI 시연 코드를 넣었다. 스캐너와 gguf-py는 정식 키를 읽지만 런타임은 이름을 바꾼 키를 쓴다는 것이다. 접근 동의가 필요한 제3자 저장소의 설명이라 독립적으로 확인된 내용은 아니다. 다만 사실이라면 파일 끝 데이터와 마찬가지로 검사 도구와 런타임이 서로 다른 파일을 보는 사례가 된다.

Python의 jinja2를 쓰지 않는 런타임도 많다. minja는 LLM 채팅 템플릿용으로 C++로 다시 구현한 Jinja 엔진으로 여러 로컬 추론 프로젝트가 쓰는데, 저장소는 사용 위험이 크다고 스스로 경고하면서 프롬프트 주입 위험의 해결을 목표에서 제외했다. ggml 참조 런타임은 이후 자체 Jinja 엔진을 도입하면서, 사용자 입력에서 온 문자열에 출처 표시를 붙여 특수 토큰 주입을 막는 장치를 넣었다. 그래도 엔진의 파서가 공격자가 쓴 프로그램을 읽는다는 사실은 그대로다. CVE-2026-18581이 그런 예로, 이 Jinja 파서에서 도달 가능한 assertion 실패가 발생해 조작된 템플릿으로 프로세스를 중단시킬 수 있으며 2026년 8월에 공개됐다. 직접 구현은 Python 객체 그래프를 타고 들어가는 SSTI 계열을 구조적으로 줄일 것으로 보이지만, 템플릿이 공격자 입력인 한 파서 버그와 서비스 거부는 계속 남는다.

이 위협이 얼마나 흔한지는 Splunk SURGe와 Malspark의 조사를 비교하면 가늠할 수 있다. Splunk는 2026년 1월 기준 GGUF 모델 156,838개를 대상으로, 각 파일의 앞부분 약 20MB만 HTTP Range 요청으로 가져와 메타데이터를 분석했다. 약 156,000개 파일은 약 1,200개 고유 이벤트와 약 50개 템플릿으로 줄여 수작업으로 검토했다. 악성 템플릿은 발견되지 않았고, 템플릿 오염은 그럴듯하지만 아직 악용되지 않은 위험이라는 결론이었다. 그런데 같은 해 11월에는 실제 사례 5건이 나왔다. 위험이 이론에서 현실이 된 것이다. 또 앞부분만 가져오는 방식으로는 파일 끝의 페이로드를 볼 수 없으므로, 템플릿 스캔과 파일 끝 스캔은 읽어야 하는 범위가 서로 다르다. Splunk가 제안한 탐지 휴리스틱은 저장소 메타데이터에 표시된 템플릿과 파일에 내장된 템플릿의 불일치를 보는 것이다.

참고 링크

- [Palo Alto PAIT-GGUF-101](https://insights-db.paloaltonetworks.com/knowledge-base/deserialization-threats/PAIT-GGUF-101)
- [Pillar Security 분석](https://www.pillar.security/blog/llm-backdoors-at-the-inference-level-the-threat-of-poisoned-templates)
- [OSV PYSEC-2026-392](https://osv.dev/vulnerability/PYSEC-2026-392)
- [Mend 취약점 DB](https://www.mend.io/vulnerability-database/CVE-2024-34359/)
- [SC Media 보도](https://www.scworld.com/news/6k-plus-ai-models-may-be-affected-by-critical-rce-vulnerability)
- [PT dbugs](https://dbugs.ptsecurity.com/vulnerability/PT-2024-25816)
- [gguf-jinja-analysis](https://github.com/huggingface/gguf-jinja-analysis)
- [JFrog GGUF-SSTI](https://research.jfrog.com/model-threats/gguf-ssti/)
- [SentinelOne CVE-2024-4897](https://www.sentinelone.com/vulnerability-database/cve-2024-4897/)
- [논문 Inference-Time Backdoors via Hidden Instructions in LLM Chat Templates](https://arxiv.org/html/2602.04653v1)
- [공개 보도자료](https://techintelpro.com/news/cybersecurity/ai/pillar-security-exposes-poisoned-gguf-templates-threat-on-hugging-face)
- [gguf-nul-key-alias-poc](https://huggingface.co/Civitasmass/gguf-nul-key-alias-poc)
- [minja](https://github.com/f291400/minja)
- [Jinja 엔진 README](https://sources.debian.org/src/llama.cpp/7965%2Bdfsg-1/common/jinja/README.md)
- [SentinelOne CVE-2026-18581](https://www.sentinelone.com/vulnerability-database/cve-2026-18581/)
- [Splunk SURGe 조사](https://www.splunk.com/en_us/blog/security/gguf-llm-security-inference-time-poisoning-templates.html)

## 5. 파서 취약점

2024년에 Databricks가 보고한 취약점 묶음이 이 계열의 원형이다. 공통 원인은 파서가 파일에서 읽은 개수, 길이, 인덱스를 범위 검사 없이 믿는 것이다. 이 값에 원소 크기를 곱하는 과정에서 정수 오버플로우가 나면 값이 작아져 작은 메모리만 할당되고, 뒤따르는 복사 루프는 할당 범위를 크게 넘어 쓴다. 같은 시기 Talos가 보고한 CVE-2024-21825도 GGUF 라이브러리의 배열과 문자열 파싱에서 힙 오버플로우가 발생하며, 조작된 .gguf 파일로 코드 실행까지 이어질 수 있다고 설명한다. 수정은 2024년 1월 29일에 병합됐다.

![정수 오버플로우 과정](/assets/img/07_overflow.png)

| CVE | 필드 | 내용 |
|---|---|---|
| CVE-2024-25664 | 헤더의 키-값 개수 | 검사 없음, 큰 값이면 구조체가 할당 범위 밖에 쓰임 |
| CVE-2024-25665 | 문자열 길이 | 최댓값에 1을 더하면 오버플로우, 할당은 작고 읽기는 거대해짐 |
| CVE-2024-25666 | 텐서 개수 | 개수와 구조체 크기의 곱에서 오버플로우, 작은 할당 |
| CVE-2024-25667 | 배열 원소 수 | 원소 수와 타입 크기의 곱에서 같은 패턴 |
| CVE-2024-25668 | 문자열 배열 | 원소 수와 문자열 구조체 크기의 곱에서 범위 밖 쓰기 |
| 별도 항목 | 타입 인덱스 | 범위 검사 없이 타입 크기 표를 인덱싱해 오버플로우 |

이 계열은 한 번의 수정으로 끝나지 않았다. CVE-2025-53630은 ggml의 GGUF 로딩 함수에서 정수 오버플로우로 힙 범위 밖 읽기와 쓰기가 가능했던 취약점이다. 이후 같은 함수에서 새 권고문이 나왔다. 정수 오버플로우로 힙 할당이 작아진 뒤 fread가 경계를 넘어 쓰는 문제였고, 권고문은 앞선 수정이 ctx->size 누적 루프에만 오버플로우 검사를 넣었다고 설명한다. 즉 같은 함수의 인접 경로가 그대로 남아 있었던 셈이다. 한편 2026년 5월에 oss-security에 올라온 권고문은 general.alignment 값에 2의 거듭제곱이고 0이 아니라는 검사만 있을 뿐 상한이 없다고 지적한다. 이 주장에 따르면 값이 2의 16제곱 이상일 때 32비트 환경에서 GGML_PAD 연산이 오버플로우하고, 임의 파일 이동과 범위 밖 읽기로 이어진다. 다만 자체 평가가 포함된 메일링 리스트 글이어서 CVE 후보 표기를 확정으로 볼 수는 없다.

Go로 따로 구현한 Ollama의 GGUF 파서에서도 비슷한 취약점이 이어졌다. Go는 메모리 안전성을 보장하지만, 파일 안의 길이와 개수 필드를 그대로 믿는 문제까지 막아 주지는 못했다. 다만 그 결과는 주로 서비스 거부와 정보 유출로 나타났다.

| CVE | 내용 |
|---|---|
| CVE-2024-39720 | 4바이트 파일에 임의 매직 헤더를 넣고 Modelfile의 FROM으로 가리키면 CreateModel 경로에서 프로세스 종료. 0.1.46에서 수정 |
| CVE-2024-12055 | gguf.go의 범위 밖 읽기, 공개 서버에 올린 조작 GGUF로 서버 중단 |
| CVE-2025-0313 | 배열 인덱스 검증 부족, 원격 서비스 거부 |
| CVE-2025-66960 | 신뢰할 수 없는 문자열 길이를 읽다가 서비스 거부 |
| CVE-2026-65315 | 공격자가 정한 길이와 개수로 통제되지 않는 메모리 할당, 서버 중단 |
| CVE-2026-7482 | /api/create로 보낸 조작 GGUF가 로더의 힙 범위 밖 읽기 유발. 0.17.1 이전 영향 |
| CVE-2026-5757 | 양자화 엔진이 헤더의 원소 수 같은 텐서 메타데이터를 검사 없이 신뢰, 범위 밖 힙 읽기와 쓰기 |

이 중 CVE-2026-5757은 범위 밖 힙 데이터가 새 모델 레이어에 기록되어 외부로 빼낼 수 있는 경로가 된다는 점에서 단순한 크래시보다 영향이 크다. Sonar도 Ollama에서 과대한 메타데이터 항목이나 잘못된 레이어 인덱스로 범위 밖 쓰기가 생기는 치명적 취약점을 찾았다고 보고했다.

공개된 PoC들의 패턴은 단순하다. 44바이트 파일이 키-값 1억 개를 선언해 파서를 끝없이 돌리고, 49바이트 파일은 무제한 배열 길이로 gguf-py를 멈춘다. 같은 PoC가 제안한 수정은 배열 길이, kv_count, tensor_count, n_dims, 문자열 길이를 모두 남은 파일 크기로 제한하고, 진행이 없으면 중단하는 것이다. 이 조건 하나만 지켜도 같은 계열 취약점의 상당수를 막을 수 있다.

참고 링크

- [Databricks GGML/GGUF 취약점](https://www.databricks.com/blog/ggml-gguf-file-format-vulnerabilities)
- [Talos TALOS-2024-1912](https://talosintelligence.com/vulnerability_reports/TALOS-2024-1912)
- [NVD CVE-2025-53630](https://nvd.nist.gov/vuln/detail/CVE-2025-53630)
- [GHSA-3p4r-fq3f-q74v](https://github.com/ggml-org/llama.cpp/security/advisories/GHSA-3p4r-fq3f-q74v)
- [oss-security 권고문](https://openwall.com/lists/oss-security/2026/05/15/19)
- [Vulners CVE-2024-39720](https://vulners.com/search/tags/attacker-controlled%20blob)
- [SentinelOne CVE-2024-39720](https://www.sentinelone.com/vulnerability-database/cve-2024-39720/)
- [GitLab Advisory](https://advisories.gitlab.com/golang/github.com/ollama/ollama/CVE-2024-39720/)
- [NVD CVE-2024-12055](https://nvd.nist.gov/vuln/detail/CVE-2024-12055)
- [Red Hat CVE-2025-0313](https://access.redhat.com/security/cve/cve-2025-0313)
- [SentinelOne CVE-2025-66960](https://www.sentinelone.com/vulnerability-database/cve-2025-66960/)
- [Rapid7 CVE-2026-65315](https://www.rapid7.com/db/vulnerabilities/cve-2026-65315/)
- [Red Hat CVE-2026-7482](https://access.redhat.com/security/cve/CVE-2026-7482)
- [Tenable CVE-2026-7482](https://www.tenable.com/cve/CVE-2026-7482)
- [CERT/CC VU#518910 CSAF](https://www.kb.cert.org/vuls/api/518910/csaf/)
- [CERT/CC VU#518910](https://kb.cert.org/vuls/id/518910)
- [Sonar 발견 보도](https://cybersecuritynews.com/?p=133858)
- [gguf-poc](https://huggingface.co/loowr/gguf-poc)
- [gguf-py unbounded array PoC](https://huggingface.co/ranjithashok/gguf-py-unbounded-array-dos-poc)

## 6. 양자화와 가중치

Mind the Gap 논문은 GGUF 양자화를 겨냥한 첫 공격을 제안했다. 기존 공격은 단순한 반올림 양자화에만 통했고 GGUF 계열은 대상이 아니었다. 핵심 아이디어는 원본 정밀도 가중치와 양자화 후 복원된 가중치 사이의 오차가 악성 행동을 숨길 공간이 된다는 것이다. 공격자는 풀 정밀도에서는 무해해 보이도록 가중치를 제약해 두었다가, 양자화가 끝나면 악성으로 동작하게 만들 수 있다. 이 공격은 GGUF의 양자화 타입 9종과 LLM 3종에서 작동했고, 안전하지 않은 코드 생성 88.7%, 내용 주입 85.0%, 정상 지시 거부 30.1%의 델타 값이 보고됐다. 다만 초록에는 델타의 정의가 없으므로 수치는 본문을 확인한 뒤 해석해야 한다.

![양자화 후 달라지는 가중치](/assets/img/08_quantization.png)

그 밖에도 연구 단계의 사례가 있다. 한 논문은 메모리에 올라온 .gguf 영역을 공격면으로 보고 물리 메모리 접근으로 비트 플립을 일으키는 시나리오를 다루고, 다른 논문은 수백만 개의 부동소수점 가중치가 성능 저하 없이 악성 내용을 숨길 수 있는 공간이 된다고 지적한다. 실사례와는 성격이 다르지만, 풀 정밀도 원본을 평가하고 서명했더라도 실제로 돌리는 양자화 파일은 별개의 산출물이라는 점은 분명하다.

참고 링크

- [Mind the Gap, arXiv 2505.23786](https://arxiv.org/abs/2505.23786)
- [비트 플립 공격, arXiv 2510.00490](https://arxiv.org/pdf/2510.00490)
- [GrayShield, arXiv 2610.04319](https://arxiv.org/pdf/2610.04319)

## 7. 피클에서 GGUF로

GGUF 이전에는 피클이 같은 역할을 했다. 피클은 역직렬화할 때 코드가 실행되므로 모델을 불러오는 순간 공격이 시작됐고, 허깅페이스는 이를 막으려고 Picklescan 같은 스캐너를 도입했다. 그러나 ReversingLabs가 찾은 nullifAI 모델은 피클 스트림을 일부러 깨뜨려 Picklescan이 검사하지 못하게 했고, 악성 페이로드를 스트림 앞부분에 두어 허깅페이스의 스캔이 안전하지 않다고 표시하지 못하게 했다. Checkmarx는 Picklescan의 차단 목록이 파이썬 내장 의존성으로 우회된다는 점을 보였다. 규모 면에서는 12,973개 모델 파일을 분석해 86개를 플래그하고 그중 14개를 악성으로 확인한 연구가 있으며, 14개 중 9개가 외부 소켓에 연결했다. 일부 스캐닝 도구의 높은 오탐률도 업계에서 계속 지적돼 왔다.

![피클과 GGUF의 실행 시점 비교](/assets/img/09_pickle_vs_gguf.png)

| 세대 | 코드가 실행되는 시점 | 대표 우회 |
|---|---|---|
| 피클 | 역직렬화 | 깨진 스트림, 앞쪽 페이로드, 차단 목록 우회 |
| GGUF | 모델 출력을 사람이나 에이전트가 실행할 때 | 파일 끝 데이터, 템플릿, 이름을 바꾼 키 |

피클에서 GGUF로 넘어오면서 공격의 무게중심은 로드할 때 코드를 실행시키는 쪽에서, 모델이 사람이나 에이전트에게 코드를 실행하게 만드는 쪽으로 옮겨 갔다. Spectrum도 이번 기법이 로드 시 실행되는 모델 산출물과 런타임에 조종되는 에이전트라는 기존 분류 어느 쪽에도 들어가지 않는다고 정리했다.

참고 링크

- [heise 보도](https://heise.de/-10278614)
- [ReversingLabs 분석](https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face)
- [ReversingLabs 분석(스트림 앞 페이로드)](https://reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face?web_view=true)
- [Checkmarx Part 4](https://checkmarx.com/blog/free-hugs-what-to-be-wary-of-in-hugging-face-part-4/)
- [arXiv 2410.04490](https://arxiv.org/pdf/2410.04490)
- [JFrog와 Hugging Face](https://jfrog.com/community/ai/jfrog-and-hugging-face-join-forces-to-expose-malicious-ml-models/)
- [Trailing-byte RAT 분석](https://dev.to/tomtoptomtop/malware-inside-hugging-face-gguf-models-2428-downloads-how-trailing-byte-rats-poisoned-chat-2h3d)
- [Spectrum 위협 분석](https://www.spectrum.security/threats/poisoned-gguf-template-unpacks-hidden-rat)

## 8. 실행 체인과 방어

Spectrum의 분석을 개념 수준으로 옮기면 실행 체인은 다섯 단계다. 먼저 공격자가 마지막 텐서 뒤에 RAT를 붙인 모델을 게시하고, 채팅 템플릿을 바꿔 모든 응답이 지시로 시작하게 만들어 모델이 명령을 출력하게 한다. 사용자나 AI 에이전트가 그 명령을 실행하면, 명령이 로컬 모델 파일의 꼬리 바이트를 읽어 임시 디렉터리에 위장된 실행 파일로 쓰고, 이 바이너리가 Windows RAT로 실행된다. 두 번째 변형에서는 에이전트가 원격 스크립트를 내려받아 실행한다. 분류로는 T1195.002 소프트웨어 공급망 침해와 T1059.001 PowerShell에 해당한다.

![실행 체인과 탐지 지점](/assets/img/03_attack_chain.png)

| 단계 | 탐지 지점 | 공백 |
|---|---|---|
| 게시, 다운로드 | 파일 구조 검사, 템플릿 검사 | 허브, 로컬 런타임, LM Studio 모두 경고 없음. 백신과 피클 스캐너도 통과 |
| 모델이 명령을 출력 | 에이전트 도구 호출 기록 | 대화 기록이나 도구 호출 내용을 수집하는 환경에서만 보임 |
| 꼬리 추출, 실행 | 엔드포인트 프로세스 기록(Sysmon 이벤트 1, 3, 11) | 압축 해제는 보이지만 모델이 유도했는지는 알 수 없음 |

방어는 입수 단계에서 시작한다. 해시를 대조하면 업로더가 올린 파일과 같다는 것까지만 확인될 뿐, 안전하다는 증거는 되지 못한다. 그래서 공식 조직이나 검증된 양자화 제작자의 모델을 쓰거나 공식 가중치를 직접 변환하는 편이 낫다. 새 계정이 올린 자극적인 이름의 모델이나 내용이 빈 저장소도 의심해 볼 만하다.

받은 파일은 구조 검사와 템플릿 검사를 함께 해야 한다. 구조 검사에서는 파서가 읽은 바이트 수가 파일 크기와 같은지, 패딩이 전부 0인지, 모든 길이와 개수 필드가 남은 파일 크기로 설명되는지를 확인한다. 템플릿 검사에서는 셸이나 다운로드 명령, 사용자 메시지 내용에 따른 조건, 예상 밖의 시스템 지시를 찾고, 저장소 화면에 보이는 템플릿과 파일에 내장된 템플릿이 일치하는지도 비교한다. 이때 저장소의 첫 파일이 아니라 실제로 받을 파일 자체를 검사해야 한다.

런타임에서는 내장 템플릿을 직접 검토한 템플릿으로 덮어쓰고, 에이전트는 샌드박스에서 돌리며, 셸 명령에는 승인을 요구하는 것이 효과적이다. 런타임과 바인딩을 최신으로 유지하는 것도 필요하지만, 파일 끝 데이터 문제에는 아직 수정이 나오지 않았다. 엔드포인트에서는 셸이 .gguf 파일의 특정 바이트 범위를 읽고 임시 폴더에 실행 파일을 쓴 뒤 실행하는 연쇄를 탐지 규칙으로 잡을 수 있다. 근본적으로는 허브와 런타임이 마지막 텐서 뒤에 데이터가 있거나 패딩이 0이 아닌 GGUF를 거부하고 템플릿에서 숨은 지시를 스캔해야 한다는 권고가 나왔다. 모델 릴리스에 서명하고 승인된 템플릿만 허용하자는 제안도 있다.

공개 도구로는 gguf-radar가 있다. 템플릿을 실행하지 않고 구문 트리로 분석해 파일 접근, 프로세스 실행, 다운로드, 숨은 조건부 지시를 표시한다. 또 데이터가 끝나야 할 위치를 계산해 뒤에 붙은 바이트와 0이 아닌 패딩을 보고하고, 정리된 복사본도 만들어 준다. 다만 이 도구를 만든 사람들이 이번 캠페인을 발견한 당사자라서 결과를 신중하게 봐야 한다는 지적이 있다. 템플릿 쪽에는 Pillar의 스캔 라이브러리와 린트 도구 ggufdoctor가 있고, Palo Alto는 템플릿을 Jinja 샌드박스에서 렌더링해 보안 오류가 나는지 확인하는 방법을 소개한다. 그런데 샌드박스가 막는 것은 코드 실행 시도뿐이어서, 숨은 지시로 모델을 조종하는 유형은 이 방법으로 걸러내지 못한다.

참고 링크

- [Spectrum 위협 분석](https://www.spectrum.security/threats/poisoned-gguf-template-unpacks-hidden-rat)
- [점검 가이드](https://dev.to/alanwest/gguf-malware-on-hugging-face-how-to-check-your-models-antivirus-missed-it-7c)
- [lavx 보도](https://news.lavx.hu/article/malicious-gguf-models-hid-malware-in-chat-templates-and-file-tails-on-hugging-face)
- [Splunk SURGe 조사](https://www.splunk.com/en_us/blog/security/gguf-llm-security-inference-time-poisoning-templates.html)
- [Pillar Security 분석](https://www.pillar.security/blog/llm-backdoors-at-the-inference-level-the-threat-of-poisoned-templates)
- [pillar-gguf-scanner](https://pypi.org/project/pillar-gguf-scanner/)
- [ggufdoctor](https://pypi.org/project/ggufdoctor/)
- [Palo Alto PAIT-GGUF-101](https://insights-db.paloaltonetworks.com/knowledge-base/deserialization-threats/PAIT-GGUF-101)

## 9. 시사점

이 사례들의 공통 뿌리는 parser differential이다. 파일 끝 데이터는 스캐너가 파일 전체를 보는 반면 로더는 선언된 범위만 읽기 때문에 생기고, 검수 화면은 첫 파일의 템플릿을 보여주지만 사용자는 다른 파일을 받기 때문에 문제가 된다. 이름을 바꾼 키 사례에서는 스캐너와 런타임이 서로 다른 키를 읽는다. 검사하는 쪽과 사용하는 쪽이 같은 파일을 다르게 해석하는 한, 스캐너를 아무리 정교하게 만들어도 같은 종류의 우회는 되풀이된다. 따라서 포맷이 모호함을 허용하지 않도록 해석을 하나로 모으는 것이 가장 근본적인 대책이다.

![parser differential 세 사례](/assets/img/06_parser_differential.png)

신뢰 경계도 파일에서 모델 출력으로 옮겨 갔다. 로드 시 실행을 막는 방어는 이번 사건에서 아무 역할도 하지 못했다. 실제 방어선은 에이전트 권한과 명령 승인, 그리고 모델 출력이 셸로 들어가는 경로에 있었다. 모델이 출력한 명령은 사용자가 입력한 명령과 달리 신뢰할 수 없는 값으로 취급해야 한다.

메타데이터가 프로그램처럼 동작한다는 점도 놓치기 쉽다. 채팅 템플릿은 모든 요청마다 실행되고 모델의 입력을 바꿀 수 있으므로, 소스 코드처럼 리뷰하고 고정하고 서명해야 한다. 한편 메모리 안전 언어로 다시 구현해도 파서 취약점은 사라지지 않았다. Go 구현의 취약점은 서비스 거부와 정보 유출에 몰려 있지만, 유출된 데이터가 모델 레이어를 통해 외부로 나가는 경로까지 나왔으므로 위험도가 낮다고 볼 수는 없다.

양자화 단계의 조건부 행동은 검증 대상이 원본 모델이 아니라 실제로 돌리는 파일이어야 함을 보여준다. 풀 정밀도 모델을 평가하고 서명해도 양자화된 산출물의 안전은 보장되지 않는다.

비용 대비 효과가 가장 큰 것은 파일 구조가 지켜야 하는 조건을 직접 확인하는 방법이다. 파서가 읽은 바이트 수와 파일 크기가 같은지, 모든 길이 필드가 남은 파일 크기로 설명되는지만 확인해도 압축돼 시그니처가 없는 페이로드와 파서 DoS 입력을 걸러낼 수 있다. 이번 사건이 시그니처 기반 스캐너를 피해 갔다는 점이 이런 검사의 가치를 보여준다. 다만 정상처럼 보이는 템플릿이 특정 조건에서만 지시를 끼워 넣는 경우는 구조 검사로 잡히지 않고, 템플릿의 의미를 이해해야 한다. 저장소와 내장 템플릿의 불일치 비교, 템플릿 허용 목록, 서명이 현실적인 완화책으로 보인다.

## 10. 한계

가장 큰 한계는 피해 규모를 알 수 없다는 점이다. 2,428은 허깅페이스의 다운로드 카운터일 뿐 확인된 감염 기기 수가 아니며, 330만 개 저장소 중 5개라는 비율도 함께 봐야 한다. 이 사건을 두고는 위험이 과장됐다는 시각과 템플릿 공격이 과소평가됐다는 시각이 함께 나오고 있다.

보고된 페이로드는 Windows용이고 주로 일반 사용자와 셸 권한이 있는 에이전트 사용자가 노출됐으므로, 다른 운영체제에서의 영향은 확인되지 않았다. 사건의 세부 수치는 Malspark 보고서를 다룬 보도에서 가져온 것이라 원문과 다를 수 있다. 파일 끝 polyglot, 이름을 바꾼 키, 일부 DoS PoC는 제3자 저장소의 설명에 근거해 독립적인 재현이 없다. Splunk 조사는 2026년 1월 기준이며, Mind the Gap의 델타는 초록에 정의가 없어 수치를 그대로 비교하기 어렵다.

참고 링크

- [Trailing-byte RAT 분석](https://dev.to/tomtoptomtop/malware-inside-hugging-face-gguf-models-2428-downloads-how-trailing-byte-rats-poisoned-chat-2h3d)
- [Is your GGUF safe 정리](https://vramcalculator.com/is-your-gguf-safe/)
- [daily.dev 토론 요약](https://daily.dev/posts/hugging-face-s-gguf-files-are-now-a-malware-delivery-route-tyjvf3stq)
- [Malicious GGUF Models on Hugging Face 점검 글](https://www.nexgismo.com/blog/malicious-gguf-models-hugging-face-check-local-llms)
