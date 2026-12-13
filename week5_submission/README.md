# 5주차 과제 — 상태 기능과 작업 컨텍스트

- 학번/이름: 2025136047 정예슬
- 대상 앱: 온디바이스 스마트 약 복용 알리미 (`week13` 프로젝트)
- 상태 기능: 오늘 일정 카드의 **복용 완료 ↔ 복용 취소**

> `[ ]`로 표시한 칸은 명령을 직접 실행한 뒤 결과로 바꿔 주세요.

---

## 제출 설명

| 질문 | 답 |
|---|---|
| 누가 상태를 소유하는가 | `MedicationController`(ChangeNotifier)가 일정 목록 `_schedules`를 소유한다. 화면(`_FirstWindowPageState`)은 컨트롤러를 만들고 해제만 하며, 상태를 직접 바꾸지 않고 `toggleScheduleCompletion()`을 호출한다. |
| AI에게 어떤 자료를 왜 제공했는가 | PRD 5.3절 문장(완료 원터치 체크), `medication_controller.dart`, `home_tab.dart`, AGENTS.md를 제공했다. 기능 기준과 실제 파일 위치, 상태 소유자, 검수 규칙을 AI가 추측하지 않게 하려는 목적이다. (`CONTEXT_PACKET.md`) |
| 실행 증거가 어느 AC를 확인하는가 | 초기 화면은 AC1, 변경 화면은 AC2, 원복 화면은 AC3, 달성도가 목록에서 계산되는 코드는 AC4, `flutter analyze` 결과는 AC7을 확인한다. |
| 다음 수정에 무엇을 다시 읽어야 하는가 | `toggleScheduleCompletion()`의 원복 규칙('점심'이면 pendingNow, 아니면 upcoming)과 `test/widget_test.dart`의 완료 테스트를 다시 읽어야 한다. |

---

## 1. 상태 기능

점심 카드의 **지금 복용 완료**를 누르면 카드가 '복용 완료'로 바뀌고 달성도가 1/3에서 2/3이 된다. **복용 취소하기**를 누르면 원래 상태로 돌아간다.

- 상태 변경: `lib/state/medication_controller.dart` → `toggleScheduleCompletion(String scheduleId)`
- 버튼 연결: `lib/widgets/home_tab.dart` → `PillCard(onToggleCompleted: ...)`
- 결과 안내: `showActionSnackBar()` → "점심 복용 복용을 완료했습니다." / "…복용 완료를 취소했습니다."

---

## 2. 상태 계약

### 원본 상태 (저장하는 값)

| 이름 | 타입 | 초기값 | 바뀌는 곳 |
|---|---|---|---|
| `_schedules` | `List<MedicationSchedule>` | 아침 `completed`, 점심 `pendingNow`, 저녁 `upcoming` | `toggleScheduleCompletion()`, `addMedicationFromScan()`, `resetDemoData()` |
| `MedicationSchedule.status` | `MedicationStatus` | 일정마다 위와 같음 | `copyWith(status: ...)`로 새 객체를 만들어 교체 |

### 계산값 (저장하지 않고 원본에서 계산)

| 이름 | 계산식 | 화면 |
|---|---|---|
| `completedCount` | `_schedules`에서 `status == completed`인 개수 | 홈 달성도 숫자, 일정 탭 필터 |
| `totalCount` | `_schedules.length` | "/ 3회 복용" |
| `completionRatio` | `completedCount / totalCount` (0이면 0) | 달성도 막대 |
| `filteredSchedules` | 필터에 맞는 일정만 고름 | 일정 탭 목록 |

달성도 숫자와 막대는 따로 저장하지 않는다. 일정 상태 하나만 바꾸면 계산값이 함께 바뀐다(AC4).

### 상태 흐름도 (이벤트 → 상태 → UI)

```mermaid
flowchart LR
  A["사용자: '지금 복용 완료' 탭"] --> B["home_tab.dart<br/>onToggleCompleted"]
  B --> C["MedicationController<br/>toggleScheduleCompletion('lunch')"]
  C --> D["_schedules[점심].status<br/>pendingNow → completed"]
  D --> E["notifyListeners()"]
  E --> F["AnimatedBuilder 다시 그림"]
  F --> G["점심 카드: '복용 완료' + 취소선"]
  F --> H["completedCount 1 → 2<br/>달성도 2/3"]
  B --> I["SnackBar 안내"]
  G -. "'복용 취소하기' 탭" .-> C
```

---

## 3. 프로젝트 컨텍스트 지도

| 파일 | 역할 | 화면 | 상태·데이터 |
|---|---|---|---|
| `lib/main.dart` | 앱 시작 | - | - |
| `lib/window.dart` | 앱 껍데기, 컨트롤러 생성·해제, 탭 전환 | 상단 바, 하단 탭 | 컨트롤러 소유 (`initState`/`dispose`) |
| `lib/state/medication_controller.dart` | 상태 보관과 변경 | - | `_schedules`, `completedCount`, `toggleScheduleCompletion()` |
| `lib/models/medication.dart` | 데이터 모양 | - | `MedicationSchedule`, `MedicationStatus` |
| `lib/widgets/home_tab.dart` | 홈 화면, 버튼과 컨트롤러 연결 | 달성도 카드, 오늘의 복약 일정 | `completedCount`, `totalCount`, `completionRatio` 읽기 |
| `lib/widgets/pill_card.dart` | 일정 카드 하나 | 카드, 완료/취소 버튼 | `schedule.status` 읽기 |
| `lib/widgets/schedule_tab.dart` | 전체 일정, 필터 | 복용 일정 탭 | `filteredSchedules` 읽기 |
| `test/widget_test.dart` | 검증 | - | 완료 토글 단위 테스트, 위젯 테스트 |

---

## 4. 실행 증거

| 증거 | 확인하는 AC | 내용 |
|---|---|---|
| ![초기](images/01_initial.jpg) | AC1 | 초기 화면: 달성도 **1/3**, 점심 카드에 '지금 복용 완료' 버튼 |
| ![변경](images/02_changed.jpg) | AC2 | 변경 화면: 점심 카드가 '복용 완료'로 바뀌고 달성도 **2/3**, 안내 메시지 표시 |
| `[images/03_reverted.jpg]` | AC3 | 원복 화면: '복용 취소하기'를 눌러 달성도가 **1/3**으로, 점심 카드가 '지금 복용 완료'로 돌아옴 `[캡처해서 넣기]` |

### flutter analyze

```text
[flutter analyze 결과를 그대로 붙여 넣기]
```

### Git commit

- 저장소: `[저장소 링크]`
- commit id: `[ ]`
- 메시지: `feat: document state and task context`

---

## 인수 조건 확인

| AC | 확인 | 근거 |
|---|---|---|
| AC1 초기값과 첫 화면 일치 | ✅ | 초기 `_schedules`의 완료 1개 = 화면 1/3 (`01_initial.jpg`) |
| AC2 입력 한 번에 상태와 화면이 함께 바뀜 | ✅ | 한 번 탭 → status completed, 카드와 2/3 동시 변경 (`02_changed.jpg`) |
| AC3 역동작으로 값과 화면이 함께 원복 | `[v ]` | 원복 캡처 후 체크. 점심은 `pendingNow`로 돌아와 초기값과 같다. 아침은 취소하면 초기값(`completed`)이 아니라 `upcoming`이 되므로, 원복 확인은 점심 카드로 한다. |
| AC4 계산값을 따로 저장하지 않음 | ✅ | `completedCount`, `completionRatio`는 getter로 계산 |
| AC5 맥락의 파일·제약·AC가 실제 프로젝트와 일치 | ✅ | 위 컨텍스트 지도의 파일 경로가 실제 `week13/lib`와 같음 |
| AC6 두 요청을 실제 관찰로 비교 | `[ ]` | `PROMPT_COMPARISON.md` 참고. 아직 실행하지 않은 항목은 미확인으로 표시 |
| AC7 기능·문서·화면·분석이 같은 기능을 가리킴 | `[ v]` | analyze와 commit을 채운 뒤 체크 |
