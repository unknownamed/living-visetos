# 리빙 비세토스 (Living Visetos)

카메라 앞에서 움직이면 관객의 색과 리듬이 패턴으로 바뀌고, 그 패턴을 3D 가방에 입혀 QR 코드로 가져가는 무인 키오스크입니다. 행사장에서 관객이 90초 안에 혼자 체험을 마치도록 만들었습니다.

<img src="docs/demo/walkthrough.gif" width="300" alt="카메라 사용에 동의하면 색과 움직임으로 만든 패턴이 3D 가방에 입혀지고, 이름을 지어 결과를 받는 화면">

카메라 대신 모의 입력으로 녹화했습니다. [체험 흐름 시연 영상](https://cdn.jsdelivr.net/gh/unknownamed/living-visetos@5cf0779858bff09a324719a52f37e77f9ff09642/docs/demo/walkthrough.mp4)

<img src="docs/images/stage-attract.jpg" width="180" alt="대기 화면"> <img src="docs/images/stage-transform.jpg" width="180" alt="패턴을 짓는 중 화면"> <img src="docs/images/stage-qr.jpg" width="180" alt="결과를 전달하는 QR 화면">

`TypeScript` · `Vite` · `three.js` · `MediaPipe` · `Node.js` · `Supabase`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026년 8월 (첫 커밋 8월 13일, 행사 8월 25일) |
| 형태 | 해커톤 팀 프로젝트 5명 |
| 행사 | 멋쟁이사자처럼 대학 14기 중앙 해커톤(코엑스 마곡), 창원대 팀 빽빽한하마. 미수상 |
| 맡은 부분 | 패턴 엔진 (카메라 특징값 → 반복 무늬 타일) |

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 색·움직임 추출 | 조명을 보정하고 인물 영역에서 색과 움직임을 읽습니다. |
| 패턴 엔진 | 추출한 값으로 모티프와 격자를 정해 반복 무늬 타일을 만듭니다. |
| 실루엣 오버레이 | 화면 속 실루엣에 패턴을 WebGL 셰이더로 입힙니다. |
| 3D 가방 미리보기 | GLTF 가방 표면에 같은 패턴을 반복해 입힙니다. |
| 결과 전달 | 8초 세로 영상을 만들고 QR 코드로 전달하며, 업로드가 실패하면 오프라인 코드를 발급합니다. |
| 결과·주문 페이지 | 공개 결과 페이지, 굿즈 목업 주문, 한정판 드랍 페이지, 멤버십 컨셉 화면, 운영 대시보드가 있습니다. |

## 내가 한 일

패턴 엔진(`src/pattern`)을 구현했습니다. 비전 모듈이 넘긴 특징값을 받아 모티프 종류·크기·격자 간격을 정하고, 색과 명암 범위를 검사한 뒤 타일을 그립니다. 같은 입력은 항상 같은 무늬가 나오도록 난수를 고정했고, 관객 색을 섞는 비율은 최대 35%로 제한했습니다. 렌더러는 격자 간격과 밀도를 메타데이터로 함께 돌려줍니다.

- [패턴 엔진 구현](https://github.com/unknownamed/living-visetos/commit/01444da) (8월 17일): 패턴 규칙, 색·배치 검사, 모티프, 타일 렌더러, 테스트
- [코드 리뷰 반영](https://github.com/unknownamed/living-visetos/commit/812885e) (8월 19일): 격자 각도 제거, 강조색 교대 배치, 생성형 AI 패턴 경로에도 같은 검사 적용
- [레거시 별칭 정리](https://github.com/unknownamed/living-visetos/commit/c72098f) (8월 19일)

코드: [규칙](src/pattern/grammar.ts) · [범위 검사](src/pattern/guard.ts) · [타일 렌더러](src/pattern/l1.ts) · [테스트](test/pattern.test.ts)

## 실행 방법

Node.js 22.6 이상이 필요합니다. 아래 검사는 Node.js 24에서 모두 통과했습니다.

```sh
npm ci
npm run typecheck
npm test          # 57개 통과 (패턴 엔진 테스트 37개 포함)
npm run build
npm run dev       # http://localhost:5173
```

- `/?debug=1&mockCamera=1` : 카메라 없이 모듈별 흐름을 확인합니다. 개발 서버가 이 주소에서 응답하는 것까지 확인했습니다.
- `/admin.html`, `/drop.html`, `/membership.html` : 운영 대시보드, 한정판 드랍, 멤버십 화면입니다.
- 키오스크 실행과 현장 운영 방법은 [docs/OPERATIONS.md](docs/OPERATIONS.md)에 있습니다.

## 구조

```text
src/
├─ contracts.ts   모듈 사이에서 주고받는 공통 타입
├─ vision/        카메라 캡처, 인물 분할, 특징 추출
├─ pattern/       패턴 엔진 (L1 문법, 범위 검사, 생성형 AI 연결)
├─ render/        WebGL 실루엣 오버레이, 3D 가방
├─ output/        세로 녹화, 업로드, 재시도 큐, QR
└─ app/           상태 머신, 키오스크 화면, 운영 단축키
api/              결과·주문 API
docs/             설계, 현장 운영, 디자인 문서
```

## 참고

- 팀원: [@woohyun212](https://github.com/woohyun212) (비전·캡처), [@jiyeon-BB](https://github.com/jiyeon-BB) (오버레이), [@tnflawkd3494-web](https://github.com/tnflawkd3494-web) (3D 가방), [@khw04](https://github.com/khw04) (결과·웹)
- 행사 안내: [멋쟁이사자처럼 대학 14기 중앙 해커톤](https://coexmagok.co.kr/exhibitions/멋쟁이사자처럼-대학-14기-중앙-해커톤/)
- 설계 문서: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
