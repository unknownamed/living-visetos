# 리빙 비세토스 (Living Visetos)

카메라 앞에서 움직이면 관객의 색과 리듬이 패턴으로 바뀝니다. 그 패턴을 3D 가방에 입혀 보고, 완성된 결과를 QR 코드로 가져가는 무인 키오스크입니다.

2026년 8월 25일 코엑스 마곡에서 열린 **멋쟁이사자처럼 대학 14기 중앙 해커톤** 참가작입니다(미수상). 창원대 멋쟁이사자처럼 1기 팀 빽빽한하마로 참가했습니다. [행사 안내](https://coexmagok.co.kr/exhibitions/멋쟁이사자처럼-대학-14기-중앙-해커톤/)

<img src="docs/demo/walkthrough.gif" width="680" alt="모의 카메라 입력에서 패턴을 만들어 가방에 적용한 실제 실행">

[패턴 생성 시연 영상](https://cdn.jsdelivr.net/gh/unknownamed/living-visetos@5cf0779858bff09a324719a52f37e77f9ff09642/docs/demo/walkthrough.mp4) · [현장용 세로 화면](docs/images/stage-transform.jpg)

[대기 화면](docs/images/stage-attract.jpg) · [결과를 전달하는 QR 화면](docs/images/stage-qr.jpg)

## 90초 동안 무엇을 체험하나요?

1. **카메라 앞에 섭니다.** 촬영에 동의한 뒤 움직이면 카메라가 옷의 색과 움직임의 리듬을 읽습니다.
2. **나만의 무늬를 확인합니다.** 화면 속 실루엣에 패턴이 나타나고, 같은 무늬를 입힌 3D 가방을 확인합니다.
3. **결과를 가져갑니다.** 패턴에 이름을 붙이고 8초 세로 영상을 QR 코드로 받습니다. 체험이 끝나면 다음 관객을 위한 대기 화면으로 돌아갑니다.

개발 서버의 `/?debug=1&mockCamera=1`에서 카메라 시작 → 특징 추출 → 패턴 생성 → 실루엣 → 가방 적용까지 순서대로 확인했습니다. 실제 카메라 없이 영상과 같은 무늬 생성 과정을 따라갈 수 있습니다. QR을 통한 외부 전송은 별도입니다.

**황대겸이 맡은 부분** · 카메라에서 추출한 색과 움직임을 반복 무늬로 바꾸는 패턴 엔진을 구현했습니다. [패턴 생성 코드](src/pattern) · [키오스크 체험](https://visetos.w00.kr)

## 관객의 색이 가방의 어느 부분에 반영되나요?

파란 옷을 입은 관객이 카메라 앞에서 움직일 때, 가방에 입히려면 반복할 수 있는 작은 무늬 한 장을 만들어야 합니다. 비전 모듈이 만든 특징값을 받아 패턴 엔진이 색·간격·모티프를 정하고, 가방 미리보기는 완성된 타일을 표면에 반복해 입힙니다. 황대겸이 담당한 부분은 **특징값에서 타일을 만드는 구간**입니다.

| 패턴 엔진의 단계 | 결정하는 값 | 결과물에서 확인할 부분 |
| --- | --- | --- |
| 특징값으로 패턴 규칙 만들기 | 모티프 종류, 크기, 격자 간격 | 같은 면적 안의 무늬 모양과 밀도 |
| 색과 배치 범위 검사하기 | 색상 형식, 강조색 혼합 범위, 배경과 무늬의 명암 차이 | 관객 색을 반영한 뒤에도 배경 위에 무늬가 구분되는지 |
| 타일 그리기 | 기본·보조 모티프와 반복 배치 | 평면 타일과 3D 가방에 같은 패턴이 나타나는지 |

렌더러는 그린 결과와 함께 격자 간격과 밀도를 메타데이터로 돌려줍니다. 그래서 가방의 인상이 달라졌을 때 입력 특징이 달라졌는지, 패턴 규칙이 달라졌는지를 나눠 살펴볼 수 있습니다. 위 시연은 모의 카메라 입력을 사용해 이 구간을 보여줍니다. [패턴 규칙](src/pattern/grammar.ts) · [색과 배치 범위 검사](src/pattern/guard.ts) · [타일 렌더러](src/pattern/l1.ts)

## 구현에서 살펴볼 점

- **같은 입력을 다시 써도 같은 무늬가 나옵니다.** 세 가지 색과 움직임·리듬을 패턴 생성에 사용합니다. 관객에게서 추출한 색의 혼합 비율은 최대 35%로 제한했습니다.
- **행사장 연결이 끊겨도 체험을 마칠 수 있습니다.** 모델과 폰트를 기기에 두고, 영상 업로드가 실패하면 오프라인 코드를 발급합니다. [오류 상황별 처리](docs/ARCHITECTURE.md)
- **카메라 원본은 저장하지 않습니다.** 특징값과 마스크를 사용해 결과 영상을 만들고, 세션이 끝나면 메모리를 비웁니다. 다섯 모듈이 주고받는 값은 [공통 타입](src/contracts.ts)에 정의했습니다.

## 기능

| ID | 기능 | 상태 |
| --- | --- | --- |
| F-01 | 모션·컬러 특징 추출 (조명 정규화·인물 영역 샘플링) | ✅ |
| F-02 | L1 프로시저럴 패턴 엔진 + Grammar Guard (+ L2 생성AI 배선) | ✅ |
| F-03 | 실시간 실루엣 오버레이 (WebGL 셰이더, 경계 페더링) | ✅ |
| F-04 | 3D 가방 프리뷰 (GLTF + 패턴 UV 텍스처 스왑) | ✅ |
| F-05 | 결과물 전송 — 세로 8초 영상 + QR + 오프라인 코드 폴백 | ✅ |
| F-06 | 공개 결과 페이지 + 굿즈 목업 주문 | ✅ |
| F-07 | 한정판 드랍 페이지 (목업 — 실제 L1 엔진 렌더) | ✅ |
| F-08 | 멤버십 패턴 진화 컨셉 화면 | ✅ |
| F-09 | 운영 대시보드 (토큰 인증) | ✅ |

## 실행

```bash
npm ci && npm run dev        # http://localhost:5173  ← 관객용 무대 (카메라 허용)
```

- `/?debug=1` — 모듈별 디버그 계기판 (버튼 1개 = 모듈 1개 = 계약 핸드오프 1개)
- `/admin.html` — 운영 대시보드 · `/drop.html` 한정판 드랍 · `/membership.html` 멤버십 컨셉
- `/?mockCamera=1` — 카메라 없이 여정 완주 (개발 전용)
- 검증: `npm run typecheck && npm test && npm run build` (CI가 모든 push·PR에서 동일하게 실행)

**데모데이 키오스크**: `npm run build && npm run preview` 후
`chrome --kiosk --autoplay-policy=no-user-gesture-required http://localhost:4173`
카메라는 행사 전 미리 1회 허용. 현장 운영 단축키(Shift+D 데모 모드 / Shift+R 강제 리셋 / Shift+F 폴백 영상)와 수습 절차는 [`docs/OPERATIONS.md`](docs/OPERATIONS.md).

**배포**: CloudFront(HTTPS) → 자체 서버(Node 22, systemd) → Supabase(저장). 재배포는 `scripts/deploy.sh` 한 번. 절차·env는 [`cloud/README.md`](cloud/README.md).

## 아키텍처

```
src/
├─ contracts.ts    ★ 모듈 간 국경 — 변경은 팀 합의 + 리뷰 2인
├─ vision/    A 캡처·세그멘테이션(tasks-vision 로컬)·씨앗 추출
├─ pattern/   B L1 문법 엔진·Grammar Guard·L2 승격 게이트
├─ render/    C WebGL 실루엣 오버레이·GLTF 가방
├─ output/    D 세로 녹화·업로드·재시도 큐·QR
└─ app/       E 상태머신·키오스크 여정·무대 화면·운영 단축키
api/          결과·주문 API (자체 서버·Vercel 겸용 웹 핸들러)
```

| 문서 | 내용 |
| --- | --- |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | 설계 원칙 4 · 상태머신 · ADR 7건 · 성능 예산 · 폴백 매트릭스 |
| [`docs/DEV_SETUP.md`](docs/DEV_SETUP.md) | 모듈 분담 · 협업 규칙 · 걷는 스켈레톤 킥오프 |
| [`docs/OPERATIONS.md`](docs/OPERATIONS.md) | 현장 운영 · 단축키 · 폴백 영상 준비 |
| [`docs/skeleton_v0.html`](docs/skeleton_v0.html) | 이 리포가 태어난 v0 걷는 스켈레톤 (단일 파일 실행 가능) |
| [`docs/DESIGN.md`](docs/DESIGN.md) | 웹 서피스 디자인 토큰 (무대는 비세토스 무드 별도 트랙) |

**스택**: Vite + TypeScript(프레임워크 无) · three.js · MediaPipe tasks-vision(로컬 번들) · MediaRecorder · Supabase · Node 22 자체 서버 + CloudFront

**성능 실측**: 세그멘터 초기화 98ms · 씨앗 추출 ~500ms(예산 1.5s) · L1 타일 ~2ms(예산 0.8s) · 마스크 스트림 65–100fps@720p(예산 24) · 세션 최악 82s(예산 90s)

## 팀 빽빽한하마

| 모듈 | 담당 |
| --- | --- |
| A 비전·캡처 (F-01) | [@woohyun212](https://github.com/woohyun212) (PO) |
| B 패턴 엔진 (F-02) | [@unknownamed](https://github.com/unknownamed) |
| C-1 오버레이 (F-03) | [@jiyeon-BB](https://github.com/jiyeon-BB) |
| C-2 3D 가방 (F-04) | [@tnflawkd3494-web](https://github.com/tnflawkd3494-web) |
| D 결과물·웹 (F-05·06·09) | [@khw04](https://github.com/khw04) |
| E 앱셸·무대·운영 | 공동 |

*걷는 스켈레톤 → 계약 → 모듈 교체식으로 8일간 개발. main은 언제나 데모 가능 상태를 유지했습니다.*
