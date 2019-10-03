# How to get SafetyNet API key from the original app

## First method: using a proxy like Burp Suite, Fiddler or Charles

### Requirements
* Magisk
* EdXposed
* [TrustMeAlready](https://repo.xposed.info/module/com.virb3.trustmealready)
  (Xposed Module)

### Steps
1. Setup your preferred proxy to listen to all interfaces
	* [Burp Suite](https://support.portswigger.net/customer/portal/articles/1841101-configuring-an-android-device-to-work-with-burp)

2. You need to search for this URL:
https://www.googleapis.com/androidcheck/v1/attestations/attest?alt=PROTO&key=THIS_IS_THE_API_KEY

3. The API key shuold be in the query parameters

## Second method: decompiling the APK
1. Open the APK with JaDX GUI
2. Click on the search icon 

	![](images/jadx-search-1.png)

3. Search for `"zaS"`

	![](images/jadx-search-2.png)

4. Open the first result
	* (Optional) You can either switch to Smali view or keep the Code view

		![](images/jadx-search-3.png)

5. Search for the key, it should look something like this 

	```java
	String[] x = {"A", "I", "zaS", "y", "XX", "X", "XX", "XXX", "X", "X", "XXX", "X", "X", "X", "XXX", "X", "X", "X", "X", "X", "X", "XXXX", "X", "X", "X", "X"};
	```

6. Now remove all unnecessary characters and extract something like this

	`AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX`

	(It should start with `AIzaSy` and be 39 characters long)

<details><summary>Key location for every version</summary>
<p>
McDonald's v2.2.2: <code>com.rha</code>
</p>
</details>
