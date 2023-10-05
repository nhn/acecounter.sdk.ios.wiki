- NHN DATA 분석시스템으로 로그 전송을 목적으로 하는 library 입니다.
  - 이후 가이드에서는 library 를 SDK 로 통칭합니다.

## 사용 가능 환경

- swift/objective-c
  - objective-c를 기반으로 작성된 `Static Framework`
  - swift 개발환경에서도 import 해서 사용 가능
    - [framework import 하기](./API-초기화#framework-import-하기)
- 네트워크 연결 필수(오프라인 사용 불가)
- iOS Deployment Target 14.5
- bitcode **no** 로 제공
- SKAdNetwork 리포팅을 위한 연동
  - 미지원
- SDK는 universal 빌드를 이용해 fat file 형태로 제공됩니다.
  - 앱 배포시 x86_64, i386 아키텍처를 제거하는 run script를 사용해야합니다.
  - [ACE iOS SDK는 fat file 형태로 제공됩니다.](./SDK-설치-가이드#ace-ios-sdk는-fat-file-형태로-제공됩니다)

## 필수 iOS framework

- AdSupport.framework
- AppTrackingTransparency.framework
  - 광고 식별자를 얻기 위해 사용

## 방화벽 설정(필수)

- 다음 도메인에 대해 양방향 통신이 가능해야 합니다.
  - https://policy.acecounter.com
  - https://gmb.acecounter.com/mac
  - https://cr.acecounter.com/Mobile
