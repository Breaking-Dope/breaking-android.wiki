# 안드로이드 - Kakao SDK Guide documentation


> 본 글은 [Kakao Developers](https://developers.kakao.com/docs/latest/ko/getting-started/app)의 **카카오 로그인** 공식 문서를 참고하였음.
> 

- **Written by: 박태현**
- **Language: Kotlin**

&nbsp;


# 1. 카카오 로그인 이해하기

- 카카오 로그인은 카카오 계정의 사용자 자격정보(닉네임, 이메일, 프로필 사진 등)로 **인가 코드**를 받아오고, 받아온 인가 코드를 통해 **액세스 토큰**과 **리프레시 토큰을** 얻는 2단계로 구성된다.
- 즉 **Redirect Request**를 보내는데, 다음과 같은 2단계로 이루어진다.
    1. 앱에서 사용자 클라이언트와 서비스 서버가 인가 코드를 요청하도록 함.
    2. 받아온 인가 코드로 다시 카카오 인증 서버에 토큰 발급을 요청

- ![Untitled](https://user-images.githubusercontent.com/31824443/176995969-337d112f-b916-4bf1-aaf8-f0dffe34e94c.png)


---
&nbsp;
# 2. 애플리케이션 등록

## 1. 카카오 로그인 애플리케이션 등록

- 먼저, 카카오 SDK API를 사용하기 위해서는 Kakao Developers (카카오 개발자 웹 사이트)에 [앱을 등록](https://developers.kakao.com/docs/latest/ko/getting-started/app)해야 한다.
- 문서의 시작하기→애플리케이션 등록 과정을 참고하자.

---
&nbsp;
# 3. 카카오 로그인

## 1. 필요한 모듈 설정하기

### 1-1. bundle.gradle(Project)에 SDK 레파지토리 설정

```java
// 최신 Android Studio에서는 allprojects 사용 불가능
allprojects {    
    repositories {        
        google()        
        jcenter()        
        maven { url 'https://devrepo.kakao.com/nexus/content/groups/public/'}    
    }
}
```

### 1-2. settings.gradle에 SDK 레파지토리 설정

```java
// 최신 안드로이드의 버전에서는 settings.gradle만 설정할 것!
dependencyResolutionManagement {    
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)    
        repositories {        
            google()        
            mavenCentral()        
            maven { url 'https://devrepo.kakao.com/nexus/content/groups/public/' }    
    }
}
```

### 1-3. bundle.gradle(Module)에 dependencies 추가

```java
dependencies {
  implementation "com.kakao.sdk:v2-all:2.11.0" // 전체 모듈 설치, 2.11.0 버전부터 지원
  implementation "com.kakao.sdk:v2-user:2.11.0" // 카카오 로그인
  implementation "com.kakao.sdk:v2-talk:2.11.0" // 친구, 메시지(카카오톡)
  implementation "com.kakao.sdk:v2-story:2.11.0" // 카카오스토리
  implementation "com.kakao.sdk:v2-share:2.11.0" // 메시지(카카오톡 공유)
  implementation "com.kakao.sdk:v2-navi:2.11.0" // 카카오내비
  implementation "com.kakao.sdk:v2-friend:2.11.0" // 카카오톡 소셜 피커, 리소스 번들 파일 포함
}
```

---

## 2. 설정하기

### 2-1. 인터넷 사용 권한 설정

```java
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.sample">
 
    <!-- 인터넷 사용 권한 설정-->
    <uses-permission android:name="android.permission.INTERNET" />

    <application
    android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
    ...
```

### 2-2. Java 8 사용 설정하기

```java
// Java 8 사용을 위한 build.gradle(Module) 설정
android {

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }

    kotlinOptions {
        jvmTarget = "1.8"
    }
}
```

### 2-3. 키 해시 등록하기

- 카카오 API 호출을 위해서는 Kakao developer에 키 해시를 등록해야한다.
- **키 해시란 인증서의 지문 값을 해싱한 값**으로, 악성 앱인지 판별하는 데에 사용된다. 용도에 따라 **디버그**와 **릴리즈 키 해시** 2가지가 있다.
- 여러 명의 개발자가 한 프로젝트를 사용한다면, 각 개발자들의 환경에 따라 디버그 키스토어가 다르므로 **디버그 키 해시를 모두 등록**해야 한다.
- Kakao SDK를 이용하여 키 해시를 확인하고, 이를 developers에 등록하자.
    
    ```kotlin
    import com.kakao.sdk.common.util.Utility
    
    var keyHash = Utility.getKeyHash(this)
    ```
    

### 2-4. 네이티브 앱 키로 Kakao SDK 초기화하기

- Application 클래스를 상속한 클래스를 만들어서 Global한 카카오 SDK 초기화가 필요하다.
    
    ```kotlin
    class GlobalApplication : Application() {
      override fun onCreate() {
        super.onCreate()
        // 다른 초기화 코드들
    
        // Kakao SDK 초기화
        KakaoSdk.init(this, "{NATIVE_APP_KEY}")
      }
    }
    ```
    
- AndroidManifast.xml에 초기화한 클래스 이름을 추가한다.
    
    ```xml
    <application
        <!-- android:name 설정 -->
        android:name=".GlobalApplication"
        ...
    >
    ```
    

 

### 2-5. Redirect URI 설정

- 위에서 말했듯이 카카오 로그인 기능을 구현을 위해서 리다이렉션을 통해 인가 코드를 받아야 한다.
- 이를 위해 메니페스트에 특정 액티비티 설정이 필요하다. (`AuthCodeHandlerActivity.kt`도 만들어두자)

       Ex) 앱 키가 1234567이라면, scheme 값은 kakao1234567이다.

```xml
<activity 
    android:name="com.kakao.sdk.auth.AuthCodeHandlerActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        
        <!-- Redirect URI: "kakao${NATIVE_APP_KEY}://oauth" -->
        <data android:host="oauth"
                android:scheme="kakao${NATIVE_APP_KEY}" />
    </intent-filter>
</activity
```

> 여기까지 Kakao API 호출을 위한 환경 세팅은 마쳤다. 아래부터 본격적인 카카오 로그인 코드를 살펴본다.
> 

---
&nbsp;
## 3. 카카오 로그인 예시

### 3-1. 기본적인 로그인 구현 코드

- `isKaKaoTalkLoginAvailable()` : 카카오톡 어플의 설치 여부를 판단한다.
- `loginWithKakaoTalk()` : 카카오톡 어플로 로그인한다.
- `loginWithKakaoAccount()` : 카카오 계정으로 로그인한다.

```kotlin
        // 카카오계정 로그인 공통 callback
        // 카카오톡으로 로그인 할 수 없어 카카오계정으로 로그인할 경우 사용됨
        val callback: (OAuthToken?, Throwable?) -> Unit = { token, error ->
            if (error != null) {
                Log.d(TAG, "카카오계정으로 로그인 실패", error)
            } else if (token != null) {
                Log.d(TAG, "카카오계정으로 로그인 성공 ${token.accessToken}")

                var intent1 = Intent(this,SecondActivty::class.java) // ::를 쓰는 이유는 코틀린에서는 클래스나 인스턴스 참조 시에 콜론을 2개 사용하기 때문!
                startActivity(intent1)
            }
        }

        // 카카오톡이 설치되어 있으면 카카오톡으로 로그인, 아니면 카카오계정으로 로그인
        if (UserApiClient.instance.isKakaoTalkLoginAvailable(applicationContext)) {
            UserApiClient.instance.loginWithKakaoTalk(applicationContext) { token, error ->
                if (error != null) {
                    Log.d(TAG, "카카오톡으로 로그인 실패", error)

                    // 사용자가 카카오톡 설치 후 디바이스 권한 요청 화면에서 로그인을 취소한 경우,
                    // 의도적인 로그인 취소로 보고 카카오계정으로 로그인 시도 없이 로그인 취소로 처리 (예: 뒤로 가기)
                    if (error is ClientError && error.reason == ClientErrorCause.Cancelled) {
                        return@loginWithKakaoTalk
                    }

                    // 카톡이 설치되어 있지만, 연결된 카카오계정이 없는 경우, 카카오계정으로 로그인 시도
                    UserApiClient.instance.loginWithKakaoAccount(applicationContext, callback = callback)
                } else if (token != null) {
                    Log.d(TAG, "카카오톡으로 로그인 성공 ${token.accessToken}")
                }
            }
        } else { // 카카오톡 설치가 안 되어있는 경우
            UserApiClient.instance.loginWithKakaoAccount(applicationContext, callback = callback)
        }
```

### 3-2. 토큰 유효성 체크

- 사용자가 기존 로그인을 통해 발급받은 토큰이 있는지, 있다면 유효한지 확인한다.
- 만약 유효하지 않다면→>다시 로그인하여 토큰 발급
- 만약 유효하다면→필요에 의해 토큰 갱신 가능
- `hasToken()` : 액세스 토큰 혹은 리프레시 토큰이 있는지 확인한다.
- `accessTokenInfo {tokenInfo, error->...}` : 토큰의 세부정보(회원번호, 만료까지 남은 시간)그리고 에러를 확인할 수 있다.
    
    ```kotlin
    if (AuthApiClient.instance.hasToken()) {
        UserApiClient.instance.accessTokenInfo { _, error ->
            if (error != null) {
                if (error is KakaoSdkError && error.isInvalidTokenError() == true) {
                    //로그인 필요
                }
                else {
                    //기타 에러
                }
            }
            else {
                //토큰 유효성 체크 성공(필요 시 토큰 갱신됨)
            }
        }
    }
    else {
        //로그인 필요
    }
    ```
    

### 3-3. 로그아웃 (토큰 삭제)

- 액세스 토큰과 리프레시 토큰을 모두 만료시켜, 더 이상 사용자 정보로 카카오 API를 호출할 수 없도록 한다.
    
    ```kotlin
    // 로그아웃
    UserApiClient.instance.logout { error ->
        if (error != null) {
            Log.e(TAG, "로그아웃 실패. SDK에서 토큰 삭제됨", error)
        }
        else {
            Log.i(TAG, "로그아웃 성공. SDK에서 토큰 삭제됨")
        }
    }
    ```
    

### 3-4. 사용자 정보 가져오기

- 현재 로그인한 사용자의 정보를 불러온다.
- 클래스 `UserApiClient`의 컴페니언 객체인 `instance` 에서 `me()` 라는 메소드를 호출하여 user객체를 반환한다.
- 반환된 `user`객체를 통하여
    - `user.KakaoAccount?.email`,
    - `user.KakaoAccount?.nickname`,
    - `user.KakaoAccount?.thumbnailImageUrl`  와 같은 정보를 얻을 수 있다.
    
    ```kotlin
    // 사용자 정보 요청
    UserApiClient.instance.me { user, error ->
        if (error != null) {
            Log.e(TAG, "사용자 정보 요청 실패", error)
        }
        else if (user != null) {
            Log.i(TAG, "사용자 정보 요청 성공" +
                    "\n회원번호: ${user.id}" +
                    "\n이메일: ${user.kakaoAccount?.email}" +
                    "\n닉네임: ${user.kakaoAccount?.profile?.nickname}" +
                    "\n프로필사진: ${user.kakaoAccount?.profile?.thumbnailImageUrl}")
        }
    }
    ```
    

> 보다 자세한 내용은 이후 프로젝트 진행을 하면서 추가할 예정이다. 더 많은 사용법이 궁금하다면 [공식 문서 링크](https://developers.kakao.com/docs/latest/ko/kakaologin/android)를 참고하자.
> 

---
&nbsp;
# 4. OkHttp3를 이용한 토큰 검증 테스트

## 1. 검증 메커니즘

1. 카카오 로그인을 통해 액세스 토큰을 받았다면, 우리 프로젝트인 브레이킹의 백앤드 서버에게 토큰을 전달한다.
2. 백앤드 서버에서 해당 토큰이 유효한지 카카오 서버에 검증 요청을 하고 응답을 통해 올바른 토큰인지 확인하게 된다.
    
    ⇒ 따라서, 1번처럼 백앤드 서버에 토큰을 전달해주기 위해서는 안드로이드 스튜디오에서 HTTP 통신이 필요한데, 테스트로 `Okhttp3` 라이브러리를 사용하였다.
    

## 2. 필요 라이브러리 모듈

- bundle.gradle (Module)
    
    ```java
    // Okhttp3
    implementation 'com.squareup.okhttp3:okhttp:3.12.1'
    ```
    

## 3. 백앤드 서버 요청 코드

- 카카오 로그인의 경우 `userApiClient` 클래스를 통해 사용자의 직접적인 Request없이 토큰을 받아올 수 있다. (구글 로그인의 경우, 토큰 정보를 얻기 위해서는 `requestbody`에 상세 요청정보를 실어서 보내줘야 한다.)
- 따라서 카카오의 경우는 바로 받아온 토큰 값을 우리 서버로 한 번 request하였다.

```kotlin
        /** 요청 URL
         1. https://team-dope.link:8443/oauth/sign-in/kakao
         2. http://team-dope.link:8080/oauth/sign-in/kakao
        **/
        val url = URL("https://team-dope.link:8443/oauth/sign-in/kakao")

        val jsonObj = JSONObject()  // JSON 선언

        // Token Log
        jsonObj.put("accessToken", token)
        Log.d(TAG,"accessToken test : "+token)

        // JSON 요청
        val client=  OkHttpClient()
        var rqBody = RequestBody.create(MediaType.parse("application/json; charset=utf-8"), jsonObj.toString())

        // 데이터를 담아 보낼 바디
        val requestBody = Request.Builder()
            .url(url)
            .post(rqBody)
            .addHeader("Accept", "application/json")
            .build()

        client.newCall(requestBody).enqueue(object : Callback {
            override fun onFailure(call: Call, e: IOException) {
                Log.d(TAG,"Failed Response")
                e.printStackTrace()
                Log.e(TAG, e.toString()) // 에러 내용 출력
            }

            override fun onResponse(call: Call, response: Response) {
                Log.d(TAG,"Success onResponse")
                println(response.body()?.string())
                println(response.headers())
            }
        })
```

---