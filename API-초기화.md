# 구성

- [framework import 하기](./API-초기화#framework-import-%ED%95%98%EA%B8%B0)
- [SDK 초기화 하기](./API-초기화#sdk-초기화-하기)
- API 가이드
  - [+ (void)configure:(AceConfiguration \* \_Nonnull)config;](./API-초기화#-voidconfigureaceconfiguration--_nonnullconfig)

---

# framework import 하기

```swift
// in swift
import AceTM.ACSDK
```

```objectivec
// in objc
#import <AceTM/ACSDK.h>
```

---

# SDK 초기화 하기

- SDK 를 ACE Counter 에서 할당 받은 gcode 로 초기화하고 로그전송을 위한 사전 작업을 처리
- `YOUR_ACECOUNTER_GCODE` 는 [에이스카운터](https://www.acecounter.com)에서 **iOS 모바일 앱 서비스로 할당 받은 GCODE를** 사용하셔야 합니다.
  - Web, 안드로이드의 GCODE와 혼용하시면 옳바른 분석이 되지 않습니다.

### AppDelegate 클래스의 **didFinishLaunching 함수에 삽입**

```swift
// in swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    ACSDK.configure(AceConfiguration.init(builderForOne: BuilderForOne("YOUR_ACECOUNTER_GCODE")))
    return true
}
```

```objectivec
// in objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    BuilderForOne *buildforOne = [[BuilderForOne alloc] init:@"YOUR_ACECOUNTER_GCODE"];
    AceConfiguration *configuration = [[AceConfiguration alloc] initWithBuilderForOne:buildforOne];
    [ACSDK configure:configuration];
    return YES;
}
```

---

# API 가이드

## + (void)configure:(AceConfiguration \* \_Nonnull)config;

- SDK 초기화

### 메서드

```objectivec
+ (void)configure:(AceConfiguration * _Nonnull)config;
```

### 매개변수

- AceConfiguration: ACE Counter 에서 할당받은 gcode 로 초기화 합니다.(필수)

### 예제코드

```swift
// in swift
ACSDK.configure(AceConfiguration.init(builderForOne: BuilderForOne("YOUR_ACECOUNTER_GCODE")))
```

```objectivec
// in objc
BuilderForOne *buildforOne = [[BuilderForOne alloc] init:@"YOUR_ACECOUNTER_GCODE"];
AceConfiguration *configuration = [[AceConfiguration alloc] initWithBuilderForOne:buildforOne];
[ACSDK configure:configuration];
```
