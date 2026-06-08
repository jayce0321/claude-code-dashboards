# Claude Code Dashboards

Claude Code로 개발한 AI 대시보드 프로젝트 모음입니다.

## 프로젝트 목록

### 1. AEO 대시보드 (`aeo-dashboard/`)
세계일보 기사를 AEO(Answer Engine Optimization) 형식으로 변환하는 대시보드.

- **기술 스택:** Python FastAPI, HTML/JS, Claude API
- **주요 기능:**
  - 뉴스 기사 → AI 최적화 형식 자동 변환
  - 직접 답변, FAQ, 핵심 사실 추출
  - JSON-LD 스키마 생성
  - GEO-16 기준 품질 점수 평가

### 2. TRIZ/ASIT 대시보드 (`triz-asit-dashboard/`)
TRIZ 및 ASIT 방법론 기반 혁신 문제해결 도구.

- **기술 스택:** Python FastAPI, HTML/JS, Claude API, Gemini API
- **주요 기능:**
  - 문제 구조화 및 분석
  - TRIZ 아이디어 도출
  - ASIT 혁신 전략 생성
  - 에이전트 평가 및 최종 보고서

## 실행 방법

각 프로젝트 폴더의 `requirements.txt`로 의존성 설치 후 실행:

```bash
pip install -r requirements.txt
python aeo_대시보드.py   # AEO
python TRIZ_ASIT_대시보드.py   # TRIZ
```

## 환경 변수

| 변수 | 설명 |
|------|------|
| `ANTHROPIC_API_KEY` | Claude API 키 |
| `GEMINI_API_KEY` | Gemini API 키 (TRIZ 대시보드) |
