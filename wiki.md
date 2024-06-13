## Report Info


**User Action**: `crash report`  
**Sender**: `TermuxInstaller`  
**Report Timestamp**: `2024-06-13 06:43:19.240 UTC`  
##

## Nix Bootstrap Error

### StackTraces

```
java.net.UnknownHostException: Unable to resolve host "nix-on-droid.unboiled.info": No address associated with hostname
	at java.net.Inet6AddressImpl.lookupHostByName(Inet6AddressImpl.java:163)
	at java.net.Inet6AddressImpl.lookupAllHostAddr(Inet6AddressImpl.java:103)
	at java.net.InetAddress.getAllByName(InetAddress.java:1152)
	at com.android.okhttp.Dns$1.lookup(Dns.java:41)
	at com.android.okhttp.internal.http.RouteSelector.resetNextInetSocketAddress(RouteSelector.java:178)
	at com.android.okhttp.internal.http.RouteSelector.nextProxy(RouteSelector.java:144)
	at com.android.okhttp.internal.http.RouteSelector.next(RouteSelector.java:86)
	at com.android.okhttp.internal.http.StreamAllocation.findConnection(StreamAllocation.java:176)
	at com.android.okhttp.internal.http.StreamAllocation.findHealthyConnection(StreamAllocation.java:128)
	at com.android.okhttp.internal.http.StreamAllocation.newStream(StreamAllocation.java:97)
	at com.android.okhttp.internal.http.HttpEngine.connect(HttpEngine.java:302)
	at com.android.okhttp.internal.http.HttpEngine.sendRequest(HttpEngine.java:245)
	at com.android.okhttp.internal.huc.HttpURLConnectionImpl.execute(HttpURLConnectionImpl.java:465)
	at com.android.okhttp.internal.huc.HttpURLConnectionImpl.getResponse(HttpURLConnectionImpl.java:411)
	at com.android.okhttp.internal.huc.HttpURLConnectionImpl.getInputStream(HttpURLConnectionImpl.java:248)
	at com.android.okhttp.internal.huc.DelegatingHttpsURLConnection.getInputStream(DelegatingHttpsURLConnection.java:211)
	at com.android.okhttp.internal.huc.HttpsURLConnectionImpl.getInputStream(HttpsURLConnectionImpl.java:30)
	at java.net.URL.openStream(URL.java:1072)
	at com.termux.app.TermuxInstaller$2.run(TermuxInstaller.java:189)
Caused by: android.system.GaiException: android_getaddrinfo failed: EAI_NODATA (No address associated with hostname)
	at libcore.io.Linux.android_getaddrinfo(Native Method)
	at libcore.io.ForwardingOs.android_getaddrinfo(ForwardingOs.java:73)
	at libcore.io.BlockGuardOs.android_getaddrinfo(BlockGuardOs.java:202)
	at libcore.io.ForwardingOs.android_getaddrinfo(ForwardingOs.java:73)
	at java.net.Inet6AddressImpl.lookupHostByName(Inet6AddressImpl.java:142)
	... 18 more

```
##


## Nix Files Info


**TERMUX_REQUIRED_FILES_DIR_PATH ($PREFIX)**: `/data/data/com.termux.nix/files`  
**ANDROID_ASSIGNED_FILES_DIR_PATH**: `/data/user/0/com.termux.nix/files`  

```
$ echo 'ls info:'
/system/bin/ls -lhdZ '/data/data' '/data/user/0' '/data/data/com.termux.nix' '/data/user/0/com.termux.nix' '/data/data/com.termux.nix/files' '/data/user/0/com.termux.nix/files' '/data/user/0/com.termux.nix/files' '/data/user/com.termux.nix/files' '/data/data/com.termux.nix/files/usr-staging' '/data/data/com.termux.nix/files/usr' '/data/data/com.termux.nix/files/home' '/data/data/com.termux.nix/files/usr/bin/login' 2>&1
echo; echo 'mount info:'
/system/bin/grep -E '( /data )|( /data/data )|( /data/user/[0-9]+ )' /proc/self/mountinfo 2>&1 | /system/bin/grep -v '/data_mirror' 2>&1

ls info:
ls: /data/user/com.termux.nix/files: No such file or directory
ls: /data/data/com.termux.nix/files/usr/bin/login: No such file or directory
drwxrwx--x 466 system  system  u:object_r:system_data_file:s0                  52K 2024-06-13 02:35 /data/data
drwx------   5 u0_a516 u0_a516 u:object_r:app_data_file:s0:c4,c258,c512,c768  3.4K 2024-06-13 03:10 /data/data/com.termux.nix
drwxrwx--x   6 u0_a516 u0_a516 u:object_r:app_data_file:s0:c4,c258,c512,c768  3.4K 2024-06-13 08:42 /data/data/com.termux.nix/files
drwx------   3 u0_a516 u0_a516 u:object_r:app_data_file:s0:c4,c258,c512,c768  3.4K 2024-06-13 03:10 /data/data/com.termux.nix/files/home
drwx------   2 u0_a516 u0_a516 u:object_r:app_data_file:s0:c4,c258,c512,c768  3.4K 2024-06-13 08:42 /data/data/com.termux.nix/files/usr
drwx------   2 u0_a516 u0_a516 u:object_r:app_data_file:s0:c4,c258,c512,c768  3.4K 2024-06-13 08:42 /data/data/com.termux.nix/files/usr-staging
drwxrwx--x 466 system  system  u:object_r:system_data_file:s0                  52K 2024-06-13 02:35 /data/user/0
drwx------   5 u0_a516 u0_a516 u:object_r:app_data_file:s0:c4,c258,c512,c768  3.4K 2024-06-13 03:10 /data/user/0/com.termux.nix
drwxrwx--x   6 u0_a516 u0_a516 u:object_r:app_data_file:s0:c4,c258,c512,c768  3.4K 2024-06-13 08:42 /data/user/0/com.termux.nix/files
drwxrwx--x   6 u0_a516 u0_a516 u:object_r:app_data_file:s0:c4,c258,c512,c768  3.4K 2024-06-13 08:42 /data/user/0/com.termux.nix/files

mount info:
7646 7161 252:26 / /data rw,nosuid,nodev,noatime master:54 - f2fs /dev/block/dm-26 rw,lazytime,seclabel,background_gc=on,discard,no_heap,user_xattr,inline_xattr,acl,inline_data,inline_dentry,extent_cache,mode=adaptive,active_logs=6,reserve_root=9893,resuid=0,resgid=1065,noatgc,inlinecrypt,alloc_mode=default,fsync_mode=nobarrier
7647 7646 252:26 /data /data/user/0 rw,nosuid,nodev,noatime master:54 - f2fs /dev/block/dm-26 rw,lazytime,seclabel,background_gc=on,discard,no_heap,user_xattr,inline_xattr,acl,inline_data,inline_dentry,extent_cache,mode=adaptive,active_logs=6,reserve_root=9893,resuid=0,resgid=1065,noatgc,inlinecrypt,alloc_mode=default,fsync_mode=nobarrier

```
##


## Logcat Dump



``````
$ /system/bin/logcat -d -t 3000 2>&1
--------- beginning of main
06-13 08:42:53.216 29043 29043 I libc    : SetHeapTaggingLevel: tag level set to 0
06-13 08:42:53.227 29043 29043 E com.termux.nix: Unknown bits set in runtime_flags: 0x40000000
06-13 08:42:53.233 29043 29043 E com.termux.nix: Not starting debugger since process cannot load the jdwp agent.
06-13 08:42:53.242 29043 29043 E RefClass: java.lang.reflect.InvocationTargetException
06-13 08:42:53.243 29043 29043 I OneTrace: Mark active for pid=29043? true
06-13 08:42:53.264 29043 29043 I oplus.android.OplusFrameworkFactoryImpl: get feature:IOplusScreenModeFeature
06-13 08:42:53.264 29043 29043 I oplus.android.OplusFrameworkFactoryImpl: getOplusScreenModeFeature
06-13 08:42:53.284 29043 29043 E libc    : Access denied finding property "ro.odm.prev.product.name"
06-13 08:42:53.518 29043 29043 W Nix.SharedProperties: Not loading properties since file is null
06-13 08:42:53.528 29043 29043 I Nix.TermuxApplication: Termux files directory is accessible
06-13 08:42:53.760 29043 29069 E libEGL  : Invalid file path for libcolorx-loader.so
06-13 08:42:53.864 29043 29043 I oplus.android.OplusFrameworkFactoryImpl: getOplusRedPacketManager
06-13 08:42:53.875 29043 29043 W Nix.SharedProperties: Not loading properties since file is null
--------- beginning of system
06-13 08:42:54.001 29043 29043 E OplusCustomizeRestrictionManager: sInstance is null, start a new sInstance
06-13 08:42:54.142 29043 29043 I SurfaceFactory: [static] sSurfaceFactory = com.mediatek.view.impl.SurfaceFactoryImpl@4e04f6
06-13 08:42:54.145 29043 29072 E Parcel  : Reading a NULL string not supported here.
06-13 08:42:54.150 29043 29074 I Codec2Client: Available Codec2 services: "software"
06-13 08:42:54.154 29043 29043 I OplusFeatureCache: Milliseconds spent on init(): 7
06-13 08:42:54.158 29043 29074 I CCodec  : Created component [c2.android.vorbis.decoder]
06-13 08:42:54.162 29043 29074 I CCodecConfig: query failed after returning 7 values (BAD_INDEX)
06-13 08:42:54.166 29043 29074 W Codec2Client: query -- param skipped: index = 1107298332.
06-13 08:42:54.167 29043 29074 W Codec2Client: query -- param skipped: index = 1342179345.
06-13 08:42:54.168 29043 29074 W Codec2Client: query -- param skipped: index = 2415921170.
06-13 08:42:54.170 29043 29074 E FMQ     : grantorIdx must be less than 3
06-13 08:42:54.170 29043 29074 E FMQ     : grantorIdx must be less than 3
06-13 08:42:54.172 29043 29074 I CCodecBufferChannel: [c2.android.vorbis.decoder#19] Created output block pool with allocatorID 16 => poolID 841 - OK
06-13 08:42:54.173 29043 29074 E ion     : ioctl c0044901 failed with code -1: Invalid argument
06-13 08:42:54.176 29043 29074 E FMQ     : grantorIdx must be less than 3
06-13 08:42:54.177 29043 29043 E libEGL  : Invalid file path for libcolorx-loader.so
06-13 08:42:54.178 29043 29043 I chatty  : uid=10516(com.termux.nix) identical 4 lines
06-13 08:42:54.179 29043 29043 E libEGL  : Invalid file path for libcolorx-loader.so
06-13 08:42:54.179 29043 29043 I InputTransport: Create ARC handle: 0x7055920340
06-13 08:42:54.184 29043 29078 E FMQ     : grantorIdx must be less than 3
06-13 08:42:54.200 29043 29074 I hw-BpHwBinder: onLastStrongRef automatically unlinking death recipients
06-13 08:42:54.379 29043 29067 E libEGL  : Invalid file path for libcolorx-loader.so
06-13 08:42:54.388 29043 29067 I libMEOW_gift: try to register callback & init again
06-13 08:42:54.389 29043 29067 E Parcel  : Reading a NULL string not supported here.
06-13 08:42:54.390 29043 29067 E Parcel  : Reading a NULL string not supported here.
06-13 08:42:54.402 29043 29067 I libMEOW_gift: ctx:0x7055979d80, ARC not Enabled.
06-13 08:42:54.402 29043 29067 E libEGL  : Invalid file path for libcolorx-loader.so
06-13 08:42:54.403 29043 29067 E libEGL  : Invalid file path for libcolorx-loader.so
06-13 08:42:54.410 29043 29067 I chatty  : uid=10516(com.termux.nix) RenderThread identical 64 lines
06-13 08:42:54.410 29043 29067 E libEGL  : Invalid file path for libcolorx-loader.so
06-13 08:42:54.535 29043 29067 E ion     : ioctl c0044901 failed with code -1: Invalid argument
06-13 08:42:54.593 29043 29043 I Nix.TermuxInstaller: The termux prefix directory "/data/data/com.termux.nix/files/usr" exists but is empty or only contains specific unimportant files.
06-13 08:42:54.662 29043 29043 E libEGL  : Invalid file path for libcolorx-loader.so
06-13 08:42:54.662 29043 29043 I chatty  : uid=10516(com.termux.nix) identical 4 lines
06-13 08:42:54.663 29043 29043 E libEGL  : Invalid file path for libcolorx-loader.so
06-13 08:42:54.663 29043 29043 I InputTransport: Create ARC handle: 0x704ebf3a40
06-13 08:42:54.740 29043 29043 E ScreenmodeClient:  display mode not support 
06-13 08:42:57.353 29043 29055 I com.termux.nix: Background young concurrent copying GC freed 278056(13MB) AllocSpace objects, 12(236KB) LOS objects, 93% free, 3350KB/51MB, paused 255us total 124.756ms
06-13 08:42:58.789 29043 29043 E libEGL  : Invalid file path for libcolorx-loader.so
06-13 08:42:58.790 29043 29043 I chatty  : uid=10516(com.termux.nix) identical 4 lines
06-13 08:42:58.791 29043 29043 E libEGL  : Invalid file path for libcolorx-loader.so
06-13 08:42:58.791 29043 29043 I InputTransport: Create ARC handle: 0x70a5bbeda0
06-13 08:42:58.796 29043 29094 I Nix.TermuxInstaller: Installing Nix bootstrap packages.
06-13 08:42:58.817 29043 29094 I Nix.TermuxInstaller: Extracting bootstrap zip to prefix staging directory "/data/data/com.termux.nix/files/usr-staging".
06-13 08:42:58.823 29043 29094 W System  : ClassLoader referenced unknown path: system/framework/mediatek-cta.jar
06-13 08:42:58.823 29043 29094 I System.out: [okhttp] e:java.lang.ClassNotFoundException: com.mediatek.cta.CtaUtils
06-13 08:42:58.827 29043 29043 I InputTransport: Destroy ARC handle: 0x704ebf3a40
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: Bootstrap Error:
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: ### StackTraces
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: ```
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: java.net.UnknownHostException: Unable to resolve host "nix-on-droid.unboiled.info": No address associated with hostname
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at java.net.Inet6AddressImpl.lookupHostByName(Inet6AddressImpl.java:163)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at java.net.Inet6AddressImpl.lookupAllHostAddr(Inet6AddressImpl.java:103)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at java.net.InetAddress.getAllByName(InetAddress.java:1152)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.android.okhttp.Dns$1.lookup(Dns.java:41)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.android.okhttp.internal.http.RouteSelector.resetNextInetSocketAddress(RouteSelector.java:178)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.android.okhttp.internal.http.RouteSelector.nextProxy(RouteSelector.java:144)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.android.okhttp.internal.http.RouteSelector.next(RouteSelector.java:86)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.android.okhttp.internal.http.StreamAllocation.findConnection(StreamAllocation.java:176)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.android.okhttp.internal.http.StreamAllocation.findHealthyConnection(StreamAllocation.java:128)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.android.okhttp.internal.http.StreamAllocation.newStream(StreamAllocation.java:97)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.android.okhttp.internal.http.HttpEngine.connect(HttpEngine.java:302)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.android.okhttp.internal.http.HttpEngine.sendRequest(HttpEngine.java:245)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.android.okhttp.internal.huc.HttpURLConnectionImpl.execute(HttpURLConnectionImpl.java:465)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.android.okhttp.internal.huc.HttpURLConnectionImpl.getResponse(HttpURLConnectionImpl.java:411)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.android.okhttp.internal.huc.HttpURLConnectionImpl.getInputStream(HttpURLConnectionImpl.java:248)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.android.okhttp.internal.huc.DelegatingHttpsURLConnection.getInputStream(DelegatingHttpsURLConnection.java:211)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.android.okhttp.internal.huc.HttpsURLConnectionImpl.getInputStream(HttpsURLConnectionImpl.java:30)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at java.net.URL.openStream(URL.java:1072)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at com.termux.app.TermuxInstaller$2.run(TermuxInstaller.java:189)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: Caused by: android.system.GaiException: android_getaddrinfo failed: EAI_NODATA (No address associated with hostname)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at libcore.io.Linux.android_getaddrinfo(Native Method)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at libcore.io.ForwardingOs.android_getaddrinfo(ForwardingOs.java:73)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at libcore.io.BlockGuardOs.android_getaddrinfo(BlockGuardOs.java:202)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at libcore.io.ForwardingOs.android_getaddrinfo(ForwardingOs.java:73)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	at java.net.Inet6AddressImpl.lookupHostByName(Inet6AddressImpl.java:142)
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 	... 18 more
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: 
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: ```
06-13 08:43:18.855 29043 29094 E Nix.TermuxInstaller: ##

``````
##


## Nix App Info

**APP_NAME**: `Nix`  
**PACKAGE_NAME**: `com.termux.nix`  
**VERSION_NAME**: `0.118.0_v0.3.4_nix`  
**VERSION_CODE**: `188034`  
**UID**: `10516`  
**TARGET_SDK**: `28`  
**IS_DEBUGGABLE_BUILD**: `false`  
**SE_PROCESS_CONTEXT**: `u:r:untrusted_app_27:s0:c4,c258,c512,c768`  
**SE_FILE_CONTEXT**: `u:object_r:app_data_file:s0:c4,c258,c512,c768`  
**SE_INFO**: `default:targetSdkVersion=28:complete`  
**TERMUX_APP_PACKAGE_MANAGER**: `APT`  
**TERMUX_APP_PACKAGE_VARIANT**: `APT_ANDROID_7`  
**APK_RELEASE**: `Unknown`  
**SIGNING_CERTIFICATE_SHA256_DIGEST**: `F56BCA16B6FF24CC70C38B97F3FD5CADCCAC81E5A3681218130979374EB8C285`  
##


## Device Info

### Software

**OS_VERSION**: `4.19.127+`  
**SDK_INT**: `30`  
**RELEASE**: `11`  
**ID**: `RP1A.200720.011`  
**DISPLAY**: `CPH2269_11_A.34`  
**INCREMENTAL**: `1709799475422`  
**SECURITY_PATCH**: `2024-02-05`  
**IS_DEBUGGABLE**: `0`  
**IS_TREBLE_ENABLED**: `true`  
**TYPE**: `user`  
**TAGS**: `release-keys`  

### Hardware

**MANUFACTURER**: `OPPO`  
**BRAND**: `OPPO`  
**MODEL**: `CPH2269`  
**PRODUCT**: `CPH2269TR`  
**BOARD**: `oppo6765`  
**HARDWARE**: `mt6765`  
**DEVICE**: `OP4F97`  
**SUPPORTED_ABIS**: `arm64-v8a, armeabi-v7a, armeabi`  
##


And i didnt do anything wrong but iam blocked from F-droid , termux , nethunter and some more stuff ??

