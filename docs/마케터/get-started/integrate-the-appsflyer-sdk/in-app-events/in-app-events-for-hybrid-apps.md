---
title: 하이브리드 앱용 인앱 이벤트
metadata:
  keywords:
    - Event
    - In-App
    - Native
    - HTML
    - Web View
    - wkwebview
    - webkit
    - Developers
    - Marketers
    - Web Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-guy-sarfatty
    - Marketers
    - Web Attribution
  created_at: '2014-08-07T12:45:23Z'
  edited_at: '2026-12-07T12:54:52Z'
  id: 207031976
  locale: ko
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/ko/articles/207031976
---
> **한눈에 보기:** 모바일 앱에 포함된 웹 뷰에서 인앱 이벤트를 기록합니다. 앱의 웹 기반 콘텐츠에서 상호작용이 발생해도 모든 이벤트를 측정할 수 있습니다.

<div id="introduction" />

## 개요

앱 내에서 발생하는 <Anchor target="_blank" href="/marketers/ko/docs/in-app-events-overview">인앱 이벤트</Anchor>는 SDK를 사용하여 보고됩니다. 앱 외부에서 발생하는 이벤트는 어떻게 처리되나요?

앱 컨텍스트 외부에서 이벤트가 발생하는 시나리오는 다음의 몇 가지가 있습니다:

* 웹사이트에서 발생하는 이벤트: <Anchor target="_blank" href="/marketers/ko/docs/people-based-attribution-pba-overview">People-Based Attribution(PBA)</Anchor> 을 구현하여 채널, 웹사이트를 포함한 플랫폼 및 기기 전반에 걸친 고객 여정을 통합적으로 파악할 수 있습니다. 이를 통해 웹-to-앱, 전환 경로 분석, 원시 데이터를 제공합니다.
* <Anchor target="_blank" href="/marketers/ko/docs/server-to-server-events-api-for-mobile-s2s-mobile">백엔드 서버</Anchor>: 웹사이트나 앱에서 사용자가 취한 행동과 관계없이 이벤트가 발생합니다. 예: 구독 자동 갱신
* 하이브리드:  이 문서에서 설명하는 것처럼 앱이 설치된 기기의 모바일 웹사이트에서 이벤트가 발생합니다. JavaScript로 앱스플라이어 SDK API를 호출하여 인앱 이벤트를 기록합니다.

이 가이드에서는 하이브리드 시나리오를 다룹니다. HTML 뷰와 네이티브 뷰를 연결하여 HTML 뷰에서 이벤트를 기록하고 앱으로 전송하는 방법을 알아봅니다.

<div id="note" />

> 📘 **참고**
>
> 앱에서 **하이브리드 플러그인**(예: Cordova, Ionic, React Native, 또는 Flutter)을 사용하여 앱스플라이어를 연동한 경우, 이 가이드에서 설명하는 연결 방법은 적용되지 않습니다.
>
> 웹뷰 기반 이벤트는 <Anchor target="_blank" href="/marketers/ko/docs/server-to-server-events-api-for-mobile-s2s-mobile">앱스플라이어 Server-to-Server (S2S) API</Anchor>를 사용하여 전송하는 것이 좋습니다.

<div id="example" />

> 📄 **예시**
>
> 구독 서비스를 제공하는 하이브리드 앱이 있습니다. 웹 사이트에서 실제로 로드되는 웹 뷰에 구독 양식을 구현합니다.
>
> 웹 뷰에서 구독 인앱 이벤트를 기록하고 구독 유형이나 가격 같은 관련 데이터를 네이티브 코드로 전송할 수 있습니다.
>
> 네이티브 코드는 데이터를 수집하고 앱스플라이어 SDK를 사용하여 구독 인앱 이벤트를 전송합니다.
>
> <Image align="center" alt="" src="https://files.readme.io/b7162e6a421e2981490f5a5519e20879cfa9abf2d0eb84c5d59bd1a4e7aa8e22-360002884745.png" />

<div id="recording-in-app-events-in-hybrid-apps" />

### 하이브리드 앱에서 인앱 이벤트 기록하기

이 가이드에서는 하이브리드 앱의 인앱 이벤트를 기록하는 두 가지 방법을 안내합니다:

* **[권장]** [**JavaScript 인터페이스**](/docs/in-app-events-for-hybrid-apps#javascript-인터페이스): 네이티브 JavaScript 인터페이스를 사용하여 HTML 또는 웹 뷰와 네이티브 코드 간의 통신을 설정합니다. 이런 방식으로 웹 뷰에서 네이티브 코드로 인앱 이벤트 관련 데이터를 보낼 수 있습니다. 네이티브 코드가 데이터를 받으면 SDK를 사용해 앱스플라이어로 전송합니다.
* [**URL 로딩**](/docs/in-app-events-for-hybrid-apps#url-로딩): 이 방식에서는 네이티브 코드가 URL 로딩 이벤트를 감지합니다. 네이티브 코드가 특정 URL의 로딩 이벤트를 수신 대기하고 URL 파라미터에서 데이터를 추출하도록 설정할 수 있습니다. 그런 다음 데이터가 SDK로 전달됩니다.

<div id="javascript-interface" />

## JavaScript 인터페이스

Android와 iOS 모두 웹 뷰에서 네이티브 코드를 호출할 수 있는 네이티브 JavaScript 인터페이스를 제공합니다.

* Android: <Anchor target="_blank" href="https://developer.android.com/guide/webapps/webview">JavaScriptInterface</Anchor>
* iOS: <Anchor target="_blank" href="https://developer.apple.com/documentation/JavaScriptcore">JavaScriptCore</Anchor>

URL 로딩과 비교한 네이티브 JavaScript 인터페이스 사용의 장점:

* URL 로딩을 수신 대기하는 로직을 구현할 필요가 없습니다.
* 다른 구현 방식보다 네이티브 인터페이스를 사용하는 편이 좋습니다.
* URL 파라미터를 파싱할 필요가 없습니다.
* 코드가 줄어들어 유지보수 작업도 줄어듭니다.

구현은 다음 단계로 구성됩니다.

1. 웹뷰 또는 웹 페이지용 HTML 코드
2. 웹뷰용 네이티브 코드 구현

<div id="android" />

<Accordion title="Android">

<div id="html-code-for-android" />

#### Android용 HTML 코드

웹 뷰 또는 웹 페이지에 다음 HTML 코드를 추가하세요:

```html Markup
<h1>Recording Event From Web View</h1>
<div id="main">
 <button id="recordEvent" onclick="recordEvent()"> Record Event </button>
</div>
<script type="text/JavaScript">
<!-- Set Customer User ID -->
function setCustomerUserId(){
   app.setCustomerUserId(customerUserId)
}
function recordEvent(){
   var eventName = "af_purchase"
   var eventParams = "{\"af_revenue\":\"6.72\", \"af_content_type\": \"wallets\", \"af_content_id\": \"15854\"}";
   app.recordEvent(eventName, eventParams)
}
</script>
```

이벤트 값을 전달할 때는 다음 사항에 유의하세요.

* 이벤트 값은 JSON을 문자열로 변환한 형태로 전달하세요.

  ```html Markup
  "{\"af_revenue\":\"6.72\", \"af_content_type\": \"wallets\", \"af_content_id\": \"15854\"}"
  ```
* 발생할 수 있는 문제를 방지하기 위해 앱스플라이어는 인앱 이벤트 이름에 영문 소문자와 숫자(a-z 및 0-9)만 사용할 것을 권장합니다.

<div id="webactivity-class" />

#### WebActivity 클래스

다음 코드를 사용하여 웹 액티비티 클래스를 생성합니다:

```java
public class WebActivity extends AppCompatActivity {
 WebView web;

 @Override
 public void onCreate(Bundle savedInstanceState) {
  super.onCreate(savedInstanceState);
  setContentView(R.layout.activity_web);
  web = (WebView) findViewById(R.id.webView);
  web.getSettings().setJavaScriptEnabled(true);
  web.addJavaScriptInterface(new MainJsInterface(getApplicationContext()), "app");
  web.loadUrl("https://yourwebsite.com");
 }
}
```

상단의 코드는 웹뷰와 네이티브 코드를 연결해 주는 브릿지 역할을 수행하는 **app** 객체를 만듭니다.

<div id="javascript-interface-class" />

#### JavaScript 인터페이스 클래스

`JavaScriptInterface`로 `recordEvent()` 를 구현할 MainJsInterface 클래스를 생성합니다

```java
public class MainJsInterface {
 Context mContext;

 MainJsInterface(Context c) {
  mContext = c;
 }

 //Set Customer User ID
 @JavaScriptInterface
 public void setCustomerUserId(String customerUserId){
   AppsFlyerLib.getInstance().setCustomerUserId(customerUserId);
 }

 @JavaScriptInterface
 public void recordEvent(String name, String json){
  Map<String, Object> params = null;
  if(json!=null) {
   try {
    JSONObject jsonObject = new JSONObject(json);
    params = new HashMap<>();
    Iterator keys = jsonObject.keys();
    while (keys.hasNext()) {
     String key = keys.next();
     Object value = jsonObject.opt(key);
     params.put(key, value);
    }
   } catch (JSONException e) {
    e.printStackTrace();
   }
  }
  AppsFlyerLib.getInstance().logEvent(this.mContext, name, params);
 }
}
```

위 코드는 웹 뷰에서 JavaScript를 사용해 호출할 수 있는 `recordEvent` 메서드를 선언합니다.

HTML 코드에서 메서드가 `app.recordEvent(eventName, eventParams)`를 사용해 호출되는 것을 확인할 수 있습니다. 앞서 웹뷰와 네이티브 코드 사이의 다리 역할을 하도록 **app**을 설정했던 것을 기억해 보세요. 따라서 **app**은 MainJsInterface 클래스에서 정의한 `recordEvent` 메서드를 호출할 수 있습니다.

</Accordion>

<div id="ios" />

<Accordion title="iOS">

<div id="html-code-for-ios" />

#### iOS용 HTML 코드

다음 HTML 코드를 웹 뷰 또는 웹페이지에 추가합니다.

```html Markup
<body>
 <h1>Recroding Event From Web View</h1>
 <div id="main">
  <button id="recordEvent" onclick="recordEvent()"> Record Event </button>
 </div>
 <script type="text/JavaScript">
   <!-- Set Customer User ID --> 
   function setCustomerUserId(){  
    customerUserIdwebkit.messageHandlers.cuid.postMessage(customerUserId); 
   }
   function recordEvent(){
    var eventName = "af_purchase"
    var eventParams = "{\"af_revenue\":\"6.72\", \"af_content_type\": \"wallets\", \"af_content_id\": \"15854\"}";
    webkit.messageHandlers.event.postMessage(eventName + "+" + eventParams);
   }
 </script>
</body>
```

위 코드는 버튼을 클릭할 때 함수가 실행되도록 설정합니다. 이 함수는 `eventName` 및 `eventParams` 변수를 설정하고, `webkit.messageHandlers`를 사용해 이를 네이티브 코드로 전달합니다.

이벤트 값을 전달할 때 다음 사항에 유의하세요.

* 이벤트 값은 JSON 문자열로 변환하여 전달하세요.

  ```html Markup
  "{\"af_revenue\":\"6.72\", \"af_content_type\": \"wallets\", \"af_content_id\": \"15854\"}"
  ```
* 발생할 수 있는 문제를 방지하기 위해 앱스플라이어는 인앱 이벤트 이름에 영문 소문자와 숫자(a-z 및 0-9)만 사용할 것을 권장합니다.

<div id="note-1" />

> 📘 **참고**
>
> HTML 코드는 Objective C와 Swift에서 모두 사용할 수 있습니다.

#### Objective C

<div id="web-view-controller" />

#### 웹 뷰 컨트롤러

웹뷰 컨트롤러의 뷰 컨트롤러 내부에 다음 코드를 추가하세요.

```objectivec
-(void)loadView{
 [super loadView];

 WKWebViewConfiguration *configuration =
 [[WKWebViewConfiguration alloc] init];
 [configuration.userContentController
 addScriptMessageHandler:self name:@"event"];

 _webView = [[WKWebView alloc] initWithFrame:self.view.frame
         configuration:configuration];
 [self.view addSubview:_webView];
}

- (void)viewDidLoad {

 [super viewDidLoad];

 NSString* page = @"https://yourwebsite.com";

 NSURL *url = [NSURL URLWithString:page];
 NSURLRequest *request = [NSURLRequest requestWithURL:url];

 [_webView loadRequest:request];

 }

- (void)userContentController:(WKUserContentController *)userContentController
  didReceiveScriptMessage:(WKScriptMessage *)message {

 NSString* messageBody = message.body;
 NSString* eventName = [messageBody componentsSeparatedByString:@"+"][0];
 NSString* eventValue = [messageBody componentsSeparatedByString:@"+"][1];
 [self recordEvent:eventName eventValue:eventValue];
}

- (void)recordEvent:(NSString*)eventName eventValue:(NSString*)eventValue{

 NSData *eventValuedata = [eventValue dataUsingEncoding:(NSUTF8StringEncoding)];

 NSDictionary *eventValueDict = [NSJSONSerialization JSONObjectWithData:eventValuedata options:NSJSONReadingMutableContainers error:nil];

 [[AppsFlyerLib shared] logEvent:eventName withValues:eventValueDict];

}
```

위 코드는 웹 뷰의 메시지를 수신합니다. 메시지에는 이벤트 이름과 이벤트 값이 포함됩니다. 코드가 수신된 메시지를 감지하면 이를 `recordEvent` 메서드로 전달하며, 해당 메서드는 값을 파싱하여 네이티브 SDK의 `logEvent` 메서드를 호출합니다.

<div id="swift-webview-controller" />

#### Swift WebView 컨트롤러

웹 뷰 컨트롤러에 다음 코드를 추가하세요:

```swift
import WebKit
import UIKit
import AppsFlyerLib
import JavaScriptCore

 class JSViewController: UIViewController, WKNavigationDelegate, WKScriptMessageHandler {
   func userContentController(_ userContentController: WKUserContentController, didReceive message: WKScriptMessage) {
    if message.name == "event" {
      let messageBody = message.body as? String
      let eventName = messageBody?.components(separatedBy: "+")[0]
      let eventValue = messageBody?.components(separatedBy: "+")[1]
      recordEvent(eventName: eventName!, eventValue: eventValue!) 
    } else if message.name == "cuid" {
      AppsFlyerLib.shared().customerUserID = message.body as? String
    }
 }

 var webView: WKWebView!
 override func loadView(){
  webView = WKWebView()
  webView.navigationDelegate = self
  view = webView
 }

 override func viewDidLoad() {
  super.viewDidLoad()
  let url = URL(string: "https://yourwebsite.com")!
  webView.load(URLRequest(url: url))
  webView.configuration.userContentController.add(self, name:"event")
 }

 func recordEvent(eventName: String, eventValue: String) {

  var eventValueDict = [String: String]()

  let eventValuesData = eventValue.data(using: String.Encoding.utf8)
  do {
   eventValueDict = try (JSONSerialization.jsonObject(with: eventValuesData!, options:[]) as? [String: String])!
  } catch let error as NSError{
   print(error)
  }

  AppsFlyerLib.shared().logEvent(eventName as String?, withValues: eventValueDict)
 }

}
```

위 코드는 웹 뷰의 메시지를 수신합니다. 메시지에는 이벤트 이름과 이벤트 값이 포함됩니다. 코드가 수신된 메시지를 감지하면 이를 `recordEvent` 메서드로 전달하며, 해당 메서드는 값을 파싱하여 앱스플라이어 SDK의 `logEvent` 메서드를 호출합니다.

</Accordion>

<div id="url-loading" />

## URL 로딩

Android와 iOS 모두 url 로딩 이벤트를 수신하는 네이티브 메서드를 구현합니다. 이 메서드를 사용하면 다음을 수행할 수 있습니다:

* 특정 URL의 로딩 이벤트 수신
* URL에 추가된 파라미터 추출
* 네이티브 코드에서 해당 파라미터 사용

아래 구현은 두 단계로 구성됩니다:

1. 웹뷰 또는 웹페이지를 위한 HTML 코드
2. URL 로딩을 위한 네이티브 코드 구현

<div id="webview-implementation" />

### 웹뷰 구현

<div id="html-code-for-both-android-webview-and-ios-wkwebview" />

#### HTML 코드 (Android 웹뷰 및 iOS WKWebView 모두에 사용)

```html Markup
<html>
<head>
</head>
 <body>
  <h1>Recording From Web View</h1>
  <div id="main">
   <input id="button" type="button" value="Record Event" />
  </div>
  <script type="text/JavaScript">
  function recordEvent(eventName,eventValue){
   var iframe = document.createElement("IFRAME");
   iframe.setAttribute("src", "af-event://inappevent?eventName="+eventName+"&eventValue="+eventValue);
   document.documentElement.appendChild(iframe);
   iframe.parentNode.removeChild(iframe);
   iframe = null;
  }
  var button = document.getElementById("button");
  button.onclick = function(event) {
   var eventName = "af_purchase";
   var eventValue = "{\"af_revenue\":\"6.72\", \"af_content_type\": \"wallets\", \"af_content_id\": \"15854\"}";
   recordEvent(eventName, eventValue);
  }
  </script>
 </body>
</html>
```

위 코드는 실제 웹 페이지의 일부로 포함되거나 웹뷰에 네이티브 방식으로 로드될 수 있습니다.

위 코드는 버튼이 클릭될 때 함수가 실행되도록 설정합니다. 함수는 사용자 지정 URL을 로드하는 iframe 요소를 생성합니다. URL이 로드되면 Android 또는 iOS의 네이티브 메서드가 실행되고, 이어서 앱스플라이어 SDK의 `logEvent` 메서드가 호출됩니다.

모든 필수 파라미터(이벤트 이름과 이벤트 값)는 URL에 추가됩니다. 아래 Android 및 iOS 코드 예제는 파라미터를 추출해 앱스플라이어 SDK의 `logEvent` 메서드에 전달하는 방법을 보여줍니다.

이벤트 값을 전달할 때는 다음 사항에 유의하세요.

* 이벤트 값을 JSON 스트링으로 변환해 전달하세요.

  ```
  "{\"af_revenue\":\"6.72\", \"af_content_type\": \"wallets\", \"af_content_id\": \"15854\"}"
  ```
* 발생할 수 있는 문제를 방지하기 위해 앱스플라이어는 인앱 이벤트 이름에 영문 소문자와 숫자(a-z 및 0-9)만 사용할 것을 권장합니다.

<div id="native-implementation" />

### 네이티브 구현

<Tabs>
<Tab title="Android">

<div id="ios-implementation" />

<div id="android-implementation" />

#### Android 구현

Android 웹뷰는 웹뷰에서 알림을 수신하는 WebViewClient를 사용합니다. `shouldOverrideUrlLoading`에서 웹뷰의 URL 로딩 이벤트를 처리할 수 있습니다:

```java
@Override
public boolean shouldOverrideUrlLoading(WebView view, String url) {
	if (url.startsWith("af-event://")) {
		String[] urlParts = url.split("\\?");
		if (urlParts.length > 1) {
			String query = urlParts[1];
			String eventName = null;
			HashMap<String, Object> eventValue = new HashMap<>();

			for (String param : query.split("&")) {
				String[] pair = param.split("=");
				String key = pair[0];
				if (pair.length > 1) {
					if ("eventName".equals(key)){
						eventName = pair[1];
					} else if ("eventValue".equals(key)){
						JSONObject event;
						JSONArray keys;
						try {
							event = new JSONObject(pair[1]);
							keys = event.names();
							for (int i = 0; i < keys.length(); i++){
								eventValue.put(keys.getString(i), event.getString(keys.getString(i)));
							}
						} catch (JSONException e) {
							e.printStackTrace();
						}
					}
				}
			}
			AppsFlyerLib.getInstance().logEvent(getApplicationContext(),eventName,eventValue);
		}
		return true;
	}
	view.loadUrl(url);
	return true;

}
```

</Tab>

<Tab title="iOS">

#### iOS 구현

<Tabs>
<Tab title="Objective C">

웹뷰 컨트롤러의 `shouldStartLoadWithRequest` 메서드에 다음 코드를 추가하세요.

```objectivec
- (void)viewDidLoad {
 [super viewDidLoad];
 NSString *page = @"https://yourwebsite.com";

 NSURL *url = [NSURL URLWithString:page];
 NSURLRequest *request = [NSURLRequest requestWithURL:url];

 _webView = [[WKWebView alloc] initWithFrame:self.view.frame];
 _webView.navigationDelegate = self;
 [_webView loadRequest:request];
 _webView.frame = CGRectMake(self.view.frame.origin.x,self.view.frame.origin.y, self.view.frame.size.width, self.view.frame.size.height);
 [self.view addSubview:_webView];
}

-(void)webView:(WKWebView *)webView decidePolicyForNavigationAction:(WKNavigationAction* )navigationAction decisionHandler:(void (^)(WKNavigationActionPolicy))decisionHandler {
 decisionHandler(WKNavigationActionPolicyAllow);
 NSString *url = navigationAction.request.URL.absoluteString;
 if([url containsString:(@"af-event")]){
  [self recordEvent:(url)];
 }
}

- (void)recordEvent:(NSString*)url{

 NSString *eventNameAndEventValueString = [url componentsSeparatedByString: @"?"][1];

 NSArray *eventNameAndEventValueArray = [eventNameAndEventValueString componentsSeparatedByString: @"&"];

 NSString *eventName = [eventNameAndEventValueArray[0] componentsSeparatedByString: @"="][1];

 NSString *eventValueParams = [eventNameAndEventValueArray[1] componentsSeparatedByString: @"="][1];
 NSString *decodedValueParams = [eventValueParams stringByRemovingPercentEncoding];
 NSData *eventValuedata = [decodedValueParams dataUsingEncoding:(NSUTF8StringEncoding)];
 NSDictionary *eventValue = [NSJSONSerialization JSONObjectWithData:eventValuedata options:NSJSONReadingMutableContainers error:nil];

 if (eventName != nil){
  [[AppsFlyerLib shared] logEvent:eventName withValues:eventValue];

 }

}
```

위 코드는 모든 URL 로드를 감지합니다. "af-event"를 포함한 URL이 로드되면 네이티브 `recordEvent` 메서드가 트리거됩니다. 네이티브 `recordEvent` 메서드는 필요한 파라미터(eventName과 eventValue)를 추출하여 네이티브 SDK `logEvent` 메서드로 전달합니다.

</Tab>

<Tab title="Swift">

웹 뷰 컨트롤러의 `webView(_:decidePolicyFor:decisionHandler:)` 메서드에 다음 코드를 추가하세요.

```swift
import WebKit
import UIKit
import AppsFlyerLib
class WebViewController: UIViewController, WKNavigationDelegate {
 var webView: WKWebView!
 override func loadView(){
  webView = WKWebView()
  webView.navigationDelegate = self
  view = webView
 }

 override func viewDidLoad() {
  super.viewDidLoad()
  let url = URL(string: "https://yourwebsite.com")!
  webView.load(URLRequest(url: url))

 }

 func webView(_ view: WKWebView, decidePolicyFor navigationAction: WKNavigationAction, decisionHandler: ((WKNavigationActionPolicy) -> Void)) {
  decisionHandler(.allow)
  let pageUrl = navigationAction.request.url?.absoluteString

  if(pageUrl?.hasPrefix("af-event://") ?? false){

   let scanner = Scanner(string: pageUrl!)
   scanner.charactersToBeSkipped = CharacterSet(charactersIn: "&?")
   scanner.scanUpTo("?", into: nil)
   var tempString, eventName : NSString?
   var eventValue: [String: String] = Dictionary()

   while(scanner.scanUpTo("&", into: &tempString)){

    if let tempString = tempString {
     if(tempString.hasPrefix("eventName=") && tempString.length > 10){
      eventName = tempString.substring(from: 10) as NSString
     }
     if(tempString.hasPrefix("eventValue=") && tempString.length > 11){
      let eventValues = tempString.components(separatedBy: "=")[1].removingPercentEncoding
      let eventValuesData = eventValues?.data(using: String.Encoding.utf8)
      do {
       eventValue = try (JSONSerialization.jsonObject(with: eventValuesData!, options:[]) as? [String: String])!
      } catch let error as NSError{
       print(error)
      }
     }
    }
   }

   if(eventName != nil){
    if let eventName = eventName {
     // record event
     AppsFlyerLib.shared().logEvent(eventName as String?, withValues: eventValue)
    }

   }

  }

 }

}
```

위 코드는 모든 URL 로드를 감지합니다. "af-event"를 포함한 URL이 로드되면 필요한 파라미터(eventName 및 eventValue)를 추출하여 네이티브 SDK `logEvent` 메서드로 전달합니다.

</Tab>
</Tabs>

</Tab>
</Tabs>

<div data-zendesk-anchors="introduction=%EA%B0%9C%EC%9A%94 h_01HGWH2AEJ0DHTGD41YN7R5A1V=%EA%B0%9C%EC%9A%94 h_01KB7M7ZSM5AZACJNB32F65A62=%EC%B0%B8%EA%B3%A0 h_01HGWH2AEJZHV3KZR0ZPPFK71T=%EC%98%88%EC%8B%9C recording-inapp-events-in-hybrid-apps=%ED%95%98%EC%9D%B4%EB%B8%8C%EB%A6%AC%EB%93%9C-%EC%95%B1%EC%97%90%EC%84%9C-%EC%9D%B8%EC%95%B1-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EA%B8%B0%EB%A1%9D%ED%95%98%EA%B8%B0 h_01HGWH2AEJFEZY7WBJTFP9N3AN=%ED%95%98%EC%9D%B4%EB%B8%8C%EB%A6%AC%EB%93%9C-%EC%95%B1%EC%97%90%EC%84%9C-%EC%9D%B8%EC%95%B1-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EA%B8%B0%EB%A1%9D%ED%95%98%EA%B8%B0 JavaScript-interface=javascript-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4 h_01HGWH2AEJFVDZBPRS8DP64TRY=javascript-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4 h_01HGWH2AEKB47CJ386AN7NNX4Y=android html-code-for-android=android%EC%9A%A9-html-%EC%BD%94%EB%93%9C h_01HGWH2AEKZG98VWPECP6FBHN3=android%EC%9A%A9-html-%EC%BD%94%EB%93%9C webactivity-class=webactivity-%ED%81%B4%EB%9E%98%EC%8A%A4 h_01HGWH2AEKA5X1DPWS51WRCMD4=webactivity-%ED%81%B4%EB%9E%98%EC%8A%A4 JavaScript-interface-class=javascript-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4-%ED%81%B4%EB%9E%98%EC%8A%A4 h_01HGWH2AEK07MGR1FPFSWXYRKP=javascript-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4-%ED%81%B4%EB%9E%98%EC%8A%A4 h_01HGWH2AEN4WHKBSM69S200F5H=ios html-code-for-ios=ios%EC%9A%A9-html-%EC%BD%94%EB%93%9C h_01HGWH2AENKC2EEYJPW9KZDVJS=ios%EC%9A%A9-html-%EC%BD%94%EB%93%9C h_01HGWH2AENTMA7A71K2Y7XQF9T=%EC%B0%B8%EA%B3%A0-1 h_01HGWH2AENGAWEGD5TRTR2P6PR=objective-c web-view-controller=%EC%9B%B9-%EB%B7%B0-%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC h_01HGWH2AENJVMVHSDPMKBP6HNT=%EC%9B%B9-%EB%B7%B0-%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC swift-webview-controller=swift-webview-%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC h_01HGWH2AENV1J1M0KH36K1YSCJ=swift-webview-%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC url-loading=url-%EB%A1%9C%EB%94%A9 h_01HGWH2AENV0Q83A0GF8NK7S4B=url-%EB%A1%9C%EB%94%A9 webview-implementation=%EC%9B%B9%EB%B7%B0-%EA%B5%AC%ED%98%84 h_01HGWH2AENFH6M2ZQSGH4EGEGB=%EC%9B%B9%EB%B7%B0-%EA%B5%AC%ED%98%84 html-code-for-both-android-webview-and-ios-wkwebview=html-%EC%BD%94%EB%93%9C-android-%EC%9B%B9%EB%B7%B0-%EB%B0%8F-ios-wkwebview-%EB%AA%A8%EB%91%90%EC%97%90-%EC%82%AC%EC%9A%A9 h_01HGWH2AENEDT95283SQZDHPCD=html-%EC%BD%94%EB%93%9C-android-%EC%9B%B9%EB%B7%B0-%EB%B0%8F-ios-wkwebview-%EB%AA%A8%EB%91%90%EC%97%90-%EC%82%AC%EC%9A%A9 native-implementation=%EB%84%A4%EC%9D%B4%ED%8B%B0%EB%B8%8C-%EA%B5%AC%ED%98%84 h_01HGWH2AENS43N93D65RN80VXN=%EB%84%A4%EC%9D%B4%ED%8B%B0%EB%B8%8C-%EA%B5%AC%ED%98%84 android-implementation=android-%EA%B5%AC%ED%98%84 h_01HGWH2AEN0QYYJJGV90A27VAM=android-%EA%B5%AC%ED%98%84 ios-implementation=android-%EA%B5%AC%ED%98%84 h_01HGWH2AEN38VWNXE90BHGQQ9A=android-%EA%B5%AC%ED%98%84" />
