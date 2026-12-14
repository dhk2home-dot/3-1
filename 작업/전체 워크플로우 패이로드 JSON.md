# Make 고객 문의 워크플로우 데이터 구조

> 기준: 최종 파일 `3-1-Make.blueprint.json`. 아래 값은 구조 설명용 예시이며, 실제 고객·계정·채널 정보를 포함하지 않는다. 이메일 발송은 제외되어 있다.

## 1. 트리거 입력

Google Forms 응답이 Google Sheets 응답 시트에 새 행으로 추가되면 Make의 `Google Sheets > Watch Rows`가 실행된다.

```json
{
  "timestamp": "2026-12-14 10:00:00",
  "name": "가상 고객",
  "email": "customer@example.invalid",
  "content": "여행 상품 예약 가능 여부를 문의합니다."
}
```

## 2. AI 응답 형식

Make AI는 응답 행의 이름, 이메일, 문의 내용을 사용해 아래 구조의 JSON을 반환한다. `category`는 `긴급`, `예약`, `환불`, `일정`, `기타` 중 하나다.

```json
{
  "title": "문의 핵심 제목",
  "author": "가상 고객 / customer@example.invalid",
  "content": "문의 핵심 내용 요약",
  "category": "예약"
}
```

`JSON > Parse JSON` 모듈이 AI 응답을 파싱한 뒤 다음 단계의 분기와 Discord 메시지에서 사용한다.

## 3. 분기와 후속 동작

| 분기 조건 | Discord 대상 |
|---|---|
| 분류가 `긴급` 또는 `환불` | 긴급 채널 |
| 분류가 `예약` 또는 `일정` | 운영 채널 |
| 나머지 (`기타`) | 일반 채널 |

Discord 메시지는 AI가 생성한 제목, 요약 내용, 작성자 값을 사용한다. 블루프린트에는 이메일 발송, 분류 결과의 응답 시트 기록, 필수값 검증 모듈이 없다.
