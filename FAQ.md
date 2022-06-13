## SDK 설치가 정상적으로 완료됐는지 확인하고 싶습니다.

- 모바일앱의 경우 웹사이트와 달리 소스가 외부로 공개되지 않아 검수 요청이 불가능합니다.
- SDK 정상 설치 여부를 판단하기 위해 다음과 같은 추가 정보가 필요합니다.
- 정상설치란 아래 3가지가 모두 정상임을 의미합니다.
  1. 앱 프로젝트에 [SDK 설치](./SDK-설치-가이드#sdk-설치-방법) 완료
  2. 앱 초기화시 [SDK 초기화](./API-초기화#sdk-초기화-하기) 완료
  3. 앱 첫 ViewController 의 [viewDidLoad 에서 페이지뷰 API 사용](./페이지-뷰-관련#페이지뷰pageview-수집-방법)

1. 위 [SDK 설치](./SDK-설치-가이드#sdk-설치-방법)와 [SDK 초기화](./API-초기화#sdk-초기화-하기)가 완료된 경우 [SDK 상세정보](./sdk-상태-관련#sdk-상세-정보-확인하기) 결과 값을 첨부해 문의해 주시면 SDK 정상 설치 여부를 판단할수 있습니다.
    1. 주의사항
        1. [SDK 초기화](./API-초기화#sdk-초기화-하기) 메서드 호출 후 이어서 [SDK 상세정보](./sdk-상태-관련#sdk-상세-정보-확인하기) 메서드를 사용할 경우 [SDK 초기화](./API-초기화#sdk-초기화-하기)가 아직 진행중인탓에 [SDK 상세정보](./sdk-상태-관련#sdk-상세-정보-확인하기)를 옳바르게 얻지 못할 수 있습니다.
        2. [SDK 초기화](./API-초기화#sdk-초기화-하기)와 [SDK 상세정보](./sdk-상태-관련#sdk-상세-정보-확인하기)를 연이어 호출할 경우 [추가로 제공하는 메서드의 callback](./API-초기화#-voidconfigurewithcallbackcompletedfailed) 을 이용하시면 정상적으로 결과를 얻을 수 있습니다.

## 데이터 수집이 정상적으로 이루어지는지 확인하고 싶습니다.

1. `분석통계` 화면을 통해 수집 여부 확인하기
  1. [AceCounter](https://www.acecounter.com)에 접속하고 로그인 합니다.
  2. `분석통계 바로가기` 버튼을 선택합니다.
  3. 왼쪽 메뉴에서 `방문자`의 하위메뉴인 `현재접속중인 방문자`를 선택합니다.
  4. `최근 수집` 열에 `페이지 뷰` API를 실행한 시간대가 있는지 확인합니다.

---

## 데이터 수집이 안되는 것 같습니다.

- 데이터 수집이 정상적으로 되고 있지 않다면 다음의 사항을 점검해보세요.

### 1단계: 디버깅 로그 확인하기

- Xcode의 Console 창에 오류 메세지가 없는지 확인합니다.
- 만약 `error` 메시지가 있다면 해당 조치를 취해줍니다.

### 2단계: 필수 정보 확인

- 필수 설정 정보가 올바르게 입력 되었는지 확인합니다.

  1. [AceCounter](https://www.acecounter.com)에 접속합니다.
  2. 로그인 후 `서비스 관리`로 이동합니다.
  3. `분석스크립트`을 선택하여 `GCODE` 를 확인하여 SDK 초기화시 입력한 `GCODE`와 동일한지 확인합니다.
  4. `정보수정/관리` 를 선택하고 하위의 `서비스정보수정` 을 선택하여 표시된 `앱 이름`과 `번들 ID`가 SDK 를 사용하려는 모바일 프로젝트와 동일한지 확인합니다.

### 3단계: 페이지뷰(PageView) 수집 코드 확인

- SDK 연동이 정상적으로 됐다면 `페이지 뷰`가 수집이 되어야 합니다.
- [설치 가이드](./SDK-설치-가이드)를 참조하여 누락된 사항이 있는지 점검해봅니다.

---

## 푸시 알림이 수집되지 않는 것 같습니다.

- [AceCounter](https://www.acecounter.com)의 앱푸시에는 15 ~ 30분 정도 딜레이가 발생할 수 있습니다.
  - 15 ~ 30분 뒤에 재확인 바랍니다.
- [가이드](./딥링크-푸시-관련#푸시)대로 했지만 추가로 문의 할 경우 다음 정보들과 함께 문의 바랍니다.
  - 푸시 테스트에 사용한 json 정보
  - 푸시 알림와 관련된 **UNUserNotificationCenterDelegate** 를 구현한 클래스의 **[푸시 API](./딥링크-푸시-관련#푸시)** 코드가 포함된 정보

---

## Cocoapods 를 이용한 설치 후에 import 과정에 file not found 오류가 발생하는 경우

1. **TARGETS** > **App** > **Build Settings** 화면으로 이동합니다.
2. **Search Paths** > **User Header Search Paths** 에 **Pods** 를 아래 그림과 같이 추가하고 **recusive** 로 지정합니다.

![cocoapods_recursive](./assets/cocoapods_recursive.png)

---

## SDK를 설치하고 앱 배포 또는 validate 검사시 x86_64, i386 오류가 납니다.

- ACE iOS SDK는 앱 배포 또는 아이폰에 빌드시 추가작업이 필요합니다.
  - [ACE iOS SDK는 Universal Build로 fat file 형태로 제공됩니다.](./SDK-설치-가이드#ace-ios-sdk는-universal-build로-fat-file-형태로-제공됩니다) 참고바랍니다.
- `run script`를 앱 타겟에 추가하지 않고 앱을 배포하거나 validate 검사를 하면 아래와 같은 오류가 발생합니다.
- `run script`를 `Build Phases` 가장 하단에 있도록 합니다.

![x86_64_error](./assets/x86_64_error.png)

---

## Apple Crash organizer에 보고된 AceTM 관련 오류 제보하고 싶습니다.

- AceTM 관련 모든 오류를 제보 받습니다.
- 제보된 오류는 빠른 시일 내에 수정하도록 노력 하겠습니다.
- 제보 방법은 다음과 같습니다.

1. Xcode 상단메뉴 > Window > Organizer 실행
2. AceTM 관련 Crash를 선택 후 마우스 오른쪽 클릭 `Show in Finder` 선택

![apple_crash_show_in_finder](./assets/apple_crash_show_in_finder.png)

3. `xccrashpoint`의 파일을 [1:1 문의하기](https://www.acecounter.com/stat/help/help_ask.amz?idx=)의 `1:1문의` 기능을 이용해 첨부파일로 첨부하고 내용 작성 후 제보

![apple_crash_select_crashpoint_file_in_finder](./assets/apple_crash_select_crashpoint_file_in_finder.png)
