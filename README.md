<h1 align="center">Interview Preparation</h1>


<p align="center">
<a href="https://twitter.com/0xAwali"><img src="https://img.shields.io/twitter/follow/0xAwali?style=social"></a>
</p>


### What is a tweak ?

Piece of software that modifies the behavior of iOS or other applications at runtime typically to add new features or customize the interface.

### Why can't you run a Jailbreak tweak or frida directly on a non-jailbroken device ?

iOS enforces code signing at the kernel level so unsigned binaries , dylibs or injected code won't execute unless the device is jailbroken or the application has been re-signed with a provisioning profile that allows it e.g. via sideloadly or a developer certificate with the right entitlements.


### What is Mach-O file ?
File format used for executables , object code , shared libraries , dynamically loaded code and core dumps and it was developed to replace the older **a.out** format and is primarily used by systems based on the **Mach kernel** including **macOS and iOS** for their native executables , libraries and object code and every Mach-O file has a structured layout consisting of three main parts :
1. **Mach-O Header** contains essential information about the file.
2. **Load Commands** a series of variable-length commands that reference data pages elsewhere in the file.
3. **Segments** one or more segments and each containing between 0 and 255 sections.


### The Mach-O header contains several critical pieces of information :

- **Magic Number** `0xfeedface` for 32-bit code and `0xfeedfacf` for 64-bit architectures.
- **CPU Type and Subtype** indicates the instruction set architecture e.g. x86, ARM and its specific version.
- **File Type** defines the file's purpose such as a relocatable object file , demand-paged executable , core file or shared library.
- **Flags** a 32-bit field with various settings that control how the file is loaded and executed e.g. whether it's safe to run with root privileges or if the heap should be non-executable.


### What is dyld shared cache ?

Major optimization technique used by apple's operating systems including **macOS , iOS , tvOS and watchOS** so it is essentially a single large file or a set of files that packages together almost all system dynamic libraries dylibs and frameworks allowing them to be loaded much more efficiently and the primary goal of the shared cache is to **dramatically reduce application launch time and save memory** by following :
1. **Pre-linking** the `update_dyld_shared_cache` tool or an equivalent process during OS build or installation merges all the system dylibs into the cache file and it also resolves the connections between them , creating special regions called **"branch mappings"** or older **"branch islands"** that stitch the different libraries together.
2. **Runtime mapping** so when the system starts , `dyld` maps the entire shared cache into memory.
3. **On-Demand access** when a process needs a system library , `dyld` checks if it's in the shared cache and the process simply maps the corresponding portion of the cache directly into its own address space.

### What are iOS jailbreak types ?

- **Tethered** jailbreak only lasts until the device restarts and after a reboot , the phone won’t boot properly unless you reconnect it to a computer and re-run the jailbreak tool to boot it each time.
- **Semi-tethered** jailbreak make the phone boots normally but into a non-jailbroken state and jailbreak-dependent tweaks and applications don’t work until you reconnect to a computer and re-run the jailbreak tool.
- **Semi-untethered** jailbreak make the phone boots into a normal and non-jailbroken state after a reboot and you can re-enable the jailbreak from the device itself usually by opening a jailbreak application that’s sideloaded onto the phone with no computer needed.
- **Untethered** jailbreak persists through reboots so the phone boots straight into a jailbroken state with no extra steps.


### What's the difference between rootful and rootless jailbreaks ?

- **Rootful** modifies the actual root filesystem `/Applications`, `/Library`etc. directly.
- **Rootless** keeps `/` read-only and places all jailbreak artifacts under an isolated prefix like `/var/jb/`which evades detection logic written only for classic rootful paths.


### How does jailbreak work ?

1. **Exploit a bootrom or kernel vulnerability** to gain arbitrary code execution e.g.`checkm8` are unpatchable since they live in read-only silicon.
2. **Patch the kernel in memory** to disable code-signing enforcement and sandbox restrictions.
3. **Remount the root filesystem read-write** or rootless jailbreaks do overlay a separate writable filesystem instead of touching `/`.
4. **Install a package manager** and inject a bootstrap `/var/jb/` on rootless jailbreaks so tweaks and `su`equivalent binaries become available.
5. **Respring** to apply changes without a full reboot.

### What is Info.plist ?

Structured configuration file that sits inside every iOS application bundle and the system reads it at launch to learn essential facts about the application e.g. its identity , capabilities and how it should be launched.


### What is the main difference between the four iOS architecture layers ?

- **Core OS**: It holds the kernel , drivers and system configuration and handles memory , security and hardware communication.
- **Core Services**: Provides fundamental system services apps rely on such as data storage , networking , location and motion sensors.
- **Media**: Handles graphics , audio and video, with frameworks like Core Image , Core Audio , Core Animation , OpenGL and AVFoundation.
- **Cocoa Touch**: It provides the UI and user-facing features UIKit , MapKit , GameKit , MessageUI , including touch handling and app lifecycle.



### What are the main iOS security features ?

**1. Platform-Level Security :**
- **Secure Boot Chain :** Each stage of startup Boot ROM , bootloader and  kernel is cryptographically verified by the previous one so only apple-signed code runs at boot.
- **Secure Enclave :** Dedicated coprocessor that stores and protects sensitive data such as biometric templates and encryption keys and it is isolated from the main processor.
- **System Software Authorization :** Apple signs and verifies iOS updates which prevents downgrades to vulnerable versions.

**2. Data Protection :**

- **Hardware Encryption :** Every file is encrypted with AES so using keys tied to the device and the user’s passcode.
- **Data Protection API :** Developers choose protection classes that control when files are accessible for example only when the device is unlocked.
	1. **Complete Protection** `NSFileProtectionComplete` : Only while the device is unlocked , the key is discarded shortly after the device locks.
	2. **Protected Unless Open** `NSFileProtectionCompleteUnlessOpen` : Files can be created while locked and a file opened before locking stays accessible until closed and it's useful for background downloads or uploads.
	3. **Protected Until First User Authentication** `NSFileProtectionCompleteUntilFirstUserAuthentication` : Accessible after the user unlocks once following a reboot and stays accessible until the next reboot and this is the **default** for third-party application data.
	4. **No Protection** `NSFileProtectionNone` : Always accessible even while locked and it is still encrypted with the device key but the key is always available.
- **KeyChain :** An encrypted store for passwords , tokens and keys that used instead of plain files or UserDefaults.

**3. Application-Level Security :**

- **Code Signing :** Applications must be signed with a valid certificate and the system won’t run unsigned or modified code.
- **Application Sandbox :** Each application runs in its own container and can’t access other applications’ data or system files without permission.
- **Entitlements and Permissions :** Access to the camera , location , contacts and so on requires declared entitlements and explicit user consent.
- **Application Store Review :** Applications are vetted before distribution which adds a layer of screening.

**4. Runtime Exploit Mitigation :**

- **Address Space Layout Randomization :** Randomizes memory addresses to make exploits harder.
- **Execute Never :** Marks memory as either writable or executable and never both and blocking classic code injection.
- **Stack Canaries :** Detect stack buffer overflows.

**5. Network and Authentication :**

- **Application Transport Security :** Enforces HTTPS with modern TLS by default.
- **Touch ID / Face ID and Passcode :** Biometric and passcode authentication backed by the Secure Enclave.


### What's the difference Darwin OS and XNU ?

- **Darwin:** is a **complete core operating system** underneath appple platforms and it includes the kernel **plus** core libraries , system services and a Unix userland.
    - Darwin contains **XNU**, `libSystem`, `launchd`, BSD command-line tools and foundational system libraries.
- **XNU:** is the central component inside Darwin and it is a hybrid kernel combining Mach , BSD , and IOKit.
    - XNU provides **Mach** for IPC , virtual memory and thread scheduling , **BSD** for POSIX syscalls , networking , process model and **IOKit** for device drivers.


### What's the difference between `UIViewController` , `UIApplicationDelegate` and `UISceneDelegate` ?

- **UIViewController:** manages a single screen's view hierarchy and user interaction.
- **UIApplicationDelegate:** handles application-wide lifecycle events e.g. launch , background , termination , push notifications , URL opens at the process level.
- **UISceneDelegate:** manages the lifecycle and state of a single **scene** and each scene represents one window or UI presentation of the application and each gets its own `UISceneDelegate` instance.

### What's the difference between a Custom URL Scheme and a Universal Link ?

- **Custom URL Scheme:** application-defined scheme  e.g. `scheme://host/` registered in `Info.plist` under `CFBundleURLTypes` so any application can claim the same scheme.
- **Universal Link:** uses standard `https://` links tied to a verified domain via `apple-app-site-association`hosted at `https://HOST/.well-known/apple-app-site-association`and cryptographically associated with the application Team ID so it can't be hijacked the same way.

```swift
// Custom URL scheme handling
func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
    // parse url.scheme, url.host, url.path, url.query
    return true
}
```

```swift
// Universal Link handling
func application(_ application: UIApplication, continue userActivity: NSUserActivity,
                  restorationHandler: @escaping ([UIUserActivityRestoring]?) -> Void) -> Bool {
    guard userActivity.activityType == NSUserActivityTypeBrowsingWeb,
          let url = userActivity.webpageURL else { return false }
    return true
}
```

### What's the difference between a provisioning profile and an entitlements file ?

- **Provisioning Profile:** define the bundles the application ID , allowed devices and signing certificate and ties a binary to a specific Team ID and application identifier so iOS will trust and run it.
- **Entitlements:** property list declaring which privileged capabilities the application is granted e.g. keychain access groups , application groups , associated domains , push notifications , data protection class , embedded in the signature and checked at install or runtime.

### What's the difference between normal , when in use and always permissions ?

- **Normal:** Capabilities like network access that iOS grants without asking.
- **When In Use:** User-granted at runtime via `Info.plist` e.g. `NSCameraUsageDescription` shown only while the application is in the foreground.
- **"Always":** Persistent access e.g. background location that typically requires an additional explicit prompt after the "when in use" grant.


### What is WebKit ?

WebKit is the foundational browser engine and framework that powers all web content rendering on Apple's platforms and the primary tool for using WebKit is a class called **`WKWebView`** and it is a platform-native view object designed to seamlessly embed web content into an app's UI.



### What is the IPA structure ?

iOS applications are distributed as `.ipa` files which are just ZIP archives

```ruby
NAME.ipa  ← ZIP archive
└── Payload/
    └── NAME.app/                        ← Application bundle
        ├── NAME                         ← Mach-O executable file
        ├── Info.plist                   ← Bundle ID , permissions , URL schemes
        ├── embedded.mobileprovision     ← Provisioning profile , entitlements
        ├── PkgInfo
        ├── _CodeSignature/
        │   └── CodeResources            ← Hashes of all bundle files
        ├── Frameworks/                  ← Embedded libraries
        │   └── SomeLib.framework/
        ├── Base.lproj/                  ← Storyboards and nibs
        │   ├── Main.storyboardc
        │   └── LaunchScreen.storyboardc
        ├── Assets.car                   ← Compiled images and assets
        └── config.json                  ← Example bundled resource
```

And the application’s data container on the device separate from the bundle

```ruby
/var/mobile/Containers/
├── Bundle/Application/<UUID>/
│   └── NAME.app/                        ← The bundle above
│
└── Data/Application/<UUID>/             ← Application sandbox
    ├── Documents/                       ← User data
    ├── Library/
    │   ├── Preferences/
    │   │   └── id.bundle.name.plist  ← UserDefaults
    │   ├── Caches/                      ← Cached data
    │   └── Application Support/         ← Databases , application files
    ├── SystemData/
    └── tmp/                             ← Temporary files
```


### What's the difference between Application Sandbox paths ?


1. **Application Data : -** 

	- **`Documents`**: `/var/mobile/Containers/Data/Application/{Application-UUID}/Documents/` is user-generated content included in iTunes or iCloud backups unless excluded.
	- **`Library/Caches`**: `/var/mobile/Containers/Data/Application/{Application-UUID}/Library/Caches/` is regenerable data, not backed up.
	- **`Library/Preferences`**: `/var/mobile/Containers/Data/Application/{Application-UUID}/Library/Preferences/` is where `UserDefaults` plist files are stored.
	- **`tmp`**: `/var/mobile/Containers/Data/Application/{Application-UUID}/tmp/` is the location for short-lived , disposable temporary files.

2. **Application Shared Data : -** 

	- **Application Group container:** `/private/var/mobile/Containers/Shared/AppGroup/GROUP-ID/` is the shared container for apps and their extensions and the `{Group-ID}` is a specific identifier for the app group not the app's UUID.

3. **Application Bundle : -** 

	- **Bundle**: `/private/var/containers/Bundle/Application/{Application-UUID}/` is the application's actual executable and resources.

### What is `Application-UUID` ?

The `{Application-UUID}` regenerated each time an application is installed or updated so code should always use the provided APIs like `FileManager` or `NSSearchPathForDirectoriesInDomains` to get these paths at runtime rather than hardcoding a UUID.



### What is Inter-Process Communication ?

IPC is the controlled set of channels applications and system processes use to talk to each other and make applications read each other’s directly e.g. :
1. **URL Schemes :** Custom links like `scheme://path` that open or pass data to another app.
2. **Pasteboard :** Shared storage for copy and paste so anything an application copies e.g. passwords , tokens may leak.
3. **Application Groups and Shared Containers :** Applications from the same developer share a container directory , `UserDefaults` suite or keychain access group.
4. **XPC Services :** An application talks to a separate helper process such as an applicarion extension or system daemon that can run with different privileges.

### How application A talk to  application B using inter-process communication ?


```ruby
Application A
 │  1. Build a request using a high-level API
 ▼
CFPort / XPC / MIG / DO        ← convenience layers (serialize data , manage connections)
 │  2. Turn it into a Mach message
 ▼
Mach Messages                  ← the real wire format (mach_msg() syscall)
 │  3. Trap into the kernel
 ▼
XNU kernel                     ← validates , copies and queues the message
 │  4. Deliver to the receiver's port queue
 ▼
Application B
```


1. **Application A builds a request** with a high-level API e.g.  an XPC dictionary like `{action: "getStatus"}`.
2. **The library serializes it** into a Mach message with a header that includes the destination port and a reply port.
3. **Application A calls `mach_msg()`** which traps into the XNU kernel.
4. **XNU validates the request** and checks that application A really holds a send right for that port name then copies the message into kernel memory.
5. **XNU translates port rights** and the kernel converts them from application A’s namespace to application B’s.
6. **XNU appends a trailer** containing the sender’s **audit token** PID , UID so application A cannot forge it because the kernel writes it.
7. **XNU enqueues the message** on the destination port so application B blocked in `mach_msg()` waiting to receive and wakes up.
8. **Application deserializes the message** reads the audit token to learn who sent it and runs the handler.
9. **Application B replies** through the reply port and the same path runs in reverse.

### What are the four high-level APIs ?

1. **XPC** stands for **XNU Inter-Process Communication** and it sends structured data e.g. dictionaries , strings , file descriptors over Mach under the hood.
2. **MIG** stands for **Mach Interface Generator** it’s essentially **Remote Procedure Call** over Mach and many low-level system and kernel interfaces use it.
3. **CFPort** stands for **CFMessagePort** is a core foundation wrapper for named local message ports to create a local port , register a name and another process creates a remote port by that name to send data.
4. **DO** stands for **Distributed Objects** is an older Objective-C mechanism where you call methods on a proxy object as if it were local and the call is forwarded to the other process.

### What is Mach IPC and the APIs built on top of it ?

1. Mach IPC stands for mach inter-process communication and it is the low-level , kernel-managed message passing used on iOS and macOS where processes send messages to ports kernel message queues using port rights and most other IPC is built on top of it.
2. MIG stands for mach interface generator and it is essentially remote procedure call over mach so you define an interface and it generates client and server stubs that handle port creation and message sending so you call named functions instead of raw message IDs.
3. XPC stands for XNU inter-process communication and it is a high-level API that sends serialized , structured data e.g. dictionaries , strings , file descriptors between processes over mach under the hood and it is heavily used for sandboxed helper services and daemons.

### What is Automatic Reference Counting ?

It is the memory management mechanism for Objective-C and Swift where the compiler inserts retain and release calls at compile time and an object is freed when its reference count reaches zero and its main pitfall is retain cycles where two objects strongly reference each other and these are solved with `weak` or `unowned` references but it is not garbage collection because there is no runtime collector.


### What are Dispatch Queues ?

Dispatch Queues are part of grand central dispatch and its apple’s concurrency framework so you submit blocks of work to a queue and the system schedules them on a managed thread pool and you don’t create threads manually.

Serial queues run one task at a time in order while concurrent queues run multiple tasks simultaneously and the main queue is a serial queue tied to the main thread and used for UI updates.


### What is Demangled swift symbols ?

Demangled swift symbols are the human-readable versions of the encoded names that the Swift compiler generates for your code as swift compiles your code so every function , type , property and method needs a unique name in the binary so the linker can tell them apart :

```ruby
$s4MyApp7CounterC9incrementyyF
```

```ruby
MyApp.Counter.increment() -> ()
```

- `$s` is the Swift symbol prefix and older versions used `_T` or `$S`
- `4MyApp` is the module name e.g. length 4 and name)
- `7Counter` is the type name and `C` marks it as a class and length is 7
- `9increment` is the function name and length is 9
- `yyF` encodes the signature e.g. takes no arguments , returns void and marks it as a function

### What's the difference between Keychain , UserDefaults and Core Data for storage ?

- **Keychain:** Hardware-encrypted secure storage for credentials or tokens that governed by `kSecAttrAccessible` data protection classes.
- **UserDefaults:** Plain plist-backed key-value storage under `Library/Preferences/` and its unencrypted and readable with filesystem access on a jailbroken device.
- **Core Data:** Structured local databases that its unencrypted by default unless the application layers its own encryption e.g. realm's built-in AES-256 option or SQLCipher.

### What's the difference between WKWebView and the legacy UIWebView ?

- **UIWebView:** its deprecated and runs in-process without built-in process isolation and JIT.
- **WKWebView:** Runs in a separate process `WebContent` and supports a JS bridge via `WKScriptMessageHandler` and its the only option apple currently allows in App Store apps.

```swift
let contentController = WKUserContentController()
contentController.add(self, name: "NAME")
let config = WKWebViewConfiguration()
config.userContentController = contentController
let webView = WKWebView(frame: .zero, configuration: config)

// JS side calls: window.webkit.messageHandlers.NAME.postMessage(value)

func userContentController(_ userContentController: WKUserContentController,
                            didReceive message: WKScriptMessage) {
    // message.body
}
```

### What is your methodology to test an iOS application ?

#### 1 - Environment test cases

1. **Jailbreak detection** test if the application checks for jailbreak artifacts e.g. `/Applications/Cydia.app` , `/var/jb/` , writable system paths , `fork()` success , suspicious dylibs in the process image or Cydia URL scheme `cydia://`handler presence  and attempt bypass by using dopamine roothide.
2. **Hook detection** test if the application scans loaded dylibs , memory maps or open ports e.g. frida's default `27042` to detect frida , cycript or objection and attempt bypass by renaming `frida-server` using frida's `frida-gadget` embedded mode or patching detection checks.
3. **Debugger detection** test if the application calls `ptrace(PT_DENY_ATTACH, ...)` or checks `sysctl` for the `P_TRACED` flag to detect an attached debugger and attempt bypass by hooking `ptrace`or `sysctl` at the native layer or patching the call out of the binary.
4. **Simulator detection** test if the application checks `TARGET_OS_SIMULATOR`, architecture or hardware model strings to detect it's running in Xcode's simulator rather than a real device.

#### 2 - Integrity test cases

1. **Code signature validation** test whether the application independently re-validates its own Mach-O signature or embedded provisioning profile beyond what the OS already checks at launch to detect resigned IPA installs and attempt bypass by patching the stored hash or entitlement check.
2. **Binary encryption checks** confirm whether the shipped binary is still fairplay encrypted `cryptid` flag in the Mach-O load commands versus already decrypted which affects what static analysis is directly possible without first dumping a decrypted copy e.g. via `frida-ios-dump`.

#### 3 - Code test cases

1. **Code encryption** test whether sensitive code paths or assets are further encrypted for resisting static analysis in hopper , IDA or ghidra.
2. **Code obfuscation** test whether Swift or Objective-C symbol names , strings and control flow have been obfuscated and how resistant that is to class-dump , hopper , IDA or ghidra
3. **Cross-reference hiding** test whether calls are hidden via Objective-C runtime `objc_msgSend` indirection, `NSSelectorFromString`, dynamic library loading or Swift protocol witness tables that make static call-graph tracing harder.
4. **Client-side information disclosure** check for hardcoded secretsor API keys in `Info.plist`, compiled strings or embedded `.plist` and `.json` config files.

#### 4 - IPC test cases

**Deep Link** check whether deep link configured to handle incorrectly and allow us to start hidden functions or doing unauthorized actions.

- Using plistutil to display Info.plist content

```ruby
plistutil --infile Info.plist --outfile Info.plist.xml 
```

- Using text editor to read Info.plist.xml content

```ruby
<key>CFBundleURLTypes</key>
	<array>
		<dict>
			<key>CFBundleURLName</key>
			<string>NAME</string>
			<key>CFBundleURLSchemes</key>
			<array>
				<string>SCHEME</string>
			</array>
		</dict>
</array>
```

**Pasteboard** check whether sensitive fields passwords , OTPs , card numbers are copyable to the shared pasteboard and whether `UIPasteboard`'s `expirationDate` or local-only option is used to limit exposure.

- Using ideviceinstaller to get the application name

```ruby
ideviceinstaller list --user
```

- Using objection to read pasteboard

```ruby
objection --name "APPLICATION NAME" start
```

```ruby
ios pasteboard monitor
```


**NSUserActivity** check whether `NSUserActivity.userInfo` carries sensitive data e.g. session tokens and PII that gets synced via iCloud and Handoff to other trusted devices and whether `isEligibleForSearch` or `isEligibleForHandoff` are disabled for sensitive screens.

- Using ideviceinstaller to get the application name

```ruby
ideviceinstaller list --user
```

- Using objection to inspect activity objects at runtime

```ruby
objection --name "APPLICATION NAME" start
```

```ruby
ios hooking watch class_method "NSUserActivity" "setUserInfo:"
```


**Share Sheet** check whether the application excludes sensitive data from `activityItems` before presenting the share sheet and whether `excludedActivityTypes` is used to block risky targets like AirDrop or social posting for confidential content.

- Using ideviceinstaller to get the application name

```ruby
ideviceinstaller list --user
```

- Using objection to hook the share sheet entry point

```ruby
objection --name "APPLICATION NAME" start
```

```ruby
ios hooking watch class_method "UIActivityViewController" "initWithActivityItems:applicationActivities:"
```


**Drag and Drop** check whether draggable items e.g. `UIDragInteraction` and `NSItemProvider` expose sensitive data cross-application e.g. dragging a card number field into another application and whether `teamIdentifier` and local-only restrictions are set to confine drops to the same app or team.

- Using ideviceinstaller to get the application name

```ruby
ideviceinstaller list --user
```

- Using objection to monitor item providers created for drag sessions

```ruby
objection --name "APPLICATION NAME" start
```

```ruby
ios hooking watch class_method "NSItemProvider" "initWithObject:"
```


**XPC Services within application sandbox** check whether the XPC connection validates the calling process `xpc_connection_set_event_handler`before accepting messages carrying sensitive payloads.

- Using ideviceinstaller to get the application name

```ruby
ideviceinstaller list --user
```

- Using objection to list loaded services and hook connection handling

```ruby
objection --name "APPLICATION NAME" start
```

```ruby
ios hooking search classes xpc
```

**Application Intents** check whether intent handlers e.g. `INIntent` `SiriKit` expose sensitive actions to Siri or Shortcuts without re-authentication.

- Using ideviceinstaller to get the application name

```ruby
ideviceinstaller list --user
```

- Using objection to hook the intent handler

```ruby
objection --name "APPLICATION NAME" start
```

```ruby
ios hooking watch class_method "INExtension" "handlerForIntent:"
```


#### 5 - WebView test cases

1. Inspect from a computer

```ruby
webView.isInspectable = true
```

2. Allow JavaScript

```ruby
let config = WKWebViewConfiguration()
config.defaultWebpagePreferences.allowsContentJavaScript = true
```

```ruby
let config = WKWebViewConfiguration()
config.preferences.javaScriptEnabled = true
```


3. File access via `file://`

```ruby
let config = WKWebViewConfiguration()
let webView = WKWebView(frame: .zero, configuration: config)
let fileURL = Bundle.main.url(forResource: "index", withExtension: "html")!
webView.loadFileURL(fileURL, allowingReadAccessTo: fileURL.deletingLastPathComponent())
```

4. File access from file URLs 

```ruby
let config = WKWebViewConfiguration()
config.preferences.setValue(true, forKey: "allowFileAccessFromFileURLs")
```

5. Bypass Same Origin Policy

```ruby
let config = WKWebViewConfiguration()
config.setValue(true, forKey: "allowUniversalAccessFromFileURLs")
```

6. Expose a native object to JavaScript

```ruby
class Bridge: NSObject, WKScriptMessageHandler {
    func userContentController(_ controller: WKUserContentController,
                               didReceive message: WKScriptMessage) {
        if let arg = message.body as? String {

        }
    }
}
let config = WKWebViewConfiguration()
config.userContentController.add(Bridge(), name: "NAME")
```

```ruby
<script>
  window.webkit.messageHandlers.NAME.postMessage("value");
</script>
```

```ruby
class Bridge: NSObject, WKScriptMessageHandlerWithReply {
    func userContentController(_ controller: WKUserContentController,
                               didReceive message: WKScriptMessage,
                               replyHandler: @escaping (Any?, String?) -> Void) {
        replyHandler("\(message.body)", nil)
    }
}

let config = WKWebViewConfiguration()
config.userContentController.addScriptMessageHandler(Bridge(), contentWorld: .page, name: "NAME")
```

```ruby
<script>
  window.webkit.messageHandlers.NAME.postMessage("value").then(output => {
    document.write("<pre>" + output + "</pre>");
  });
</script>
```

#### 6 - Network test cases

1. **SSL Certificate Pinning** test whether the application validates the server certificate or public key beyond the system trust store or a pinning library like TrustKit to resist MITM even with a trusted proxy CA profile installed on the device.
2. **Application transport security exceptions** check `Info.plist`'s `NSAppTransportSecurity` for `NSAllowsArbitraryLoads` or per-domain exceptions that weaken HTTPS enforcement.

#### 7 - Storage test cases

- Using `objection` to inspect the application's data directories

- Using ideviceinstaller to get the application name

```ruby
ideviceinstaller list --user
```

- Using objection to list loaded services and hook connection handling

```ruby
objection --name "APPLICATION NAME" start
```

```ruby
env
```

1. **Caches** temporary files not backed up.

```ruby
cd /var/mobile/Containers/Data/Application/UUIDv4/Library/Caches/
```

2. **Documents** user-visible and backed-up files.

```ruby
cd /var/mobile/Containers/Data/Application/UUIDv4/Documents/
```

3. **Preferences** backs `UserDefaults`, readable plaintext.

```ruby
cd /var/mobile/Containers/Data/Application/UUIDv4/Library/Preferences/
```

```ruby
plistutil --infile BUNDLEID.plist --outfile Info.plist.xml
```

4. **Keychain dump** using `objection` or frida to enumerate stored items.

- Using ideviceinstaller to get the application name

```ruby
ideviceinstaller list --user
```

- Using objection to list loaded services and hook connection handling

```ruby
objection --name "APPLICATION NAME" start
```

```ruby
ios keychain dump
```

5. **Database files**

```ruby
find . -name "*.sqlite" -o -name "*.realm" -o -name "*.db"
```

```ruby
sqlite3 FILE.sqlite
```

```ruby
.tables
```

```ruby
select * from TABLE;
```

6. **Application Group shared container**

```ruby
cd /private/var/mobile/Containers/Shared/AppGroup/GROUP-ID/
```

#### 8 - File Provider extension test cases

- Using `plistutil` to display Info.plist content

```ruby
plistutil --infile Info.plist --outfile Info.plist.xml
```

- Using text editor to read Info.plist.xml content

```ruby
<key>NSExtension</key>
<dict>
	<key>NSExtensionPointIdentifier</key>
	<string>com.apple.fileprovider-nonui</string>
	<key>NSExtensionPrincipalClass</key>
	<string>FileProviderExtension</string>
	<key>NSExtensionFileProviderDocumentGroup</key>
	<string>NAME</string>
</dict>
```

- Using `plistutil` to display the extension's entitlements

```ruby
plistutil --infile archived-expanded-entitlements.xcent --outfile Entitlements.plist.xml
```

- Using text editor to read Entitlements.plist.xml content

```ruby
<key>com.apple.security.application-groups</key>
<array>
	<string>NAME</string>
</array>
```

#### 9 - Runtime test cases

1. **Biometric or passcode authentication bypass** test whether Face ID or Touch ID `LAContext.evaluatePolicy` gating is enforced server-side or purely a client-side boolean that can be flipped by hooking the completion handler with Frida.
2. **Token storage and expiry** check whether tokens live in Keychain vs UserDefaults or memory and whether expiry or revocation is enforced server-side after logout.
3. **Application memory** check the process heap or stack for sensitive data left resident e.g. via Frida's `Memory.scan` or an `idevicecrashreport`memory dump.
4. **Sensitive data in system logs** check unified logging `os_log`, `NSLog` output via Console.app or `idevicesyslog` for leaked secrets.
5. **Background screenshots or Application switcher snapshot** check whether a blur or placeholder view is set in `applicationDidEnterBackground` to prevent sensitive UI from being cached in the Application switcher snapshot.
6. **Clipboard** confirm the application disables copy on sensitive fields or uses `UITextField.isSecureTextEntry` appropriately without also allowing copy-paste leakage.

#### 10 - Misconfiguration test cases

1. **Over-privileged entitlements** compare declared entitlements in `Info.plist` against actual application functionality.
2. **Touch ID or Face ID fallback misuse** check whether a failed biometric falls back to an insecure code path instead of denying access.
3. **Weak or broken algorithms** check for ECB mode , hardcoded IVs , MD5 or SHA-1 used for integrity or home-grown crypto instead of CryptoKit or CommonCrypto best practice.
4. **Backup exclusion** test whether sensitive files are marked with `NSURLIsExcludedFromBackupKey` and confirm an iTunes and Finder backup doesn't expose them.
5. **Third-party and supply chain** check CocoaPods or SPM dependency versions against known CVEs.
6. **Firebase and third-party API keys** check whether the embedded config exposes open read or write rules reachable directly from the application and confirm keys are scoped or restricted appropriately.

#### 11 - Native layer test cases

1. **Dylib native analysis** decompile embedded `.dylib` or `.a` static libraries or C code called via Swift's C-interop or Objective-C++ bridging for hardcoded secrets or checks reimplemented natively specifically to defeat Objective-C or Swift-layer hooking.
#### 12 - Business logic and server-side

1. **IDOR** parameter tampering on user and object IDs in API calls the app makes.
2. **Rate limiting** check auth and OTP endpoints discovered via application traffic e.g. via burpsuite on the device.
3. **And so on** check SQLi , SSRF , LFI etc on the backend the application talks to.
