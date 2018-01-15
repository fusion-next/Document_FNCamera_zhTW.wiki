# iOS SDK 使用說明

<a name="Environment"></a>
## 1. SDK使用前置作業

<a name="Environment-API_KEY"></a>
## 1.1 - 設置API_KEY
請在 AppDelegate.m 設置API_KEY

``` objc
+ (void)setIdentifier:(NSString *)identifier;
```

|   Param    | Description |
| ---------- | ----------- |
| identifier | 32位字串    |

**範例：**

``` objc
//  AppDelegate.m

#import "AppDelegate.h"
@import Library_FNCamera;

@interface AppDelegate ()
@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.
    [FNRemoteCamera setIdentifier:@"abcdefghijklmnopqrstuvwxyzabcdef"];
    return YES;
}

@end

```

<a name="FNRemoteCamera"></a>
## 2. 相機控制 - FNRemoteCamera
FNRemoteCamera處理相機連線、斷線、設定等等相關操控，一個FNRemoteCamera物件可個別操控一台相機

<a name="FNRemoteCamera-GeneralConstants"></a>
### 通用參數

``` objc
static const NSUInteger REMOTECAMERA_DEFAULT_TIMEOUT = NSIntegerMax;
```

### 使用限制
- 任何return形式的API請勿在主線成操作

**請勿使用**

``` objc
// 主線程
NSDictionary *response = [_remoteCamera startRecord];
```

**改用**

``` objc
dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
    // 非主線程
    NSDictionary *response = [_remoteCamera startRecord];
});
```

<a name="FNRemoteCamera-setCustomTimeout"></a>
## 2.1 - setCustomTimeout
統一設置所有API預設timeout

``` objc
// 任意線程使用
- (void)setCustomTimeout:(NSUInteger)millis;
```

| Param  | Description |   Unit   |
| ------ | ----------- | -------- |
| millis | 預設timeout | 毫秒(ms) |

<a name="FNRemoteCamera-setRemoteCameraListener"></a>
## 2.2 - setRemoteCameraListener
監聽相機通知、狀態回傳

``` objc
// 任意線程使用
@property (nonatomic, weak) id<FNListenerDelegate> delegate;
```

|  Param   |                   Description                    |
| -------- | ------------------------------------------------ |
| delegate | 實例化 [FNListenerDelegate](#FNListenerDelegate) |

**範例：**

``` objc
// 實作 FNListenerDelegate

// 任意線程
[_remoteCamera setDelegate:self];
```

<a name="FNRemoteCamera-isCommandReady"></a>
## 2.3 - isCommandReady
檢查命令是否已經回傳，可以立刻發送下一個命令

``` objc
// 任意線程使用
- (BOOL)isCommandReady;
```

<a name="FNRemoteCamera-connect"></a>
## 2.4 - connect
與相機連線，並取得相機基本資訊，不使用時需主動斷線，請參考 [disconnect](#FNRemoteCamera-disconnect)

``` objc
// 非主線程使用
- (NSDictionary *)connect:(NSString *)ip isLiveMode:(BOOL)isLiveMode;
- (NSDictionary *)connect:(NSString *)ip isLiveMode:(BOOL)isLiveMode timeout:(NSUInteger)millis;
- (NSDictionary *)connect:(NSString *)ip secret:(NSData *)secret isLiveMode:(BOOL)isLiveMode;
- (NSDictionary *)connect:(NSString *)ip secret:(NSData *)secret isLiveMode:(BOOL)isLiveMode timeout:(NSUInteger)millis;
```

|   Param    |                                     Description                                      |   Unit   |
| ---------- | ------------------------------------------------------------------------------------ | -------- |
| ip         | 相機ip                                                                               |          |
| secret     | 加密連線資訊，預設為nil                                                              |          |
| isLiveMode | 是否開啟LiveStreaming功能，預設為YES                                                 |          |
| millis     | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|               Key (NSString *)              | Value Type |                      Description                       |    Note    |
| ------------------------------------------- | ---------- | ------------------------------------------------------ | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey)   | NSNumber * | [ErrorCode](#FNConstants-ErrorCode)                    |            |
| platform                                    | NSString * | 相機平台                                               |            |
| chip                                        | NSString * | Chip                                                   |            |
| api_ver                                     | NSString * | API版本號                                              |            |
| fw_ver                                      | NSString * | FW版本號                                               |            |
| model                                       | NSString * | Model                                                  |            |
| brand                                       | NSString * | Brand                                                  |            |
| root_path                                   | NSString * | 檔案根目錄                                             | (Optional) |
| sdk_ver                                     | NSString * | FNCamera SDK版本號                                     |            |
| ...                                         | id         | 其他連線資訊                                           | (Optional) |
| [KEY_SETTINGINFOS](#FNConstants-GeneralKey) | NSArray *  | [初始化設定選單](#FNRemoteCamera-connect-SettingInfos) |            |

<a name="FNRemoteCamera-connect-SettingInfos"></a>
**初始化設定選單 (NSArray<NSDictionary<NSString \*, id\> \*\> \*)**

|                   Key (NSString *)                  | Value Type |                            Description                            |    Note    |
| --------------------------------------------------- | ---------- | ----------------------------------------------------------------- | ---------- |
| [KEY_TYPE](#FNConstants-GeneralKey)                 | NSString * | 設置名稱                                                          |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)            | NSString * | 當前設定值                                                        |            |
| [KEY_OPTIONS](#FNConstants-GeneralKey)              | NSString * | 設置選項 [(備註2.4.1)](#FNRemoteCamera-connect-Note2.4.1)         |            |
| [KEY_PERMISSION](#FNConstants-GeneralKey)           | NSString * | 設置權限 [(備註2.4.2)](#FNRemoteCamera-connect-Note2.4.2)         | (Optional) |
| [KEY_LIMIT_LENGTH](#FNConstants-GeneralKey)         | NSString * | 字元長度限制 [(備註2.4.3)](#FNRemoteCamera-connect-Note2.4.3)     | (Optional) |
| [KEY_LIMIT_CHARACTER](#FNConstants-GeneralKey)      | NSString * | 字元限制 [(備註2.4.4)](#FNRemoteCamera-connect-Note2.4.4)         | (Optional) |
| [KEY_ALLOW_EMPTY_PASSWORD](#FNConstants-GeneralKey) | BOOL       | 允許密碼為空字串 [(備註2.4.5)](#FNRemoteCamera-connect-Note2.4.5) | (Optional) |

<a name="FNRemoteCamera-connect-Note2.4.1"></a>
**備註2.4.1:** &ensp;若是多個選項，會以";"分隔各個選項；若是多個定義，會以"|"分隔各個定義；若是日期，會顯示"yyyy-MM-dd HH:mm:ss"相關日期格式  
<a name="FNRemoteCamera-connect-Note2.4.2"></a>
**備註2.4.2:** &ensp;[VALUE_PERMISSION_SETTABLE](#FNConstants-GeneralValue)、[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_WRITEONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_MULTIPLE_SETTABLE](#FNConstants-GeneralValue)  
<a name="FNRemoteCamera-connect-Note2.4.3"></a>
**備註2.4.3:** &ensp;"8-32"代表此設定只允許輸入最少8最多32個字元，"1-32|8-32"代表此設定有兩個參數，規則相同  
<a name="FNRemoteCamera-connect-Note2.4.4"></a>
**備註2.4.4:** &ensp;"abc123"代表此設定只允許輸入'a'、'b'、'c'、'1'、'2'、'3'等字元，"abc123|def456"代表此設定有兩個參數，規則相同  
<a name="FNRemoteCamera-connect-Note2.4.5"></a>
**備註2.4.5:** &ensp;YES代表密碼遵守 [備註2.4.3](#FNRemoteCamera-connect-Note2.4.3) 規則以外，也可以輸入空字串

**範例：**

``` objc
// 任意線程
FNRemoteCamera *_remoteCamera = [[FNRemoteCamera alloc] init];
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera connect:@"192.168.42.1" isLiveMode:YES];
response:
@{
    @"errorCode": @0,
    @"platform": @"ambarella",
    @"chip": @"A12",
    @"api_ver": @"3.0.0",
    @"fw_ver": @"20180101",
    @"model": @"ambarella",
    @"brand": @"ambarella",
    @"root_path": @"/tmp/DCIM/",
    @"sdk_ver": @"v1.0.100",
    @"settinginfos":
        @[
            @{
                @"type": @"video_audio",
                @"param": @"on",
                @"options": @"off;on;",
                @"permission": @"settable"
            },
            @{
                @"type": @"camera_free",
                @"param": @"1048576",
                @"options": @"",
                @"permission": @"readonly"
            },
            @{
                @"type": @"format",
                @"param": @"",
                @"options": @"",
                @"permission": @"setonly"
            },
            @{
                @"type": @"wifi",
                @"param": @"TestWiFi|00000000",
                @"options": @"ssid|password",
                @"permission": @"settable",
                @"limit_length": @"1-32|8-32",
                @"limit_character": @"abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ|1234567890",
                @"allow_empty_password": @(YES)
            },
            @{
                @"type": @"wifi_ssid",
                @"param": @"TestWiFi",
                @"options": @"",
                @"permission": @"settable",
                @"limit_length": @"1-32",
                @"limit_character": @"abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
            },
            @{
                @"type": @"wifi_password",
                @"param": @"00000000",
                @"options": @"",
                @"permission": @"settable",
                @"limit_length": @"8-32",
                @"limit_character": @"1234567890",
                @"allow_empty_password": @(YES)
            },
            @{
                @"type": @"camera_clock",
                @"param": @"2018-01-01 00:00:00",
                @"options": @"yyyy-MM-dd HH:mm:ss",
                @"permission": @"settable"
            }
        ]
}
```

<a name="FNRemoteCamera-disconnect"></a>
## 2.5 - disconnect
與相機斷線

``` objc
// 非主線程使用
- (NSDictionary *)disconnect;
- (NSDictionary *)disconnect:(NSUInteger)millis;
```

| Param  |                                     Description                                      |   Unit   |
| ------ | ------------------------------------------------------------------------------------ | -------- |
| millis | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera disconnect];
response:
@{
    @"errorCode": @0
}
```

<a name="FNRemoteCamera-sendCommand"></a>
## 2.6 - sendCommand
發送客製化命令，若命令發送成功，SDK會將原始內容回傳

``` objc
// 非主線程使用
- (NSDictionary *)sendCommand:(NSString *)command;
- (NSDictionary *)sendCommand:(NSString *)command timeout:(NSUInteger)millis;
```

|  Param  |                                     Description                                      |   Unit   |
| ------- | ------------------------------------------------------------------------------------ | -------- |
| command | 客製化命令                                                                           |          |
| millis  | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | 命令回傳原始內容                    | (Optional) |
| ...                                       | id         |                                     | (Optional) |

**範例：**

``` objc
// 非主線程 (Amba)
NSDictionary<NSString *, id> *response = [_remoteCamera sendCommand:@"{\"msg_id\": 1, \"type\": \"app_status\"}"];
response:
@{
    @"errorCode": @0,
    @"rval": @0,
    @"msg_id": @1,
    @"type": @"app_status",
    @"param": @"record"
}
```

``` objc
// 非主線程 (Novatek)
NSDictionary<NSString *, id> *response = [_remoteCamera sendCommand:@"http://192.168.1.254/?custom=1&cmd=3012"];
response:
@{
    @"errorCode": @0,
    @"param": @"<?xml version="1.0" encoding="UTF-8" ?>\n<Function>\n<Cmd>3012</Cmd>\n<Status>0</Status>\n<NSString *>ECOSDEMO00010027</NSString *>\n</Function>"
}
```

<a name="FNRemoteCamera-getLivePath"></a>
## 2.7 - getLivePath
取得LiveStreaming預設串流路徑

### 特別注意
- 串流路徑可能因為 TYPE_MODE 、 TPYE_VIDEO_RESOLUTION 等部分設定參數改變產生不同串流路徑，建議每次播放前都重新取得最新串流路徑

``` objc
// 非主線程使用
- (NSDictionary *)getLivePath;
- (NSDictionary *)getLivePath:(NSUInteger)millis;
```

| Param  |                                     Description                                      |   Unit   |
| ------ | ------------------------------------------------------------------------------------ | -------- |
| millis | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | 串流路徑                            |

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera getLivePath];
response:
@{
    @"errorCode": @0,
    @"param": @"rtsp://192.168.42.1/live"
}
```

<a name="FNRemoteCamera-getLivePaths"></a>
## 2.8 - getLivePaths
取得LiveStreaming所有串流路徑，可能有多串流

### 特別注意
- 串流路徑可能因為 TYPE_MODE 、 TPYE_VIDEO_RESOLUTION 等部分設定參數改變產生不同串流路徑，建議每次播放前都重新取得最新串流路徑

``` objc
// 非主線程使用
- (NSDictionary *)getLivePaths;
- (NSDictionary *)getLivePaths:(NSUInteger)millis;
```

| Param  |                                     Description                                      |   Unit   |
| ------ | ------------------------------------------------------------------------------------ | -------- |
| millis | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |                      Description                       |
| ----------------------------------------- | ---------- | ------------------------------------------------------ |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode)                    |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSArray *  | [串流資訊清單](#FNRemoteCamera-getLivePaths-LivePaths) |

<a name="FNRemoteCamera-getLivePaths-LivePaths"></a>
**串流資訊清單 (NSArray<NSDictionary<NSString \*, NSString \*\> \*\> \*)**

|              Key (NSString *)              | Value Type | Description |
| ------------------------------------------ | ---------- | ----------- |
| [KEY_PARAMETER](#FNConstants-GeneralKey)   | NSString * | 串流路徑    |
| [KEY_DESCRIPTION](#FNConstants-GeneralKey) | NSString * | 串流描述    |

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera getLivePaths];
response:
@{
    @"errorCode": @0,
    @"param": 
        @[
            @{
                @"param": @"rtsp://192.168.42.1/live",
                @"description": @"main"
            },
            @{
                @"param": @"rtsp://192.168.42.1/live2",
                @"description": @"back"
            }
        ]
}
```

<a name="FNRemoteCamera-startRecord"></a>
## 2.9 - startRecord
開始錄影

``` objc
// 非主線程使用
- (NSDictionary *)startRecord;
- (NSDictionary *)startRecord:(NSUInteger)millis;
```

| Param  |                                     Description                                      |   Unit   |
| ------ | ------------------------------------------------------------------------------------ | -------- |
| millis | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera startRecord];
response:
@{
    @"errorCode": @0
}
```

<a name="FNRemoteCamera-stopRecord"></a>
## 2.10 - stopRecord
停止錄影，由相機決定是否回傳影片路徑

``` objc
// 非主線程使用
- (NSDictionary *)stopRecord;
- (NSDictionary *)stopRecord:(NSUInteger)millis;
```

| Param  |                                     Description                                      |   Unit   |
| ------ | ------------------------------------------------------------------------------------ | -------- |
| millis | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | 影片路徑                            | (Optional) |

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera stopRecord];
response:
@{
    @"errorCode": @0,
    @"param": @"/tmp/DCIM/MOV0001.mp4"
}
```

<a name="FNRemoteCamera-getRecordTime"></a>
## 2.11 - getRecordTime
取得當前錄影秒數

``` objc
// 非主線程使用
- (NSDictionary *)getRecordTime;
- (NSDictionary *)getRecordTime:(NSUInteger)millis;
```

| Param  |                                     Description                                      |   Unit   |
| ------ | ------------------------------------------------------------------------------------ | -------- |
| millis | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |  Unit |
| ----------------------------------------- | ---------- | ----------------------------------- | ----- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |       |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | 當前錄影秒數                        | 秒(s) |

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera getRecordTime];
response:
@{
    @"errorCode": @0,
    @"param": @"120"
}
```

<a name="FNRemoteCamera-takePhoto"></a>
## 2.12 - takePhoto
拍照，由相機決定是否回傳相片路徑，若是連拍可以使用 [stopTakePhoto](#FNRemoteCamera-stopTakePhoto) 停止拍照

``` objc
// 非主線程使用
- (NSDictionary *)takePhoto;
- (NSDictionary *)takePhoto:(NSUInteger)millis;
```

| Param  |                                     Description                                      |   Unit   |
| ------ | ------------------------------------------------------------------------------------ | -------- |
| millis | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | 相片路徑                            | (Optional) |

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera takePhoto];
response:
@{
    @"errorCode": @0,
    @"param": @"/tmp/DCIM/PIC0002.jpg"
}
```

<a name="FNRemoteCamera-stopTakePhoto"></a>
## 2.13 - stopTakePhoto
停止拍照，由相機決定是否回傳相片路徑

``` objc
// 非主線程使用
- (NSDictionary *)stopTakePhoto;
- (NSDictionary *)stopTakePhoto:(NSUInteger)millis;
```

| Param  |                                     Description                                      |   Unit   |
| ------ | ------------------------------------------------------------------------------------ | -------- |
| millis | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | 相片路徑                            | (Optional) |

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera stopTakePhoto];
response:
@{
    @"errorCode": @0,
    @"param": @"/tmp/DCIM/PIC0003.jpg"
}
```

<a name="FNRemoteCamera-getFileList"></a>
## 2.14 - getFileList
取得相機檔案列表，若相機支援 [TYPE_MODE](#FNConstants-GeneralType) 設定，可能需要切換至 "playback"，請參考 [setSetting(TYPE_MODE, @"playback")](#FNRemoteCamera-setSetting)

``` objc
// 非主線程使用
- (NSDictionary *)getFileList:(NSString *)srcPath;
- (NSDictionary *)getFileList:(NSString *)srcPath timeout:(NSUInteger)millis;
```

|  Param  |                                     Description                                      |   Unit   |
| ------- | ------------------------------------------------------------------------------------ | -------- |
| srcPath | 相機資料夾路徑，根目錄可由 [connect](#FNRemoteCamera-connect) 取得                   |          |
| millis  | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |                   Description                    |
| ----------------------------------------- | ---------- | ------------------------------------------------ |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode)              |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSArray *  | [檔案清單](#FNRemoteCamera-getFileList-FileList) |

<a name="FNRemoteCamera-getFileList-FileList"></a>
**檔案清單 (NSArray<NSDictionary<NSString \*, NSString \*\> \*\> \*)**

|                  Key (NSString *)                  | Value Type |                           Description                           |         Unit        |    Note    |
| -------------------------------------------------- | ---------- | --------------------------------------------------------------- | ------------------- | ---------- |
| [VALUE_FILE_NAME](#FNConstants-GeneralValue)       | NSString * | 檔案名稱                                                        |                     |            |
| [VALUE_FILE_PATH](#FNConstants-GeneralValue)       | NSString * | 檔案路徑                                                        |                     |            |
| [VALUE_FILE_DATE](#FNConstants-GeneralValue)       | NSString * | 檔案日期                                                        | yyyy-MM-dd HH:mm:ss |            |
| [VALUE_FILE_SIZE](#FNConstants-GeneralValue)       | NSString * | 檔案大小                                                        | bytes               |            |
| [VALUE_FILE_RESOLUTION](#FNConstants-GeneralValue) | NSString * | 檔案解析度                                                      |                     | (Optional) |
| [VALUE_FILE_DURATION](#FNConstants-GeneralValue)   | NSString * | 影片長度                                                        | 秒(s)               | (Optional) |
| [VALUE_FILE_FPS](#FNConstants-GeneralValue)        | NSString * | 影片FPS                                                         |                     | (Optional) |
| [VALUE_FILE_PERMISSION](#FNConstants-GeneralValue) | NSString * | 檔案權限 [(備註2.14.1)](#FNRemoteCamera-getFileList-Note2.14.1) |                     | (Optional) |
| ...                                                | NSString * | 其他檔案資訊                                                    |                     | (Optional) |

<a name="FNRemoteCamera-getFileList-Note2.14.1"></a>
**備註2.14.1:** &ensp;[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera getFileList:@"/tmp/DCIM/"];
response:
@{
    @"errorCode": @0,
    @"param": 
        @[
            @{
                @"name": @"MOV0001.mp4",
                @"path": @"/tmp/DCIM/MOV0001.mp4",
                @"date": @"2018-01-01 00:00:00",
                @"size": @"4096",
                @"resolution": @"1920x1080",
                @"duration": @"60",
                @"fps": @"30"
            },
            @{
                @"name": @"PIC0002.jpg",
                @"path": @"/tmp/DCIM/PIC0002.jpg",
                @"date": @"2018-01-02 00:00:00",
                @"size": @"512",
                @"resolution": @"4032x3024"
            },
            @{
                @"name": @"EVE0003.mp4",
                @"path": @"/tmp/DCIM/EVE0003.mp4",
                @"date": @"2018-01-03 00:00:00",
                @"size": @"2048",
                @"resolution": @"1920x1080",
                @"duration": @"30",
                @"fps": @"30",
                @"permission": @"readonly"
            }
        ]
}
```

<a name="FNRemoteCamera-sessionHolder"></a>
## 2.15 - sessionHolder
保持相機連線，可搭配通知 [NOTIFICATION_QUERY_SESSION_HOLDER](#FNConstants-NotificationID) 一起使用，請參考 [onNotification](#FNListenerDelegate-onNotification)

``` objc
// 非主線程使用
- (NSDictionary *)sessionHolder;
- (NSDictionary *)sessionHolder:(NSUInteger)millis;
```

| Param  |                                     Description                                      |   Unit   |
| ------ | ------------------------------------------------------------------------------------ | -------- |
| millis | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera sessionHolder];
response:
@{
    @"errorCode": @0
}
```

<a name="FNRemoteCamera-getSettingsList"></a>
## 2.16 - getSettingsList
取得相機設定支援列表，也能從 [connect](#FNRemoteCamera-connect) 連線成功後 [初始化設定選單](#FNRemoteCamera-connect-SettingInfos) 取得

``` objc
// 非主線程使用
- (NSDictionary *)getSettingsList;
- (NSDictionary *)getSettingsList:(NSUInteger)millis;
```

| Param  |                                     Description                                      |   Unit   |
| ------ | ------------------------------------------------------------------------------------ | -------- |
| millis | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |
| ...                                       | NSString * | 此設定當前參數                      |

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera getSettingsList];
response:
@{
    @"errorCode": @0,
    @"video_audio": @"on",
    @"camera_free": @"1048576",
    @"format": @"on",
    @"wifi": @"TestWiFi|00000000",
    @"wifi_ssid": @"TestWiFi",
    @"wifi_password": @"00000000",
    @"mode": @"video"
}
```

<a name="FNRemoteCamera-getSetting"></a>
## 2.17 - getSetting
取得相機設定當前設定參數，相機設定可從 [getSettingsList](#FNRemoteCamera-getSettingsList) 取得，也能從 [connect](#FNRemoteCamera-connect) 連線成功後 [初始化設定選單](#FNRemoteCamera-connect-SettingInfos) 取得

``` objc
// 非主線程使用
- (NSDictionary *)getSetting:(NSString *)type;
- (NSDictionary *)getSetting:(NSString *)type timeout:(NSUInteger)millis;
```

| Param  |                                     Description                                      |   Unit   |
| ------ | ------------------------------------------------------------------------------------ | -------- |
| type   | 相機設定                                                                             |          |
| millis | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |
| [KEY_TYPE](#FNConstants-GeneralKey)       | NSString * | 相機設定                            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | 此設定當前參數                      |

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera getSetting:TYPE_VIDEO_AUDIO];
response:
@{
    @"errorCode": @0,
    @"type": @"video_audio",
    @"param": @"on"
}
```

<a name="FNRemoteCamera-getSettingOptions"></a>
## 2.18 - getSettingOptions
取得相機設定當前設定參數選項，相機設定可從 [getSettingsList](#FNRemoteCamera-getSettingsList) 取得，也能從 [connect](#FNRemoteCamera-connect) 連線成功後 [初始化設定選單](#FNRemoteCamera-connect-SettingInfos) 取得

``` objc
// 非主線程使用
- (NSDictionary *)getSettingOptions:(NSString *)type;
- (NSDictionary *)getSettingOptions:(NSString *)type timeout:(NSUInteger)millis;
```

| Param  |                                     Description                                      |   Unit   |
| ------ | ------------------------------------------------------------------------------------ | -------- |
| type   | 相機設定                                                                             |          |
| millis | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|                   Key (NSString *)                  | Value Type |                             Description                             |    Note    |
| --------------------------------------------------- | ---------- | ------------------------------------------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey)           | NSNumber * | [ErrorCode](#FNConstants-ErrorCode)                                 |            |
| [KEY_TYPE](#FNConstants-GeneralKey)                 | NSString * | 相機設定                                                            |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)            | NSString * | 此設定當前參數 [(備註2.18.1)](#FNRemoteCamera-connect-Note2.18.1)   |            |
| [KEY_PERMISSION](#FNConstants-GeneralKey)           | NSString * | 設置權限 [(備註2.18.2)](#FNRemoteCamera-connect-Note2.18.2)         | (Optional) |
| [KEY_LIMIT_LENGTH](#FNConstants-GeneralKey)         | NSString * | 字元長度限制 [(備註2.18.3)](#FNRemoteCamera-connect-Note2.18.3)     | (Optional) |
| [KEY_LIMIT_CHARACTER](#FNConstants-GeneralKey)      | NSString * | 字元限制 [(備註2.18.4)](#FNRemoteCamera-connect-Note2.18.4)         | (Optional) |
| [KEY_ALLOW_EMPTY_PASSWORD](#FNConstants-GeneralKey) | BOOL       | 允許密碼為空字串 [(備註2.18.5)](#FNRemoteCamera-connect-Note2.18.5) | (Optional) |

<a name="FNRemoteCamera-connect-Note2.18.1"></a>
**備註2.18.1:** &ensp;若是多個選項，會以";"分隔各個選項；若是多個定義，會以"|"分隔各個定義；若是日期，會顯示"yyyy-MM-dd HH:mm:ss"相關日期格式   
<a name="FNRemoteCamera-connect-Note2.18.2"></a>
**備註2.18.2:** &ensp;[VALUE_PERMISSION_SETTABLE](#FNConstants-GeneralValue)、[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_WRITEONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_MULTIPLE_SETTABLE](#FNConstants-GeneralValue)  
<a name="FNRemoteCamera-connect-Note2.18.3"></a>
**備註2.18.3:** &ensp;"8-32"代表此設定只允許輸入最少8最多32個字元，"1-32|8-32"代表此設定有兩個參數，規則相同  
<a name="FNRemoteCamera-connect-Note2.18.4"></a>
**備註2.18.4:** &ensp;"abc123"代表此設定只允許輸入'a'、'b'、'c'、'1'、'2'、'3'等字元，"abc123|def456"代表此設定有兩個參數，規則相同  
<a name="FNRemoteCamera-connect-Note2.18.5"></a>
**備註2.18.5:** &ensp;YES代表密碼遵守 [備註2.18.3](#FNRemoteCamera-connect-Note2.18.3) 規則以外，也可以輸入空字串

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera getSettingOptions:TYPE_WIFI];
response:
@{
    @"errorCode": @0,
    @"type": @"wifi",
    @"param": @"ssid|password",
    @"permission": @"settable",
    @"limit_length": @"1-32|8-32",
    @"limit_character": @"abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ|1234567890",
    @"allow_empty_password": @(YES)
}
```

<a name="FNRemoteCamera-setSetting"></a>
## 2.19 - setSetting
設置相機設定，相機設定可從 [getSettingsList](#FNRemoteCamera-getSettingsList) 取得，設定參數可以從 [getSettingOptions](#FNRemoteCamera-getSettingOptions) 取得，也能從 [connect](#FNRemoteCamera-connect) 連線成功後 [初始化設定選單](#FNRemoteCamera-connect-SettingInfos) 取得

### 特別注意
- 部分設定無法在錄影中設置，請等待停止錄影後設定，否則會有 [ERROR_RECORDING_OPERATION](#FNConstants-ErrorCode) 錯誤
- 部分設定需要停止串流才能正常運作，請務必監聽 [NOTIFICATION_VF_STOP](#FNConstants-NotificationID)、[NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE](#FNConstants-NotificationID) 並做相關處理

``` objc
// 非主線程使用
- (NSDictionary *)setSetting:(NSString *)type param:(NSString *)param;
- (NSDictionary *)setSetting:(NSString *)type param:(NSString *)param timeout:(NSUInteger)millis;
- (NSDictionary *)setSetting:(NSString *)type param:(NSString *)param resetLive:(BOOL)resetLive;
- (NSDictionary *)setSetting:(NSString *)type param:(NSString *)param resetLive:(BOOL)resetLive timeout:(NSUInteger)millis;
```

|   Param   |                                     Description                                      |   Unit   |
| --------- | ------------------------------------------------------------------------------------ | -------- |
| type      | 相機設定                                                                             |          |
| param     | 設定參數                                                                             |          |
| resetLive | 是否重啟LiveStreaming，預設為YES                                                     |          |
| millis    | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |                   Description                    |    Note    |
| ----------------------------------------- | ---------- | ------------------------------------------------ | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode)              |            |
| [KEY_TYPE](#FNConstants-GeneralKey)       | NSString * | 相機設定                                         |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | [特殊設定狀態](#FNRemoteCamera-setSetting-param) | (Optional) |

<a name="FNRemoteCamera-setSetting-param"></a>
**特殊設定狀態 (NSString \*)**

|                             KEY_PARAMETER                              |       Description        |
| ---------------------------------------------------------------------- | ------------------------ |
| [PARAM_COMPLETE](#FNConstants-GeneralParameter)                        | 立刻生效                 |
| [PARAM_RESET_IMMEDIATE](#FNConstants-GeneralParameter)                 | 立刻生效並且相機立即斷線 |
| [PARAM_RESET_AFTER_DISCONNECT](#FNConstants-GeneralParameter)          | 相機斷線後生效           |
| [PARAM_RESET_AFTER_CAMERA_WIFI_RESTART](#FNConstants-GeneralParameter) | WiFi重啟後生效           |
| [PARAM_RESET_AFTER_CAMERA_RESTART](#FNConstants-GeneralParameter)      | 相機重啟後生效           |

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera setSetting:TYPE_WIFI param:@"TestWifi01|1234567890"];
response:
@{
    @"errorCode": @0,
    @"type": @"wifi",
    @"param": @"reset_after_camera_wifi_restart"
}
```

<a name="FNRemoteCamera-deleteFile"></a>
## 2.20 - deleteFile
刪除指定檔案，檔案可從 [getFileList](#FNRemoteCamera-getFileList) 取得

``` objc
// 非主線程使用
- (NSDictionary *)deleteFile:(NSString *)srcPath;
- (NSDictionary *)deleteFile:(NSString *)srcPath timeout:(NSUInteger)millis;
```

|  Param  |                                     Description                                      |   Unit   |
| ------- | ------------------------------------------------------------------------------------ | -------- |
| srcPath | 指定檔案路徑                                                                         | 毫秒(ms) |
| millis  | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |

**範例：**

``` objc
// 非主線程
NSDictionary<NSString *, id> *response = [_remoteCamera deleteFile:@"/tmp/DCIM/MOV0001.mp4"];
response:
@{
    @"errorCode": @0
}
```

<a name="FNRemoteCamera-getStreamingPath"></a>
## 2.21 - getStreamingPath
取得指定檔案串流路徑

### 特別注意
- 指定串流格式必須為相幾支援格式，否則無效果

``` objc
// 非主線程使用
- (NSDictionary *)getStreamingPath:(NSString *)srcPath protocol:(NSString *)protocol;
- (NSDictionary *)getStreamingPath:(NSString *)srcPath protocol:(NSString *)protocol timeout:(NSUInteger)millis;
```

|  Param   |                                     Description                                      |   Unit   |
| -------- | ------------------------------------------------------------------------------------ | -------- |
| srcPath  | 指定檔案路徑                                                                         |          |
| protocol | 指定串流格式，nil為不指定                                                            |          |
| millis   | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | 檔案串流路徑                        |

**範例：**

``` objc
// 非主線程，若相機只支援rtsp，無論protocol帶"http"、nil都只會得到rtsp串流路徑
NSDictionary<NSString *, id> *response = [_remoteCamera getStreamingPath:@"/tmp/DCIM/MOV0001.mp4" protocol:@"rtsp"];
response:
@{
    @"errorCode": @0,
    @"param": @"rtsp://192.168.42.1/tmp/DCIM/MOV0001.mp4"
}
```

<a name="FNRemoteCamera-downloadFile"></a>
## 2.22 - downloadFile
下載指定檔案，檔案可從 [getFileList](#FNRemoteCamera-getFileList) 取得，下載狀態由 [onFileTransfer](#FNListenerDelegate-onFileTransfer) 通知

### 特別注意
- 最多只會有一個檔案傳輸，必須等上一個傳輸完或是終止才會繼續下一個任務
- 若傳輸清單有多個任務，由優先級數字最小最先下載，再由清單上方往下依序下載
- 部分相機縮圖與檔案共用同一個傳輸清單，無法同時下載檔案及縮圖，只能依序下載

``` objc
// 任意線程使用
- (void)downloadFile:(id)userInfo destPath:(NSString *)destPath srcPath:(NSString *)srcPath top:(BOOL)top priority:(int)priority append:(BOOL)append;
- (void)downloadFile:(id)userInfo destPath:(NSString *)destPath srcPath:(NSString *)srcPath top:(BOOL)top priority:(int)priority append:(BOOL)append timeout:(NSUInteger)millis;
```

|  Param   |                                     Description                                      |   Unit   |
| -------- | ------------------------------------------------------------------------------------ | -------- |
| userInfo | 任意夾帶資訊，[onFileTransfer](#FNListenerDelegate-onFileTransfer) 會回傳            |          |
| destPath | 本地目標路徑                                                                         |          |
| srcPath  | 遠端來源路徑                                                                         |          |
| top      | 是否由下載清單上方插入                                                               |          |
| priority | 優先級，數字越小越先                                                                 |          |
| append   | 是否續傳，相機決定是否支援                                                           |          |
| millis   | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**範例：**

``` objc
// 任意線程
[_remoteCamera downloadFile:nil destPath:@"/phone/Download/MOV0001.mp4" srcPath:@"/tmp/DCIM/MOV0001.mp4" top:NO priority:1 append:YES];
[_remoteCamera downloadFile:nil destPath:@"/phone/Download/MOV0002.mp4" srcPath:@"/tmp/DCIM/MOV0002.mp4" top:NO priority:0 append:YES];
[_remoteCamera downloadFile:nil destPath:@"/phone/Download/MOV0003.mp4" srcPath:@"/tmp/DCIM/MOV0003.mp4" top:NO priority:0 append:YES];
[_remoteCamera downloadFile:nil destPath:@"/phone/Download/MOV0004.mp4" srcPath:@"/tmp/DCIM/MOV0004.mp4" top:NO priority:-1 append:YES];
[_remoteCamera downloadFile:nil destPath:@"/phone/Download/MOV0005.mp4" srcPath:@"/tmp/DCIM/MOV0005.mp4" top:YES priority:-1 append:YES];

// MOV0001.mp4加入瞬間只有1個任務，第一個下載
// MOV0005.mp4優先級數字最小，並且由清單上方加入，第二個下載
// MOV0004.mp4優先級數字最小，第三個下載
// MOV0002.mp4第四個下載
// MOV0003.mp4較晚加入，第五個下載
```

<a name="FNRemoteCamera-stopDownloadFile"></a>
## 2.23 - stopDownloadFile
停止下載指定檔案或所有檔案，檔案可從 [getFileList](#FNRemoteCamera-getFileList) 取得，下載狀態由 [onFileTransfer](#FNListenerDelegate-onFileTransfer) 通知，並詳看 [(備註4.1)](#FNDataTransferStatus-Note4.1)

### 特別注意
- 停止一個任務，下個任務會立即開始，若要全停，請勿一個一個停止
- 停止所有下載不會影響縮圖下載或檔案上傳

``` objc
// 任意線程使用
- (void)stopDownloadFile:(NSString *)srcPath deleteCache:(BOOL)deleteCache;
- (void)stopDownloadFile:(NSString *)srcPath deleteCache:(BOOL)deleteCache timeout:(NSUInteger)millis;
```

|    Param    |                                     Description                                      |   Unit   |
| ----------- | ------------------------------------------------------------------------------------ | -------- |
| srcPath     | 遠端來源路徑                                                                         |          |
| deleteCache | 是否清除尚未完成下載殘暫存                                                           |          |
| millis      | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**範例 (停止指定檔案下載任務)：**

``` objc
// 任意線程
[_remoteCamera stopDownloadFile:@"/tmp/DCIM/MOV0001.mp4" deleteCache:NO];
```

**範例 (停止所有檔案下載任務)：**

``` objc
// 任意線程
[_remoteCamera stopDownloadFile:nil deleteCache:NO];
```

<a name="FNRemoteCamera-downloadThumb"></a>
## 2.24 - downloadThumb
下載指定檔案縮圖，檔案可從 [getFileList](#FNRemoteCamera-getFileList) 取得，下載狀態由 [onThumbTransfer](#FNListenerDelegate-onThumbTransfer) 通知

### 特別注意
- 最多只會有一個檔案傳輸，必須等上一個傳輸完或是終止才會繼續下一個任務
- 若傳輸清單有多個任務，由優先級數字最小最先下載，再由清單上方往下依序下載
- 部分相機縮圖與檔案共用同一個傳輸清單，無法同時下載檔案及縮圖，只能依序下載

``` objc
// 任意線程使用
- (void)downloadThumb:(id)userInfo destPath:(NSString *)destPath srcPath:(NSString *)srcPath top:(BOOL)top priority:(int)priority;
- (void)downloadThumb:(id)userInfo destPath:(NSString *)destPath srcPath:(NSString *)srcPath top:(BOOL)top priority:(int)priority timeout:(NSUInteger)millis;
```

|  Param   |                                     Description                                      |   Unit   |
| -------- | ------------------------------------------------------------------------------------ | -------- |
| userInfo | 任意夾帶資訊，[onThumbTransfer](#FNListenerDelegate-onThumbTransfer) 會回傳          |          |
| destPath | 本地目標縮圖路徑                                                                     |          |
| srcPath  | 遠端來源路徑                                                                         |          |
| top      | 是否由下載清單上方插入                                                               |          |
| priority | 優先級，數字越小越先                                                                 |          |
| millis   | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**範例：**

``` objc
// 任意線程
[_remoteCamera downloadThumb:nil destPath:@"/phone/Cache/MOV0001.thumb" srcPath:@"/tmp/DCIM/MOV0001.mp4" top:NO priority:1];
[_remoteCamera downloadThumb:nil destPath:@"/phone/Cache/MOV0002.thumb" srcPath:@"/tmp/DCIM/MOV0002.mp4" top:NO priority:0];
[_remoteCamera downloadThumb:nil destPath:@"/phone/Cache/MOV0003.thumb" srcPath:@"/tmp/DCIM/MOV0003.mp4" top:NO priority:0];
[_remoteCamera downloadThumb:nil destPath:@"/phone/Cache/MOV0004.thumb" srcPath:@"/tmp/DCIM/MOV0004.mp4" top:NO priority:-1];
[_remoteCamera downloadThumb:nil destPath:@"/phone/Cache/MOV0005.thumb" srcPath:@"/tmp/DCIM/MOV0005.mp4" top:YES priority:-1];

// MOV0001.mp4加入瞬間只有1個任務，第一個下載
// MOV0005.mp4優先級數字最小，並且由清單上方加入，第二個下載
// MOV0004.mp4優先級數字最小，第三個下載
// MOV0002.mp4第四個下載
// MOV0003.mp4較晚加入，第五個下載
```

<a name="FNRemoteCamera-stopDownloadThumb"></a>
## 2.25 - stopDownloadThumb
停止下載指定檔案縮圖或所有檔案縮圖，檔案可從 [getFileList](#FNRemoteCamera-getFileList) 取得，下載狀態由 [onThumbTransfer](#FNListenerDelegate-onThumbTransfer) 通知，並詳看 [(備註4.1)](#FNDataTransferStatus-Note4.1)

### 特別注意
- 停止一個任務，下個任務會立即開始，若要全停，請勿一個一個停止
- 停止所有縮圖下載不會影響檔案下載或檔案上傳

``` objc
// 任意線程使用
- (void)stopDownloadThumb:(NSString *)srcPath;
- (void)stopDownloadThumb:(NSString *)srcPath timeout:(NSUInteger)millis;
```

|  Param  |                                     Description                                      |   Unit   |
| ------- | ------------------------------------------------------------------------------------ | -------- |
| srcPath | 遠端來源路徑                                                                         |          |
| millis  | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**範例 (停止指定縮圖下載任務)：**

``` objc
// 任意線程
[_remoteCamera stopDownloadThumb:@"/tmp/DCIM/MOV0001.mp4"];
```

**範例 (停止所有縮圖下載任務)：**

``` objc
// 任意線程
[_remoteCamera stopDownloadThumb:nil];
```

<a name="FNRemoteCamera-uploadFile"></a>
## 2.26 - uploadFile
上傳指定檔案，上傳狀態由 [onFileTransfer](#FNListenerDelegate-onFileTransfer) 通知

### 特別注意
- 最多只會有一個檔案傳輸，必須等上一個傳輸完或是終止才會繼續下一個任務
- 若傳輸清單有多個任務，由優先級數字最小最先下載，再由清單上方往下依序下載
- 部分相機檔案上傳、下載共用同一個傳輸清單，無法同時下載以及上傳檔案，只能依序傳輸

``` objc
// 任意線程使用
- (void)uploadFile:(id)userInfo srcPath:(NSString *)srcPath destPath:(NSString *)destPath top:(BOOL)top priority:(int)priority;
- (void)uploadFile:(id)userInfo srcPath:(NSString *)srcPath destPath:(NSString *)destPath top:(BOOL)top priority:(int)priority timeout:(NSUInteger)millis;
```

|  Param   |                                     Description                                      |   Unit   |
| -------- | ------------------------------------------------------------------------------------ | -------- |
| userInfo | 任意夾帶資訊，[onFileTransfer](#FNListenerDelegate-onFileTransfer) 會回傳            |          |
| srcPath  | 本地來源路徑                                                                         |          |
| destPath | 遠端目標路徑                                                                         |          |
| top      | 是否由下載清單上方插入                                                               |          |
| priority | 優先級，數字越小越先                                                                 |          |
| millis   | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**範例：**

``` objc
// 任意線程
[_remoteCamera uploadFile:nil srcPath:@"/phone/Download/MOV0001.mp4" destPath:@"/tmp/DCIM/MOV0001.mp4" top:NO priority:1];
[_remoteCamera uploadFile:nil srcPath:@"/phone/Download/MOV0002.mp4" destPath:@"/tmp/DCIM/MOV0002.mp4" top:NO priority:0];
[_remoteCamera uploadFile:nil srcPath:@"/phone/Download/MOV0003.mp4" destPath:@"/tmp/DCIM/MOV0003.mp4" top:NO priority:0];
[_remoteCamera uploadFile:nil srcPath:@"/phone/Download/MOV0004.mp4" destPath:@"/tmp/DCIM/MOV0004.mp4" top:NO priority:-1];
[_remoteCamera uploadFile:nil srcPath:@"/phone/Download/MOV0005.mp4" destPath:@"/tmp/DCIM/MOV0005.mp4" top:YES priority:-1];

// MOV0001.mp4加入瞬間只有1個任務，第一個上傳
// MOV0005.mp4優先級數字最小，並且由清單上方加入，第二個上傳
// MOV0004.mp4優先級數字最小，第三個上傳
// MOV0002.mp4第四個上傳
// MOV0003.mp4較晚加入，第五個上傳
```

<a name="FNRemoteCamera-stopUploadFile"></a>
## 2.27 - stopUploadFile
停止上傳指定檔案或所有檔案，上傳狀態由 [onFileTransfer](#FNListenerDelegate-onFileTransfer) 通知，並詳看 [(備註4.1)](#FNDataTransferStatus-Note4.1)

### 特別注意
- 停止一個任務，下個任務會立即開始，若要全停，請勿一個一個停止
- 停止所有檔案上傳不會影響檔案下載或縮圖下載

``` objc
// 任意線程使用
- (void)stopUploadFile:(NSString *)destPath;
- (void)stopUploadFile:(NSString *)destPath timeout:(NSUInteger)millis;
```

|  Param   |                                     Description                                      |   Unit   |
| -------- | ------------------------------------------------------------------------------------ | -------- |
| destPath | 本地來源路徑                                                                         |          |
| millis   | 指定timeout，預設為 [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**範例 (停止指定檔案上傳任務)：**

``` objc
// 任意線程
[_remoteCamera stopUploadFile:@"/phone/Download/MOV0001.mp4"];
```

**範例 (停止所有檔案上傳任務)：**

``` objc
// 任意線程
[_remoteCamera stopUploadFile:nil];
```

<a name="FNRemoteCamera-actionComplete"></a>
## 2.28 - actionComplete
完成類似 [NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE](#FNConstants-NotificationID) 指定通知動作，請參考 [onNotification](#FNListenerDelegate-onNotification)

``` objc
// 任意線程使用
- (void)actionComplete:(FNNotification)notificationId;
```

|     Param      | Description |
| -------------- | ----------- |
| notificationId | 通知ID      |

**範例：**

``` objc
- (void)onNotification:(FNNotification)notificationId otherInfo:(NSDictionary *)otherInfo {
    if (notificationId == NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE) {
        // 等待播放器完全停止
        [_remoteCamera actionComplete:notificationId];
    }
}
```

<a name="FNRemoteCamera-typeOut"></a>
## 2.29 - typeOut
取得經由SDK轉換後設定字串，若不需轉換，會直接回傳

``` objc
// 任意線程使用
- (NSString *)typeOut:(NSString *)type;
```

| Param | Description |
| ----- | ----------- |
| type  | 相機設定    |

**命令回傳 (NSString \*)**

| typeOut (NSString *) |  Description   |
| -------------------- | -------------- |
| ...                  | 轉換後設定字串 |

**範例：**

``` objc
// 任意線程
NSString *typeOut = [_remoteCamera typeOut:@"app_status"];
typeOut: @"status"
```

<a name="FNRemoteCamera-paramOut"></a>
## 2.30 - paramOut
取得經由SDK轉換後設定參數字串，若不需轉換，會直接回傳

### 特別注意
- type必須為經由SDK轉換後字串，請參考 [typeOut](#FNRemoteCamera-typeOut)

``` objc
// 任意線程使用
- (NSString *)paramOut:(NSString *)type param:(NSString *)param;
```

| Param | Description  |
| ----- | ------------ |
| type  | 相機設定     |
| param | 相機設定參數 |

**命令回傳 (NSString \*)**

| paramOut (NSString *) |    Description     |
| --------------------- | ------------------ |
| ...                   | 轉換後設定參數字串 |

**範例：**

``` objc
// 任意線程
NSString *typeOut = [_remoteCamera typeOut:@"video_cyclic"];
typeOut: @"video_cyclic"
NSString *paramOut = [_remoteCamera paramOut:typeOut param:@"3minutes"];
paramOut: @"3 min"
```

<a name="FNListenerDelegate"></a>
## 3. 相機控制監聽 - FNListenerDelegate

<a name="FNListenerDelegate-onNotification"></a>
## 3.1 - onNotification
監聽相機各種通知，包含未定義通知

``` objc
- (void)onNotification:(FNNotification)notificationId otherInfo:(NSDictionary *)otherInfo;
```

|     Param      |                          Description                           |    Note    |
| -------------- | -------------------------------------------------------------- | ---------- |
| notificationId | [NotificationID](#FNConstants-NotificationID)                  |            |
| otherInfo      | [其他自定義參數](#FNListenerDelegate-onNotification-OtherInfo) | (Optional) |

<a name="FNListenerDelegate-onNotification-OtherInfo"></a>
**其他自定義參數 (<HashMap<NSString \*, id\>)**

|               Key (String)               | Value Type |      Description       |    Note    |
| ---------------------------------------- | ---------- | ---------------------- | ---------- |
| [KEY_PARAMETER](#FNConstants-GeneralKey) | id         | 通知資訊或原始通知內容 | (Optional) |
| ...                                      | id         | 其他通知資訊           | (Optional) |

**範例：**

``` objc
// Ambarella
- (void)onNotification:(FNNotification)notificationId otherInfo:(NSDictionary *)otherInfo {
    switch (notificationId) {
        case NOTIFICATION_UNDEFINED: {
            otherInfo:
            @{
                @"msg_id": @7,
                @"type": @"custom_notify",
                @"param": @"/tmp/DCIM/MOV0001.mp4"
            }
        }
        case NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE: {
            // 等待播放器完全停止
            [_remoteCamera actionComplete:notificationId];
        }
        case NOTIFICATION_STARTING_VIDEO_RECORD: {
            // 開始錄影通知
        }
    }
}
```

``` objc
// Novatek
- (void)onNotification:(FNNotification)notificationId otherInfo:(NSDictionary *)otherInfo {
    switch (notificationId) {
        case NOTIFICATION_UNDEFINED: {
            otherInfo:
            @{
                @"param": @"<?xml version="1.0" encoding="UTF-8" ?>\n<Function>\n<Cmd>3012</Cmd>\n<Status>0</Status>\n<NSString *>ECOSDEMO00010027</NSString *>\n</Function>"
            }
        }
        case NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE: {
            // 等待播放器完全停止
            [_remoteCamera actionComplete:notificationId];
        }
        case NOTIFICATION_STARTING_VIDEO_RECORD: {
            // 開始錄影通知
        }
    }
}
```

<a name="FNListenerDelegate-onFileTransfer"></a>
## 3.2 - onFileTransfer
檔案下載、上傳狀態通知

``` objc
- (void)onFileTransfer:(id)userInfo
              destPath:(NSString *)destPath
               srcPath:(NSString *)srcPath
               sizeNow:(long long)sizeNow
               sizeAll:(long long)sizeAll
              fileInfo:(NSDictionary *)fileInfo
                status:(FNDataTransferStatus)status;
```

|  Param   |                                               Description                                               |    Note    |
| -------- | ------------------------------------------------------------------------------------------------------- | ---------- |
| userInfo | [downloadFile](#FNRemoteCamera-downloadFile)、[uploadFile](#FNRemoteCamera-uploadFile) 所帶入的userInfo |            |
| destPath | 本地目標路徑                                                                                            |            |
| srcPath  | 遠端來源路徑                                                                                            |            |
| sizeNow  | 已傳輸大小                                                                                              |            |
| sizeAll  | 總傳輸大小，-1代表未知大小                                                                              |            |
| fileInfo | [其他檔案參數](#FNListenerDelegate-onFileTransfer-FileInfo)                                             | (Optional) |
| status   | [FNDataTransferStatus](#FNDataTransferStatus)                                                           |            |

<a name="FNListenerDelegate-onFileTransfer-FileInfo"></a>
**其他檔案參數 (<NSDictionary<NSString \*, NSString \*\> \*)**

|                  Key (NSString *)                  | Value Type |                             Description                              |  Unit |    Note    |
| -------------------------------------------------- | ---------- | -------------------------------------------------------------------- | ----- | ---------- |
| [VALUE_FILE_RESOLUTION](#FNConstants-GeneralValue) | NSString * | 檔案解析度                                                           |       | (Optional) |
| [VALUE_FILE_DURATION](#FNConstants-GeneralValue)   | NSString * | 影片長度                                                             | 秒(s) | (Optional) |
| [VALUE_FILE_FPS](#FNConstants-GeneralValue)        | NSString * | 影片FPS                                                              |       | (Optional) |
| [VALUE_FILE_PERMISSION](#FNConstants-GeneralValue) | NSString * | 檔案權限 [(備註3.2.1)](#FNListenerDelegate-onFileTransfer-Note3.2.1) |       | (Optional) |
| ...                                                | NSString * | 其他檔案資訊                                                         |       | (Optional) |

<a name="FNListenerDelegate-onFileTransfer-Note3.2.1"></a>
**備註3.2.1:** &ensp;[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)

**範例：**

``` objc
- (void)onFileTransfer:(id)userInfo destPath:(NSString *)destPath srcPath:(NSString *)srcPath sizeNow:(long long)sizeNow sizeAll:(long long)sizeAll fileInfo:(NSDictionary *)fileInfo status:(FNDataTransferStatus)status {
    switch (status) {
        case DOWNLOADED: {
            fileInfo:
            @{
                @"resolution": @"1920x1080",
                @"duration": @"30",
                @"fps": @"30",
                @"permission": @"readonly"
            }
        }
        case DOWNLOADING: {
            // 檔案下載中
            NSInteger progress = (NSInteger) (sizeNow * 100 / sizeAll);
        }
        case DOWNLOAD_STOP: {
            // 檔案下載停止
        }
        case DOWNLOAD_FAIL: {
            // 檔案下載失敗
        }
    }
}
```

<a name="FNListenerDelegate-onThumbTransfer"></a>
## 3.3 - onThumbTransfer
縮圖下載通知

``` objc
- (void)onThumbTransfer:(id)userInfo
               destPath:(NSString *)destPath
                srcPath:(NSString *)srcPath
                sizeNow:(long long)sizeNow
                sizeAll:(long long)sizeAll
               fileInfo:(NSDictionary *)fileInfo
                  isIdr:(BOOL)isIdr
                 status:(FNDataTransferStatus)status;
```

|  Param   |                                 Description                                  |    Note    |
| -------- | ---------------------------------------------------------------------------- | ---------- |
| userInfo | [downloadThumb](#FNRemoteCamera-downloadThumb) 所帶入的userInfo              |            |
| destPath | 本地目標路徑                                                                 |            |
| srcPath  | 遠端來源路徑                                                                 |            |
| sizeNow  | 已傳輸大小                                                                   |            |
| sizeAll  | 總傳輸大小，-1代表未知大小                                                   |            |
| fileInfo | [其他檔案參數](#FNListenerDelegate-onThumbTransfer-FileInfo)                 | (Optional) |
| isIdr    | 是否為idr frame [(備註3.3.1)](#FNListenerDelegate-onThumbTransfer-Note3.3.1) |            |
| status   | [FNDataTransferStatus](#FNDataTransferStatus)                                |            |

<a name="FNListenerDelegate-onThumbTransfer-Note3.3.1"></a>
**備註3.3.1:** &ensp;若為idr frame，需要另外轉檔後才能使用

<a name="FNListenerDelegate-onThumbTransfer-FileInfo"></a>
**其他檔案參數 (<NSDictionary<NSString \*, NSString \*\> \*)**

|                  Key (NSString *)                  | Value Type |                              Description                              |  Unit |    Note    |
| -------------------------------------------------- | ---------- | --------------------------------------------------------------------- | ----- | ---------- |
| [VALUE_FILE_RESOLUTION](#FNConstants-GeneralValue) | NSString * | 檔案解析度                                                            |       | (Optional) |
| [VALUE_FILE_DURATION](#FNConstants-GeneralValue)   | NSString * | 影片長度                                                              | 秒(s) | (Optional) |
| [VALUE_FILE_FPS](#FNConstants-GeneralValue)        | NSString * | 影片FPS                                                               |       | (Optional) |
| [VALUE_FILE_PERMISSION](#FNConstants-GeneralValue) | NSString * | 檔案權限 [(備註3.3.2)](#FNListenerDelegate-onThumbTransfer-Note3.3.2) |       | (Optional) |
| ...                                                | NSString * | 其他檔案資訊                                                          |       | (Optional) |

<a name="FNListenerDelegate-onThumbTransfer-Note3.3.2"></a>
**備註3.3.2:** &ensp;[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)

**範例：**

``` objc
- (void)onThumbTransfer:(id)userInfo destPath:(NSString *)destPath srcPath:(NSString *)srcPath sizeNow:(long long)sizeNow sizeAll:(long long)sizeAll fileInfo:(NSDictionary *)fileInfo isIdr:(BOOL)isIdr status:(FNDataTransferStatus)status {
    switch (status) {
        case DOWNLOADED: {
            fileInfo:
            @{
                @"resolution": @"1920x1080",
                @"duration": @"30",
                @"fps": @"30",
                @"permission": @"readonly"
            }
            if (isIdr) {
                // 需要轉檔
            }
        }
        case DOWNLOAD_FAIL: {
            // 檔案下載失敗
        }
    }
}
```

<a name="FNListenerDelegate-onCameraUnstableAndReconnectSuccess"></a>
## 3.4 - onCameraUnstableAndReconnectSuccess
連線不穩定，SDK內部自動斷線重連成功

### 特別注意
- 因為有完整斷線再次連線成功，所有傳輸都會停止

``` objc
- (void)onCameraUnstableAndReconnectSuccess;
```

**範例：**

``` objc
- (void)onCameraUnstableAndReconnectSuccess {
    // 相機連線不穩定，重新連線成功，刷新UI所有傳輸已停止
}
```

<a name="FNListenerDelegate-onDisconnected"></a>
## 3.5 - onDisconnected
連線不穩定，SDK內部已經斷線

### 特別注意
- 因為SDK內部已經斷線，必須重新連線才能繼續操作，請參考 [connect](#FNRemoteCamera-connect)

``` objc
- (void)onDisconnected;
```

**範例：**

``` objc
- (void)onDisconnected {
    // 相機連線不穩定，刷新UI已經斷線
}
```

<a name="FNDataTransferStatus"></a>
## 4. 傳輸狀態 - FNDataTransferStatus
檔案、縮圖傳輸狀態

``` objc
typedef enum {
    DOWNLOADING = 0,
    DOWNLOADED = 1,
    DOWNLOAD_STOP = 2,
    DOWNLOAD_CANNOT_STOP = 3,
    DOWNLOAD_FILE_CREATE_FAIL = 4,
    DOWNLOAD_SOURCE_NOT_FOUND = 5,
    DOWNLOAD_NOT_SUPPORT = 6,
    DOWNLOAD_FAIL = 7,
    UPLOADING = 8,
    UPLOADED = 9,
    UPLOAD_STOP = 10,
    UPLOAD_CANNOT_STOP = 11,
    UPLOAD_SOURCE_NOT_FOUND = 12,
    UPLOAD_NOT_SUPPORT = 13,
    UPLOAD_FAIL = 14,
} FNDataTransferStatus;
```

|    FNDataTransferStatus   |                     Description                     |
| ------------------------- | --------------------------------------------------- |
| DOWNLOADING               | 下載中                                              |
| DOWNLOADED                | 下載完成                                            |
| DOWNLOAD_STOP             | 下載停止 [(備註4.1)](#FNDataTransferStatus-Note4.1) |
| DOWNLOAD_CANNOT_STOP      | 不支援停止下載                                      |
| DOWNLOAD_FILE_CREATE_FAIL | 本地檔案創建失敗                                    |
| DOWNLOAD_SOURCE_NOT_FOUND | 遠端來源遺失                                        |
| DOWNLOAD_NOT_SUPPORT      | 不支援下載                                          |
| DOWNLOAD_FAIL             | 其他原因導致下載失敗                                |
| UPLOADING                 | 上傳中                                              |
| UPLOADED                  | 上傳完成                                            |
| UPLOAD_STOP               | 上傳停止 [(備註4.1)](#FNDataTransferStatus-Note4.1) |
| UPLOAD_CANNOT_STOP        | 不支援停止上傳                                      |
| UPLOAD_SOURCE_NOT_FOUND   | 本地檔案遺失                                        |
| UPLOAD_NOT_SUPPORT        | 不支援上傳                                          |
| UPLOAD_FAIL               | 其他原因導致上傳失敗                                |

<a name="FNDataTransferStatus-Note4.1"></a>
**備註4.1:** &ensp;只有正在傳輸中的任務被停止才會有通知，傳輸列表內尚未傳輸的任務將會直接清空

<a name="FNRemoteDiscovery"></a>
## 5. 尋找設備 - FNRemoteDiscovery
FNRemoteDiscovery可搜尋所有可嘗試連線的裝置，需要透過 [FNRemoteCamera](#FNRemoteCamera) 連線成功才能知道是否為相機，預設只會透過WiFi連線搜尋

<a name="FNRemoteDiscovery-GeneralConstants"></a>
### 通用參數

``` objc
typedef NS_OPTIONS(NSUInteger, FNDiscoveryProtocol) {
    FNDiscoveryProtocolNone = 0,
    FNDiscoveryProtocolWifi = 1 << 0,
    FNDiscoveryProtocolP2p = 1 << 1,
    FNDiscoveryProtocolBle = 1 << 2
};

#define DISCOVERY_KEY_IP            @"IP"
#define DISCOVERY_KEY_MAC           @"MAC"
#define DISCOVERY_KEY_SSID          @"SSID"
#define DISCOVERY_KEY_TYPE          @"TYPE"
#define DISCOVERY_KEY_MSG           @"MSG"
#define DISCOVERY_KEY_NAME          @"NAME"
#define DISCOVERY_KEY_UID           @"UID"
#define DISCOVERY_KEY_PROTOCOL      @"PROTOCOL"

#define DISCOVERY_TYPE_UNKNOWN      @"UNKNOWN"
#define DISCOVERY_TYPE_AMBA         @"AMBA"
#define DISCOVERY_TYPE_NOVATEK      @"NOVATEK"
#define DISCOVERY_TYPE_OTUS         @"OTUS"
#define DISCOVERY_TYPE_AIT          @"AIT"
#define DISCOVERY_TYPE_ICATCH       @"ICATCH"

#define DISCOVERY_PROTOCOL_WIFI     @"WIFI"
#define DISCOVERY_PROTOCOL_P2P      @"P2P"
#define DISCOVERY_PROTOCOL_BLE      @"BLE"

#define DEFAULT_MIN_SCAN_PERIOD     1000  // 1 sec
```

<a name="FNRemoteDiscovery-shareInstance"></a>
## 5.1 - shareInstance
取得FNRemoteDiscovery唯一物件

``` objc
// 任意線程使用
+ (instancetype)shareInstance;
```

**範例：**

``` objc
// 任意線程
FNRemoteDiscovery *_remoteDiscovery = [FNRemoteDiscovery shareInstance];
```

<a name="FNRemoteDiscovery-setDiscoveryProtocol"></a>
## 5.2 - setDiscoveryProtocol
設置搜尋協議

### 特別注意
- 必須在 [registerListener](#FNRemoteDiscovery-registerListener) 前，或是 [unregisterListener](#FNRemoteDiscovery-unregisterListener) 所有 [FNRemoteDiscoveryListener](#FNRemoteDiscoveryListener) 後使用，方可生效

``` objc
// 任意線程使用
- (void)setDiscoveryProtocol:(FNDiscoveryProtocol)discoveryProtocol;
```

|       Param       |                                                                      Description                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| discoveryProtocol | 搜尋協議，預設值為 [FNDiscoveryProtocolWifi](#FNRemoteDiscovery-GeneralConstants) &#124; [FNDiscoveryProtocolP2p](#FNRemoteDiscovery-GeneralConstants) |

**範例：**

``` objc
// 任意線程
[_remoteDiscovery setDiscoveryProtocol:FNDiscoveryProtocolWifi | FNDiscoveryProtocolP2p];
```

<a name="FNRemoteDiscovery-setScanPeriod"></a>
## 5.3 - setScanPeriod
設置掃描間隔

### 特別注意
- 掃描間隔最小值為 [DEFAULT_MIN_SCAN_PERIOD](#FNRemoteDiscovery-GeneralConstants)

``` objc
// 任意線程使用
- (void)setScanPeriod:(NSUInteger)scanPeriod;
```

|   Param    |                                        Description                                        |   Unit   |
| ---------- | ----------------------------------------------------------------------------------------- | -------- |
| scanPeriod | 指定掃描循環間隔，最小值為 [DEFAULT_MIN_SCAN_PERIOD](#FNRemoteDiscovery-GeneralConstants) | 毫秒(ms) |

**範例：**

``` objc
// 任意線程
[_remoteDiscovery setScanPeriod:1000];
```

<a name="FNRemoteDiscovery-scanAllDevice"></a>
## 5.4 - scanAllDevice
掃描當前可嘗試連線裝置

### 特別注意
- 掃描時間設置太短可能掃描不到當前WiFi以外的裝置，不建議低於1秒，或是以 [registerListener](#FNRemoteDiscovery-registerListener) 長時間掃描代替
- 此API耗時，請勿在主線程使用

``` objc
// 非主線程使用
- (NSArray *)scanAllDevice:(NSUInteger)scanTimeout;
```

|    Param    |   Description    |   Unit   |
| ----------- | ---------------- | -------- |
| scanTimeout | 指定本次掃瞄時間 | 毫秒(ms) |

**命令回傳 (NSArray<NSDictionary<NSString \*, NSString \*\> \*\> \*)**

|                        Key (NSString *)                       | Value Type |                            Description                             |    Note    |
| ------------------------------------------------------------- | ---------- | ------------------------------------------------------------------ | ---------- |
| [DISCOVERY_KEY_IP](#FNRemoteDiscovery-GeneralConstants)       | NSString * | 裝置IP                                                             |            |
| [DISCOVERY_KEY_MAC](#FNRemoteDiscovery-GeneralConstants)      | NSString * | 裝置MAC                                                            |            |
| [DISCOVERY_KEY_SSID](#FNRemoteDiscovery-GeneralConstants)     | NSString * | 裝置WiFi SSID                                                      | (Optional) |
| [DISCOVERY_KEY_TYPE](#FNRemoteDiscovery-GeneralConstants)     | NSString * | 裝置廠商 [(備註5.4.1)](#FNRemoteDiscovery-scanAllDevice-Note5.4.1) | (Optional) |
| [DISCOVERY_KEY_MSG](#FNRemoteDiscovery-GeneralConstants)      | NSString * | 裝置訊息                                                           | (Optional) |
| [DISCOVERY_KEY_NAME](#FNRemoteDiscovery-GeneralConstants)     | NSString * | 裝置名稱、BLE名稱                                                  | (Optional) |
| [DISCOVERY_KEY_UID](#FNRemoteDiscovery-GeneralConstants)      | NSString * | 裝置UID                                                            | (Optional) |
| [DISCOVERY_KEY_PROTOCOL](#FNRemoteDiscovery-GeneralConstants) | NSString * | 搜尋協議 [(備註5.4.2)](#FNRemoteDiscovery-scanAllDevice-Note5.4.2) |            |

<a name="FNRemoteDiscovery-scanAllDevice-Note5.4.1"></a>
**備註5.4.1:** &ensp;[DISCOVERY_TYPE_UNKNOWN](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_AMBA](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_NOVATEK](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_OTUS](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_AIT](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_ICATCH](#FNRemoteDiscovery-GeneralConstants)  
<a name="FNRemoteDiscovery-scanAllDevice-Note5.4.2"></a>
**備註5.4.2:** &ensp;[DISCOVERY_PROTOCOL_WIFI](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_PROTOCOL_P2P](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_PROTOCOL_BLE](#FNRemoteDiscovery-GeneralConstants)

**範例：**

``` objc
// 非主線程
NSArray<NSDictionary<NSString *, NSString *> *> *deviceList = [_remoteDiscovery scanAllDevice:1000];
deviceList:
@[
    @{
        @"IP": @"192.168.0.1",
        @"MAC": @"AA:BB:CC:DD:EE:FF",
        @"SSID": @"TestWiFi",
        @"TYPE": @"UNKNOWN",
        @"PROTOCOL": @"WIFI"
    },
    @{
        @"IP": @"192.168.0.101",
        @"MAC": @"GG:HH:II:JJ:KK:LL",
        @"MSG": @"SDV360_T3",
        @"TYPE": @"OTUS",
        @"UID": @"zxcvbnmasdfghjkl",
        @"PROTOCOL": @"P2P"
    },
    @{
        @"IP": @"ble:MM:NN:OO:PP:QQ:RR",
        @"MAC": @"MM:NN:OO:PP:QQ:RR",
        @"NAME": @"BLECamera",
        @"TYPE": @"AMBA",
        @"PROTOCOL": @"BLE"
    }
]
```

<a name="FNRemoteDiscovery-registerListener"></a>
## 5.5 - registerListener
註冊 [FNRemoteDiscoveryListener](#FNRemoteDiscoveryListener) 進行長時間監聽，可多人註冊，不使用時需主動取消註冊，請參考 [unregisterListener](#FNRemoteDiscovery-unregisterListener)

``` objc
// 任意線程使用
- (void)registerListener:(id<FNRemoteDiscoveryListener>)listener;
```

|  Param   |                          Description                           |
| -------- | -------------------------------------------------------------- |
| listener | 實例化 [FNRemoteDiscoveryListener](#FNRemoteDiscoveryListener) |

**範例：**

``` objc
- (void)didUpdateDeviceList:(NSArray *)deviceList {

}

// 任意線程
[_remoteDiscovery registerListener:self];
```

<a name="FNRemoteDiscovery-unregisterListener"></a>
## 5.6 - unregisterListener
取消註冊 [FNRemoteDiscoveryListener](#FNRemoteDiscoveryListener)

``` objc
// 任意線程使用
- (void)unregisterListener:(id<FNRemoteDiscoveryListener>)listener;
```

|  Param   |                          Description                           |
| -------- | -------------------------------------------------------------- |
| listener | 實例化 [FNRemoteDiscoveryListener](#FNRemoteDiscoveryListener) |

**範例：**

``` objc
// 任意線程
[_remoteDiscovery unregisterListener:self];
```

<a name="FNRemoteDiscovery-startOtusP2pServer"></a>
## 5.7 - startOtusP2pServer
開啟Otus P2P服務器功能

``` objc
// 任意線程使用
- (void)startOtusP2pServer:(NSString *)domainName listener:(id<FNOtusP2pListener>)listener;
```

|   Param    |                  Description                   |
| ---------- | ---------------------------------------------- |
| domainName | Otus 域名                                      |
| listener   | 實例化 [FNOtusP2pListener](#FNOtusP2pListener) |

**範例：**

``` objc
- (void)didOtusP2pInfoError:(FNOtusP2pInfo *)info error:(unsigned int)error {

}

NSString *domainName = @"domain_name";
// 任意線程
[_remoteDiscovery startOtusP2pServer:domainName listener:self];
```

<a name="FNRemoteDiscovery-stopOtusP2pServer"></a>
## 5.8 - stopOtusP2pServer
關閉Otus P2P服務器功能

### 特別注意
- 關閉P2P服務器會導致正在使用P2P連線的裝置斷線

``` objc
// 任意線程使用
- (void)stopOtusP2pServer;
```

**範例：**

``` objc
// 任意線程
[_remoteDiscovery stopOtusP2pServer];
```

<a name="FNRemoteDiscovery-setOtusP2pUids"></a>
## 5.9 - setOtusP2pUids
設置Otus P2P配對物件列表，讓Otus P2P服務器嘗試建立P2P通道

### 特別注意
- 重新設置配對列表，新列表多出來的 [FNOtusP2pInfo](#FNOtusP2pInfo) 配對物件將嘗試配對，缺少的將取消連線

``` objc
// 任意線程使用
- (void)setOtusP2pUids:(NSArray<FNOtusP2pInfo *> *)infos;
```

| Param |                 Description                  |
| ----- | -------------------------------------------- |
| infos | [FNOtusP2pInfo](#FNOtusP2pInfo) 配對物件列表 |

**範例：**

``` objc
FNOtusP2pInfo *info1 = [[FNOtusP2pInfo alloc] initWithUid:@"zxcvbnmasdfghjkl" mac:@"AA:BB:CC:DD:EE:FF" password:@"12345678"];
FNOtusP2pInfo *info2 = [[FNOtusP2pInfo alloc] initWithUid:@"qwertyuiopasdfgh" mac:@"GG:HH:II:JJ:KK:LL"];
// 任意線程
[_remoteDiscovery setOtusP2pUids:@[info1, info2]];
```

<a name="FNRemoteDiscoveryListener"></a>
## 6. 尋找設備監聽 - FNRemoteDiscoveryListener
FNRemoteDiscoveryListener將回傳所有可嘗試連線的裝置

<a name="FNRemoteDiscoveryListener-didUpdateDeviceList"></a>
## 6.1 - didUpdateDeviceList

``` objc
- (void)didUpdateDeviceList:(NSArray *)deviceList;
```

|   Param    |                              Description                              |
| ---------- | --------------------------------------------------------------------- |
| deviceList | [裝置列表](#FNRemoteDiscoveryListener-didUpdateDeviceList-DeviceList) |

<a name="FNRemoteDiscoveryListener-didUpdateDeviceList-DeviceList"></a>
**裝置列表 (NSArray<NSDictionary<NSString \*, NSString \*\> \*\> \*)**

|                        Key (NSString *)                       | Value Type |                                   Description                                    |    Note    |
| ------------------------------------------------------------- | ---------- | -------------------------------------------------------------------------------- | ---------- |
| [DISCOVERY_KEY_IP](#FNRemoteDiscovery-GeneralConstants)       | NSString * | 裝置IP                                                                           |            |
| [DISCOVERY_KEY_MAC](#FNRemoteDiscovery-GeneralConstants)      | NSString * | 裝置MAC                                                                          |            |
| [DISCOVERY_KEY_SSID](#FNRemoteDiscovery-GeneralConstants)     | NSString * | 裝置WiFi SSID                                                                    | (Optional) |
| [DISCOVERY_KEY_TYPE](#FNRemoteDiscovery-GeneralConstants)     | NSString * | 裝置廠商 [(備註6.1.1)](#FNRemoteDiscoveryListener-didUpdateDeviceList-Note6.1.1) | (Optional) |
| [DISCOVERY_KEY_MSG](#FNRemoteDiscovery-GeneralConstants)      | NSString * | 裝置訊息                                                                         | (Optional) |
| [DISCOVERY_KEY_NAME](#FNRemoteDiscovery-GeneralConstants)     | NSString * | 裝置名稱、BLE名稱                                                                | (Optional) |
| [DISCOVERY_KEY_UID](#FNRemoteDiscovery-GeneralConstants)      | NSString * | 裝置UID                                                                          | (Optional) |
| [DISCOVERY_KEY_PROTOCOL](#FNRemoteDiscovery-GeneralConstants) | NSString * | 搜尋協議 [(備註6.1.2)](#FNRemoteDiscoveryListener-didUpdateDeviceList-Note6.1.2) |            |

<a name="FNRemoteDiscoveryListener-didUpdateDeviceList-Note6.1.1"></a>
**備註6.1.1:** &ensp;[DISCOVERY_TYPE_UNKNOWN](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_AMBA](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_NOVATEK](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_OTUS](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_AIT](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_ICATCH](#FNRemoteDiscovery-GeneralConstants)  
<a name="FNRemoteDiscoveryListener-didUpdateDeviceList-Note6.1.2"></a>
**備註6.1.2:** &ensp;[DISCOVERY_PROTOCOL_WIFI](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_PROTOCOL_P2P](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_PROTOCOL_BLE](#FNRemoteDiscovery-GeneralConstants)

**範例：**

``` objc
- (void)didUpdateDeviceList:(NSArray *)deviceList {
    deviceList:
    @[
        @{
            @"IP": @"192.168.0.1",
            @"MAC": @"AA:BB:CC:DD:EE:FF",
            @"SSID": @"TestWiFi",
            @"TYPE": @"UNKNOWN",
            @"PROTOCOL": @"WIFI"
        },
        @{
            @"IP": @"192.168.0.101",
            @"MAC": @"GG:HH:II:JJ:KK:LL",
            @"MSG": @"SDV360_T3",
            @"TYPE": @"OTUS",
            @"UID": @"zxcvbnmasdfghjkl",
            @"PROTOCOL": @"P2P"
        },
        @{
            @"IP": @"ble:MM:NN:OO:PP:QQ:RR",
            @"MAC": @"MM:NN:OO:PP:QQ:RR",
            @"NAME": @"BLECamera",
            @"TYPE": @"AMBA",
            @"PROTOCOL": @"BLE"
        }
    ]
}
```

<a name="FNOtusP2pListener"></a>
## 7. Otus P2P服務器監聽 - FNOtusP2pListener
FNOtusP2pListener將回傳所有Otus P2P配對物件配對錯誤資訊

<a name="FNOtusP2pListener-didOtusP2pInfoError"></a>
## 7.1 - didOtusP2pInfoError

``` objc
- (void)didOtusP2pInfoError:(FNOtusP2pInfo *)info error:(unsigned int)error;
```

| Param |                     Description                     |
| ----- | --------------------------------------------------- |
| info  | [Otus P2P配對物件](#FNOtusP2pInfo)                  |
| error | [Otus P2P ErrorCode](#FNConstants-OtusP2PErrorCode) |

**範例：**

``` objc
- (void)didOtusP2pInfoError:(FNOtusP2pInfo *)info error:(unsigned int)error {
    info: [@"mac": @"AA:BB:CC:DD:EE:FF", @"uid": @"zxcvbnmasdfghjkl", @"password": @"12345678"]
    switch (error) {
        case OTUS_P2P_AUTH_ERROR: {
            // Otus P2P配對物件密碼錯誤
        }
    }
}
```

<a name="FNOtusP2pInfo"></a>
## 8. Otus P2P配對物件 - FNOtusP2pInfo
Otus P2P配對物件，將帶入 [setOtusP2pUids](#FNRemoteDiscovery-setOtusP2pUids) 讓Otus P2P服務器嘗試建立P2P通道

``` objc
// 任意線程使用
- (instancetype)initWithUid:(NSString *)uid mac:(NSString *)mac;
- (instancetype)initWithUid:(NSString *)uid mac:(NSString *)mac password:(NSString *)password;
```

|  Param   |        Description        |
| -------- | ------------------------- |
| uid      | P2P配對UID                |
| mac      | P2P配對MAC                |
| password | P2P配對密碼，預設為空字串 |

**範例：**

``` objc
// 任意線程
FNOtusP2pInfo *info1 = [[FNOtusP2pInfo alloc] initWithUid:@"qwertyuiopasdfgh" mac:@"GG:HH:II:JJ:KK:LL"];
FNOtusP2pInfo *info2 = [[FNOtusP2pInfo alloc] initWithUid:@"zxcvbnmasdfghjkl" mac:@"AA:BB:CC:DD:EE:FF" password:@"12345678"];
```

<a name="FNConstants"></a>
## 9. 常用參數 - FNConstants

<a name="FNConstants-ErrorCode"></a>
## 9.1 ErrorCode

``` objc
typedef enum {
    ERROR_OK = 0,
    ERROR_UNDEFINED = -1,
    ERROR_NOT_SUPPORT = -2,
    ERROR_INVALID_TOKEN = -3,
    ERROR_COMMAND_TIMEOUT = -4,
    ERROR_SEND_COMMAND_ERROR = -5,
    ERROR_RECEIVED_COMMAND_ERROR = -6,
    ERROR_SESSION_START_FAIL = -7,
    ERROR_REACH_MAX_CLIENT = -8,
    ERROR_NO_MORE_SPACE = -9,
    ERROR_FILE_READ_ONLY = -10,
    ERROR_FILE_ERROR = -11,
    ERROR_INVALID_PATH = -12,
    ERROR_SYSTEM_BUSY = -13,
    ERROR_CARD_ERROR = -14,
    ERROR_CARD_REMOVED = -15,
    ERROR_FW_ERROR = -16,
    ERROR_HDMI_INSERTED = -17,
    ERROR_CONFIG_FILE_NOT_EXIST = -18,
    ERROR_DIR_EXIST = -19,
    ERROR_FOLDER_FULL = -20,
    ERROR_PERMISSION_DENIED = -21,
    ERROR_AUTHENTICATION_FAILED = -22,
    ERROR_DELETE_FAILED = -23,
    ERROR_BATTERY_LOW = -24,
    ERROR_PIV_NOT_ALLOWED = -25,
    ERROR_FORCE_STOP = -26,
    ERROR_READY_FOR_REBOOT = -27,
    ERROR_FILE_DOWNLOADING = -28,
    ERROR_MODE_ERROR = -29,
    ERROR_RECORDING_OPERATION = -30,
    ERROR_WIFI_DISABLED = -31,
    ERROR_MAY_SYSTEM_PERMISSION_ERROR = -100,
} FNErrorCode;
```

<a name="FNConstants-NotificationID"></a>
## 9.2 Notification ID

``` objc
typedef enum {
    NOTIFICATION_UNDEFINED = 0,
    NOTIFICATION_NEW_MW_STATE_PREVIEW = 1,
    NOTIFICATION_SESSION_DISCON_MANUAL_OP = 2,
    NOTIFICATION_RES_HDMI_INSERT = 3,
    NOTIFICATION_STORAGE_RUNOUT = 4,
    NOTIFICATION_STORAGE_IO_ERROR = 5,
    NOTIFICATION_MEMORY_RUNOUT = 6,
    NOTIFICATION_REACH_INDEX_LIMIT = 7,
    NOTIFICATION_REACH_FILE_LIMIT = 8,
    NOTIFICATION_CARD_REMOVED = 9,
    NOTIFICATION_CANNOT_ISSUE_PIV = 10,
    NOTIFICATION_BOSS_BOOT_READY = 11,
    NOTIFICATION_BOSS_NET_RECONNECTED = 12,
    NOTIFICATION_FW_UPGRADE_COMPLETE = 13,
    NOTIFICATION_GET_FILE_COMPLETE = 14,
    NOTIFICATION_PUT_FILE_COMPLETE = 15,
    NOTIFICATION_PUT_FILE_FAIL = 16,
    NOTIFICATION_DISCONNECT_HDMI = 17,
    NOTIFICATION_DISCONNECT_SHUTDOWN = 18,
    NOTIFICATION_STARTING_VIDEO_RECORD = 19,
    NOTIFICATION_VIDEO_RECORD_COMPLETE = 20,
    NOTIFICATION_PHOTO_TAKEN = 21,
    NOTIFICATION_CONTINUE_CAPTURE_START = 22,
    NOTIFICATION_CONTINUE_CAPTURE_STOP = 23,
    NOTIFICATION_CONTINUE_BURST_START = 24,
    NOTIFICATION_CONTINUE_BURST_COMPLETE = 25,
    NOTIFICATION_LOW_BATTERY_WARNING = 26,
    NOTIFICATION_LOW_STORAGE_WARNING = 27,
    NOTIFICATION_TIMELAPSE_VIDEO_STATUS = 28,
    NOTIFICATION_TIMELAPSE_PHOTO_STATUS = 29,
    NOTIFICATION_CAMERA_CONNECT_TO_PC = 30,
    NOTIFICATION_LOG_UPDATED = 31,
    NOTIFICATION_POWER_MODE_CHANGE = 32,
    NOTIFICATION_VF_START = 33,
    NOTIFICATION_VF_STOP = 34,
    NOTIFICATION_AUTO_FILE_DELETE = 35,
    NOTIFICATION_LOW_SPEED_CARD = 36,
    NOTIFICATION_QUERY_SESSION_HOLDER = 37,
    NOTIFICATION_MIC_ON = 38,
    NOTIFICATION_MIC_OFF = 39,
    NOTIFICATION_POWER_OFF = 40,
    NOTIFICATION_REMOVE_BY_USER = 41,
    NOTIFICATION_FILE_PROTECT_OFF = 42,
    NOTIFICATION_FILE_PROTECT_ON = 43,
    NOTIFICATION_AUTO_FILE_CYCLIC = 44,
    NOTIFICATION_CHANGE_PHOTO_MODE = 45,
    NOTIFICATION_CHANGE_VIDEO_MODE = 46,
    NOTIFICATION_CHANGE_PLAYBACK_MODE = 47,
    NOTIFICATION_CHANGE_PARKING_MONITOR_ON = 48,
    NOTIFICATION_CHANGE_PARKING_MONITOR_OFF = 49,
    NOTIFICATION_HEARTBEAT = 50,
    NOTIFICATION_DISCONNECT = 51,
    NOTIFICATION_LIVEVIEW_RESET = 52,
    NOTIFICATION_CARD_INSERTED = 53,
    NOTIFICATION_CARD_ERROR = 54,
    NOTIFICATION_BATTERY_LEVEL_CHANGED = 55,
    NOTIFICATION_PHOTO_SELFTIMER_COUNT = 56,
    NOTIFICATION_CAR_GO_FORWARD = 57,
    NOTIFICATION_CAR_GO_BACKWARD = 58,
    NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE = 59,
    NOTIFICATION_RECORD_FAIL = 60,
    NOTIFICATION_CHECK_AUTO_RECORD = 61,
    NOTIFICATION_REMIND_TO_STOP_DOWNLOAD_IN_LIVE_STREAMING = 62,
    NOTIFICATION_EVENT_FOLDER_FULL = 63,
} FNNotification;
```

<a name="FNConstants-GeneralKey"></a>
## 9.3 General Key

``` objc
#define KEY_ERROR_CODE                                  @"errorCode"
#define KEY_TYPE                                        @"type"
#define KEY_PARAMETER                                   @"param"
#define KEY_PERMISSION                                  @"permission"
#define KEY_SETTINGINFOS                                @"settinginfos"
#define KEY_OPTIONS                                     @"options"
#define KEY_COUNT                                       @"count"
#define KEY_DESCRIPTION                                 @"description"
#define KEY_RTSP_TRANSPORT                              @"rtsp_transport"
#define KEY_LIMIT_LENGTH                                @"limit_length"
#define KEY_LIMIT_CHARACTER                             @"limit_character"
#define KEY_ALLOW_EMPTY_PASSWORD                        @"allow_empty_password"
```

<a name="FNConstants-GeneralValue"></a>
## 9.4 General Value

``` objc
#define VALUE_PERMISSION_READONLY                       @"readonly"
#define VALUE_PERMISSION_SETTABLE                       @"settable"
#define VALUE_PERMISSION_MULTIPLE_SETTABLE              @"multiple_settable"
#define VALUE_PERMISSION_WRITEONLY                      @"setonly"
#define VALUE_FILE_NAME                                 @"name"
#define VALUE_FILE_PATH                                 @"path"
#define VALUE_FILE_DATE                                 @"date"
#define VALUE_FILE_SIZE                                 @"size"
#define VALUE_FILE_RESOLUTION                           @"resolution"
#define VALUE_FILE_DURATION                             @"duration"
#define VALUE_FILE_FPS                                  @"fps"
#define VALUE_FILE_PERMISSION                           @"permission"
#define VALUE_RTMP_TYPE_OFF                             @"off"
#define VALUE_RTMP_TYPE_YOUTUBE                         @"youtube"
#define VALUE_RTMP_TYPE_EASYLIVE                        @"easylive"
#define VALUE_RTMP_TYPE_FACEBOOK                        @"facebook"
#define VALUE_RTMP_STATUS_DISCONNECT                    @"disconnect"
#define VALUE_RTMP_STATUS_CONNECTING                    @"connecting"
#define VALUE_RTMP_STATUS_CONNECTED                     @"connected"
#define VALUE_RTMP_STATUS_RECONNECTING                  @"reconnecting"
#define VALUE_RTMP_STATUS_STREAMING_FAIL                @"streaming_fail"
#define VALUE_P2P_TYPE_OFF                              @"off"
#define VALUE_P2P_TYPE_OTUS                             @"otus"
#define VALUE_P2P_STATUS_DISCONNECT                     @"disconnect"
#define VALUE_P2P_STATUS_CONNECTING                     @"connecting"
#define VALUE_P2P_STATUS_CONNECTED                      @"connected"
#define VALUE_P2P_STATUS_RECONNECTING                   @"reconnecting"
#define VALUE_P2P_STATUS_CONNECT_FAIL                   @"connect_fail"
#define VALUE_PUSH_NOTIFICATION_TYPE_IOS_PRODUCT        @"ios_product"
#define VALUE_PUSH_NOTIFICATION_TYPE_IOS_DEVELOPMENT    @"ios_development"
#define VALUE_PUSH_NOTIFICATION_TYPE_ANDROID_GOOGLE     @"android_google"
#define VALUE_PUSH_NOTIFICATION_TYPE_ANDROID_BAIDU      @"android_baidu"
```

<a name="FNConstants-GeneralParameter"></a>
## 9.5 General Parameter

``` objc
#define PARAM_COMPLETE                          @"complete"
#define PARAM_RESET_IMMEDIATE                   @"reset_immediate"
#define PARAM_RESET_AFTER_DISCONNECT            @"reset_after_disconnect"
#define PARAM_RESET_AFTER_CAMERA_WIFI_RESTART   @"reset_after_camera_wifi_restart"
#define PARAM_RESET_AFTER_CAMERA_RESTART        @"reset_after_camera_restart"
```

<a name="FNConstants-GeneralType"></a>
## 9.6 General Type

``` objc
// Video Settings
#define TYPE_VIDEO_RESOLUTION           @"video_resolution"
#define TYPE_VIDEO_QUALITY              @"video_quality"
#define TYPE_VIDEO_TIMELAPSE            @"video_timelapse"
#define TYPE_VIDEO_TIMELAPSE_DURATION   @"video_timelapse_duration"
#define TYPE_VIDEO_SLOWMOTION           @"video_slowmotion"
#define TYPE_VIDEO_STAMP                @"video_stamp"
#define TYPE_VIDEO_STAMP_DATE           @"video_stamp_date"
#define TYPE_VIDEO_STAMP_TIME           @"video_stamp_time"
#define TYPE_VIDEO_STAMP_DRIVERID       @"video_stamp_driverid"
#define TYPE_VIDEO_HDR                  @"video_hdr"
#define TYPE_VIDEO_AUDIO                @"video_audio"
#define TYPE_VIDEO_MOTION_DET           @"video_motion_det"
#define TYPE_AUTO_RECORD                @"auto_record"
#define TYPE_VIDEO_CYCLIC               @"video_cyclic"
#define TYPE_LIVE_RESOLUTION            @"live_resolution"
#define TYPE_VIDEO_BITRATE              @"video_bitrate"
#define TYPE_LIVE_BITRATE               @"live_bitrate"
#define TYPE_PIP_STYLE                  @"pip_style"
#define TYPE_VIDEO_FISHEYE_MODE         @"video_fisheye_mode"
#define TYPE_VIDEO_WDR                  @"video_wdr"

// Photo Settings
#define TYPE_PHOTO_RESOLUTION           @"photo_resolution"
#define TYPE_PHOTO_QUALITY              @"photo_quality"
#define TYPE_PHOTO_TIMELAPSE            @"photo_timelapse"
#define TYPE_PHOTO_STAMP                @"photo_stamp"
#define TYPE_PHOTO_STAMP_DATE           @"photo_stamp_date"
#define TYPE_PHOTO_STAMP_TIME           @"photo_stamp_time"
#define TYPE_PHOTO_STAMP_DRIVERID       @"photo_stamp_driverid"
#define TYPE_CAPTURE_MODE               @"capture_mode"
#define TYPE_CONTINUE_SHOT              @"continue_shot"
#define TYPE_PHOTO_BURST                @"photo_burst"
#define TYPE_PHOTO_SELFTIMER            @"photo_selftimer"
#define TYPE_PHOTO_FISHEYE_MODE         @"photo_fisheye_mode"
#define TYPE_PHOTO_WDR                  @"photo_wdr"
#define TYPE_PHOTO_EV                   @"photo_ev"

// GPS Settings
#define TYPE_GPS                        @"gps"
#define TYPE_GPS_VOICE                  @"gps_voice"
#define TYPE_FCWS                       @"fcws"
#define TYPE_LDWS                       @"ldws"

// Other Settings
#define TYPE_MODE                       @"mode"
#define TYPE_FISHEYE_MODE               @"fisheye_mode"
#define TYPE_STAMP                      @"stamp"
#define TYPE_EV                         @"ev"
#define TYPE_DUAL_STREAMS               @"dual_streams"
#define TYPE_CAMERA_CLOCK               @"camera_clock"
#define TYPE_CAMERA_DATE                @"camera_date"
#define TYPE_CAMERA_TIME                @"camera_time"
#define TYPE_WIFI                       @"wifi"
#define TYPE_WIFI_SSID                  @"wifi_ssid"
#define TYPE_WIFI_PASSWORD              @"wifi_password"
#define TYPE_WIFI_ENABLE                @"wifi_enable"
#define TYPE_DRIVERID                   @"driverid"
#define TYPE_AUTO_POWEROFF              @"auto_poweroff"
#define TYPE_SENSOR_SENSITIVITY         @"sensor_sensitivity"
#define TYPE_TV_MODE                    @"tv_mode"
#define TYPE_FORMAT                     @"format"
#define TYPE_LANGUAGE                   @"language"
#define TYPE_CAMERA_RESET               @"camera_reset"
#define TYPE_WIFI_RECONNECT             @"wifi_reconnect"
#define TYPE_VIDEO_STREAM_TYPE          @"video_stream_type"
#define TYPE_STREAM_TYPE                @"stream_type"
#define TYPE_FILE_PROTECT               @"file_protect"
#define TYPE_WIFI_STATION               @"wifi_station"
#define TYPE_WIFI_STATION_SSID          @"wifi_station_ssid"
#define TYPE_WIFI_STATION_PASSWORD      @"wifi_station_password"
#define TYPE_WIFI_STATION_TIMEOUT       @"wifi_station_timeout"
#define TYPE_WIFI_MODE                  @"wifi_mode"
#define TYPE_ZOOM_MAX                   @"zoom_max"
#define TYPE_ZOOM_CURRENT               @"zoom_current"
#define TYPE_SENSOR_ROTATE              @"sensor_rotate"
#define TYPE_BACK_SENSOR_ROTATE         @"back_sensor_rotate"
#define TYPE_SHARPNESS                  @"sharpness"
#define TYPE_COLOR                      @"color"
#define TYPE_ISO                        @"iso"
#define TYPE_WB                         @"wb"
#define TYPE_VOLUME                     @"volume"
#define TYPE_PARKING_MONITOR            @"parking_monitor"
#define TYPE_BUTTON_SOUND               @"button_sound"
#define TYPE_RECORDING_SETTING          @"recording_setting"
#define TYPE_HTTP_DOWNLOAD_PORT         @"http_download_port"
#define TYPE_HTTP_PLAYBACK_PORT         @"http_playback_port"
#define TYPE_VIDEO_DELAY_POWER_OFF      @"video_delay_power_off"
#define TYPE_VIDEO_EV                   @"video_ev"
#define TYPE_AUTO_SCREEN_POWEROFF       @"auto_screen_poweroff"
#define TYPE_UPDATE_FIRMWARE            @"update_firmware"
#define TYPE_LIGHT_FREQUENCY            @"light_frequency"
#define TYPE_RTMP_STREAM_ID             @"rtmp_stream_id"
#define TYPE_RTMP_STREAM_ID_YOUTUBE     @"rtmp_stream_id_youtube"
#define TYPE_RTMP_STREAM_ID_FACEBOOK    @"rtmp_stream_id_facebook"
#define TYPE_RTMP_STREAM_ID_EASYLIVE    @"rtmp_stream_id_easylive"
#define TYPE_RTMP_ENABLE                @"rtmp_enable"
#define TYPE_RTMP_STATUS                @"rtmp_status"
#define TYPE_STREAM_CHANNEL             @"stream_channel"
#define TYPE_GPS_TIMEZONE               @"gps_timezone"
#define TYPE_SPEED_WARNING              @"speed_warning"
#define TYPE_PIP_ENABLE                 @"pip_enable"
#define TYPE_BACK_EV                    @"back_ev"
#define TYPE_STAMP_ISO                  @"stamp_iso"
#define TYPE_BONJOUR_DISCOVERY_NAME     @"bonjour_discovery_name"
#define TYPE_POWER_VOICE                @"power_voice"
#define TYPE_SOS                        @"sos"
#define TYPE_CHECK_AUTO_RECORD          @"check_auto_record"
#define TYPE_STAMP_GPS                  @"stamp_gps"
#define TYPE_P2P_ENABLE                 @"p2p_enable"
#define TYPE_P2P_UID                    @"p2p_uid"
#define TYPE_P2P_STATUS                 @"p2p_status"
#define TYPE_P2P_PASSWORD               @"p2p_password"
#define TYPE_STITCHIMG_MODE             @"stitching_mode"
#define TYPE_RTSP_TRANSPORT             @"rtsp_transport"
#define TYPE_P2P_DOMAIN_OTUS            @"p2p_domain_otus"
#define TYPE_SCREEN_BRIGHTNESS          @"screen_brightness"
#define TYPE_PUSH_NOTIFICATION          @"push_notification"
#define TYPE_DEVICE_LOCATION            @"device_location"

// Settings Info
#define TYPE_STATUS                 @"status"
#define TYPE_CARD_STATUS            @"card_status"
#define TYPE_VIDEO_FREE             @"video_free"
#define TYPE_PHOTO_FREE             @"photo_free"
#define TYPE_CAMERA_FREE            @"camera_free"
#define TYPE_CAMERA_TOTAL           @"camera_total"
#define TYPE_BATTERY_LEVEL          @"battery_level"
```

<a name="FNConstants-OtusP2PErrorCode"></a>
## 9.7 Otus P2P ErrorCode

``` objc
#define OTUS_P2P_NOT_INITIALIZED                0x80000000
#define OTUS_P2P_EXCEED_MAX_SERVICE             0x80000001
#define OTUS_P2P_BIND_LOCAL_SERVICE             0x80000002
#define OTUS_P2P_LISTEN_LOCAL_SERVICE           0x80000003
#define OTUS_P2P_FAIL_CREATE_THREAD             0x80000004
#define OTUS_P2P_ALREADY_CONNECTED              0x80000005
#define OTUS_P2P_DISCONNECTED                   0x80000006
#define OTUS_P2P_ALREADY_INITIALIZED            0x80000007
#define OTUS_P2P_INVALID_SID                    0x80000008
#define OTUS_P2P_UID_UNLICENSE                  0x80000009
#define OTUS_P2P_BIND_UID_NO_PERMISSION         0x80000010
#define OTUS_P2P_UID_NOT_SUPPORT_RELAY          0x80000011
#define OTUS_P2P_UID_NOT_SUPPORT_P2P            0x80000012
#define OTUS_P2P_DEVICE_NOT_ONLINE              0x80000013
#define OTUS_P2P_DEVICE_NOT_LISTENING           0x80000014
#define OTUS_P2P_NETWORK_UNREACHABLE            0x80000015
#define OTUS_P2P_FAILED_SETUP_CONNECTION        0x80000016
#define OTUS_P2P_LOGIN_FAILED                   0x80000017
#define OTUS_P2P_EXCEED_MAX_SESSION             0x80000018
#define OTUS_P2P_CLIENT_NOT_SUPPORT             0x80000019
#define OTUS_P2P_INVALID_ARG                    0x80000020
#define OTUS_P2P_SYSTEM_RESOURCE_LACK           0x80000021
#define OTUS_P2P_FAIL_RESOLVE_HOSTNAME          0x80000022
#define OTUS_P2P_FAIL_CREATE_MUTEX              0x80000023
#define OTUS_P2P_SETCALLBACK_NULL               0x80000024
#define OTUS_P2P_FAIL_GET_DNSIP                 0x80000025
#define OTUS_P2P_FAIL_STOP_THREAD               0x80000026
#define OTUS_P2P_SERVICE_PROTOCOL_NOT_SUPPORT   0x80000027
#define OTUS_P2P_INVALID_PORTMAPPING_INDEX      0x80000028
#define OTUS_P2P_SDK_INCOMPATIBLE               0x80000029
#define OTUS_P2P_INVALID_OPTNAME                0x8000002a
#define OTUS_P2P_INVALID_OPT                    0x8000002b
#define OTUS_P2P_EXPIRED                        0x8000002c
#define OTUS_P2P_ENCRYPT_FAILED                 0x8000002d
#define OTUS_P2P_DECRYPT_FAILED                 0x8000002e
#define OTUS_P2P_NEED_AUTH                      0x10000007
#define OTUS_P2P_AUTH_ERROR                     0x10000008
```
