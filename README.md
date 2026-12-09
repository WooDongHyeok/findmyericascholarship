# 한양대 ERICA 교내 장학금 맞춤 판독기

한양대학교 ERICA캠퍼스 재학생·신입생·휴학생이 학적 상태, 한국장학재단 소득분위, 직전학기 성적 및 추가 자격을 입력하면 **12종의 교내 장학금 수혜 가능 여부, 장학금 간 중복 수혜 판정, 신규·외부 장학금 공고문 자격 대조 결과**를 즉시 확인할 수 있는 웹 애플리케이션입니다.

배포 주소: https://findmyericascholarship.pages.dev/

---

## 기획 배경 및 목적
매 학기 공지되는 다수의 교내·외 장학금은 소득분위, 장학용 평점평균(F·재수강 포함), 학년별 최소 취득학점, 국가장학금 연계 여부, 중복 수혜 제한 규정 등 세부 조건이 복잡해 학생들이 수혜 자격을 일일이 대조하기 어렵습니다.

본 프로젝트는 **규칙 기반 판별 엔진(Rule-based Engine)** 과 **LLM 기반 자연어·공고문 판독기**를 결합한 하이브리드 구조를 통해 정확한 장학금 맞춤 조회 기능을 제공하는 것을 목표로 제작되었습니다.

---

## 주요 기능

### 1. 교내 12종 장학금 자동 판별 엔진
- **지원 대상 장학금:** 한양브레인(성적우수), 실용인재, 사랑의실천, ERICA미래로 생활장학, ERICA 응원한대장학, 보훈장학금, 한양형제자매장학금, 북한이탈주민(새터민)장학금, 특기자장학금, 기여장학금, 고시반 장학금, 학군단 장학금
- **학적 상태별 동적 폼 제어:**
  - `1학년 1학기 신입생` 선택 시 직전학기 학점·평점 입력칸 자동 비활성화 및 신입생 특례 기준 적용
  - `휴학 중 / 졸업유보` 선택 시 정규학기 교내 장학금 제외 안내 배너 출력 및 외부 공고문 조회 모드 지원
- **부정어 방어 필터:** 특이사항 입력 시 `"고시반 1차 불합격"`, `"새터민 아님"` 등 부정 문맥을 걸러내어 오판독 방지
- **장학용 평점 안내 UX:** `F·재수강 포함` 배지 및 HY-IN 포털 내 장학평점 확인 경로 툴팁 제공

### 2. LLM 기반 중복 수혜 질문 판독 및 외부 공고문 파싱
- **장학금 중복 수혜 규정 판독:** *"현재 사랑의실천 장학금 수혜 중인데 ERICA미래로 생활장학 중복되나요?"*, *"국가근로장학금과 같이 받을 수 있나요?"* 등 자연어 질문에 대해 대가성 근로·멘토링 예외 규정까지 반영하여 답변
- **외부·신규 공고문 자동 대조:** 내장 12종 외의 신규 장학금 공고문 텍스트를 붙여넣으면 학생의 현재 입력 조건과 대조하여 지원 가능 여부 및 장학금액·신청 방법·제출 서류를 5줄 카드 형태로 구조화하여 출력

### 3. 후처리 파이프라인 및 사용자 편의 기능
- **LLM 출력 정제 및 모순 교정 필터:** 모델 응답 시 발생할 수 있는 영문 접두어나 앞뒤 문맥 모순(`가능합니다` vs `불가능`)을 프론트엔드 파서에서 2차 검증하여 일관된 순수 한국어 결과 제공
- **실시간 상태 동기화 및 결과 복사:** 조회 후 왼쪽 입력 조건을 수정하면 오른쪽 결과창에 재조회 안내 배지 표시, 원클릭 **[결과 복사]** 및 **[초기화]** 지원

---

## 기술 스택 및 아키텍처

- **Frontend:** HTML5, CSS3 (Responsive Split-Pane Grid Layout), Vanilla JavaScript (ES6+)
- **Backend / Hosting:** Cloudflare Pages & Cloudflare Pages Functions (Serverless API)
- **AI Model:** Cloudflare Workers AI (`@cf/meta/llama-3.3-70b-instruct-fp8-fast`)
- **Hybrid Architecture:**
  - **정형 데이터(내장 12종 장학금):** 프론트엔드 내 결정론적 자바스크립트 엔진으로 즉각 판별
  - **비정형 데이터(중복 수혜 질문·외부 공고문):** `/api/ask` 서버리스 엔드포인트를 통해 Workers AI에 전달 후 구조화 파싱 및 내장 결과와 병합

```mermaid
flowchart TD
    %% 스타일 정의
    classDef userStyle fill:#DCE6F7,stroke:#5B84D7,stroke-width:1.5px,color:#111
    classDef uiStyle fill:#DAE8FC,stroke:#6C8EBF,stroke-width:1.5px,color:#111
    classDef ruleStyle fill:#FFE6CC,stroke:#D79B00,stroke-width:1.5px,color:#111
    classDef llmStyle fill:#D5E8D4,stroke:#82B366,stroke-width:1.5px,color:#111
    classDef configStyle fill:#F8CECC,stroke:#B85450,stroke-width:1.5px,color:#111

    Student((ERICA 학생)):::userStyle

    subgraph UI["사용자 인터페이스 (UI)"]
        direction LR
        Form["자격 조건 입력 폼<br>[index.html]"]:::uiStyle
        Result["결과 출력 패널<br>[index.html]"]:::uiStyle
        SplitUI["분할 화면 프론트엔드<br>[index.html]"]:::uiStyle
    end

    subgraph RuleEngine["규칙 기반 판별 엔진"]
        direction LR
        TwelveRule["교내 12종 장학금 판별 엔진<br>[index.html]"]:::ruleStyle
        Parser["출력 정제 및 모순 교정 파서<br>[index.html]"]:::ruleStyle
    end

    subgraph LLMService["LLM 서비스"]
        AskAPI["질의 API 엔드포인트<br>[ask.js]"]:::llmStyle
    end

    WorkersAI["Workers AI 모델"]:::configStyle

    subgraph Config["설정 관리"]
        direction TB
        MetaAPI["메타 API 엔드포인트<br>[meta.js]"]:::configStyle
        LLMConfig["장학금 LLM 설정<br>[_config.js]"]:::configStyle
    end

    %% 연결 흐름
    Student -->|"조건 제출"| Form
    Form -->|"판별 실행"| TwelveRule
    TwelveRule -->|"수혜 대상 반환"| Result
    Parser -->|"정제된 결과 렌더링"| Result
    SplitUI -->|"LLM 출력 정제"| Parser
    SplitUI -->|"질의 요청 전송"| AskAPI
    AskAPI -->|"답변 반환"| SplitUI
    AskAPI -->|"모델 실행"| WorkersAI
    WorkersAI -->|"응답 반환"| AskAPI
    AskAPI -->|"프롬프트 구성 참조"| LLMConfig
    MetaAPI -.->|"화면 표시 텍스트 조회"| SplitUI
    LLMConfig -->|"화면 문구 가져오기"| MetaAPI
```

---

## 개인정보 보호 원칙
- 본 서비스는 데이터베이스나 별도 서버 스토리지를 사용하지 않는 **Stateless(무상태) 구조**로 설계되었습니다.
- 사용자가 입력한 학적·소득·성적 및 질문 내용은 장학금 판독 응답을 생성하는 데에만 일회성으로 사용되며, 어떠한 개인정보도 저장되거나 수집되지 않습니다.
