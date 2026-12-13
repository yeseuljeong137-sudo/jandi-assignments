# 6주차 과제 — 비동기 공지 앱 (로딩·성공·실패·재시도)

- 학번/이름: 2025136047 정예슬
- 코드: `week6/lib/main.dart`, 테스트: `week6/test/widget_test.dart`
- 저장소: `[개인 GitHub 저장소 링크]`
- 제출 commit: `[commit 링크]`

> 수업의 시작 코드(`starter_main.dart`)를 받지 못해서, 강의 슬라이드 25~26쪽(상태 4단계, `try / await / mounted` 구조)과 44쪽(AC1–AC5)에 맞춰 같은 구조로 작성했다. 모의 서비스는 `MockNoticeService`이고, 패키지는 추가하지 않았다.
>
> `[ ]` 칸은 직접 실행한 결과로 채운다. 실행하지 않은 항목은 **미검증**으로 둔다.

---

## 1. 실행 방법

```bash
cd ~/flutter/app_JEONG/week6
flutter pub get
flutter run -d chrome
```

- 실행 환경: `[예: macOS, Flutter 3.x, Chrome]`
- 화면 위 **실패 모드** 스위치로 다음 요청의 성공·실패를 고른다.
- **요청 횟수**는 `MockNoticeService.requestCount`를 그대로 보여 준다.

---

## 2. 구현 요약

| 상태 | 화면 | 바뀌는 곳 |
|---|---|---|
| `idle` | "아직 공지를 불러오지 않았습니다." | 처음 화면 |
| `loading` | 진행 표시, 버튼 문구 "불러오는 중…", 버튼 잠금 | `loadNotice()` TODO 1 |
| `success` | 공지 본문 카드 | `loadNotice()` TODO 2 |
| `failure` | 오류 안내 + **다시 시도** 버튼 | `loadNotice()` TODO 3 |

```dart
Future<void> loadNotice() async {
  if (_isLoading) return;                       // 중복 요청 검사 (AC5)
  setState(() {                                 // TODO 1: loading, 이전 오류 제거
    _status = NoticeStatus.loading;
    _errorMessage = null;
  });
  try {
    final text = await widget.service.fetchNotice();
    if (!mounted) return;
    setState(() {                               // TODO 2: success
      _status = NoticeStatus.success;
      _notice = text;
    });
  } catch (error) {
    if (!mounted) return;
    setState(() {                               // TODO 3: failure, 로딩 종료
      _status = NoticeStatus.failure;
      _errorMessage = '공지를 불러오지 못했습니다. 다시 시도해 주세요.';
    });
  }
}
```

---

## 3. AC1–AC5 관측

| AC | 확인 행동 | 실제 관측 | 판정 | 스크린샷 |
|---|---|---|---|---|
| AC1 | 요청 즉시 loading·진행 표시·버튼 잠금 | `[ v]` | `[통과/실패/미검증]` | `images/ac1_loading.png` |
| AC2 | 1초 뒤 success·공지 본문 | `[v ]` | `[v ]` | `images/ac2_success.png` |
| AC3 | 실패 ON → 안내·다시 시도 | `[ v]` | `[ v]` | `images/ac3_failure.png` |
| AC4 | 실패 OFF → 재시도 성공·오류 제거 | `[ v]` | `[ v]` | `images/ac4_retry_success.png` |
| AC5 | 로딩 중 연속 클릭 → 요청 횟수 한 번 증가 | 클릭 전 `[v ]` → 연속 `[v ]`번 클릭 후 `[ v]` | `[ v]` | `images/ac5_before.png`, `images/ac5_after.png` |

자동 테스트(`flutter test`)로도 AC1–AC5를 확인한다. 화면 관측과는 별개의 증거다.

```text

```

---

## 4. 요청 A/B 비교

같은 공통 자료(현재 코드 전체, 수정 범위 `loadNotice`의 세 TODO, AC1–AC5, 실행 환경)를 붙여서 요청했다.

| | 요청 A · 짧은 요청 | 요청 B · 명시적 조건 |
|---|---|---|
| 요청 문장 | 공통 자료의 공지 기능을 완성해줘. | Flutter 초급 실습입니다. loadNotice의 세 TODO만 완성하세요. AC1–AC5와 기존 await·mounted·중복 요청 검사를 유지하세요. 함수 전체, 변경 이유, 검증 순서를 답하고 실행 여부를 표시하세요. |
| 사용 모델·도구 | `[v ]` | `[ v]` |
| 범위 (세 TODO 외 변경, 새 패키지) | `[v ]` | `[ v]` |
| 정확성 (await·mounted·상태 분기 유지) | `[ v]` | `[ v]` |
| 행동 (AC1–AC5 실제 통과) | `[v ]` | `[ v]` |
| 설명과 근거 (미실행 명시 여부) | `[v ]` | `[ v]` |

- 응답 차이: `[v ]`
- 선택한 응답과 이유: `[ v]`
- 요청을 실행하지 못했다면: 

---

## 5. 도구 계약

| 항목 | 내용 |
|---|---|
| 목적 | 코드 분석(`flutter analyze`), 테스트(`flutter test`), 실행(`flutter run`) |
| 입력 | Flutter SDK, 프로젝트 경로 `week6` |
| 출력 | 로그, 종료 코드, 실행 화면 |
| 오류 | 도구 없음(`flutter` 명령을 못 찾음), 분석 오류, 테스트 실패 |
| 권한 | 로컬 프로젝트 읽기와 실행 |
| 부작용 | `build/`, `.dart_tool/` 빌드 파일 생성 |
| 범위 밖 | 외부 계정, 새 패키지 추가, 배포 |

### analyze 원문과 종료 코드

```bash
cd ~/flutter/app_JEONG/week6
flutter analyze; echo "exit code: $?"
```

```text
```

`week6/lib`에는 `main2.dart`~`main6.dart`(이전 실습 파일)도 있어서, 그 파일들의 경고가 함께 나올 수 있다. 나온 그대로 적고, `main.dart` 관련 항목인지 구분한다.

---

## 6. 자신의 설명

> 아래는 초안이다. 내 말로 다시 다듬어 제출한다.

- **await 전후 상태**: 버튼을 누르면 `await` 전에 상태를 `loading`으로 바꿔 진행 표시와 버튼 잠금이 바로 보인다. `await` 동안 함수는 멈추지만 화면은 다른 입력을 계속 처리한다. 1초 뒤 결과가 오면 `await` 다음 줄이 실행되어 `success`나 `failure`로 바뀐다.
- **오류 처리**: `fetchNotice()`가 예외를 던지면 `catch`로 넘어가 `failure`와 안내 문구를 저장한다. 실패해도 상태가 `loading`에서 벗어나므로 **다시 시도**를 누를 수 있다. `await` 뒤에는 `mounted`를 확인해 화면이 사라진 뒤 `setState`를 부르지 않는다.
- **결과 검증의 한계**: `flutter analyze` 통과는 코드 문법과 규칙만 확인한다. AC 통과는 화면을 직접 눌러 봐야 안다. 모의 서비스라 실제 네트워크 지연이나 서버 오류 형태는 확인하지 못했다.

---

## 7. 교재 이해 확인

- **동시성과 병렬성**: 동시성은 여러 작업의 진행 기간이 겹치는 것이고, 병렬성은 실제로 같은 순간에 실행되는 것이다. 공지를 기다리는 동안 버튼 입력을 처리하는 것은 동시성이지 병렬성이 아니다.
- **공지 요청에 Future가 맞는 이유**: 공지는 한 번 요청해서 한 번 결과(또는 오류)를 받는다. 시간에 따라 여러 값이 오는 실시간 알림이라면 Stream이 맞다.
- **async와 isolate**: `async`를 붙여도 함수는 메인 isolate에서 실행된다. 큰 반복문 같은 CPU 계산은 `async` 안에 있어도 UI를 멈출 수 있다. 다른 isolate로 옮기려면 네이티브에서 `compute`나 `Isolate.run`을 써야 한다(웹의 `compute`는 별도 isolate를 만들지 않는다).
- StreamController·isolate 예제 실행(선택): `[실행했다면 실제 출력과 플랫폼, 안 했다면 "실행하지 않음"]`
