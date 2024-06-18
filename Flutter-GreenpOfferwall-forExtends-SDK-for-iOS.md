> Flutter GreenpOfferwall SDK for iOS 지원 가이드는 Native로 개발되어 있는 GreenpOfferwall forExtends SDK를 Flutter에 연동하는 <b>개발 코드 작성 가이드<b> 입니다. <br><b>Plugin 형태로 지원되지 않으니 유의하시기 바랍니다.<b> <br>
> 다음의 가이드를 준수한 샘플 프로젝트를 경로를 참고 하시여 개발에 적용하시길 바랍니다. [[Sample Guide]](https://drive.google.com/file/d/1XzbHtF8Ojz_Twe25M2PpAR8eEaG6PuOJ/view?usp=sharing)

##  바로가기
1. [Installation 설정](#chapter-1)
2. [Info.plist 설정](#chapter-2)
3. [Flutter 채널 연결](#chapter-3)
4. [SDK 초기화](#chapter-4)
5. [SDK 사용법](#chapter-5)
6. [콜백 URL 파라미터 설정](#chapter-6)

## 1. Installation 설정 <a id="chapter-1"></a>
flutter 프로젝트 파일의 iOS 모듈 > Runner  > Runner.xcodeproj를 Xcode로 열고  File > Add Packages에서 SDK 를 연동합니다.
- GreepPOfferwall SDK의 최소 iOS 지원 버전은 14.0 입니다. 
- Podfile을 열고, 타겟모듈에 use_framework! 선언과 함께  GreenpOfferwall SDK pod 의존성을 작성 합니다.
- 라이브러리의 표준화된 호환성 보장을 위해  post_install 내에 BUILD_LIBRARY_FOR_DISTRIBUTION 설정을 추가합니다.
```ruby
platform :ios, '14.0' 
''' 중략 '''
target 'YourProject' do
  
  use_frameworks!
  pod 'GreenPOfferWallExs', '3.1.2.0'
  
  ''' 중략 '''
post_install do |pi|
  pi.pods_project.targets.each do |t|
    t.build_configurations.each do |config|
      config.build_settings[‘BUILD_LIBRARY_FOR_DISTRIBUTION’] = ‘YES’
    end
  end
end 
```

수정된 Podfile을 저장하고, ios 경로에서 터미널 명령으로 pod update 와 pod install 명령으로 프로젝트 내에 의존성을 적용합니다.


## 2. Info.plist 설정 <a id="chapter-2"></a>
개인 식별과 리워드 적립을 위해 아래의 권한이 필요합니다. 권한 설정이 되지 않는 경우
SDK를 사용할 수 없습니다.

광고 추적 권한<br>
<img width="1234" alt="스크린샷 2023-11-21 오후 9 05 22" src="https://i.imgur.com/mSqChu7.png">
<br>http 통신 예외처리<br>
<img width="803" alt="스크린샷 2023-11-21 오후 9 08 45" src="https://i.imgur.com/W43n4Oc.pnga">

<br>Application ID 설정 및 광고 최적화 설정<br>
GADApplicationIdentifier키 값에  Application Id를 입력하세요.  (앱별 Application ID를 Adforus 운영팀에 문의해주세요.)
<img width="1234" alt="AppID" src="https://i.imgur.com/kmNgWv6.png">
또는
```xml
<key>GADApplicationIdentifier</key>  
<string>Your Application ID</string>  
```
<br>
광고 최적화를 위해 광고 추적 예외 설정에 필요한 값을 추가합니다. 아래 스니펫을 Info.plist에 포함하여 주세요.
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

## 3. Flutter 채널 연결 <a id="chapter-4"></a>
플러터 엔진 초기화 시에 채널을 설정합니다. Flutter 프로젝트 내부의 AppDelegate에 GreenpFlutter 인스턴스를 생성하여주세요. 채널 연결에 필요한 parameter를 Greenp SDK로 전달합니다.

```swift
import UIKit
import GreenpFramework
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

## 4. SDK 초기화 <a id="chapter-5"></a>
채널 이름을 다음과 같이 'com.adforus.sdk/greenp_channel' 으로 설정하여주세요.
### init 호출
```dart
late MethodChannel greenpChannel;
bool isInit = false;

Future<void> greenpInit() async {  
  try{  
    // 채널 id 설정
    greenpChannel = MethodChannel('com.adforus.sdk/greenp_channel');  
    // 'initOfferWall' 키값으로 Native 초기화 함수 호출, 매개변수 이름 'appCode, userId에 각 value 입력
    await greenpChannel.invokeMethod('initOfferWall', {'appCode': 'Your App Code','userId':'User Name'});
    isInit = true;  
  }catch(e){  
    print("greenpChannel error !! : ${e.toString()}");  
  }  
}
```
```dart
@override  
Widget build(BuildContext context) {  
  greenpInit();
  return Scaffold( 
	  '''
	  '''
  );
}
```
※ 유저 구분값 생성 규칙
1. 각각의 유저별 고유한 값을 이용해야 합니다.
2. 개인정보 및 IDFA는 사용할 수 없습니다. ( 암호화 후 사용 가능 )
3. 한글, 특수문자, 공백은 반드시 URL 인코딩 후 사용하셔야 합니다.

## 5. SDK 사용법 <a id="chapter-6"></a>

### Offerwall 호출
초기화 성공 이후 'startOfferWallActivity' 키 값으로 그린피 OfferWall을 게재 합니다.
```dart
if(isInit) {  
  greenpChannel.invokeMethod('startOfferWallActivity');  
}
```

## 6. 파라미터 콜백 설정 <a id="chapter-7"></a>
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
