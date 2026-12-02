<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4F46E5,100:06B6D4&height=190&section=header&text=Shin%20Yeonggi&fontSize=50&fontColor=ffffff&fontAlignY=36&desc=AX%20Developer%20%7C%20LLM%20Agent%20%C2%B7%20RAG%20%C2%B7%20Work%20Automation&descSize=17&descAlignY=58" width="100%" alt="Shin Yeonggi"/>

### 사람이 손으로 하던 일을 AI와 코드로 옮기는 개발자, 신영기입니다

<a href="mailto:shinyonggi@naver.com"><img src="https://img.shields.io/badge/Email-shinyonggi%40naver.com-03C75A?style=flat-square&logo=naver&logoColor=white"/></a>
<a href="https://duckgii.github.io"><img src="https://img.shields.io/badge/Blog-duckgii.github.io-4F46E5?style=flat-square&logo=jekyll&logoColor=white"/></a>
<a href="https://solved.ac/shin9063"><img src="https://img.shields.io/badge/solved.ac-shin9063-17CE3A?style=flat-square&logo=codeforces&logoColor=white"/></a>
<a href="https://profile.intra.42.fr/"><img src="https://img.shields.io/badge/42Seoul-Common_Core-000000?style=flat-square"/></a>

</div>

<br/>

## 👋 About

- 홍익대학교 화학공학 전공, 컴퓨터공학 복수전공 (2027년 2월 졸업 예정)
- 연구실에서 공정 하나에 몇 시간씩 걸리던 경제성 평가(TEA)를 자동화해 10분 안으로 줄였고, 연구실 약 10명이 이 도구로 SAF 공정을 연구했습니다.
- 지금은 LLM 에이전트와 RAG로 긴 규정 문서에서 근거를 찾아 답하는 일을 자동화합니다.
- 기본기는 42서울에서 C로 메모리, 프로세스, 네트워크를 직접 다루며 쌓았습니다. 동료 평가만 300회 넘게 받았습니다.

<br/>

## 🤖 AX Projects

> 현장에서 반복되던 일을 찾아 AI와 자동화로 바꾼 작업들입니다.

| 프로젝트 | 무엇을 바꿨나 | 결과 |
|:--|:--|:--|
| **[TEA 자동화 도구](https://github.com/AutoTEAProject/V2)**<br/><sub>2025 하반기 · 연구실 · 1인</sub><br/>[demo](https://tea-calculator.up.railway.app) | Aspen Plus 리포트(.rep)를 읽어 장치별 CAPEX·OPEX와 생산단가를 계산합니다. 사용자 피드백에 따라 입력을 터미널에서 엑셀로, 다시 설치 없는 웹(v2)으로 바꿨습니다.<br/><sub>`Python` `Spring Boot` `FastAPI` `React` `PostgreSQL` `Railway`</sub> | 평가 시간 몇 시간 ➜ **10분 이내**<br/>석사 연구원 논문으로 이어짐 |
| **[14 CFR Agentic RAG](https://github.com/duckgii/rag_starter)**<br/><sub>2026 여름 · 시애틀 창업 연수</sub> | 미국 항공우주 법률(14 CFR) 질문에 답하고 읽은 조항만 인용하는 챗봇입니다. 저장 단위를 청크, 섹션, Adaptive RAG, 질문 분해 순으로 바꾸며 검색 정확도와 토큰을 함께 맞췄습니다.<br/><sub>`Claude API` `Flask` `React` `SSE`</sub> | 검색 구조를 네 번 바꿔 답변당 토큰 약 8,000 ➜ **약 1,800 (77.5%↓)** |
| **[Studia](https://github.com/duckgii/study-assistant)**<br/><sub>2026 여름 · 시애틀 창업 연수 · 단독 개발</sub> | 강의 자료(PDF, PPTX)를 올리면 AI가 개념 단위로 나눠 예습 요약, 페이지별 설명, 퀴즈, 복습 테스트를 만듭니다.<br/><sub>`Next.js` `Gemini API` `Prisma` `Docker`</sub> | 현지 대학생 **20명 이상 인터뷰**, 초기 사용자 25명 |
| **[창뽀 chang-bbo](https://github.com/duckgii/chang-bbo)**<br/><sub>2026.11 ~ · 1인</sub> | 한두 문장짜리 창업 아이디어를 Claude가 질문으로 다듬어 등록 양식 초안을 채웁니다. 비밀유지 동의, 열람 기록, SHA-256 해시 체인, RLS로 아이디어를 보호합니다.<br/><sub>`Next.js 15` `Supabase` `Claude API` `Docker Compose`</sub> | 양식 정의 하나(Zod)를 AI 구조화 출력, 폼 검증, 서버 검증이 함께 사용 |
| **[경제 뉴스 요약 봇](https://github.com/duckgii/news-scraper-bot)**<br/><sub>2025</sub> | 네이버 뉴스 API로 키워드 30여 개의 기사를 모아 중복을 지우고 묶은 뒤, GPT로 요약해 매일 아침 노션에 올립니다.<br/><sub>`Python` `OpenAI API` `Notion API` `GitHub Actions`</sub> | 매일 08:00 KST 무인 실행, 기사 10개 + 투자 브리핑 |
| **[데일리 IT 브리핑](https://duckgii.github.io)**<br/><sub>2026.12 ~</sub> | AI 어시스턴트 루틴이 매일 아침 IT 뉴스를 모아 요약하고 블로그에 올립니다. 읽고 생각하는 일은 제가 합니다.<br/><sub>`Jekyll` `GitHub Pages` `GitHub Actions`</sub> | 매일 자동 게시 |

<br/>

## 🛠 Tech Stack

**AI · LLM**<br/>
<img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white"/>
<img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white"/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white"/>
<img src="https://img.shields.io/badge/RAG-0EA5E9?style=flat-square"/>
<img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white"/>
<img src="https://img.shields.io/badge/Agent_Loop-6366F1?style=flat-square"/>

**Backend · Web**<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white"/>
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white"/>
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>

**Infra · Automation**<br/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white"/>
<img src="https://img.shields.io/badge/Notion_API-000000?style=flat-square&logo=notion&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>

**Systems**<br/>
<img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black"/>
<img src="https://img.shields.io/badge/C++98-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white"/>
<img src="https://img.shields.io/badge/POSIX_thread_·_socket_·_epoll-555555?style=flat-square"/>

<br/>

## 🧭 Experience

| 기간 | 내용 |
|:--|:--|
| 2026.06 ~ 2026.08 | **미국 시애틀 창업 연수** (과기정통부 지원, 42경산 운영, WTIA 공동 주관) · 42서울 선발, Studia와 법률 RAG 챗봇 개발 |
| 2025 하반기 | **홍익대 공정 시스템 최적화 연구실 학부연구생** · TEA 자동화 도구 개발 |
| 2025.02 | **삼성전자 DX 동계 S/W 알고리즘 특강** 수료 · 사내 알고리즘 테스트 B형 취득 |
| 2023.10 ~ 2025.08 | **42서울 공통과정** 수료 · C, C++, 시스템, 네트워크, Docker, 웹 |
| 2020.03 ~ | **홍익대학교** 화학공학 전공 · 컴퓨터공학 복수전공 |

**자격** &nbsp; SQLD (2026.03) · ADsP (2025.03) · 삼성전자 사내 알고리즘 테스트 B형 (2025.03)

**진행 중** &nbsp; 졸업 프로젝트 NeroPlan · 뇌과학 기반 AI 플래너 (2인 팀, Spring, MSA)

<br/>

## ⚙️ How I Work

- **1차 문서 먼저** · 블로그보다 man 페이지, RFC, 공식 매뉴얼을 먼저 봅니다. TEA 도구도 Aspen Plus 매뉴얼로 리포트 구조를 읽는 데서 시작했습니다.
- **쓰는 사람에게 맞춘다** · 터미널에서 엑셀, 웹으로 입력 방식을 바꾼 것도, Studia 기능 순서를 다시 정한 것도 사용자 반응을 보고 정했습니다.
- **숫자로 비교한다** · RAG 챗봇은 버전마다 답변당 토큰과 실패한 질문을 기록해 다음 구조를 골랐습니다.

<br/>

<div align="center">

<a href="https://solved.ac/shin9063"><img src="http://mazassumnida.wtf/api/v2/generate_badge?boj=shin9063" alt="solved.ac shin9063"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06B6D4,100:4F46E5&height=100&section=footer" width="100%"/>

</div>
