# 스마트요양병원 관제 시스템 — 백엔드

> **산학 프로젝트** · 3인 팀(프론트엔드 2, 백엔드 1) · 2026.07.17 – 2026.07.31
> 팀 저장소: [HaJeong-K/smart-hospital-dashboard](https://github.com/HaJeong-K/smart-hospital-dashboard)
> **내 역할: 백엔드 단독** — FastAPI + SQLite 서버를 새로 만들고, 관제 대시보드·관리자 앱과 실제로 연동

60GHz mmWave 레이더 센서가 감지한 **낙상 · 호흡이상 · 움직임없음 · 센서오류** 이벤트를 받아 저장하고,
요양병원 층별 평면도 대시보드에 실시간으로 띄우는 관제 시스템의 서버를 만들었습니다.

<br>

## 시스템 구조

```mermaid
flowchart LR
    S["가상 센서<br/>dummy-sensor"]
    A["관리자 앱<br/>admin · 5174"]
    F["관제 대시보드<br/>frontend · 5173"]
    B["FastAPI 서버<br/>backend · 8000"]
    D[("SQLite<br/>hospital.db")]

    A -- "PUT /hospital<br/>구조 저장" --> B
    S -- "POST /events/ingest<br/>이벤트 전송" --> B
    S -- "GET /hospital<br/>10초마다 구역 목록 갱신" --> B
    F -- "GET /hospital<br/>3초 폴링" --> B
    F -- "GET /events?since_id=<br/>1초 폴링" --> B
    B -- "읽기 / 쓰기" --> D
```

- **관리자 앱**에서 층·호실·구역 구조를 편집하면 서버에 통째로 저장되고, **대시보드**가 폴링으로 가져가 자동 반영됩니다.
- **센서**는 이벤트를 한 건씩 서버에 보내고, 대시보드는 마지막으로 받은 이벤트 이후의 것만 가져가 알람으로 띄웁니다.

<br>

## 이벤트가 화면에 뜨기까지

```mermaid
sequenceDiagram
    participant S as 센서
    participant B as FastAPI
    participant DB as SQLite
    participant F as 대시보드

    S->>B: POST /events/ingest (floor, room, zone, alarm_type)
    B->>B: Pydantic 검증 (필수값 누락 시 422)
    B->>DB: INSERT sensor_events
    B-->>S: 200 OK (id: 1016)

    loop 1초마다
        F->>B: GET /events?since_id=1015
        B->>DB: SELECT ... WHERE id > 1015 ORDER BY id
        B-->>F: [ {id: 1016, alarm_type: "fall", ...} ]
        F->>F: since_id를 1016으로 갱신, 해당 구역에 알람 표시
    end
```

<br>

## DB 설계

```mermaid
erDiagram
    hospital_structure {
        string id PK "hospital-001 고정"
        json data "병원·건물·층·호실·구역 구조 전체"
        datetime updated_at "수정 시 자동 갱신"
    }
    sensor_events {
        int id PK "자동 증가, 폴링 커서로 사용"
        string floor_id "인덱스"
        string room_id
        string zone_id
        string alarm_type "fall / breath / inactivity / sensor"
        datetime created_at "인덱스"
    }
```

두 테이블은 성격이 완전히 다르게 설계했습니다.

| | `hospital_structure` | `sensor_events` |
|---|---|---|
| 역할 | 병원 구조 **스냅샷** | 센서 이벤트 **로그** |
| 행 개수 | 항상 최대 1개 | 이벤트마다 계속 누적 |
| 쓰기 방식 | PUT으로 전체 교체(upsert) | POST로 추가만 (수정·삭제 없음) |
| 읽는 방식 | 매번 전체를 다시 조회 | `since_id` 이후 새 이벤트만 조회 |

**구조를 JSON 한 컬럼에 저장한 이유**
평면도 구조는 캔버스 좌표(폴리곤, 벽, 문)까지 포함해 여러 단계로 깊게 중첩되어 있고, 2주 안에 프론트 화면이 계속 바뀌는 상황이었습니다.
이걸 정규화된 여러 테이블로 쪼개면 프론트가 바뀔 때마다 스키마도 같이 바꿔야 해서, 관리자 앱의 `hospital` 객체를 그대로 저장하는 방식을 택했습니다.
대신 서버에서 구조 검증을 하지 않는다는 한계가 있습니다(아래 "한계와 다음 단계" 참고).

**FK가 없는 이유**
이벤트의 `floor_id` / `room_id` / `zone_id`는 구조 JSON 안의 id와 **문자열로** 매칭됩니다. 구조가 JSON 한 덩어리라 FK를 걸 대상 테이블이 없기 때문입니다.

<br>

## API

| Method | Path | 설명 |
|---|---|---|
| `GET` | `/health` | 서버·DB 상태 확인 |
| `GET` | `/hospital` | 병원 구조 조회 (아직 저장 전이면 `204 No Content`) |
| `PUT` | `/hospital` | 병원 구조 전체 저장 (단일 행 upsert) |
| `POST` | `/events/ingest` | 센서 이벤트 1건 기록 |
| `GET` | `/events?since_id=&limit=` | `since_id`보다 큰 이벤트만 오름차순 조회 (기본 50건) |
| `GET` | `/events/max-id` | 현재 최대 이벤트 id (대시보드 커서 리셋 판단용) |

<details>
<summary><b>POST /events/ingest 요청·응답 예시</b></summary>

**요청**
```json
{
  "floor_id": "1F",
  "room_id": "101",
  "zone_id": "101__area",
  "alarm_type": "fall"
}
```

**응답 200**
```json
{
  "id": 1016,
  "floor_id": "1F",
  "room_id": "101",
  "zone_id": "101__area",
  "alarm_type": "fall",
  "created_at": "2026-07-30T08:23:51"
}
```

**응답 422** (필수값 누락)
```json
{
  "detail": [
    { "type": "missing", "loc": ["body", "room_id"], "msg": "Field required" }
  ]
}
```
</details>

> 평면도·로고 이미지 업로드(`POST /upload/image`)는 팀원이 추가한 API라 위 목록에서 뺐습니다.

<br>

## 내가 직접 한 것

- **FastAPI + SQLite 서버 신규 구축**
  `config` / `database` / `models` / `schemas` / `routers` 구조로 나누고, CORS 설정과 서버 시작 시 테이블 자동 생성까지 구성
- **병원 구조 API** (`GET` · `PUT /hospital`)와 **센서 이벤트 API** (`POST /events/ingest`, `GET /events`) 구현
- **`since_id` 커서 기반 증분 조회 설계**
  대시보드가 1초마다 폴링할 때 전체 이력을 매번 다시 받지 않고, 마지막으로 본 id 이후의 새 이벤트만 가져가도록 설계
- **가상 센서(dummy-sensor) 제작**
  실제 장비 없이 1~3층 전 구역에서 무작위 알람을 발생시켜 전체 흐름을 시연할 수 있게 함.
  구역 목록은 `GET /hospital`로 실제 저장된 구조를 받아 쓰기 때문에, 관리자 앱에서 층·방을 추가하면 자동으로 센서 후보에 들어감
- **백엔드 개발 문서 8종 작성**
  라이브러리, 빌드 환경, DB 스키마, DB 접속정보 관리 방침, 코드 아카이빙, Floor Editor 데이터 흐름, 가상 센서 사용법, API 명세서

<br>

## 트러블슈팅

### 이벤트는 들어가는데 대시보드에 알람이 안 뜸

| | |
|---|---|
| **증상** | 가상 센서가 이벤트를 정상적으로 보내고 DB에도 저장되는데, 대시보드에 알람이 하나도 안 뜸 |
| **원인** | 센서의 기본 구역 목록에 있던 `room_id` / `zone_id`가 프론트 시드 데이터의 실제 id와 형식이 달랐음 (`2F-room-toilet` vs `toilet-1f`). 대시보드는 모르는 위치의 이벤트를 에러 없이 조용히 무시하고 있었음 |
| **해결** | 기본 구역 목록을 프론트 시드 데이터의 실제 id에 맞추고, 평소에는 `GET /hospital`로 **지금 실제로 저장된 구조**를 받아 그 안의 id만 쓰도록 변경 |
| **배운 점** | 시스템 사이를 문자열 id로만 잇고 있으면, 한쪽만 바뀌어도 에러 없이 조용히 깨진다. 이후 `alarm_type`도 정해진 값만 받도록 서버에서 검증하는 개선으로 이어짐 |

### 시연할 때 알람이 너무 빨리 몰아침

시연 피드백을 받고 가상 센서의 발생 주기를 1초에서 3초로 늘림.

<br>

## 최종 점검 때 보강된 부분

팀 최종 점검(07.30)에서 백엔드에 추가된 개선 사항입니다. 운영 환경에서 생길 수 있는 문제들이라 정리해 두었습니다.

| 문제 | 개선 |
|---|---|
| SQLite 동시 쓰기 시 `database is locked`로 즉시 실패 | **WAL 모드** + `busy_timeout` 5초 |
| 이벤트 저장 실패 시 로그 없이 500만 반환 (낙상 이벤트가 사라져도 아무도 모름) | `rollback` + 에러 로그 + `503 재전송 필요` 응답 |
| `/health`가 DB 상태와 상관없이 항상 `ok` | `SELECT 1`로 실제 DB를 확인, 실패 시 503 |
| 오타 난 `alarm_type`도 그대로 저장돼 알람 누락 | Pydantic `Literal`로 4가지 값만 허용, 그 외는 422 |
| DB를 다시 만들면 대시보드 커서가 실제 최대 id보다 커져서 새 이벤트를 영원히 못 받음 | `GET /events/max-id` 추가, 대시보드가 비교해서 커서 리셋 |
| 서버 실행 위치에 따라 DB 파일이 다른 곳에 새로 생김 | DB 경로를 절대경로로 고정 |

<br>

## 한계와 다음 단계

| 지금 | 다음 단계 |
|---|---|
| 인증 없음 (데모 단계, 사측 담당으로 합의) | 인증 미들웨어(JWT 등) |
| 1초 폴링 — 화면이 늘수록 요청 수가 그대로 늘어남 | WebSocket / SSE로 서버 푸시 |
| `sensor_events`가 정리 없이 계속 쌓임 | 보관 기간 정책, 오래된 이벤트 아카이빙 |
| `PUT /hospital`은 구조 검증 없이 저장 | Pydantic 모델로 구조 검증 |
| 마이그레이션 도구 없음 (컬럼을 바꾸려면 DB 재생성) | Alembic 도입 |
| 로컬 SQLite | PostgreSQL + 클라우드 배포 (EC2 / RDS) |

<br>

## 기술 스택

`Python` `FastAPI` `SQLAlchemy 2.0` `Pydantic v2` `SQLite` `Uvicorn` `requests`
