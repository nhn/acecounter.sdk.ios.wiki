# 구성

- [IDFA 설정(ATT framework 사용)](<./idfa(att)-관련#idfa-설정att-framework-사용>)
- API 가이드
  - [+ (void)setAdvertisingIdentifier:](<./idfa(att)-관련#-voidsetadvertisingidentifier>)

---

# IDFA 설정([ATT framework](https://developer.apple.com/documentation/apptrackingtransparency?language=objc) 사용)

- [애플 공식 ATT 가이드](https://developer.apple.com/kr/app-store/user-privacy-and-data-use/)에 따라 2021년초 부터는 ATT(AppTrackingTransparency)를 적용해야합니다.
- 수동으로 설정하는 경우
  1. 앱이 시작된 후 사용자가 광고 ID를 제한할 수 있으므로 앱에서 ID 값을 확인해야 할 때마다 수동으로 설정해야합니다.
      - SDK 내부에서는 초기화시 1회만 얻습니다.
- 간단한 ATT 적용 가이드

1. [필수 iOS framework](./home#필수-ios-framework) 에서와 같이 IDFA를 얻는데 필요한 프레임워크를 추가합니다.
2. Information Property List Files(Info.plist)에 `Privacy - Tracking Usage Description` 를 추가하고, Value 는 ATT 알림에 표시할 문구를 작성합니다.
3. 하기 샘플 코드를 참고해 ATT 알림을 통해 사용자로부터 권한을 허용받은뒤 SDK에 IDFA 값을 설정합니다.

```swift
// in swift
import AppTrackingTransparency
import AdSupport
import ACE.ACSDK

ATTrackingManager.requestTrackingAuthorization { (status: ATTrackingManager.AuthorizationStatus) in
  ACSDK.setAdvertisingIdentifier(ASIdentifierManager.shared().advertisingIdentifier.uuidString)
  print("IDFA: \(ASIdentifierManager.shared().advertisingIdentifier.uuidString)")
}
```

```objectivec
// in objc
#import <AdSupport/AdSupport.h>
#import <AppTrackingTransparency/ATTrackingManager.h>
#import <ACE/ACSDK.h>

[ATTrackingManager requestTrackingAuthorizationWithCompletionHandler:^(ATTrackingManagerAuthorizationStatus status) {
  dispatch_queue_t mainQueue = dispatch_get_main_queue();
  dispatch_async(mainQueue, ^{
      [ACSDK setAdvertisingIdentifier:[[[ASIdentifierManager sharedManager] advertisingIdentifier] UUIDString]];
  });

  NSLog(@"IDFA: %@", [[[ASIdentifierManager sharedManager] advertisingIdentifier] UUIDString]);
}];
```

---

# API 가이드

## + (void)setAdvertisingIdentifier:

### 메서드

```objectivec
+ (void)setAdvertisingIdentifier:(NSString * _Nullable)advertisingIdentifier
```

### 매개변수

- advertisingIdentifier: ATTrackingManagerAuthorizationStatus 또는 ATTrackingManager.AuthorizationStatus 가 허용(ATTrackingManagerAuthorizationStatusAuthorized/authorized) 상태일때 IDFA 문자열을 설정하시면 됩니다. (입력하지 않으실 경우, 사용자가 허용하지 않은 것으로 간주합니다.)
