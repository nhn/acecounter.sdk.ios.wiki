# 구성

- [SDK 설치 방법](./SDK-설치-가이드#sdk-설치-방법)
- [ACE iOS SDK는 Universal Build로 fat file 형태로 제공됩니다.](./SDK-설치-가이드#ace-ios-sdk는-universal-build로-fat-file-형태로-제공됩니다)

---

## SDK 설치 방법

- 다음 2가지 방법중 앱 개발 환경에 적합한 방법을 사용해 설치
- 설치 후 정상적으로 앱 빌드가 되는지 확인합니다.

1. [cocoapods 를 이용한 설치](./cocoapods-설치-가이드)
2. 수동 설치

- Framework 추가하기 (Xcode>프로젝트파일> AceTM-x.y.z.framework Drag&Drop)

![README1](./assets/README1.png)

- Link Binary With Libraries 연결 확인

![Link Binary With Libraries](./assets/link_binary_with_libraries.png)

---

## ACE iOS SDK는 Universal Build로 fat file 형태로 제공됩니다.

- Universal Build로 아래와 같이 모든 아키텍쳐가 포함된 파일이므로 앱 스트어 배포시에는 x86_64, i386 아키텍처를 제거해서 배포해야합니다.

  - `Architectures in the fat file: AceTM are: armv7 i386 x86_64 arm64`

- Build Phases > + 버튼 눌러서 Run Script 추가

![add_run_script](./assets/add_run_script.png)

- 아래 코드를 복사해서 script에 붙여넣기

```
APP_PATH="${TARGET_BUILD_DIR}/${WRAPPER_NAME}"

# This script loops through the frameworks embedded in the application and
# removes unused architectures.
find "$APP_PATH" -name '*.framework' -type d | while read -r FRAMEWORK
do
FRAMEWORK_EXECUTABLE_NAME=$(defaults read "$FRAMEWORK/Info.plist" CFBundleExecutable)
FRAMEWORK_EXECUTABLE_PATH="$FRAMEWORK/$FRAMEWORK_EXECUTABLE_NAME"
echo "Executable is $FRAMEWORK_EXECUTABLE_PATH"

EXTRACTED_ARCHS=()

for ARCH in $ARCHS
do
echo "Extracting $ARCH from $FRAMEWORK_EXECUTABLE_NAME"
lipo -extract "$ARCH" "$FRAMEWORK_EXECUTABLE_PATH" -o "$FRAMEWORK_EXECUTABLE_PATH-$ARCH"
EXTRACTED_ARCHS+=("$FRAMEWORK_EXECUTABLE_PATH-$ARCH")
done

echo "Merging extracted architectures: ${ARCHS}"
lipo -o "$FRAMEWORK_EXECUTABLE_PATH-merged" -create "${EXTRACTED_ARCHS[@]}"
rm "${EXTRACTED_ARCHS[@]}"

echo "Replacing original executable with thinned version"
rm "$FRAMEWORK_EXECUTABLE_PATH"
mv "$FRAMEWORK_EXECUTABLE_PATH-merged" "$FRAMEWORK_EXECUTABLE_PATH"

done
```
