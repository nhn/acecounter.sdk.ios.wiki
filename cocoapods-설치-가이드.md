항상 최신 버전에 연결하려면 SDK를 다운로드해 수동 설치하는 방법 보다는 cocoaPods를 이용해 ACE Counter iOS SDK(AceAnalytics)에 연결하세요.

1. 터미널 창에서 프로젝트 폴더로 이동합니다.
2. [AceAnalytics](https://cocoapods.org/pods/AceAnalytics) Pod를 설치하기 전에 시스템에 [CocoaPods](https://cocoapods.org/) 젬을 설치해야 합니다.

- 다음과 같이 하면 프로젝트의 루트 디렉터리에 `Podfile` 파일이 생성됩니다.

```bash
$ sudo gem install cocoapods
$ pod init
```

3. 다음을 Podfile에 추가합니다.

- `platform :ios, '14.0'` 이 활성화 되어 있지 않을 경우 `1.3.20` 이 설치될수 있으니 주의 바랍니다.

```
pod 'AceAnalytics', '>=2.2.11'
```

4. 터미널 창에서 프로젝트 루트 디렉터리의 다음 명령을 실행합니다.

```bash
$ pod install
```

- 이미 설치가 되어 있는 경우 터미널 창에서 프로젝트 루트 디렉터리의 다음 명령을 실행합니다.

```bash
$ pod update
```

##### sample Podfile

```bash
# Uncomment the next line to define a global platform for your project
platform :ios, '14.0'

target 'testCocoapods_objc' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!

  # Pods for testCocoapods_objc
pod 'AceAnalytics', '>=2.2.11'

  target 'testCocoapods_objcTests' do
    inherit! :search_paths
    # Pods for testing
  end

  target 'testCocoapods_objcUITests' do
    # Pods for testing
  end

end
```

---

[Cocoapods 를 이용한 설치 후에 import 과정에 file not found 오류가 발생하는 경우](./FAQ#cocoapods-를-이용한-설치-후에-import-과정에-file-not-found-오류가-발생하는-경우)
