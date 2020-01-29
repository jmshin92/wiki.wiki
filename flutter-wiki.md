## Build 실패
아래와 같은 문구로 실패하는 경우, `flutter clean` 실행 후 build 디렉토리 정리하고 실행하면 된다
```
Xcode's output:
↳
    fatal error: lipo: -extract armv7 specified but fat file: /XXX/build/ios/Debug-iphoneos/Runner.app/Frameworks/Flutter.framework/Flutter does not contain that architecture
    Failed to extract armv7 for /XXX/build/ios/Debug-iphoneos/Runner.app/Frameworks/Flutter.framework/Flutter. Running lipo -info:
    Architectures in the fat file: /XXX/build/ios/Debug-iphoneos/Runner.app/Frameworks/Flutter.framework/Flutter are: arm64 
    Command PhaseScriptExecution failed with a nonzero exit code
    note: Using new build systemnote: Planning buildnote: Constructing build description

Could not build the precompiled application for the device.
```

## `module not found` 문제
ios/Podfile.lock 제거, .flutter-plugins-dependencies 제거, flutter clean 후 빌드
```
fatal error: module 'cloud_firestore' not found
```