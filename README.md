## Sumin Kang 🐯

**AI Agent · 데이터 엔지니어**

데이터를 모으는 일부터 서비스가 매일 돌아가게 만드는 일까지, 직접 만들며 개발을 익혔습니다.

✉️ kangsumin2ya@gmail.com · 📝 [Blog](https://velog.io/@klaus/posts)

### 🔭 Now
- **신한 커리어넥스트 K-뉴딜 아카데미** 수료 (2026.09 – 11) · 🏆 **우수상** — 배달 주문 AI Agent [**ODIGO**](https://github.com/TEAM-ODIGO/delivery-agent-odigo) 팀장
- Java · Spring Boot로 백엔드 역량 확장 중
- 관심 분야: LLM 멀티 에이전트, 에이전트 품질 평가, 데이터 파이프라인

### 🚀 Featured Projects

#### 🏆 [ODIGO](https://github.com/TEAM-ODIGO/delivery-agent-odigo) — 말 한마디로 주문부터 결제까지, 배달 주문 AI Agent
`2026.09 – 11` · 신한 커리어넥스트 K-뉴딜 아카데미 · 3인 · **팀장** · **우수상**
- "둘이서 안 매운 걸로 3만원" 같은 한 문장으로 가게·메뉴 추천부터 혜택이 가장 큰 결제수단 선택까지 처리하고, 사용자가 승인해야만 결제
- **Orchestrator** 개발: 인원·예산·취향·도착 시간 추출, 부족한 정보 되묻기, 추천→장바구니→결제로 이어지는 전체 주문 흐름 관리
- **Delegation** 개발: 위임 범위 → 주문 검증 → 사용자 승인(NFC·카드 링크) → 결제 전 최종 확인의 **4단계 게이트**로 에이전트가 위임받은 범위 안에서만 동작하게 설계
- 후보 LLM에 주문 문장 20건을 테스트해 실패 0건인 6개 모델 중 평균 응답이 가장 빠른 **KT Midm K 3.0 Pro(평균 1.3초)** 선정, GPT-4.1 mini를 폴백으로 구성
- 모듈러 모놀리스 구조(모듈 교체 가능한 wiring), 주문·결제 서버 테스트 **약 580개**, GitHub Actions → AWS EC2 자동 배포
- **Stack** Python · FastAPI · SQLAlchemy · Pydantic · OpenRouter · React · TypeScript · AWS EC2 · GitHub Actions

#### 💼 [FinAgent-SME](TODO-저장소-링크) — 중소기업 B2B 거래 리스크 심사 멀티 에이전트
`2026.05 – 07` · BDAI PoCaT 금융 AI 포트폴리오 프로그램 · 4인
- 재무 정보가 부족한 중소기업을 뉴스로 보완해 심사. 재무·산업·뉴스·리스크 4개 에이전트가 분석하고, 등급·한도는 규칙으로, 설명만 LLM이 생성
- **News Collector Agent** 개발: 금융 뉴스 크롤링 → LLM 3줄 요약 → Risk Event 전달
- 동명 기업·기사 속 다른 기업 뉴스가 섞이는 문제를 **제목 필터 + 본문 점수 2단계 필터**로 해결 (오탐 리스크 이벤트 → 0건)
- 신용평가 관점 6개 기준과 정답 요약셋을 설계해 요약 LLM 3종 비교·선정 (Langfuse)
- OpenDart · ECOS · KOSIS 데이터 수집, 신용평가 리포트 8개 항목 구성 설계
- **Stack** Python · BeautifulSoup · Selenium · LLM API · Langfuse · FastAPI · LangGraph · PostgreSQL

#### 🐳 NFT 고래 분석 및 추천 시스템 — [Pipeline](https://github.com/our-ml-flow/data_pipeline) · [Web](https://github.com/our-ml-flow/streamlit)
`2023.07 – 09` · SK플래닛 T아카데미 ASAC · 3인
- 매일 쌓이는 NFT 거래 데이터로 추천을 자동 갱신하는 MLOps 시스템. 데이터 파이프라인 설계·구축·배포, Streamlit 대시보드 담당
- Prefect로 일일 수집·전처리, 주간 모델 재학습 자동화 · Docker + GitHub Actions로 GCP VM 자동 배포
- 병목 개선: 수집 **30분+ → 40초**(멀티스레딩) · 대시보드 로딩 **44초 → 3초**(사전 집계) · 쿼리 **12초 → 0.9초**(인덱스 튜닝)
- 지갑 없는 신규 사용자 Cold Start를 선호 NFT 3개 기반 가상 지갑으로 해결
- **Stack** Python · PostgreSQL · Prefect · Docker · GitHub Actions · GCP · FastAPI · Streamlit · MLflow

#### 🌐 [O-RAN SC AI/ML Framework](https://github.com/o-ran-sc) — 오픈소스 기여
`2025.07 – 11` · 오픈소스 컨트리뷰션 아카데미
- Kubeflow 학습 파이프라인 개선 참여 · Gerrit · Jira 기반 리뷰/이슈 협업

<details>
<summary>이전 프로젝트 더 보기</summary>

- **인스타그램 광고 효과 예측** — 게시글·댓글 크롤링, 회귀·분류 모델 (ASAC, 2023.05)
- **Multimodal 모델 프로젝트** — 목소리 생성 모델 활용 미술관 도슨트 (ASAC, 2023.06)
- **CLRS 케어라벨 인식 서비스** — 졸업 프로젝트 (2022)

</details>

### 🛠️ Tech Stack
| 분야 | 기술 |
| --- | --- |
| LLM · Agent | LLM API · OpenRouter · Langfuse · LangGraph |
| Data · Pipeline | Python · PostgreSQL · Prefect · BeautifulSoup · Selenium |
| Serving · Infra | FastAPI · Streamlit · Docker · GitHub Actions · GCP |
| ML | PyTorch · scikit-learn |
| Backend (학습 중) | Java · Spring Boot |
| Collaboration | Git · GitHub · Gerrit · Jira |

### 🎓 Education & Experience
| 기간 | 내용 |
| --- | --- |
| `2026.09 – 11` | **신한 커리어넥스트 K-뉴딜 아카데미** · 🏆 우수상 |
| `2026.04 – 06` | **BDAI PoCaT** 금융 AI 포트폴리오 프로그램 |
| `2025.07 – 11` | **오픈소스 컨트리뷰션 아카데미** (O-RAN AI/ML FW) |
| `2023.03 – 09` | **SK플래닛 T아카데미 ASAC** 빅데이터 분석가 2기 |
| `2022.06 – 12` | **건국대학교 자동차 지능 연구실** 인턴 · 학부연구생 |
| `2018.03 – 2023.02` | **세종대학교** 전자정보통신공학과 졸업 |

### 🪪 Certificates
**OPIc IH** `2026.05` · **SQLD** `2025.06` · **ADsP** `2023.03`


---
[![solved.ac](http://mazassumnida.wtf/api/v2/generate_badge?boj=dustmqwnd2ya)](https://solved.ac/profile/dustmqwnd2ya)