# 구성

- [SDK 활성화 여부 확인하기](./sdk-상태-관련#sdk-활성화-여부-확인하기)
- [SDK 상세 정보 확인하기](./sdk-상태-관련#sdk-상세-정보-확인하기)
- [SDK 버전 확인하기](./sdk-상태-관련#sdk-버전-확인하기)
- API 가이드
  - [+ (BOOL)isEnableSDK](./sdk-상태-관련#-boolisenablesdk)
  - [+ (NSDictionary \* \_Nonnull)getSdkDetails](./sdk-상태-관련#-nsdictionary--_nonnullgetsdkdetails)
  - [+ (NSString \* \_Nonnull)getSdkVersion](./sdk-상태-관련#-nsstring--_nonnullgetsdkversion)

---

# SDK 활성화 여부 확인하기

- 호출시점에 SDK 활성화 상태를 `BOOL` 타입으로 반환합니다.
- SDK 초기화 직후 사용시에는 callback 기능이 포함된 [초기화 메서드](./API-초기화#-voidconfigurewithcallbackcompletedfailed)를 이용하세요.
  - SDK 초기화 중에 호출될 경우 SDK가 비활성화 상태로 확인될 수도 있습니다.

```swift
// in swift
ACSDK.isEnable()
```

```objectivec
// in objc
[ACSDK isEnableSDK]
```

---

# SDK 상세 정보 확인하기

- 호출시점에 SDK의 상세한 상태를 `NSDictionary` 타입으로 반환합니다.
- SDK 초기화 직후 사용시에는 callback 기능이 포함된 [초기화 메서드](./API-초기화#-voidconfigurewithcallbackcompletedfailed)를 이용하세요.
  - SDK 초기화 중에 호출될 경우 SDK가 비활성화 상태의 상세정보로 확인될 수도 있습니다.
- 고객센터 문의시 `SDK 상세정보 내용`과 `재현경로`를 첨부해주시면 원인분석에 도움이 됩니다.

```swift
// in swift
ACSDK.getDetails()
```

```objectivec
// in objc
[ACSDK getSdkDetails]
```

# SDK 버전 확인하기

- 호출시점에 SDK 활성화 상태를 `NSString` 타입으로 반환합니다.
  - 문자열내부에 json 포맷으로 작성됨

```swift
// in swift
ACSDK.getVersion()
```

```objectivec
// in objc
[ACSDK getSdkVersion]
```

---

# API 가이드

## + (BOOL)isEnableSDK

- SDK 활성화 여부

### 메서드

```objectivec
+ (BOOL)isEnableSDK
```

## + (NSDictionary \* \_Nonnull)getSdkDetails

- SDK 내부 설정값

### 메서드

```objectivec
+ (NSDictionary * _Nonnull)getSdkDetails
```

## + (NSString \* \_Nonnull)getSdkVersion

- SDK 버전

### 메서드

```objectivec
+ (NSString * _Nonnull)getSdkVersion
```
