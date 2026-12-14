Make와 Zapier에서 자동화 워크플로우를 설정할 때, **생성형 AI 모듈(OpenAI / Anthropic 등)에서 출력(Response Format) 및 조건 분기로 사용할 JSON 구조**와 **워크플로우 전체 데이터 매핑용 JSON**.

실제 자동화 도구에서 JSON Parse 모듈이나 API Response에 복사해서 사용하실 수 있음.

---

### 1. 생성형 AI 모듈 응답용 JSON 스키마 (AI Response JSON)

> Make의 **`JSON Parse` / `OpenAI (Create a Completion - Response Format: JSON)**` 또는 Zapier의 `Formatter (JSON Parse)`에서 AI가 무조건 이 규격으로 응답하도록 설정할 때 사용하는 JSON .

```json
{
  "inquiry_analysis": {
    "category": "예약문의",
    "category_code": "RESERVATION",
    "summary": "내년 1월 15일 방콕 패키지 4인 예약 가능 여부 문의",
    "is_refund": false,
    "urgency": "보통",
    "extracted_intent": {
      "destination": "방콕",
      "pax_count": 4,
      "date": "2027-01-15",
      "key_keywords": ["방콕", "패키지", "예약 가능 여부"]
    }
  }
}

```

* **`category`** 값에 따라 다음 단계의 조건 분기(Router / Path)를 실행합니다:
* `"예약문의"` (또는 `RESERVATION`) ➔ Discord 알림 발송 경로
* `"환불문의"` (또는 `REFUND`) ➔ 환불 안내 이메일 발송 경로



---

### 2. 전체 워크플로우 페이로드 JSON (Full Workflow Payload)

> Make / Zapier 내부에서 트리거부터 액션까지 단계별로 흐르는 전체 데이터 구조.

```json
{
  "trigger": {
    "source": "Google Forms",
    "event_id": "evt_trv_20261214_001",
    "received_at": "2026-12-14T14:30:22+09:00",
    "customer": {
      "name": "홍길동",
      "phone": "010-1234-5678",
      "email": "customer@example.com"
    },
    "raw_inquiry_content": "내년 1월 15일 방콕 패키지 여행 4명 예약 가능한가요? 일정과 가격 문의드립니다."
  },
  "ai_processing": {
    "model_used": "gpt-4o",
    "processed_at": "2026-12-14T14:30:25+09:00",
    "classification": {
      "category": "예약문의",
      "confidence_score": 0.98,
      "summary": "1/15 방콕 패키지 4인 예약 및 요금 문의",
      "key_entity": {
        "location": "방콕",
        "date": "2027-01-15",
        "party_size": 4
      }
    }
  },
  "routing": {
    "branch_taken": "예약문의_경로",
    "condition_matched": "category == '예약문의'"
  },
  "actions": {
    "discord_notification": {
      "executed": true,
      "channel_id": "123456789012345678",
      "message_sent": "🔔 [신규 예약 문의] 홍길동 고객님 / 1/15 방콕 패키지 4인 예약 및 요금 문의 / 문의 원본: '내년 1월 15일 방콕 패키지 여행 4명 예약 가능한가요? 일정과 가격 문의드립니다.'",
      "status": "SUCCESS"
    },
    "email_auto_reply": {
      "executed": false,
      "reason": "조건 불일치 (예약문의 경로 진입)"
    },
    "google_sheets_record": {
      "sheet_id": "1AbCdEfGhIjKlMnOpQrStUvWxYz",
      "row_inserted": 2,
      "status": "SUCCESS"
    }
  }
}

```

---

### 🛠️ Make / Zapier 설정 가이드

1. **AI 프롬프트 설정 시:**
프롬프트 마지막에 아래 지침을 추가.
```text
반드시 다음 JSON 형식으로만 출력:
{
  "category": "예약문의" 또는 "환불문의",
  "summary": "한 줄 요약"
}

```


2. **Make (라우터) / Zapier (Paths) 설정 시:**
* **경로 1 (Discord 발송):** `{{ai_processing.classification.category}}` **Equal to** `예약문의`
* **경로 2 (이메일 발송):** `{{ai_processing.classification.category}}` **Equal to** `환불문의`