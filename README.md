# 잔고예보

<img src="images/forecast.webp" width="760" alt="정산 예정일과 고정비를 반영한 30일 잔액 예보"/>

> 정산과 지출을 반영해 앞으로의 잔액을 예측합니다. 소상공인이 자금이 부족해질 날을 미리 확인할 수 있습니다.

> [!NOTE]
> SSAFY 15기 특화 프로젝트(금융, **2위**)의 **쇼케이스 저장소**입니다. 팀 프로젝트라 전체 소스 코드는 공개하지 않고, 제가 작성한 코드 일부와 작업 내용만 정리했습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 프로젝트 | 잔고예보 — 소상공인을 위한 잔액 예보 · 세무 신고 준비 서비스 |
| 팀 | 6인 |
| 담당 | 웹 프론트엔드 |
| 핵심 계산 | 날짜별 예상 잔액 = 현재 잔액 + 해당일까지 예상 입금 − 해당일까지 예상 지출 |
| 기술 | React · TypeScript · Canvas 2D · WebGL |

### 제가 맡은 일

- **잔액 차트와 날짜 선택** — 날짜 카드와 차트의 선택 상태를 연결했습니다.
- **신고 자료 화면** — 신고서 초안 화면과 인증이 필요한 파일 다운로드를 구현했습니다.
- **배경 렌더링 개선** — 지갑을 여닫을 때 배경 필름이 다시 만들어지는 문제를 고쳤습니다.

## 화면

| 로그인 | 맑음 | 흐림 | 비 |
| :-: | :-: | :-: | :-: |
| <img src="images/light-teal-login.png" width="180"/> | <img src="images/light-teal-sunny.png" width="180"/> | <img src="images/light-teal-cloudy.png" width="180"/> | <img src="images/light-teal-rainy.png" width="180"/> |

메인 화면 배경은 Canvas 2D로 그린 맑음·흐림·비 날씨 효과(빛, 김서림, 빗방울, 필름 그레인)입니다.

## 잔액 차트 — 실제 잔액과 예측 잔액을 하나의 차트에

<img src="images/date-selection.gif" width="760" alt="날짜 선택 화면 · 데모 데이터"/>

날짜 카드와 차트의 선택을 연결했습니다. 어느 쪽에서 날짜를 선택해도 같은 날의 잔액이 표시됩니다.

## 인증이 필요한 신고서를 파일로 저장하기

<img src="images/report.webp" width="760" alt="신고서 초안 화면"/>

인증 헤더를 보내고, 401 응답 시 토큰 갱신과 재시도를 거쳐 파일을 Blob으로 받습니다. 서버가 보낸 `filename*`을 우선 읽어 한글 파일명을 사용합니다.

파일명 파싱 테스트에서 한글 이름, 일반 이름, 헤더가 없는 경우를 확인했습니다.

→ [`snippets/client.ts`](snippets/client.ts) (`requestFile`, `fileNameFrom`, `refreshOnce`) · [`snippets/client.file.test.ts`](snippets/client.file.test.ts)

## 문제 해결 — 지갑을 여닫으면 화면이 멈추던 문제

| 펼침 | 접힘 |
| :-: | :-: |
| <img src="images/wallet-open.webp" width="370"/> | <img src="images/wallet-closed.webp" width="370"/> |

### 문제

비가 내리는 화면에서 지갑을 여닫으면 화면 갱신이 잠시 멈췄다가 건너뛰었습니다.

### 원인 — 너비가 바뀔 때마다 배경을 다시 만들었습니다

지갑을 여닫으면 `ResizeObserver`가 차트 크기 변화를 감지합니다. 그때마다 배경 필름의 픽셀을 다시 계산했습니다.

```text
지갑 너비 변경 → 차트 크기 변경 → 필름 재생성
```

### 해결 — 한 번 만든 필름을 다시 사용했습니다

이미 만들었다면 생성을 건너뛰고 기존 필름을 새 크기로 그립니다.

```ts
// 수정 전: 크기가 바뀔 때마다 필름을 생성
film.width = width;
film.height = height;
const grain = filmCtx.createImageData(width, height);

// 수정 후: 생성 여부를 확인해 반복 계산 방지
if (filmMade) return;
filmMade = true;
film.width = width;
film.height = height;
const grain = filmCtx.createImageData(width, height);
```

### 결과

지갑을 네 번 여닫아 비교했을 때 필름 추가 생성 횟수가 **4회 → 0회**로 줄었습니다.

→ [`snippets/windowWeather.ts`](snippets/windowWeather.ts)

## 코드 발췌

| 파일 | 내용 |
| --- | --- |
| [`windowWeather.ts`](snippets/windowWeather.ts) | Canvas 2D 날씨 배경 (비·구름·필름 그레인) 렌더링 |
| [`client.ts`](snippets/client.ts) | 공통 API 클라이언트 — 토큰 갱신 단일화, 인증 파일 다운로드, 한글 파일명 파싱 |
| [`client.file.test.ts`](snippets/client.file.test.ts) | 파일명 파싱 테스트 |

발췌 코드는 원본 저장소의 파일을 그대로 옮긴 것이라 다른 모듈을 import 합니다. 단독으로 빌드되지는 않습니다.
