# CONTEXT_PACKET — 복용 완료 ↔ 복용 취소

AI에게 이 기능을 맡기거나 고치게 할 때 함께 주는 작업 맥락이다.

## 1. 목표

오늘 일정 카드에서 버튼 한 번으로 복용 완료와 취소를 오가고, 달성도 숫자와 막대가 함께 바뀌게 한다.

## 2. 현재 코드

| 위치 | 내용 |
|---|---|
| `week13/lib/state/medication_controller.dart` | `MedicationController`가 `_schedules`를 소유. `toggleScheduleCompletion(String scheduleId)`가 상태를 바꾸고 `notifyListeners()` 호출 |
| 같은 파일 getter | `completedCount`, `totalCount`, `completionRatio`, `filteredSchedules` |
| `week13/lib/models/medication.dart` | `MedicationStatus { completed, pendingNow, upcoming }`, `MedicationSchedule.copyWith()` |
| `week13/lib/widgets/home_tab.dart` | `PillCard(onToggleCompleted: ...)`에서 토글 호출 후 `showActionSnackBar()` |
| `week13/lib/window.dart` | `_FirstWindowPageState`가 컨트롤러 생성(`initState`)과 해제(`dispose`), `AnimatedBuilder`로 다시 그림 |
| `week13/test/widget_test.dart` | `toggles schedule completion and updates progress` 단위 테스트 |

## 3. 근거

- PRD 5.3절: "오늘 먹어야 할 약 목록 표시 및 '복용 완료' 원터치 체크 기능"
- 초기 데이터: 아침 `completed`, 점심 `pendingNow`, 저녁 `upcoming` → 달성도 1/3
- 기존 테스트: 점심 토글 후 `completedCount == 2`, 아침 토글 후 `completedCount == 1`

## 4. 제약

- 외부 상태관리 패키지, 서버, 비동기 기능을 쓰지 않는다. `ChangeNotifier`만 쓴다.
- import는 `package:material_ui/material_ui.dart`를 쓴다.
- 계산 가능한 값(완료 수, 비율)은 따로 저장하지 않는다.
- AGENTS.md 규칙: 구현 후 `dart analyze`, `dart format`, `flutter test`로 검수하고, 남은 개선 항목이 0개가 될 때까지 반복해 `.agents/review_log.md`에 기록한다.
- 스킬: `.agents/skills/effective-dart-vibe/SKILL.md` (Effective Dart 규칙)

## 5. 인수 조건

- AC1: 첫 화면 달성도가 1/3이고 점심 카드에 '지금 복용 완료'가 보인다.
- AC2: '지금 복용 완료'를 한 번 누르면 점심 status가 `completed`가 되고, 카드와 달성도(2/3)가 함께 바뀐다.
- AC3: '복용 취소하기'를 누르면 점심 status가 `pendingNow`로 돌아오고, 화면도 1/3으로 돌아온다.
- AC4: `completedCount`와 `completionRatio`는 getter로만 계산한다.

## 6. 검증

| 방법 | 명령 또는 행동 | 기대 결과 |
|---|---|---|
| 정적 분석 | `flutter analyze` | `No issues found!` |
| 테스트 | `flutter test` | 완료 토글 테스트 통과 |
| 수동 확인 | 앱 실행 → 점심 '지금 복용 완료' → '복용 취소하기' | 1/3 → 2/3 → 1/3, 캡처 3장 |
