# 안녕하세요, 이윤지입니다 👋

서비스가 왜 필요한지 정의하는 **기획**에서 출발해, 사용자가 계속 쓰고 싶어지게 만드는 **캐릭터**와 서비스를 움직이는 **개발**까지 직접 만듭니다.

📫 yunglee1548@gmail.com

## 📂 Projects

| 프로젝트 | 한 줄 소개 | 역할 |
| --- | --- | --- |
| [👗 Fashion Planner](#fashion-planner) | 트렌드 근거가 붙은 신상품 기획안을 만드는 멀티 에이전트 시스템 | 전체 기획 · 재고 매칭 서비스 개발 · 기획서 디자인 |
| [🚗 짠드라이브](#zzan-drive) | 아낀 돈만큼 캐릭터가 자라는 차량용 절약 앱 | 팀장 · 전체 기획 · 디자인 총괄 · 캐릭터 제작 |

---

<a id="fashion-planner"></a>
## 👗 [Fashion Planner](https://github.com/kg-trend)

> 트렌드 근거가 붙은 신상품 기획안을 만드는 멀티 에이전트 시스템.
> MD가 "27년 SS 상의"처럼 요청하면, 서비스 5개가 트렌드·재고·신상품·판매 검토를 차례로 처리해 한 장짜리 기획서 PNG를 만듭니다.

| 항목 | 내용 |
| --- | --- |
| 구분 | 부트캠프 팀 프로젝트 · 4인 팀 |
| 기간 | 2026.11 |
| 역할 | 전체 기획 · 재고 매칭 서비스 개발 · 기획서 디자인 |
| 링크 | [kg-trend](https://github.com/kg-trend) · [inventory](https://github.com/kg-trend/fashion-planner-inventory) · [orchestrator](https://github.com/kg-trend/fashion-planner-orchestrator) |

### 담당한 부분

**전체 기획**
- 서비스 콘셉트: MD의 요청을 트렌드 근거가 붙은 신상품 기획안으로 바꾸는 흐름 설계
- 서비스 구조: 트렌드 분석, 재고 매칭, 신상품 기획, 판매·시장 조사, 조정의 5개 서비스로 역할 분리, 6단계 워크플로 설계
- 데이터 출처 선정: Vogue Korea 기사, H&M 판매 데이터, 무신사 스냅

**재고 매칭 서비스 ([fashion-planner-inventory](https://github.com/kg-trend/fashion-planner-inventory)) 설계·개발 전체**
- 트렌드마다 신상품과 함께 제안할 과잉재고 상품 1개를 고르는 FastAPI 서비스
- 규칙 기반 파이프라인: 짝 카테고리(상의 → 하의 등), 색 조합표와 톤온톤 색 매칭, 후보가 없을 때의 색 완화, 또래 대비 판매 추세, 재고 금액·판매율·판매 감소·시즌 비중으로 매기는 순위. LLM 없이 같은 입력이면 같은 결과가 나오도록 설계
- CLIP 멀티모달 필터: OpenCLIP으로 착장 사진(무신사 스냅)과 재고 상품 이미지를 비교하고, 흑백 이미지와 소재·디테일 텍스트로 색 영향을 줄임
- 데이터 구축: Kaggle H&M 판매 기록으로 DuckDB 스냅샷과 가상 재고를 만들고, DB·이미지·CLIP 인덱스를 Cloudflare R2에 보관
- 운영: Docker(비root·읽기 전용 컨테이너), 토큰 인증, 요청 제한 시간, 준비 상태 검사, 오프라인 테스트 392개와 CI
- 문서: 아키텍처, 설계 결정 기록 5건, 트러블슈팅 11건

**기획서 PNG ([fashion-planner-orchestrator](https://github.com/kg-trend/fashion-planner-orchestrator)) 기획·디자인·구현**
- 한 장짜리 상품 제안 포스터의 구성과 내용별 기획: 어떤 내용을 넣고, 어떻게 계산하고, 어떤 기술로 채울지 정의
  - 분석: 소비 트렌드(이름·시즌·정의·기사 관찰, 색 견본, 소재 질감, 핵심 아이템과 핏·실루엣·패턴·디테일), 트렌드 기사 사진, 재고 현황(상품 이미지·컬러·소재·핏·재고 수량·매칭 이유), SWOT
  - 디자인: 신상품 정의, 착장(LOOK) 이미지, 상품 프로필, 기획 포인트
  - 마케팅: 타깃, 판매·시장 값, 가격·원가·마진, 프로모션 아이디어, MD 검토 항목
- 포스터 디자인: 3열 레이아웃, 배너("Reframe the Everyday"), 열별 색과 글자 크기
- 구현
  - Pillow 렌더러
  - 트렌드·재고·신상품·판매/시장 조사 4개 서비스의 결과를 한 장의 기획서로 통합
  - LLM 호출 한 번으로 SWOT·프로모션·차별화 포인트 초안 작성(프롬프트 설계 포함)
  - 허용한 사이트에서만 기사 사진을 받는 기능

### 사용 기술

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCLIP](https://img.shields.io/badge/OpenCLIP-412991?style=flat-square)
![Pillow](https://img.shields.io/badge/Pillow-3776AB?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Cloudflare R2](https://img.shields.io/badge/Cloudflare_R2-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)

<sub>※ 학습용 비상업 프로젝트입니다. Condé Nast, Vogue Korea, 무신사, H&M과 관련이 없으며, 'Vogue'는 해당 권리자의 상표입니다.</sub>

---

<a id="zzan-drive"></a>
## 🚗 [짠드라이브 (ZZAN DRIVE)](https://github.com/ZZAN-DRIVE/zzan-drive-pleos)

> 이동에 드는 돈 전체를 계산해 가장 이득인 선택을 캐릭터 음성으로 알려 주고,
> 차가 직접 확인한 절약액만큼 캐릭터를 키우는 차량용 앱

| 항목 | 내용 |
| --- | --- |
| 구분 | 현대자동차그룹 차량용 앱 개발 · 4인 팀 |
| 기간 | 2026.11 |
| 플랫폼 | Pleos Connect (Android Automotive) |
| 역할 | 팀장 · 기획 · 디자인 총괄 · 캐릭터 제작 |
| 링크 | [ZZAN-DRIVE](https://github.com/ZZAN-DRIVE) · [저장소](https://github.com/ZZAN-DRIVE/zzan-drive-pleos) |

### 담당한 부분

**기획**
- 서비스 기획 전반: 문제 정의, 사용자·시장 조사, 핵심 흐름(비용 계산 → 음성 안내 → 차량 확인 → 적립 → 캐릭터 성장) 설계, 사용 시나리오, 기대효과, 수익 모델
- 비용 계산 방식 설계: 주유·충전소와 경로를 고를 때 오가는 연료비, 통행료, 시간 비용까지 합쳐 비교하는 기준 정의
- 캐릭터 레벨 시스템: 레벨 0~10 음식표, 레벨이 내려가지 않는 적립·차감 규칙, 짠포인트 보상 구조

**캐릭터 제작**
- 짠돌이·짠순이 두 캐릭터의 콘셉트, 디자인, 3D 모델링
- 레벨별 음식 11종(빈 지갑부터 킹크랩까지) 이미지 제작
- 다음 레벨까지의 진행률을 보여 주는 머리 위 번개(짠돌이)·고리(짠순이) 게이지 기획·디자인

**디자인**
- 앱 화면에 현대자동차 CI 색 체계 적용
- 기획서 도식 제작: 서비스 흐름도, 이용 흐름, 캐릭터 레벨표 등

### 사용 기술

![Blender](https://img.shields.io/badge/Blender-F5792A?style=flat-square&logo=blender&logoColor=white)
![Meshy](https://img.shields.io/badge/Meshy-000000?style=flat-square)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white)
![ChatGPT](https://img.shields.io/badge/ChatGPT-412991?style=flat-square)
