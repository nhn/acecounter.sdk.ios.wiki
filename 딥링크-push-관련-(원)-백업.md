# 구성

- [딥링크](<./딥링크-push-관련-(원)#딥링크>)
- [Push 서비스](<./딥링크-push-관련-(원)#push-%EC%84%9C%EB%B9%84%EC%8A%A4>)
  - [APNS](<./딥링크-push-관련-(원)#apns>)
- [API 가이드](<./딥링크-push-관련-(원)#api-가이드>)
  - [+ (void)appOpenUrl:](<./딥링크-push-관련-(원)#-voidappopenurl>)
  - [+ (void)push:](<./딥링크-push-관련-(원)#-voidpush>)

---

## 딥링크

#### 딥링크 설정

- 프로젝트 > Info 선택합니다.
- URL Schemes는 "ACE" + SID 구성으로 입력합니다. (중요: 반드시 대문자로 입력할것)
- identifier는 앱 프로젝트의 번들 id 입력합니다.

![deep_link](./assets/deep_link.png)

- AppDelegate 에 딥링크 수신시 호출되는 delegate 메서드에 코드 추가

```objectivec
// in objc
- (BOOL)application:(UIApplication *)app openURL:(NSURL *)url options:(NSDictionary<UIApplicationOpenURLOptionsKey,id> *)options {
    [ACSDK appOpenUrl:url];
    return YES;
}

// in SceneDelegate
- (void)scene:(UIScene *)scene openURLContexts:(NSSet<UIOpenURLContext *> *)URLContexts {
    NSURL *url = [[URLContexts allObjects] firstObject].URL;
    [ACSDK appOpenUrl:url];
}

- (void)scene:(UIScene *)scene willConnectToSession:(UISceneSession *)session options:(UISceneConnectionOptions *)connectionOptions {
    NSURL *url = [[[connectionOptions URLContexts] allObjects] firstObject].URL;
    [ACSDK appOpenUrl:url];
}
```

---

### Push 서비스

#### APNS

1. APNS 적용법
   - [공식 문서](https://developer.apple.com/documentation/usernotifications/registering_your_app_with_apns)
2. AppDelegate 에 APNS 수신시 호출되는 delegate 메서드에 코드 추가

```objectivec
// in objc
#import <UserNotifications/UserNotifications.h>

- (void)userNotificationCenter:(UNUserNotificationCenter *)center
didReceiveNotificationResponse:(UNNotificationResponse *)response
         withCompletionHandler:(void (^)(void))completionHandler {
    [ACSDK push:[[[[response notification] request] content] userInfo]];
    completionHandler();
}

```

---

# API 가이드

## + (void)appOpenUrl:

- 딥링크로 인해 앱이 forground 된 경우 호출되는 delegate에 코드를 삽입합니다.

### 메서드

```objectivec
+ (void)appOpenUrl:(NSURL * _Nullable)url;
```

### 매개변수

- url: open 또는 handleOpen 로 전달받은 딜리게이트 파라미터(필수)

### 예제코드

```swift
// in swift
AceTM.appOpenUrl(url: url)
```

```objectivec
// in objc
[AceTM appOpenUrl:url];
```

---

## + (void)push:

- Push로 인해 앱이 forground 된 경우 호출되는 delegate에 코드를 삽입합니다.

### 메서드

```objectivec
+ (void)push:(NSDictionary * _Nullable)data;
```

### 매개변수

- data: didReceive 또는 didReceiveRemoteNotification 로 전달받은 딜리게이트 파라미터(필수)

### 예제코드

```swift
// in swift
AceTM.push(data: response.notification.request.content.userInfo)
```

```objectivec
// in objc
[AceTM push:userInfo];
```
