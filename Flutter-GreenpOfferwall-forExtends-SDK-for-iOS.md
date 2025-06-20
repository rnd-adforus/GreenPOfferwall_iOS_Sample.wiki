
> Flutter GreenpOfferwall SDK for iOS 지원 가이드는 Native로 개발되어 있는 GreenpOfferwall forExtends SDK를 Flutter에 연동하는 <b>개발 코드 작성 가이드<b> 입니다. <br><b>Plugin 형태로 지원되지 않으니 유의하시기 바랍니다.<b> <br>
> 다음의 가이드를 준수한 샘플 프로젝트를 경로를 참고 하시여 개발에 적용하시길 바랍니다. [[Sample Guide]](https://drive.google.com/file/d/1sUMxgh-Bpflms-tJQ3_Q5UcV-G3odL5a/view?usp=sharing)

##  바로가기
1. [Installation 설정](#chapter-1)
2. [Info.plist 설정](#chapter-2)
3. [Flutter 채널 연결](#chapter-3)
4. [GreenpSdkManager 클래스 설명 (Helper 클래스 구현)](#chapter-4)
5. [SDK 초기화 위치 및 실행 방법 (위젯 페이지 방식)](#chapter-5)
6. [SDK 사용법 (void main 방식)](#chapter-6)
7. [파라미터 콜백 설정](#chapter-7)


## 1. Podfile 설정 <a id="chapter-1"></a>

Flutter 프로젝트 파일의 iOS 모듈 > Runner  > Runner.xcodeproj를 Xcode로 열고  File > Add Packages에서 SDK 를 연동합니다.
* GreepPOfferwall SDK의 최소 iOS 지원 버전은 14.0 입니다. 
* Podfile을 열고, 타겟모듈에 use_framework! 선언과 함께  GreenpOfferwall SDK pod 의존성을 작성 합니다.
* 라이브러리의 표준화된 호환성 보장을 위해  post_install 내에 BUILD_LIBRARY_FOR_DISTRIBUTION 설정을 추가합니다.
* 수정된 Podfile을 저장하고, ios 경로에서 터미널 명령으로 pod update 와 pod install 명령으로 프로젝트 내에 의존성을 적용합니다.

### .../ios/Podfile

```ruby
# Uncomment the next line to define a global platform for your project
platform :ios, '14.0'
source 'https://github.com/CocoaPods/Specs.git'

target 'Runner' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!
  pod 'GreenPOfferWallExs', '3.5.2'
  pod 'UAdKit', '1.2.0'
  # Pods for Runner

  target 'RunnerTests' do
    inherit! :search_paths
    # Pods for testing
  end

end

post_install do |pi|
  pi.pods_project.targets.each do |t|
    t.build_configurations.each do |config|
      config.build_settings[‘BUILD_LIBRARY_FOR_DISTRIBUTION’] = ‘YES’
    end
  end
end

```

* 수정된 Podfile을 저장하고, ios 경로에서 터미널 명령으로 pod update 와 pod install 명령으로 프로젝트 내에 의존성을 적용합니다.


## 2. Info.plist 필수 수정 <a id="chapter-2"></a>

### 광고 추적 권한
* iOS 14 이상에서는 NSUserTrackingUsageDescription 키가 앱의 Info.plist 파일에 반드시 포함되어야 합니다.
이 키는 앱이 사용자의 트래킹 데이터를 수집하거나 추적하려는 목적을 사용자에게 명확히 설명하는 데 필요합니다. 만약 이 항목이 Info.plist 파일에 없다면,
앱은 앱 스토어에 제출될 때 거부될 수 있습니다.

### XCode 사용: Info.plist 설정

<img width="1280" alt="스크린샷 2023-11-21 오후 9 08 45" src="https://i.imgur.com/liFxkik.png">

***

### 일반 IDE 사용: Info.plist 바로 파일 수정 방법 (ios/Runner/Info.plist)


```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
...
	<key>NSUserTrackingUsageDescription</key>
        <string>개인 맞춤 광고를 제공하기 위해 귀하의 활동을 추적하려고 합니다. 이를 허용하시겠습니까?</string>
...
</dict>
</plist>

```

* `<key>NSUserTrackingUsageDescription</key>` : 변경하지 않고 그대로 사용해야 하는 고정된 키입니다.
* `<string>개인 맞춤 광고를 제공하기 위해 귀하의 활동을 추적하려고 합니다. 이를 허용하시겠습니까?</string>` : 사용자에게 표시될 대화 상자 메시지.

***

### ⚠️ 주위사항
* 메시지는 명확하고 의미 있게 작성해야 함.
* Apple은 적절한 설명이 없으면 앱을 거부할 수 있음

***

### http 통신 예외처리

### XCode 사용: Info.plist 설정
<img width="1280" alt="스크린샷 2023-11-21 오후 9 05 22" src="https://i.imgur.com/mSqChu7.png">

***

### 일반 IDE 사용: Info.plist 바로 파일 수정 방법 (ios/Runner/Info.plist)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
...
	<key>NSAppTransportSecurity</key>
	<dict>
		<key>NSAllowsArbitraryLoads</key>
		<true/>
		<key>NSExceptionDomains</key>
		<dict>
			<key>greenp.kr</key>
			<dict/>
		</dict>
	</dict>
...
</dict>
</plist>

```

### Application ID 설정 및 광고 최적화 설정 

GADApplicationIdentifier키 값에  Application Id를 입력하세요.
(앱별 Application ID를 Adforus 운영팀에 문의해주세요.)

<img width="1234" alt="AppID" src="https://i.imgur.com/kmNgWv6.png">

또는

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
...
      <key>GADApplicationIdentifier</key>  
      <string>Your Application ID</string>  
```
...
</dict>
</plist>
***

### 광고 최적화를 위해 광고 추적 예외 설정에 필요한 값을 추가합니다. 아래 스니펫을 Info.plist에 포함하여 주세요.
<details><br>
<summary><b>작성예시</summary>

```xml
<key>SKAdNetworkItems</key>
<array>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>cstr6suwn9.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>4fzdc2evr5.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>4pfyvq9l8r.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>2fnua5tdw4.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>ydx93a7ass.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>5a6flpkh64.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>p78axxw29g.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>v72qych5uu.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>ludvb6z3bs.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>cp8zw746q7.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>3sh42y64q3.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>c6k4g5qg8m.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>s39g8k73mm.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>3qy4746246.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>f38h382jlk.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>hs6bdukanm.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
	<string>v4nxqhlyqp.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>wzmmz9fp6w.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>yclnxrl5pm.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>t38b2kh725.skadnetwork</string>
  </dict>
  <dict>
	<key>SKAdNetworkIdentifier</key>
	<string>7ug5zh24hu.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>gta9lk7p23.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>vutu7akeur.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>y5ghdn5j9k.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>n6fk4nfna4.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>v9wttpbfk9.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>n38lu8286q.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>47vhws6wlr.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>kbd757ywx3.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>9t245vhmpl.skadnetwork</string>
  </dict>
  <dict>
	<key>SKAdNetworkIdentifier</key>
	<string>eh6m2bh4zr.skadnetwork</string>
  </dict>
  <dict>
	<key>SKAdNetworkIdentifier</key>
	<string>a2p9lx4jpn.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>22mmun2rn5.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>4468km3ulz.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>2u9pt9hc89.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>8s468mfl3y.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>klf5c3l5u5.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>ppxm28t8ap.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>ecpz2srf59.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>uw77j35x4d.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>pwa73g5rt2.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
	 <string>mlmmfzh3r3.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>578prtvx9j.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>4dzt52r2t5.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>e5fvkxwrpn.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>8c4e2ghe7u.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>zq492l623r.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>3rd42ekr43.skadnetwork</string>
  </dict>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>3qcr597p9d.skadnetwork</string>
  </dict>
</array>
```
<br>
</details>

## 3. Flutter 채널 연결 <a id="chapter-3"></a>
플러터 엔진 초기화 시에 채널을 설정합니다. Flutter 프로젝트 내부의 AppDelegate에 GreenpFlutter 인스턴스를 생성하여주세요. 채널 연결에 필요한 parameter를 Greenp SDK로 전달합니다.

```swift
import UIKit
import GreenpOfferwall
import Flutter // binary 형태로 연결되어 있는 import 입니다. import되지 않을 시, build를 실행하여 연결해주세요.

@UIApplicationMain
@objc class AppDelegate: FlutterAppDelegate {

var greenpFlutter: GreenpFlutter?

override func application(
	_ application: UIApplication,
	didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
) -> Bool {
		let flutterEngine = FlutterEngine(name : "greenp_flutter_engine")
		flutterEngine.run()
	
		let flutterViewController = FlutterViewController(engine: flutterEngine, nibName: nil, bundle: nil)
		window = UIWindow(frame: UIScreen.main.bounds)
		window?.rootViewController = flutterViewController
		window?.makeKeyAndVisible()
		greenpFlutter = GreenpFlutter(flutterEngine: flutterEngine)
		greenpFlutter?.setController(flutterViewController)
		return super.application(application, didFinishLaunchingWithOptions: launchOptions)
	}
}
```

## 4. GreenpSdkManager 클래스 설명 (Helper 클래스 구현) <a id="chapter-4"></a>

이 Dart 파일은 Flutter에서 네이티브 SDK를 쉽게 초기화하고 오퍼월(Offerwall) 기능을 호출할 수 있도록 도와주는 SDK 헬퍼 클래스입니다.
이 클래스를 Dart 파일에 그대로 복사하여 붙여넣어 사용할 수 있습니다.

```dart
import 'package:flutter/services.dart';

enum GreenpSdkStatus { initializing, success, failedWithError }

class GreenpSdkManager {

  GreenpSdkStatus _sdkStatus = GreenpSdkStatus.initializing;
  static const String _sdkMethodChannel = "com.adforus.sdk/greenp_channel";
  static const String _offerWallMethodName = "initOfferWall";
  static const String _offerWallInvokeChannel = 'startOfferWallActivity';
  static late final MethodChannel _platformViewChannel;

  GreenpSdkManager() {
    _platformViewChannel = const MethodChannel(_sdkMethodChannel);
  }

  bool get isInitialized => _sdkStatus == GreenpSdkStatus.success;
  bool get hasError => _sdkStatus == GreenpSdkStatus.failedWithError;
  GreenpSdkStatus get sdkStatus => _sdkStatus;

  Future<void> initGreenpSDK({
    required String appCode,
    required String userId,
    required Function() onSuccess,
    required Function(dynamic) onFailed,
  }) async {
    final sdkInitializeOptions = {'appCode': appCode, 'userId': userId};

    try {
      if (_sdkStatus != GreenpSdkStatus.success) {
        await _platformViewChannel.invokeMethod(
          _offerWallMethodName,
          sdkInitializeOptions,
        );
        _sdkStatus = GreenpSdkStatus.success;
        onSuccess();
      }
    } catch (e) {
      _sdkStatus = GreenpSdkStatus.failedWithError;
      onFailed(e);
    }
  }

   void navigateToOfferWall() {
    _platformViewChannel.invokeMethod(_offerWallInvokeChannel);
  }
}

```

***

### Greenp SDK 초기화 (initGreenpSDK 메서드)

```dart
_sdkHelper.initGreenpSDK(
      appCode: "appCode",
      userId: "user1234",
      onSuccess: () {},
      onFailed: (e) {},
    );
```

* appCode와 userId를 사용하여 SDK를 초기화합니다.
* 성공하면 onSuccess() 콜백이 실행됩니다.
* 실패하면 onFailed(e) 콜백이 실행되며, _sdkStatus 값이 failedWithError로 변경됩니다.

※ 유저 구분값 생성 규칙
1. 각각의 유저별 고유한 값을 이용해야 합니다.
2. 개인정보 및 ADID는 사용할 수 없습니다. ( 암호화 후 사용 가능 )
3. 한글, 특수문자, 공백은 반드시 URL 인코딩 후 사용하셔야 합니다.

***

### 오퍼월 화면 이동 (navigateToOfferWall 메서드)

```dart
  void navigateToOfferWall() {
    _platformViewChannel.invokeMethod(_offerWallInvokeChannel);
  }
```

* 네이티브 SDK의 메서드를 호출하여 오퍼월 화면을 엽니다.

***

## 핵심 상수
이 클래스에서 가장 중요한 값들은 다음과 같습니다. 이 값들이 변경되면 네이티브 SDK와의 연동이 제대로 이루어지지 않을 수 있습니다.

### _sdkMethodChannel (네이티브와 통신하는 채널 이름)

```dart
static const String _sdkMethodChannel = "com.adforus.sdk/greenp_channel";
```

* Flutter와 네이티브(Android/iOS) 코드가 통신하는 MethodChannel의 식별자입니다.

***

### _offerWallMethodName (SDK 초기화 메서드 이름)

```dart
static const String _offerWallMethodName = "initOfferWall";
```

* SDK를 초기화할 때 네이티브 코드에서 실행할 메서드의 이름입니다.
* initGreenpSDK 메서드에서 이 값을 사용하여 네이티브의 initOfferWall 메서드를 호출합니다.
* 이 이름이 변경되면 SDK 초기화가 동작하지 않을 수 있습니다.

### _offerWallInvokeChannel (오퍼월 실행 메서드 이름)

```dart
static const String _offerWallInvokeChannel = 'startOfferWallActivity';
```

* 오퍼월 화면을 실행하기 위해 네이티브 코드에서 실행할 메서드의 이름입니다

## 5. SDK 초기화 위치 및 실행 방법 (위젯 페이지 방식)<a id="chapter-5"></a>

SDK 초기화는 initState() 내부에서 실행하는 것이 가장 좋습니다.
이렇게 하면 앱이 실행될 때 한 번만 호출되며, 초기화가 완료된 후 SDK를 사용할 준비가 됩니다

```dart
class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key});
  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {

  final GreenpSdkManager _sdkHelper = GreenpSdkManager();
  String errorMessage = "";

  @override
  void initState() {
    super.initState();
    _initializeSdk();
  }

  Future<void> _initializeSdk() async {
    await _sdkHelper.initGreenpSDK(
      appCode: "B8PcNMrpS7",
      userId: "1234",
      onSuccess: () {},
      onFailed: (error) {
        setState(() {
          errorMessage = error.toString();
        });
      },
    );
    setState(() {});
  }

...
}
```

* initGreenpSDK()는 Future를 반환하는 비동기 함수이므로, await을 사용하여 초기화가 완료될 때까지 기다려야 합니다.
* 초기화가 끝나기 전에 SDK 관련 메서드를 실행하면 오류가 발생할 수 있습니다
* 만약 초기화에 실패하면 onFailed 콜백을 통해 errorMessage를 업데이트하여 사용자에게 오류 정보를 제공할 수 있습니다
* GreenpSdkManager는 SDK 사용을 쉽게 하기 위해 제공된 헬퍼 클래스입니다.
* 만약 GreenpSdkManager가 정의되지 않았다면, 6단계(Helper 클래스 구현)에서 GreenpSdkManager를 직접 구현해야 합니다.

***

### Offerwall 호출


초기화 성공 이후 'startOfferWallActivity' 키 값으로 그린피 OfferWall을 게재 합니다.
```dart
@override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Colors.greenAccent,
        centerTitle: true,
        title: Text("GreenP Sdk Demo"),
        elevation: 1,
      ),
      body:
          _sdkHelper.isInitialized
              ? readyStateWidget()  // ✅ 초기화 성공 → 오퍼월 이동 버튼 표시
              : _sdkHelper.hasError
              ? errorPlaceHolderWidget() // ❌ 초기화 실패 → 오류 메시지 표시
              : loadingPlaceHolder(), // ⏳ 초기화 중 → 로딩 UI 표시
    );
  }

  Widget readyStateWidget() {
    return SizedBox(
      width: double.infinity,
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        crossAxisAlignment: CrossAxisAlignment.center,
        children: [
          Text("초기화 성공\n오퍼월로 이동할 준비가 되었습니다", textAlign: TextAlign.center),
          TextButton(
            onPressed: () {
              _sdkHelper.navigateToOfferWall(); // ✅ 오퍼월로 이동
            },
            child: Text("오퍼월로 이동하기"),
          ),
        ],
      ),
    );
  }

  Widget errorPlaceHolderWidget() {
    return SizedBox(
      width: double.infinity,
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        crossAxisAlignment: CrossAxisAlignment.center,
        children: [Text(errorMessage, textAlign: TextAlign.center)],
      ),
    );
  }

  Widget loadingPlaceHolder() {
    return SizedBox(
      width: double.infinity,
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        crossAxisAlignment: CrossAxisAlignment.center,
        children: [
          Container(width: 120, child: LinearProgressIndicator()),
          Container(margin: EdgeInsets.all(12), child: Text("SDK 초기화 중")),
        ],
      ),
    );
  }
```



### 📌 GreenP SDK 초기화 상태에 따른 UI 변화 설명
이 Widget은 GreenP Offerwall SDK의 초기화 상태에 따라 UI를 동적으로 업데이트하는 예제입니다.
SDK의 상태에 따라 3가지 UI 상태를 가집니다:

* 1️⃣ SDK 초기화 중 (loadingPlaceHolder())
* 2️⃣ SDK 초기화 실패 (errorPlaceHolderWidget())
* 3️⃣ SDK 초기화 성공 (readyStateWidget()) → 오퍼월 이동 버튼 활성화


***

## 6. SDK 사용법 (void main 방식) <a id="chapter-6"></a>

### sdkHelper.initGreenpSDK() 호출 시 ensureInitialized() 필요성

sdkHelper.initGreenpSDK()는 네이티브 코드를 호출하여.
Flutter에서 네이티브 코드와 통신할 때는 Platform Channel을 사용하며, 이는 비동기적으로 실행됩니다.

따라서, Flutter 엔진이 완전히 초기화되기 전에 네이티브 코드를 호출하면 오류가 발생할 수 있습니다.
이를 방지하기 위해 WidgetsFlutterBinding.ensureInitialized()를 
호출하여 Flutter 엔진이 초기화된 후에 네이티브 코드가 실행되도록 보장해야 합니다


```dart

final GreenpSdkManager _sdkHelper = GreenpSdkManager();

void main() async {
  WidgetsFlutterBinding.ensureInitialized(); // ✅ Flutter 엔진 초기화 보장
  try {
      await sdkHelper.initGreenpSDK(
    appCode: "B8PcNMrpS7",
    userId: "1234",
    onSuccess: () {},
    onFailed: (error) {},
  );
  } catch (e) {
    
  }
  runApp(MaterialApp(home: MyHomePage()));
}
```
### try-catch로 SDK 초기화를 감싸야 하는 이유

SDK 초기화(initGreenpSDK())는 네이티브 코드와 통신하는 
과정에서 오류가 발생할 가능성이 있습니다. 예를 들어:

* 네트워크 연결 문제
* 잘못된 appCode 또는 userId

이런 경우 에러가 발생하면 앱이 강제 종료될 수도 있기 때문에,
try-catch를 사용하여 오류가 발생해도 앱이 멈추지 않도록 보호해야 합니다

***

### ✅ void main 실행 장점

GreenpSdkManager 인스턴스를 전역 변수로 선언하는 주요 장점은 다음과 같습니다:

* 앱 어디서든 오퍼월(OfferWall) 호출 가능
  void main()에서 SDK를 초기화하면, 앱 전역에서 sdkHelper를 사용하여 오퍼월을 호출할 수 있습니다.
* 반복적인 인스턴스 생성 방지
* 네이티브 호출을 일관되게 유지

```dart

   TextButton(
            onPressed: () {
              if (sdkHelper.isInitialized) {
                sdkHelper.navigateToOfferWall();
              }
            },
            child: Text("오퍼월로 이동하기"),
          ),
```

### ❌ void main 실행 단점

앱 시작 속도 지연
* void main()에서 Future 함수로 초기화하는 경우, await을 사용하면 앱 부팅 시간이 길어질 수 있음.
* 특히 여러 개의 비동기 초기화 작업이 포함될 경우, runApp() 호출까지의 시간이 길어질 위험이 있음.

예).

```dart

final GreenpSdkManager _sdkHelper = GreenpSdkManager();

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await myApiForUserData()
  await initializingDataBase()
  await preparingSharedPeferences()
  await checkingAppIntegrity()
  await checkingUserToken()
  try {
      await sdkHelper.initGreenpSDK(
    appCode: "B8PcNMrpS7",
    userId: "1234",
    onSuccess: () {},
    onFailed: (error) {},
  );
  } catch (e) {
  }
  runApp(MaterialApp(home: MyHomePage()));
}
```

***

만약 main 메서드에서 초기화해야 한다면, unawaited를 사용할 수 있습니다. 하지만 이렇게 하면 
SDK 초기화가 완료되지 않았을 수 있어, 내비게이션 버튼이 제대로 작동하지 않을 수 있습니다

```dart
final GreenpSdkManager _sdkHelper = GreenpSdkManager();
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  unawaited(sdkHelper.initGreenpSDK(
    appCode: "B8PcNMrpS7",
    userId: "1234",
    onSuccess: () {},
    onFailed: (error) {},));
  runApp(MaterialApp(home: MyHomePage()));
}
```

***


## 7. 파라미터 콜백 설정 <a id="chapter-7"></a>
> 광고 참여가 정상적으로 완료된 경우, 매체사에서 등록 하신 콜백 URL로 암호화키를 전송해 드립니다.
> <pre><b>CallBack url : 매체사 URL</b></pre>
> <pre><b>Method : GET or POST (기본은 GET 방식이나 요청시 POST 방식으로도 가능합니다.</b></pre>
|Ad Parameter|Type|설명|
|----------------|-------------------------------|-----------------------------|
|ads_idx   |`int`    |광고키             |
|ads_name  |`string` |갬페인 타이틀        |
|rwd_cost  |`int`    |매체사에 지급되는 단가 |
|app_uid   |`string` |매체사에 보낸 유저 구분 값 (UserID) |
|gp_key    |`int`    |전환 건에 대한 유니크 값 |
|etc       |`int`    |referrer 값. 매체용 추가 정보(매체 uniq 클릭값 등) etc 대신 원하는 파라미터로 변경가능 |
