## Q : 데이터 수집이 정상적으로 이루어지는지 확인하고 싶습니다.

- SDK 를 정상적으로 설치 후 수집 여부 확인하기

  1. [AceCounter](https://www.acecounter.com)에 접속하고 로그인 합니다.
  2. `분석통계바로가기` 버튼을 선택합니다.
  3. 왼쪽 메뉴에서 `방문자`의 하위메뉴인 `현재접속중인 방문자`를 선택합니다.
  4. `최근 수집` 열에 `페이지 뷰` API를 실행한 시간대가 있는지 확인합니다.

---

## Q : 데이터 수집이 안되는 것 같습니다.

- 데이터 수집이 정상적으로 되고 있지 않다면 다음의 사항을 점검해보세요.

### 1단계 : 디버깅 로그 확인하기

- Xcode의 Console 창에 오류 메세지가 없는지 확인합니다.
- 만약 `error`메시지가 있다면 해당 조치를 취해줍니다.

### 2단계 : 필수 정보 확인

- 필수 설정 정보가 올바르게 입력 되었는지 확인합니다.

  1. [AceCounter](https://www.acecounter.com)에 접속합니다.
  2. 로그인 후 `서비스 관리`로 이동합니다.
  3. `분석스크립트`을 선택하여 `iOS테스트 의 GCODE` 를 확인하여 SDK 초기화시 입력한 GCODE와 동일한지 확인합니다.
  4. `정보수정/관리` 를 선택하고 하위의 `서비스정보수정` 을 선택하여 표시된 `앱 이름`과 `번들 ID`가 SDK 를 사용하려는 모바일 프로젝트와 동일한지 확인합니다.

### 3단계 : 페이지뷰(PageView) 수집 코드 확인

- SDK 연동이 정상적으로 됐다면 `페이지 뷰`가 수집이 되어야 합니다.
- [설치 가이드](./SDK-설치-가이드)를 참조하여 누락된 사항이 있는지 점검해봅니다.

---

## Q : SDK를 설치하고 앱 배포 또는 validate 검사시 x86_64, i386 오류가 납니다.

- ACE iOS SDK는 앱 배포 또는 아이폰에 빌드시 추가작업이 필요합니다.
  - [ACE iOS SDK는 Universal Build로 fat file 형태로 제공됩니다.](./SDK-설치-가이드#ace-ios-sdk는-universal-build로-fat-file-형태로-제공됩니다) 참고바랍니다.
- `run script`를 앱 타겟에 추가하지 않고 앱을 배포하거나 validate 검사를 하면 아래와 같은 오류가 발생합니다.
- `run script`를 `Build Phases` 가장 하단에 있도록 합니다.

![x86_64_error](./assets/x86_64_error.png)

---

## Q : 테스트시 테스트 폰 또는 특정 단말기의 수집 여부를 확인 하고 싶습니다.

- 몇가지 추가 정보와 함께 수집 확인 요청을 고객센터를 통해서 문의를 주시면 확인해드립니다.
  1. SDK 정상 설치 후 실행시 Xcode 콘솔창에 `AceSDK Info:cid: 1540533613943671925` 와 같이 출력 됩니다.
  2. 발급 받은 sid와 함께 1번의 cid 값 그리고 실행한 날짜와 시간을 알려주시기 바랍니다.

---

## Q : Apple Crash organizer에 보고된 AceTM 관련 오류 제보를 하고 싶습니다.

- AceTM 관련 모든 오류를 제보 받습니다.
- 제보된 오류는 빠른 시일 내에 수정하도록 노력 하겠습니다.
- 제보 방법은 다음과 같습니다.

1. Xcode 상단메뉴 > Window > Organizer 실행
2. AceTM 관련 Crash를 선택 후 마우스 오른쪽 클릭 `Show in Finder` 선택

![apple_crash_show_in_finder](./assets/apple_crash_show_in_finder.png)

3. `xccrashpoint`의 파일을 [1:1 문의하기](https://www.acecounter.com/stat/help/help_ask.amz?idx=)의 `1:1문의` 기능을 이용해 첨부파일로 첨부하고 내용 작성 후 제보

![apple_crash_select_crashpoint_file_in_finder](./assets/apple_crash_select_crashpoint_file_in_finder.png)
