# 구성

- [framework import 하기](./API-초기화#framework-import-%ED%95%98%EA%B8%B0)
- [SDK 초기화 하기](./API-초기화#sdk-초기화-하기)
- API 가이드
  - [BuilderForOne](./API-초기화#builderforone)
  - [+ (void)configure:](./API-초기화#-voidconfigure)
  - [+ (void)configureWithCallback:completed:failed:](./API-초기화#-voidconfigurewithcallbackcompletedfailed)

---

# framework import 하기

```swift
// in swift
import ACE.ACSDK
```

```objectivec
// in objc
#import <ACE/ACSDK.h>
```

---

# SDK 초기화 하기

- SDK 를 에이스카운터에서 할당 받은 gcode 로 초기화하고 로그전송을 위한 사전 작업을 처리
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

### BuilderForOne

- SDK 초기화시 필수, 선택 기능 설정

### 메서드

```objectivec
        - (instancetype _Nonnull)init:(NSString * _Nullable)key
                  enablePrivacyPolicy:(BOOL)enablePrivacyPolicy
                              isDebug:(BOOL)isDebug
disableToCollectAdvertisingIdentifier:(BOOL)disableToCollectAdvertisingIdentifier;
```

### 매개변수

- key: 에이스카운터에서 할당받은 gcode 로 초기화 합니다.(필수)
- enablePrivacyPolicy: default 로 `false` 입니다. (선택)
  - `true` 일 경우, [로그인/회원가입/탈퇴](./로그인-관련) API 이용시 USER ID를 `undefined_member` 문구로 대체해 NHN DATA 에이스카운터 서버로 전송합니다.
  - `false` 일 경우, `ACParams` 객체의 `userId` 프로퍼티에 대입한 문자열을 NHN DATA 에이스카운터 서버로 전송합니다.
- isDebug: default 로 `true` 입니다. (선택)
  - `true` 일 경우, SDK API 를 사용하면서 debug 목적의 NHN DATA 에이스카운터 서버로 전송하는 URL 등의 로그를 xcode console 에 표시합니다.
  - `false` 일 경우, SDK API 를 사용하면서 최소한의 로그를 xcode console 에 표시합니다.
- disableToCollectAdvertisingIdentifier: default 로 `false` 입니다. (선택)
  - `true` 일 경우, SDK 내부에서 광고식별자 코드를 실행하지 않습니다.
    - [+ (void)setAdvertisingIdentifier:isAdvertisingTrackingEnabled:](./광고식별자-관련#-voidsetadvertisingidentifierisadvertisingtrackingenabled) API 로 앱개발자가 수동으로 설정해주기 주기전까지 수집 비허용, 식별코드는 `00000000-0000-0000-0000-000000000000` 으로 간주합니다.
  - `false` 일 경우, SDK 초기화시 1회 광고식별자 코드를 실행합니다.
    - ATT(AppTrackingTransparency) 팝업이 발생될 수 있습니다.

![sample_of_att](./assets/sample_of_att.png)

### 예제코드

```swift
// in swift
let configuration = AceConfiguration(builderForOne:
                                      BuilderForOne("YOUR_ACECOUNTER_GCODE",
                                                    enablePrivacyPolicy: false,
                                                    isDebug: true,
                                                    disableToCollectAdvertisingIdentifier:false))
ACSDK.configure(configuration)
```

```objectivec
// in objc
BuilderForOne *buildforOne = [[BuilderForOne alloc] init:@"YOUR_ACECOUNTER_GCODE"
                                     enablePrivacyPolicy:NO
                                                 isDebug:YES
                   disableToCollectAdvertisingIdentifier:NO];
AceConfiguration *configuration = [[AceConfiguration alloc] initWithBuilderForOne:buildforOne];
```

## + (void)configure:

- SDK 초기화

### 메서드

```objectivec
+ (void)configure:(AceConfiguration * _Nonnull)config
```

### 매개변수

- config: 에이스카운터에서 할당받은 gcode 로 초기화 합니다.(필수)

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

## + (void)configureWithCallback:completed:failed:

- SDK 초기화
- SDK 초기화 결과 및 초기화 후 실행할 callback 명령문을 사용자가 작성할수 있습니다.

### 메서드

```objectivec
+ (void)configureWithCallback:(AceConfiguration * _Nonnull)config
                    completed:(void (^ _Nullable)(NSDictionary * _Nullable results))completed
                       failed:(void (^ _Nullable)(NSDictionary * _Nullable results))failed
```

### 매개변수

- config: 에이스카운터에서 할당받은 gcode 로 초기화 합니다.(필수)
- completed: SDK 초기화 성공시 callback 호출, results 파라미터에 성공과 과련된 정보 포함 (선택, nil 가능)
- failed: SDK 초기화 실패시 callback 호출, results 파라미터에 실패와 과련된 정보 포함 (선택, nil 가능)

### callback 파라미터 results 정보

##### 초기화 성공

1. 정상적으로 ACE 서버와 통신 완료한 경우

| key              | value                                       | type               | remark                                                      |
| ---------------- | ------------------------------------------- | ------------------ | ----------------------------------------------------------- |
| taskHash         | 13833916638345                              | NSString           | SDK debug를 위한 값                                         |
| code             | 200                                         | NSNumber.NSInteger | 결과코드                                                    |
| result           | success                                     | NSString           | 결과 성공 여부                                              |
| message          | done                                        | NSString           | 결과 메세지                                                 |
| response         |                                             | NSDictionary       | controlTower, responseCode, AppKeyForLNC 서브 key 들의 상위 |
| responseCode     | 200                                         | NSNumber.NSInteger | response 의 서브, Http 응답 코드                            |
| AppKeyForLNC     | received<br>don't received<br>don't existed | NSString           | response 의 서브, SDK debug 정보                            |
| controlTower     |                                             | NSDictionary       | response 의 서브, SDK 정보                                  |
| isCompletePolicy | true/false                                  | NSNumber.BOOL      | controlTower 의 서브, SDK debug 정보                        |
| isForceStop      | true/false                                  | NSNumber.BOOL      | controlTower 의 서브, SDK debug 정보                        |
| isSDKEnabled     | true/false                                  | NSNumber.BOOL      | controlTower 의 서브, SDK debug 정보                        |

##### 초기화 실패

1. 이미 초기화 된 경우

- 대처법: 앱 실행시 SDK 초기화를 2회 이상하고 있지 않은지 확인합니다.

| key      | value                                      | type               | remark              |
| -------- | ------------------------------------------ | ------------------ | ------------------- |
| taskHash | 13833916638345                             | NSString           | SDK debug를 위한 값 |
| code     | 1000                                       | NSNumber.NSInteger | 결과코드            |
| result   | fail                                       | NSString           | 결과 성공 여부      |
| message  | Already set to '사용자가 입력한 key 내용'. | NSString           | 결과 메세지         |

2. SDK 초기화시 전달하는 `AceConfiguration` 의 값 재확인 요청

- 대처법: 앱 실행시 SDK 초기화때 전달하는 `AceConfiguration` 의 값을 재확인 합니다.

| key      | value                             | type               | remark              |
| -------- | --------------------------------- | ------------------ | ------------------- |
| taskHash | 13833916638345                    | NSString           | SDK debug를 위한 값 |
| code     | 1010                              | NSNumber.NSInteger | 결과코드            |
| result   | fail                              | NSString           | 결과 성공 여부      |
| message  | Please check the 'configuration'. | NSString           | 결과 메세지         |

3. SDK 초기화 과정에 문제가 발생

- 대처법
  - SDK 초기화 코드가 AppDelegate.m 의 `application:didFinishLaunchingWithOptions:` 딜리게이트 함수에 작성했는지 확인합니다.
  - 진행하신 SDK 초기화 과정과 문제발생 재현경로를 함께 문의 바랍니다.

| key      | value                               | type               | remark              |
| -------- | ----------------------------------- | ------------------ | ------------------- |
| taskHash | 13833916638345                      | NSString           | SDK debug를 위한 값 |
| code     | 1011                                | NSNumber.NSInteger | 결과코드            |
| result   | fail                                | NSString           | 결과 성공 여부      |
| message  | SDK is maybe that don't initialize. | NSString           | 결과 메세지         |

4. SDK 가 비활성화 된 경우

- 대처법
  - 초기화 과정에 인터넷이 안되는 경우 SDK는 비활성화 됩니다.
  - 앱 재실행 바랍니다.

| key      | value                                      | type               | remark              |
| -------- | ------------------------------------------ | ------------------ | ------------------- |
| taskHash | 13833916638345                             | NSString           | SDK debug를 위한 값 |
| code     | 1012                                       | NSNumber.NSInteger | 결과코드            |
| result   | fail                                       | NSString           | 결과 성공 여부      |
| message  | Maybe disabled SDK or not implemented api. | NSString           | 결과 메세지         |

5. ACE 서버와 통신시 네트워크 오류

- 대처법
  - 초기화 과정에 인터넷이 안되는 경우 SDK는 비활성화 됩니다.
  - 앱 재실행 바랍니다.

| key      | value                                                       | type               | remark              |
| -------- | ----------------------------------------------------------- | ------------------ | ------------------- |
| taskHash | 13833916638345                                              | NSString           | SDK debug를 위한 값 |
| code     | 1005/1019/1020/1021/1022,<br>200 이외의 Http response codes | NSNumber.NSInteger | 결과코드            |
| result   | fail                                                        | NSString           | 결과 성공 여부      |
| message  | 네트워크 실패 메세지                                        | NSString           | 결과 메세지         |

### 예제코드

```swift
// in swift
let configuration = AceConfiguration(builderForOne: BuilderForOne("YOUR_ACECOUNTER_GCODE"))
ACSDK.configure(withCallback: configuration) { (results: [AnyHashable : Any]?) in
    print(results ?? "results is nil")
    print("ACSDK.getKey(): \(ACSDK.getKey())")
    print("ACSDK.getVersion(): \(ACSDK.getVersion())")
    print("ACSDK.isEnable(): \(ACSDK.isEnable())")
    print("ACSDK.getDetails(): \(ACSDK.getDetails())")
} failed: { (results: [AnyHashable : Any]?) in
    print(results ?? "resresultsult is nil")
    print("ACSDK.getKey(): \(ACSDK.getKey())")
    print("ACSDK.getVersion(): \(ACSDK.getVersion())")
    print("ACSDK.isEnable(): \(ACSDK.isEnable())")
    print("ACSDK.getDetails(): \(ACSDK.getDetails())")
}
```

```objectivec
// in objc
BuilderForOne *buildforOne = [[BuilderForOne alloc] init:@"YOUR_ACECOUNTER_GCODE"];
AceConfiguration *configuration = [[AceConfiguration alloc] initWithBuilderForOne:buildforOne];
[ACSDK configureWithCallback:configuration
                   completed:^(NSDictionary * _Nullable results) {
    NSLog(@"%@", results);
    NSLog(@"[ACSDK isEnableSDK]: %@", [ACSDK isEnableSDK] == YES ? @"YES" : @"NO");
    NSLog(@"%@", [ACSDK getSdkDetails]);
} failed:^(NSDictionary * _Nullable results) {
    NSLog(@"%@", results);
    NSLog(@"[ACSDK isEnableSDK]: %@", [ACSDK isEnableSDK] == YES ? @"YES" : @"NO");
    NSLog(@"%@", [ACSDK getSdkDetails]);
}];
```
