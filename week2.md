1. 개발환경 체크리스트
[v] git --version이 실행된다. → [git version 결과]
[v] flutter --version이 실행된다. → [Flutter 버전 결과]
[v] flutter doctor -v에서 Android 개발에 필요한 상태를 설명할 수 있다.
[v] flutter devices에서 사용한 실행 대상을 확인했다.

Android 개발 상태: Android toolchain 항목이 ✓로 표시되어 Android SDK와 라이선스가 준비된 상태다.

경고 판단: Xcode가 설치되지 않아 iOS·macOS 항목에 경고가 있다. 오늘은 Android로 실행하므로 관련이 없다.

2. 첫 앱 실행
항목	      내용
프로젝트 이름	week2
바꾼 문구	lib/main.dart 13행 Text('저는예민하지않아요!')
실행 명령	flutter run -d emulator-5554
device    emulator-5554
실행 시각	2026-09-07 


3. GitHub 저장소와 첫 commit
항목	내용
본인 소유 저장소	https://github.com/yeseuljeong137-sudo/prd
commit id	0f78365
commit 메시지	first commit
화면과 코드 일치	이 commit의 Week2/lib/main.dart에 화면과 같은 문구 '저는예민하지않아요!'가 있다.

4. 학습기록
항목	작성 내용
목표	Android 에뮬레이터에서 week2 앱을 실행해, 내가 바꾼 문구 '저는예민하지않아요!'가 화면에 뜨는지 확인하려 했다.
관찰	flutter doctor -v에서 Android toolchain은 ✓였고, Xcode가 없다는 경고가 떴다.
원인	Android SDK와 에뮬레이터가 연결되어 있어 Android 실행이 가능했고, Xcode 경고는 iOS에만 해당했다.
행동	main.dart의 문구를 바꾸고 flutter run -d emulator-5554로 다시 실행했다.
결과	기본 카운터 화면 대신 '저는예민하지않아요!'가 화면 가운데에 보였다.
다음	3주차 전에 실제 휴대폰을 USB로 연결해 flutter devices에 뜨는지 확인한다.