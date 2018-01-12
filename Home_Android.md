# Android SDK 使用說明

## 索引

[1. SDK使用前置作業](#Environment)  
&emsp;&emsp;[1.1 - 設置API_KEY](#Environment-API_KEY)  
&emsp;&emsp;[1.1 - 初始化SDK](#Environment-init)  
[2. 相機控制 - FNRemoteCamera](#FNRemoteCamera)  
&emsp;&emsp;[2.1 - setCustomTimeout](#FNRemoteCamera-setCustomTimeout)  
&emsp;&emsp;[2.2 - setRemoteCameraListener](#FNRemoteCamera-setRemoteCameraListener)  
&emsp;&emsp;[2.3 - isCommandReady](#FNRemoteCamera-isCommandReady)  
&emsp;&emsp;[2.4 - connect](#FNRemoteCamera-connect)  
&emsp;&emsp;[2.5 - disconnect](#FNRemoteCamera-disconnect)  
&emsp;&emsp;[2.6 - sendCommand](#FNRemoteCamera-sendCommand)  
&emsp;&emsp;[2.7 - getLivePath](#FNRemoteCamera-getLivePath)  
&emsp;&emsp;[2.8 - getLivePaths](#FNRemoteCamera-getLivePaths)  
&emsp;&emsp;[2.9 - startRecord](#FNRemoteCamera-startRecord)  
&emsp;&emsp;[2.10 - stopRecord](#FNRemoteCamera-stopRecord)  
&emsp;&emsp;[2.11 - getRecordTime](#FNRemoteCamera-getRecordTime)  
&emsp;&emsp;[2.12 - takePhoto](#FNRemoteCamera-takePhoto)  
&emsp;&emsp;[2.13 - stopTakePhoto](#FNRemoteCamera-stopTakePhoto)  
&emsp;&emsp;[2.14 - getFileList](#FNRemoteCamera-getFileList)  
&emsp;&emsp;[2.15 - sessionHolder](#FNRemoteCamera-sessionHolder)  
&emsp;&emsp;[2.16 - getSettingsList](#FNRemoteCamera-getSettingsList)  
&emsp;&emsp;[2.17 - getSetting](#FNRemoteCamera-getSetting)  
&emsp;&emsp;[2.18 - getSettingOptions](#FNRemoteCamera-getSettingOptions)  
&emsp;&emsp;[2.19 - setSetting](#FNRemoteCamera-setSetting)  
&emsp;&emsp;[2.20 - deleteFile](#FNRemoteCamera-deleteFile)  
&emsp;&emsp;[2.21 - getStreamingPath](#FNRemoteCamera-getStreamingPath)  
&emsp;&emsp;[2.22 - downloadFile](#FNRemoteCamera-downloadFile)  
&emsp;&emsp;[2.23 - stopDownloadFile](#FNRemoteCamera-stopDownloadFile)  
&emsp;&emsp;[2.24 - downloadThumb](#FNRemoteCamera-downloadThumb)  
&emsp;&emsp;[2.25 - stopDownloadThumb](#FNRemoteCamera-stopDownloadThumb)  
&emsp;&emsp;[2.26 - uploadFile](#FNRemoteCamera-uploadFile)  
&emsp;&emsp;[2.27 - stopUploadFile](#FNRemoteCamera-stopUploadFile)  
&emsp;&emsp;[2.28 - actionComplete](#FNRemoteCamera-actionComplete)  
&emsp;&emsp;[2.29 - typeOut](#FNRemoteCamera-typeOut)  
&emsp;&emsp;[2.30 - paramOut](#FNRemoteCamera-paramOut)  
[3. 相機控制監聽 - OnRemoteCameraListener](#OnRemoteCameraListener)  
&emsp;&emsp;[3.1 - onNotification](#OnRemoteCameraListener-onNotification)  
&emsp;&emsp;[3.2 - onFileTransfer](#OnRemoteCameraListener-onFileTransfer)  
&emsp;&emsp;[3.3 - onThumbTransfer](#OnRemoteCameraListener-onThumbTransfer)  
&emsp;&emsp;[3.4 - onCameraUnstableAndReconnectSuccess](#OnRemoteCameraListener-onCameraUnstableAndReconnectSuccess)  
&emsp;&emsp;[3.5 - onDisconnected](#OnRemoteCameraListener-onDisconnected)  
[4. 傳輸狀態 - FNDataTransferStatus](#FNDataTransferStatus)  
[5. 尋找設備 - FNRemoteDiscovery](#FNRemoteDiscovery)  
&emsp;&emsp;[5.1 - getInstance](#FNRemoteDiscovery-getInstance)  
&emsp;&emsp;[5.2 - setConnectionProtocol](#FNRemoteDiscovery-setConnectionProtocol)  
&emsp;&emsp;[5.3 - setScanPeriod](#FNRemoteDiscovery-setScanPeriod)  
&emsp;&emsp;[5.4 - scanAllDevice](#FNRemoteDiscovery-scanAllDevice)  
&emsp;&emsp;[5.5 - registerListener](#FNRemoteDiscovery-registerListener)  
&emsp;&emsp;[5.6 - unregisterListener](#FNRemoteDiscovery-unregisterListener)  
&emsp;&emsp;[5.7 - startOtusP2pServer](#FNRemoteDiscovery-startOtusP2pServer)  
&emsp;&emsp;[5.8 - stopOtusP2pServer](#FNRemoteDiscovery-stopOtusP2pServer)  
&emsp;&emsp;[5.9 - setOtusP2pUids](#FNRemoteDiscovery-setOtusP2pUids)  
[6. 尋找設備監聽 - OnRemoteDiscoveryListener](#OnRemoteDiscoveryListener)  
&emsp;&emsp;[6.1 - onDeviceListUpdated](#OnRemoteDiscoveryListener-onDeviceListUpdated)  
[7. Otus P2P服務器監聽 - OnOtusP2pListener](#OnOtusP2pListener)  
&emsp;&emsp;[7.1 - onOtusP2pError](#OnOtusP2pListener-onOtusP2pError)  
[8. Otus P2P配對物件 - FNOtusP2pInfo](#FNOtusP2pInfo)  
[9. 常用參數 - FNConstants](#FNConstants)  
&emsp;&emsp;[9.1 - ErrorCode](#FNConstants-ErrorCode)  
&emsp;&emsp;[9.2 - Notification ID](#FNConstants-NotificationID)  
&emsp;&emsp;[9.3 - General Key](#FNConstants-GeneralKey)  
&emsp;&emsp;[9.4 - General Value](#FNConstants-GeneralValue)  
&emsp;&emsp;[9.5 - General Parameter](#FNConstants-GeneralParameter)  
&emsp;&emsp;[9.6 - General Type](#FNConstants-GeneralType)  
&emsp;&emsp;[9.7 - Otus P2P ErrorCode](#FNConstants-OtusP2PErrorCode)

<a name="Environment"></a>
## 1. SDK使用前置作業

<a name="Environment-API_KEY"></a>
## 1.1 - 設置API_KEY
請再 AndroidManifest.xml 內新增對應 API_KEY，每個 packageName 會有各自的 API_KEY

| meta-data |        Description         |
| --------- | -------------------------- |
| name      | com.fusionnext.sdk.API_KEY |
| value     | 32位字串                   |

**範例：**

``` xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.fusionnext.fncamera">

    <application
        android:name=".MyApplication"
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name">

        <activity
            android:name=".MainActivity"
            android:label="@string/app_name">

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <meta-data
            android:name="com.fusionnext.sdk.API_KEY"
            android:value="abcdefghijklmnopqrstuvwxyzabcdef" />
    </application>
</manifest>
```

<a name="Environment-init"></a>
## 1.2 - 初始化SDK
請在 AndroidManifest.xml ```android:name=``` 設置指定 Application，並在指定 Application 進行初始化動作，請參考 [設置API_KEY](#Environment-API_KEY) 範例

``` java
public static void init(Application application);
```

|    Param    |                            Description                            |
| ----------- | ----------------------------------------------------------------- |
| application | 被 AndroidManifest.xml ```android:name=``` 設置指定的 Application |

**範例：**

``` java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        FNRemoteCamera.init(this);
    }
}
```

<a name="FNRemoteCamera"></a>
## 2. 相機控制 - FNRemoteCamera
FNRemoteCamera處理相機連線、斷線、設定等等相關操控，一個FNRemoteCamera物件可個別操控一台相機

<a name="FNRemoteCamera-GeneralConstants"></a>
### 通用參數

``` java
public static final int DEFAULT_TIMEOUT = -1;
```

### 使用限制
- 任何return形式的API請勿在主線成操作

**請勿使用**

``` java
// 主線程
HashMap<String, Object> response = mRemoteCamera.fnRemoteCamera.startRecord();
```

**改用**

``` java
new Thread(new Runnable() {
    @Override
    public void run() {
        // 非主線程
        HashMap<String, Object> response = mRemoteCamera.fnRemoteCamera.startRecord();
    }
}).start();
```

<a name="FNRemoteCamera-setCustomTimeout"></a>
## 2.1 - setCustomTimeout
統一設置所有API預設timeout

``` java
// 任意線程使用
public void setCustomTimeout(int customTimeout);
```

|     Param     | Description |   Unit   |
| ------------- | ----------- | -------- |
| customTimeout | 預設timeout | 毫秒(ms) |

<a name="FNRemoteCamera-setRemoteCameraListener"></a>
## 2.2 - setRemoteCameraListener
監聽相機通知、狀態回傳

``` java
// 任意線程使用
public void setRemoteCameraListener(OnRemoteCameraListener listener);
```

|  Param   |                       Description                        |
| -------- | -------------------------------------------------------- |
| listener | 實例化 [OnRemoteCameraListener](#OnRemoteCameraListener) |

<a name="FNRemoteCamera-isCommandReady"></a>
## 2.3 - isCommandReady
檢查命令是否已經回傳，可以立刻發送下一個命令

``` java
// 任意線程使用
public boolean isCommandReady();
```

<a name="FNRemoteCamera-connect"></a>
## 2.4 - connect
與相機連線，並取得相機基本資訊，不使用時需主動斷線，請參考 [disconnect](#FNRemoteCamera-disconnect)

``` java
// 非主線程使用
public HashMap<String, Object> connect(String ip, boolean isLiveMode);
public HashMap<String, Object> connect(String ip, boolean isLiveMode, int timeout);
public HashMap<String, Object> connect(String ip, byte[] secret, boolean isLiveMode);
public HashMap<String, Object> connect(String ip, byte[] secret, boolean isLiveMode, int timeout);
```

|   Param    |                               Description                               |   Unit   |
| ---------- | ----------------------------------------------------------------------- | -------- |
| ip         | 相機ip                                                                  |          |
| secret     | 加密連線資訊，預設為null                                                |          |
| isLiveMode | 是否開啟LiveStreaming功能，預設為true                                   |          |
| timeout    | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                 Key (String)                | Value Type |                      Description                       |    Note    |
| ------------------------------------------- | ---------- | ------------------------------------------------------ | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey)   | int        | [ErrorCode](#FNConstants-ErrorCode)                    |            |
| platform                                    | String     | 相機平台                                               |            |
| chip                                        | String     | Chip                                                   |            |
| api_ver                                     | String     | API版本號                                              |            |
| fw_ver                                      | String     | FW版本號                                               |            |
| model                                       | String     | Model                                                  |            |
| brand                                       | String     | Brand                                                  |            |
| root_path                                   | String     | 檔案根目錄                                             | (Optional) |
| sdk_ver                                     | String     | FNCamera SDK版本號                                     |            |
| ...                                         | Object     | 其他連線資訊                                           | (Optional) |
| [KEY_SETTINGINFOS](#FNConstants-GeneralKey) | ArrayList  | [初始化設定選單](#FNRemoteCamera-connect-SettingInfos) |            |

<a name="FNRemoteCamera-connect-SettingInfos"></a>
**初始化設定選單 (ArrayList<HashMap<String, Object\>\>)**

|                     Key (String)                    | Value Type |                            Description                            |    Note    |
| --------------------------------------------------- | ---------- | ----------------------------------------------------------------- | ---------- |
| [KEY_TYPE](#FNConstants-GeneralKey)                 | String     | 設置名稱                                                          |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)            | String     | 當前設定值                                                        |            |
| [KEY_OPTIONS](#FNConstants-GeneralKey)              | String     | 設置選項 [(備註2.4.1)](#FNRemoteCamera-connect-Note2.4.1)         |            |
| [KEY_PERMISSION](#FNConstants-GeneralKey)           | String     | 設置權限 [(備註2.4.2)](#FNRemoteCamera-connect-Note2.4.2)         | (Optional) |
| [KEY_LIMIT_LENGTH](#FNConstants-GeneralKey)         | String     | 字元長度限制 [(備註2.4.3)](#FNRemoteCamera-connect-Note2.4.3)     | (Optional) |
| [KEY_LIMIT_CHARACTER](#FNConstants-GeneralKey)      | String     | 字元限制 [(備註2.4.4)](#FNRemoteCamera-connect-Note2.4.4)         | (Optional) |
| [KEY_ALLOW_EMPTY_PASSWORD](#FNConstants-GeneralKey) | Boolean    | 允許密碼為空字串 [(備註2.4.5)](#FNRemoteCamera-connect-Note2.4.5) | (Optional) |

<a name="FNRemoteCamera-connect-Note2.4.1"></a>
**備註2.4.1:** &ensp;若是多個選項，會以";"分隔各個選項；若是多個定義，會以"|"分隔各個定義；若是日期，會顯示"yyyy-MM-dd HH:mm:ss"相關日期格式  
<a name="FNRemoteCamera-connect-Note2.4.2"></a>
**備註2.4.2:** &ensp;[VALUE_PERMISSION_SETTABLE](#FNConstants-GeneralValue)、[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_WRITEONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_MULTIPLE_SETTABLE](#FNConstants-GeneralValue)  
<a name="FNRemoteCamera-connect-Note2.4.3"></a>
**備註2.4.3:** &ensp;"8-32"代表此設定只允許輸入最少8最多32個字元，"1-32|8-32"代表此設定有兩個參數，規則相同  
<a name="FNRemoteCamera-connect-Note2.4.4"></a>
**備註2.4.4:** &ensp;"abc123"代表此設定只允許輸入'a'、'b'、'c'、'1'、'2'、'3'等字元，"abc123|def456"代表此設定有兩個參數，規則相同  
<a name="FNRemoteCamera-connect-Note2.4.5"></a>
**備註2.4.5:** &ensp;true代表密碼遵守 [備註2.4.3](#FNRemoteCamera-connect-Note2.4.3) 規則以外，也可以輸入空字串

**範例：**

``` java
// 任意線程
FNRemoteCamera mRemoteCamera = new mRemoteCamera();
// 非主線程
HashMap<String, Object> response = mRemoteCamera.connect("192.168.42.1", true);
response:
{
    "errorCode": 0,
    "platform": "ambarella",
    "chip": "A12",
    "api_ver": "3.0.0",
    "fw_ver": "20180101",
    "model": "ambarella",
    "brand": "ambarella",
    "root_path": "/tmp/DCIM/",
    "sdk_ver": "v1.0.100",
    "settinginfos":
        [
            {
                "type": "video_audio",
                "param": "on",
                "options": "off;on;",
                "permission": "settable"
            },
            {
                "type": "camera_free",
                "param": "1048576",
                "options": "",
                "permission": "readonly"
            },
            {
                "type": "format",
                "param": "",
                "options": "",
                "permission": "setonly"
            },
            {
                "type": "wifi",
                "param": "TestWiFi|00000000",
                "options": "ssid|password",
                "permission": "settable",
                "limit_length": "1-32|8-32",
                "limit_character": "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ|1234567890",
                "allow_empty_password": true
            },
            {
                "type": "wifi_ssid",
                "param": "TestWiFi",
                "options": "",
                "permission": "settable",
                "limit_length": "1-32",
                "limit_character": "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
            },
            {
                "type": "wifi_password",
                "param": "00000000",
                "options": "",
                "permission": "settable",
                "limit_length": "8-32",
                "limit_character": "1234567890",
                "allow_empty_password": true
            },
            {
                "type": "camera_clock",
                "param": "2018-01-01 00:00:00",
                "options": "yyyy-MM-dd HH:mm:ss",
                "permission": "settable"
            }
        ]
}
```

<a name="FNRemoteCamera-disconnect"></a>
## 2.5 - disconnect
與相機斷線

``` java
// 非主線程使用
public HashMap<String, Object> disconnect();
public HashMap<String, Object> disconnect(int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.disconnect();
response:
{
    "errorCode": 0
}
```

<a name="FNRemoteCamera-sendCommand"></a>
## 2.6 - sendCommand
發送客製化命令，若命令發送成功，SDK會將原始內容回傳

``` java
// 非主線程使用
public HashMap<String, Object> sendCommand(String command);
public HashMap<String, Object> sendCommand(String command, int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| command | 客製化命令                                                              |          |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | 命令回傳原始內容                    | (Optional) |
| ...                                       | Object     |                                     | (Optional) |

**範例：**

``` java
// 非主線程 (Amba)
HashMap<String, Object> response = mRemoteCamera.sendCommand("{\"msg_id\": 1, \"type\": \"app_status\"}");
response:
{
    "errorCode": 0,
    "rval": 0,
    "msg_id": 1,
    "type": "app_status",
    "param": "record"
}
```

``` java
// 非主線程 (Novatek)
HashMap<String, Object> response = mRemoteCamera.sendCommand("http://192.168.1.254/?custom=1&cmd=3012");
response:
{
    "errorCode": 0,
    "param": "<?xml version="1.0" encoding="UTF-8" ?>\n<Function>\n<Cmd>3012</Cmd>\n<Status>0</Status>\n<String>ECOSDEMO00010027</String>\n</Function>"
}
```

<a name="FNRemoteCamera-getLivePath"></a>
## 2.7 - getLivePath
取得LiveStreaming預設串流路徑

### 特別注意
- 串流路徑可能因為 TYPE_MODE 、 TPYE_VIDEO_RESOLUTION 等部分設定參數改變產生不同串流路徑，建議每次播放前都重新取得最新串流路徑

``` java
// 非主線程使用
public HashMap<String, Object> getLivePath();
public HashMap<String, Object> getLivePath(int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | 串流路徑                            |

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.getLivePath();
response:
{
    "errorCode": 0,
    "param": "rtsp://192.168.42.1/live"
}
```

<a name="FNRemoteCamera-getLivePaths"></a>
## 2.8 - getLivePaths
取得LiveStreaming所有串流路徑，可能有多串流

### 特別注意
- 串流路徑可能因為 TYPE_MODE 、 TPYE_VIDEO_RESOLUTION 等部分設定參數改變產生不同串流路徑，建議每次播放前都重新取得最新串流路徑

``` java
// 非主線程使用
public HashMap<String, Object> getLivePaths();
public HashMap<String, Object> getLivePaths(int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |                      Description                       |
| ----------------------------------------- | ---------- | ------------------------------------------------------ |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode)                    |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | ArrayList  | [串流資訊清單](#FNRemoteCamera-getLivePaths-LivePaths) |

<a name="FNRemoteCamera-getLivePaths-LivePaths"></a>
**串流資訊清單 (ArrayList<HashMap<String, String\>\>)**

|                Key (String)                | Value Type | Description |
| ------------------------------------------ | ---------- | ----------- |
| [KEY_PARAMETER](#FNConstants-GeneralKey)   | String     | 串流路徑    |
| [KEY_DESCRIPTION](#FNConstants-GeneralKey) | String     | 串流描述    |

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.getLivePaths();
response:
{
    "errorCode": 0,
    "param": 
        [
            {
                "param": "rtsp://192.168.42.1/live",
                "description": "main"
            },
            {
                "param": "rtsp://192.168.42.1/live2",
                "description": "back"
            }
        ]
}
```

<a name="FNRemoteCamera-startRecord"></a>
## 2.9 - startRecord
開始錄影

``` java
// 非主線程使用
public HashMap<String, Object> startRecord();
public HashMap<String, Object> startRecord(int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.startRecord();
response:
{
    "errorCode": 0
}
```

<a name="FNRemoteCamera-stopRecord"></a>
## 2.10 - stopRecord
停止錄影，由相機決定是否回傳影片路徑

``` java
// 非主線程使用
public HashMap<String, Object> stopRecord();
public HashMap<String, Object> stopRecord(int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | 影片路徑                            | (Optional) |

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.stopRecord();
response:
{
    "errorCode": 0,
    "param": "/tmp/DCIM/MOV0001.mp4"
}
```

<a name="FNRemoteCamera-getRecordTime"></a>
## 2.11 - getRecordTime
取得當前錄影秒數

``` java
// 非主線程使用
public HashMap<String, Object> getRecordTime();
public HashMap<String, Object> getRecordTime(int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |  Unit |
| ----------------------------------------- | ---------- | ----------------------------------- | ----- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |       |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | 當前錄影秒數                        | 秒(s) |

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.getRecordTime();
response:
{
    "errorCode": 0,
    "param": "120"
}
```

<a name="FNRemoteCamera-takePhoto"></a>
## 2.12 - takePhoto
拍照，由相機決定是否回傳相片路徑，若是連拍可以使用 [stopTakePhoto](#FNRemoteCamera-stopTakePhoto) 停止拍照

``` java
// 非主線程使用
public HashMap<String, Object> takePhoto();
public HashMap<String, Object> takePhoto(int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | 相片路徑                            | (Optional) |

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.takePhoto();
response:
{
    "errorCode": 0,
    "param": "/tmp/DCIM/PIC0002.jpg"
}
```

<a name="FNRemoteCamera-stopTakePhoto"></a>
## 2.13 - stopTakePhoto
停止拍照，由相機決定是否回傳相片路徑

``` java
// 非主線程使用
public HashMap<String, Object> takePhoto();
public HashMap<String, Object> takePhoto(int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | 相片路徑                            | (Optional) |

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.stopTakePhoto();
response:
{
    "errorCode": 0,
    "param": "/tmp/DCIM/PIC0003.jpg"
}
```

<a name="FNRemoteCamera-getFileList"></a>
## 2.14 - getFileList
取得相機檔案列表，若相機支援 [TYPE_MODE](#FNConstants-GeneralType) 設定，可能需要切換至 "playback"，請參考 [setSetting(FNConstants.TYPE_MODE, "playback")](#FNRemoteCamera-setSetting)

``` java
// 非主線程使用
public HashMap<String, Object> getFileList(String srcPath);
public HashMap<String, Object> getFileList(String srcPath, int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| srcPath | 相機資料夾路徑，根目錄可由 [connect](#FNRemoteCamera-connect) 取得      |          |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |                   Description                    |
| ----------------------------------------- | ---------- | ------------------------------------------------ |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode)              |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | ArrayList  | [檔案清單](#FNRemoteCamera-getFileList-FileList) |

<a name="FNRemoteCamera-getFileList-FileList"></a>
**檔案清單 (ArrayList<HashMap<String, String\>\>)**

|                    Key (String)                    | Value Type |                           Description                           |         Unit        |    Note    |
| -------------------------------------------------- | ---------- | --------------------------------------------------------------- | ------------------- | ---------- |
| [VALUE_FILE_NAME](#FNConstants-GeneralValue)       | String     | 檔案名稱                                                        |                     |            |
| [VALUE_FILE_PATH](#FNConstants-GeneralValue)       | String     | 檔案路徑                                                        |                     |            |
| [VALUE_FILE_DATE](#FNConstants-GeneralValue)       | String     | 檔案日期                                                        | yyyy-MM-dd HH:mm:ss |            |
| [VALUE_FILE_SIZE](#FNConstants-GeneralValue)       | String     | 檔案大小                                                        | bytes               |            |
| [VALUE_FILE_RESOLUTION](#FNConstants-GeneralValue) | String     | 檔案解析度                                                      |                     | (Optional) |
| [VALUE_FILE_DURATION](#FNConstants-GeneralValue)   | String     | 影片長度                                                        | 秒(s)               | (Optional) |
| [VALUE_FILE_FPS](#FNConstants-GeneralValue)        | String     | 影片FPS                                                         |                     | (Optional) |
| [VALUE_FILE_PERMISSION](#FNConstants-GeneralValue) | String     | 檔案權限 [(備註2.14.1)](#FNRemoteCamera-getFileList-Note2.14.1) |                     | (Optional) |
| ...                                                | String     | 其他檔案資訊                                                    |                     | (Optional) |

<a name="FNRemoteCamera-getFileList-Note2.14.1"></a>
**備註2.14.1:** &ensp;[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.getFileList("/tmp/DCIM/");
response:
{
    "errorCode": 0,
    "param": 
        [
            {
                "name": "MOV0001.mp4",
                "path": "/tmp/DCIM/MOV0001.mp4",
                "date": "2018-01-01 00:00:00",
                "size": "4096",
                "resolution": "1920x1080",
                "duration": "60",
                "fps": "30"
            },
            {
                "name": "PIC0002.jpg",
                "path": "/tmp/DCIM/PIC0002.jpg",
                "date": "2018-01-02 00:00:00",
                "size": "512"
                "resolution": "4032x3024"
            },
            {
                "name": "EVE0003.mp4",
                "path": "/tmp/DCIM/EVE0003.mp4",
                "date": "2018-01-03 00:00:00",
                "size": "2048",
                "resolution": "1920x1080",
                "duration": "30",
                "fps": "30",
                "permission": "readonly"
            }
        ]
}
```

<a name="FNRemoteCamera-sessionHolder"></a>
## 2.15 - sessionHolder
保持相機連線，可搭配通知 [NOTIFICATION_QUERY_SESSION_HOLDER](#FNConstants-NotificationID) 一起使用，請參考 [onNotification](#OnRemoteCameraListener-onNotification)

``` java
// 非主線程使用
public HashMap<String, Object> sessionHolder();
public HashMap<String, Object> sessionHolder(int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.sessionHolder();
response:
{
    "errorCode": 0
}
```

<a name="FNRemoteCamera-getSettingsList"></a>
## 2.16 - getSettingsList
取得相機設定支援列表，也能從 [connect](#FNRemoteCamera-connect) 連線成功後 [初始化設定選單](#FNRemoteCamera-connect-SettingInfos) 取得

``` java
// 非主線程使用
public HashMap<String, Object> getSettingsList();
public HashMap<String, Object> getSettingsList(int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |
| ...                                       | String     | 此設定當前參數                      |

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.getSettingsList();
response:
{
    "errorCode": 0,
    "video_audio": "on",
    "camera_free": "1048576",
    "format": "on",
    "wifi": "TestWiFi|00000000",
    "wifi_ssid": "TestWiFi",
    "wifi_password": "00000000"
    "mode": "video"
}
```

<a name="FNRemoteCamera-getSetting"></a>
## 2.17 - getSetting
取得相機設定當前設定參數，相機設定可從 [getSettingsList](#FNRemoteCamera-getSettingsList) 取得，也能從 [connect](#FNRemoteCamera-connect) 連線成功後 [初始化設定選單](#FNRemoteCamera-connect-SettingInfos) 取得

``` java
// 非主線程使用
public HashMap<String, Object> getSetting(String type);
public HashMap<String, Object> getSetting(String type, int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| type    | 相機設定                                                                |          |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |
| [KEY_TYPE](#FNConstants-GeneralKey)       | String     | 相機設定                            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | 此設定當前參數                      |

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.getSetting(FNConstants.TYPE_VIDEO_AUDIO);
response:
{
    "errorCode": 0,
    "type": "video_audio",
    "param": "on"
}
```

<a name="FNRemoteCamera-getSettingOptions"></a>
## 2.18 - getSettingOptions
取得相機設定當前設定參數選項，相機設定可從 [getSettingsList](#FNRemoteCamera-getSettingsList) 取得，也能從 [connect](#FNRemoteCamera-connect) 連線成功後 [初始化設定選單](#FNRemoteCamera-connect-SettingInfos) 取得

``` java
// 非主線程使用
public HashMap<String, Object> getSettingOptions(String type);
public HashMap<String, Object> getSettingOptions(String type, int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| type    | 相機設定                                                                |          |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                     Key (String)                    | Value Type |                             Description                             |    Note    |
| --------------------------------------------------- | ---------- | ------------------------------------------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey)           | int        | [ErrorCode](#FNConstants-ErrorCode)                                 |            |
| [KEY_TYPE](#FNConstants-GeneralKey)                 | String     | 相機設定                                                            |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)            | String     | 此設定當前參數 [(備註2.18.1)](#FNRemoteCamera-connect-Note2.18.1)   |            |
| [KEY_PERMISSION](#FNConstants-GeneralKey)           | String     | 設置權限 [(備註2.18.2)](#FNRemoteCamera-connect-Note2.18.2)         | (Optional) |
| [KEY_LIMIT_LENGTH](#FNConstants-GeneralKey)         | String     | 字元長度限制 [(備註2.18.3)](#FNRemoteCamera-connect-Note2.18.3)     | (Optional) |
| [KEY_LIMIT_CHARACTER](#FNConstants-GeneralKey)      | String     | 字元限制 [(備註2.18.4)](#FNRemoteCamera-connect-Note2.18.4)         | (Optional) |
| [KEY_ALLOW_EMPTY_PASSWORD](#FNConstants-GeneralKey) | Boolean    | 允許密碼為空字串 [(備註2.18.5)](#FNRemoteCamera-connect-Note2.18.5) | (Optional) |

<a name="FNRemoteCamera-connect-Note2.18.1"></a>
**備註2.18.1:** &ensp;若是多個選項，會以";"分隔各個選項；若是多個定義，會以"|"分隔各個定義；若是日期，會顯示"yyyy-MM-dd HH:mm:ss"相關日期格式   
<a name="FNRemoteCamera-connect-Note2.18.2"></a>
**備註2.18.2:** &ensp;[VALUE_PERMISSION_SETTABLE](#FNConstants-GeneralValue)、[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_WRITEONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_MULTIPLE_SETTABLE](#FNConstants-GeneralValue)  
<a name="FNRemoteCamera-connect-Note2.18.3"></a>
**備註2.18.3:** &ensp;"8-32"代表此設定只允許輸入最少8最多32個字元，"1-32|8-32"代表此設定有兩個參數，規則相同  
<a name="FNRemoteCamera-connect-Note2.18.4"></a>
**備註2.18.4:** &ensp;"abc123"代表此設定只允許輸入'a'、'b'、'c'、'1'、'2'、'3'等字元，"abc123|def456"代表此設定有兩個參數，規則相同  
<a name="FNRemoteCamera-connect-Note2.18.5"></a>
**備註2.18.5:** &ensp;true代表密碼遵守 [備註2.18.3](#FNRemoteCamera-connect-Note2.18.3) 規則以外，也可以輸入空字串

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.getSettingOptions(FNConstants.TYPE_WIFI);
response:
{
    "errorCode": 0
    "type": "wifi",
    "param": "ssid|password",
    "permission": "settable",
    "limit_length": "1-32|8-32",
    "limit_character": "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ|1234567890",
    "allow_empty_password": true
}
```

<a name="FNRemoteCamera-setSetting"></a>
## 2.19 - setSetting
設置相機設定，相機設定可從 [getSettingsList](#FNRemoteCamera-getSettingsList) 取得，設定參數可以從 [getSettingOptions](#FNRemoteCamera-getSettingOptions) 取得，也能從 [connect](#FNRemoteCamera-connect) 連線成功後 [初始化設定選單](#FNRemoteCamera-connect-SettingInfos) 取得

### 特別注意
- 部分設定無法在錄影中設置，請等待停止錄影後設定，否則會有 [ERROR_RECORDING_OPERATION](#FNConstants-ErrorCode) 錯誤
- 部分設定需要停止串流才能正常運作，請務必監聽 [NOTIFICATION_VF_STOP](#FNConstants-NotificationID)、[NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE](#FNConstants-NotificationID) 並做相關處理

``` java
// 非主線程使用
public HashMap<String, Object> setSetting(String type, String param);
public HashMap<String, Object> setSetting(String type, String param, int timeout);
public HashMap<String, Object> setSetting(String type, String param, boolean resetLive);
public HashMap<String, Object> setSetting(String type, String param, boolean resetLive, int timeout);
```

|   Param   |                               Description                               |   Unit   |
| --------- | ----------------------------------------------------------------------- | -------- |
| type      | 相機設定                                                                |          |
| param     | 設定參數                                                                |          |
| resetLive | 是否重啟LiveStreaming，預設為true                                       |          |
| timeout   | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

| Key (String)                              | Value Type | Description                                    | Note       |
| ----------------------------------------- | ---------- | ---------------------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode)            |            |
| [KEY_TYPE](#FNConstants-GeneralKey)       | String     | 相機設定                                        |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | [特殊設定狀態](#FNRemoteCamera-setSetting-param) | (Optional) |

<a name="FNRemoteCamera-setSetting-param"></a>
**特殊設定狀態 (String)**

|                             KEY_PARAMETER                              |       Description        |
| ---------------------------------------------------------------------- | ------------------------ |
| [PARAM_COMPLETE](#FNConstants-GeneralParameter)                        | 立刻生效                 |
| [PARAM_RESET_IMMEDIATE](#FNConstants-GeneralParameter)                 | 立刻生效並且相機立即斷線 |
| [PARAM_RESET_AFTER_DISCONNECT](#FNConstants-GeneralParameter)          | 相機斷線後生效           |
| [PARAM_RESET_AFTER_CAMERA_WIFI_RESTART](#FNConstants-GeneralParameter) | WiFi重啟後生效           |
| [PARAM_RESET_AFTER_CAMERA_RESTART](#FNConstants-GeneralParameter)      | 相機重啟後生效           |

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.setSetting(FNConstants.TYPE_WIFI, "TestWifi01|1234567890");
response:
{
    "errorCode": 0,
    "type": "wifi",
    "param": "reset_after_camera_wifi_restart"
}
```

<a name="FNRemoteCamera-deleteFile"></a>
## 2.20 - deleteFile
刪除指定檔案，檔案可從 [getFileList](#FNRemoteCamera-getFileList) 取得

``` java
// 非主線程使用
public HashMap<String, Object> deleteFile(String srcPath);
public HashMap<String, Object> deleteFile(String srcPath, int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| srcPath | 指定檔案路徑                                                            | 毫秒(ms) |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |

**範例：**

``` java
// 非主線程
HashMap<String, Object> response = mRemoteCamera.deleteFile("/tmp/DCIM/MOV0001.mp4");
response:
{
    "errorCode": 0
}
```

<a name="FNRemoteCamera-getStreamingPath"></a>
## 2.21 - getStreamingPath
取得指定檔案串流路徑

### 特別注意
- 指定串流格式必須為相幾支援格式，否則無效果

``` java
// 非主線程使用
public HashMap<String, Object> getStreamingPath(String srcPath, String protocol);
public HashMap<String, Object> getStreamingPath(String srcPath, String protocol, int timeout);
```

|  Param   |                               Description                               |   Unit   |
| -------- | ----------------------------------------------------------------------- | -------- |
| srcPath  | 指定檔案路徑                                                            |          |
| protocol | 指定串流格式，null為不指定                                              |          |
| timeout  | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**命令回傳 (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | 檔案串流路徑                        |

**範例：**

``` java
// 非主線程，若相機只支援rtsp，無論protocol帶"http"、null都只會得到rtsp串流路徑
HashMap<String, Object> response = mRemoteCamera.getStreamingPath("/tmp/DCIM/MOV0001.mp4", "rtsp");
response:
{
    "errorCode": 0,
    "param": "rtsp://192.168.42.1/tmp/DCIM/MOV0001.mp4"
}
```

<a name="FNRemoteCamera-downloadFile"></a>
## 2.22 - downloadFile
下載指定檔案，檔案可從 [getFileList](#FNRemoteCamera-getFileList) 取得，下載狀態由 [onFileTransfer](#OnRemoteCameraListener-onFileTransfer) 通知

### 特別注意
- 最多只會有一個檔案傳輸，必須等上一個傳輸完或是終止才會繼續下一個任務
- 若傳輸清單有多個任務，由優先級數字最小最先下載，再由清單上方往下依序下載
- 部分相機縮圖與檔案共用同一個傳輸清單，無法同時下載檔案及縮圖，只能依序下載

``` java
// 任意線程使用
public void downloadFile(Object userInfo, File destFile, String srcPath, boolean top, int priority, boolean append);
public void downloadFile(Object userInfo, File destFile, String srcPath, boolean top, int priority, boolean append, int timeout);
```

|  Param   |                                  Description                                  |   Unit   |
| -------- | ----------------------------------------------------------------------------- | -------- |
| userInfo | 任意夾帶資訊，[onFileTransfer](#OnRemoteCameraListener-onFileTransfer) 會回傳 |          |
| destFile | 本地目標檔案                                                                  |          |
| srcPath  | 遠端來源路徑                                                                  |          |
| top      | 是否由下載清單上方插入                                                        |          |
| priority | 優先級，數字越小越先                                                          |          |
| append   | 是否續傳，相機決定是否支援                                                    |          |
| timeout  | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants)       | 毫秒(ms) |

**範例：**

``` java
// 任意線程
downloadFile(null, new File("/phone/Download/MOV0001.mp4"), "/tmp/DCIM/MOV0001.mp4", false, 1, true);
downloadFile(null, new File("/phone/Download/MOV0002.mp4"), "/tmp/DCIM/MOV0002.mp4", false, 0, true);
downloadFile(null, new File("/phone/Download/MOV0003.mp4"), "/tmp/DCIM/MOV0003.mp4", false, 0, true);
downloadFile(null, new File("/phone/Download/MOV0004.mp4"), "/tmp/DCIM/MOV0004.mp4", false, -1, true);
downloadFile(null, new File("/phone/Download/MOV0005.mp4"), "/tmp/DCIM/MOV0005.mp4", true, -1, true);

// MOV0001.mp4加入瞬間只有1個任務，第一個下載
// MOV0005.mp4優先級數字最小，並且由清單上方加入，第二個下載
// MOV0004.mp4優先級數字最小，第三個下載
// MOV0002.mp4第四個下載
// MOV0003.mp4較晚加入，第五個下載
```

<a name="FNRemoteCamera-stopDownloadFile"></a>
## 2.23 - stopDownloadFile
停止下載指定檔案或所有檔案，檔案可從 [getFileList](#FNRemoteCamera-getFileList) 取得，下載狀態由 [onFileTransfer](#OnRemoteCameraListener-onFileTransfer) 通知，並詳看 [(備註4.1)](#FNDataTransferStatus-Note4.1)

### 特別注意
- 停止一個任務，下個任務會立即開始，若要全停，請勿一個一個停止
- 停止所有下載不會影響縮圖下載或檔案上傳

``` java
// 任意線程使用
public void stopDownloadFile(String srcPath, boolean deleteCache);
public void stopDownloadFile(String srcPath, boolean deleteCache, int timeout);
```

|    Param    |                               Description                               |   Unit   |
| ----------- | ----------------------------------------------------------------------- | -------- |
| srcPath     | 遠端來源路徑                                                            |          |
| deleteCache | 是否清除尚未完成下載殘暫存                                              |          |
| timeout     | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**範例 (停止指定檔案)：**

``` java
// 任意線程
stopDownloadFile("/tmp/DCIM/MOV0001.mp4", false);
```

**範例 (停止所有檔案)：**

``` java
// 任意線程
stopDownloadFile(null);
```

<a name="FNRemoteCamera-downloadThumb"></a>
## 2.24 - downloadThumb
下載指定檔案縮圖，檔案可從 [getFileList](#FNRemoteCamera-getFileList) 取得，下載狀態由 [onThumbTransfer](#OnRemoteCameraListener-onThumbTransfer) 通知

### 特別注意
- 最多只會有一個檔案傳輸，必須等上一個傳輸完或是終止才會繼續下一個任務
- 若傳輸清單有多個任務，由優先級數字最小最先下載，再由清單上方往下依序下載
- 部分相機縮圖與檔案共用同一個傳輸清單，無法同時下載檔案及縮圖，只能依序下載

``` java
// 任意線程使用
public void downloadThumb(Object userInfo, File destFile, String srcPath, boolean top, int priority);
public void downloadThumb(Object userInfo, File destFile, String srcPath, boolean top, int priority, int timeout);
```

|  Param   |                                   Description                                   |   Unit   |
| -------- | ------------------------------------------------------------------------------- | -------- |
| userInfo | 任意夾帶資訊，[onThumbTransfer](#OnRemoteCameraListener-onThumbTransfer) 會回傳 |          |
| destFile | 本地目標縮圖檔案                                                                |          |
| srcPath  | 遠端來源路徑                                                                    |          |
| top      | 是否由下載清單上方插入                                                          |          |
| priority | 優先級，數字越小越先                                                            |          |
| timeout  | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants)         | 毫秒(ms) |

**範例：**

``` java
// 任意線程
downloadThumb(null, new File("/phone/Cache/MOV0001.thumb"), "/tmp/DCIM/MOV0001.mp4", false, 1);
downloadThumb(null, new File("/phone/Cache/MOV0002.thumb"), "/tmp/DCIM/MOV0002.mp4", false, 0);
downloadThumb(null, new File("/phone/Cache/MOV0003.thumb"), "/tmp/DCIM/MOV0003.mp4", false, 0);
downloadThumb(null, new File("/phone/Cache/MOV0004.thumb"), "/tmp/DCIM/MOV0004.mp4", false, -1);
downloadThumb(null, new File("/phone/Cache/MOV0005.thumb"), "/tmp/DCIM/MOV0005.mp4", true, -1);

// MOV0001.mp4加入瞬間只有1個任務，第一個下載
// MOV0005.mp4優先級數字最小，並且由清單上方加入，第二個下載
// MOV0004.mp4優先級數字最小，第三個下載
// MOV0002.mp4第四個下載
// MOV0003.mp4較晚加入，第五個下載
```

<a name="FNRemoteCamera-stopDownloadThumb"></a>
## 2.25 - stopDownloadThumb
停止下載指定檔案縮圖或所有檔案縮圖，檔案可從 [getFileList](#FNRemoteCamera-getFileList) 取得，下載狀態由 [onThumbTransfer](#OnRemoteCameraListener-onThumbTransfer) 通知，並詳看 [(備註4.1)](#FNDataTransferStatus-Note4.1)

### 特別注意
- 停止一個任務，下個任務會立即開始，若要全停，請勿一個一個停止
- 停止所有縮圖下載不會影響檔案下載或檔案上傳

``` java
// 任意線程使用
public void stopDownloadThumb(String srcPath);
public void stopDownloadThumb(String srcPath, int timeout);
```

|  Param  |                               Description                               |   Unit   |
| ------- | ----------------------------------------------------------------------- | -------- |
| srcPath | 遠端來源路徑                                                            |          |
| timeout | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**範例 (停止指定檔案)：**

``` java
// 任意線程
stopDownloadThumb("/tmp/DCIM/MOV0001.mp4");
```

**範例 (停止所有檔案)：**

``` java
// 任意線程
stopDownloadThumb(null);
```

<a name="FNRemoteCamera-uploadFile"></a>
## 2.26 - uploadFile
上傳指定檔案，上傳狀態由 [onFileTransfer](#OnRemoteCameraListener-onFileTransfer) 通知

### 特別注意
- 最多只會有一個檔案傳輸，必須等上一個傳輸完或是終止才會繼續下一個任務
- 若傳輸清單有多個任務，由優先級數字最小最先下載，再由清單上方往下依序下載
- 部分相機檔案上傳、下載共用同一個傳輸清單，無法同時下載以及上傳檔案，只能依序傳輸

``` java
// 任意線程使用
public void uploadFile(Object userInfo, File srcFile, String destPath, boolean top, int priority);
public void uploadFile(Object userInfo, File srcFile, String destPath, boolean top, int priority, int timeout);
```

|  Param   |                                  Description                                  |   Unit   |
| -------- | ----------------------------------------------------------------------------- | -------- |
| userInfo | 任意夾帶資訊，[onFileTransfer](#OnRemoteCameraListener-onFileTransfer) 會回傳 |          |
| srcFile  | 本地來源檔案                                                                  |          |
| destPath | 遠端目標路徑                                                                  |          |
| top      | 是否由下載清單上方插入                                                        |          |
| priority | 優先級，數字越小越先                                                          |          |
| timeout  | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants)       | 毫秒(ms) |

**範例：**

``` java
// 任意線程
uploadFile(null, new File("/phone/Download/MOV0001.mp4"), "/tmp/DCIM/MOV0001.mp4", false, 1);
uploadFile(null, new File("/phone/Download/MOV0002.mp4"), "/tmp/DCIM/MOV0002.mp4", false, 0);
uploadFile(null, new File("/phone/Download/MOV0003.mp4"), "/tmp/DCIM/MOV0003.mp4", false, 0);
uploadFile(null, new File("/phone/Download/MOV0004.mp4"), "/tmp/DCIM/MOV0004.mp4", false, -1);
uploadFile(null, new File("/phone/Download/MOV0005.mp4"), "/tmp/DCIM/MOV0005.mp4", true, -1);

// MOV0001.mp4加入瞬間只有1個任務，第一個上傳
// MOV0005.mp4優先級數字最小，並且由清單上方加入，第二個上傳
// MOV0004.mp4優先級數字最小，第三個上傳
// MOV0002.mp4第四個上傳
// MOV0003.mp4較晚加入，第五個上傳
```

<a name="FNRemoteCamera-stopUploadFile"></a>
## 2.27 - stopUploadFile
停止上傳指定檔案或所有檔案，上傳狀態由 [onFileTransfer](#OnRemoteCameraListener-onFileTransfer) 通知，並詳看 [(備註4.1)](#FNDataTransferStatus-Note4.1)

### 特別注意
- 停止一個任務，下個任務會立即開始，若要全停，請勿一個一個停止
- 停止所有檔案上傳不會影響檔案下載或縮圖下載

``` java
// 任意線程使用
public void stopUploadFile(String destPath);
public void stopUploadFile(String destPath, int timeout);
```

|  Param   |                               Description                               |   Unit   |
| -------- | ----------------------------------------------------------------------- | -------- |
| destPath | 本地來源路徑                                                            |          |
| timeout  | 指定timeout，預設為 [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | 毫秒(ms) |

**範例 (停止指定檔案)：**

``` java
// 任意線程
stopUploadFile("/phone/Download/MOV0001.mp4");
```

**範例 (停止所有檔案)：**

``` java
// 任意線程
stopUploadFile(null);
```

<a name="FNRemoteCamera-actionComplete"></a>
## 2.28 - actionComplete
完成類似 [NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE](#FNConstants-NotificationID) 指定通知動作，請參考 [onNotification](#OnRemoteCameraListener-onNotification)

``` java
// 任意線程使用
public void actionComplete(int notification);
```

|    Param     | Description |
| ------------ | ----------- |
| notification | 通知ID      |

**範例：**

``` java
@Override
public void onNotification(int id, HashMap<String, Object> otherInfo) {
    if (id == FNConstants.NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE) {
        // 等待播放器完全停止
        actionComplete(id);
    }
}
```

<a name="FNRemoteCamera-typeOut"></a>
## 2.29 - typeOut
取得經由SDK轉換後設定字串，若不需轉換，會直接回傳

``` java
// 任意線程使用
public String typeOut(String type);
```

| Param | Description |
| ----- | ----------- |
| type  | 相機設定    |

**命令回傳 (String)**

| typeOut (String) |  Description   |
| ---------------- | -------------- |
| ...              | 轉換後設定字串 |

**範例：**

``` java
// 任意線程
String typeOut = typeOut("app_status");
typeOut: "status"
```

<a name="FNRemoteCamera-paramOut"></a>
## 2.30 - paramOut
取得經由SDK轉換後設定參數字串，若不需轉換，會直接回傳

### 特別注意
- type必須為經由SDK轉換後字串，請參考 [typeOut](#FNRemoteCamera-typeOut)

``` java
// 任意線程使用
public String paramOut(String type, String param);
```

| Param | Description  |
| ----- | ------------ |
| type  | 相機設定     |
| param | 相機設定參數 |

**命令回傳 (String)**

| paramOut (String) |    Description     |
| ----------------- | ------------------ |
| ...               | 轉換後設定參數字串 |

**範例：**

``` java
// 任意線程
String typeOut = typeOut("video_cyclic");
typeOut: "video_cyclic"
String paramOut = paramOut(typeOut, "3minutes");
paramOut: "3 min"
```

<a name="OnRemoteCameraListener"></a>
## 3. 相機控制監聽 - OnRemoteCameraListener

<a name="OnRemoteCameraListener-onNotification"></a>
## 3.1 - onNotification
監聽相機各種通知，包含未定義通知

``` java
void onNotification(int id, HashMap<String, Object> otherInfo);
```

|   Param   |                  Description                  |    Note    |
| --------- | --------------------------------------------- | ---------- |
| id        | [NotificationID](#FNConstants-NotificationID) |            |
| otherInfo | 其他自定義參數                                | (Optional) |

**範例：**

``` java
// Ambarella
@Override
public void onNotification(int id, HashMap<String, Object> otherInfo) {
    switch (id) {
        case FNConstants.NOTIFICATION_UNDEFINED: {
            otherInfo:
            {
                "msg_id": 7,
                "type": "custom_notify",
                "param": "/tmp/DCIM/MOV0001.mp4"
            }
        }
        case FNConstants.NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE: {
            // 等待播放器完全停止
            actionComplete(id);
        }
        case FNConstants.NOTIFICATION_STARTING_VIDEO_RECORD: {
            // 開始錄影通知
        }
    }
}
```

``` java
// Novatek
@Override
public void onNotification(int id, HashMap<String, Object> otherInfo) {
    switch (id) {
        case FNConstants.NOTIFICATION_UNDEFINED: {
            otherInfo:
            {
                "param": "<?xml version="1.0" encoding="UTF-8" ?>\n<Function>\n<Cmd>3012</Cmd>\n<Status>0</Status>\n<String>ECOSDEMO00010027</String>\n</Function>"
            }
        }
        case FNConstants.NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE: {
            // 等待播放器完全停止
            actionComplete(id);
        }
        case FNConstants.NOTIFICATION_STARTING_VIDEO_RECORD: {
            // 開始錄影通知
        }
    }
}
```

<a name="OnRemoteCameraListener-onFileTransfer"></a>
## 3.2 - onFileTransfer
檔案下載、上傳狀態通知

``` java
void onFileTransfer(Object userInfo, File destFile, String srcPath, long sizeNow, long sizeAll, HashMap<String, String> fileInfo, FNDataTransferStatus status);
```

|  Param   |                                               Description                                               |    Note    |
| -------- | ------------------------------------------------------------------------------------------------------- | ---------- |
| userInfo | [downloadFile](#FNRemoteCamera-downloadFile)、[uploadFile](#FNRemoteCamera-uploadFile) 所帶入的userInfo |            |
| destFile | 本地目標檔案                                                                                            |            |
| srcPath  | 遠端來源路徑                                                                                            |            |
| sizeNow  | 已傳輸大小                                                                                              |            |
| sizeAll  | 總傳輸大小，-1代表未知大小                                                                              |            |
| fileInfo | [其他檔案參數](#OnRemoteCameraListener-onFileTransfer-FileInfo)                                         | (Optional) |
| status   | [FNDataTransferStatus](#FNDataTransferStatus)                                                           |            |

<a name="OnRemoteCameraListener-onFileTransfer-FileInfo"></a>
**其他檔案參數 (<HashMap<String, String\>)**

|                    Key (String)                    | Value Type |                               Description                                |  Unit |    Note    |
| -------------------------------------------------- | ---------- | ------------------------------------------------------------------------ | ----- | ---------- |
| [VALUE_FILE_RESOLUTION](#FNConstants-GeneralValue) | String     | 檔案解析度                                                               |       | (Optional) |
| [VALUE_FILE_DURATION](#FNConstants-GeneralValue)   | String     | 影片長度                                                                 | 秒(s) | (Optional) |
| [VALUE_FILE_FPS](#FNConstants-GeneralValue)        | String     | 影片FPS                                                                  |       | (Optional) |
| [VALUE_FILE_PERMISSION](#FNConstants-GeneralValue) | String     | 檔案權限 [(備註3.2.1)](#OnRemoteCameraListener-onFileTransfer-Note3.2.1) |       | (Optional) |
| ...                                                | String     | 其他檔案資訊                                                             |       | (Optional) |

<a name="OnRemoteCameraListener-onFileTransfer-Note3.2.1"></a>
**備註3.2.1:** &ensp;[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)

**範例：**

``` java
@Override
public void onFileTransfer(Object userInfo, File destFile, String srcPath, long sizeNow, long sizeAll, HashMap<String, String> fileInfo, FNDataTransferStatus status) {
    switch (status) {
        case DOWNLOADED: {
            fileInfo:
            {
                "resolution": "1920x1080",
                "duration": "30",
                "fps": "30",
                "permission": "readonly"
            }
        }
        case DOWNLOADING: {
            // 檔案下載中
            int progress = (int) (sizeNow * 100 / sizeAll);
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

<a name="OnRemoteCameraListener-onThumbTransfer"></a>
## 3.3 - onThumbTransfer
縮圖下載通知

``` java
void onThumbTransfer(Object userInfo, File destFile, String srcPath, long sizeNow, long sizeAll, HashMap<String, String> fileInfo, boolean isIdr, FNDataTransferStatus status);
```

|  Param   |                                   Description                                    |    Note    |
| -------- | -------------------------------------------------------------------------------- | ---------- |
| userInfo | [downloadThumb](#FNRemoteCamera-downloadThumb) 所帶入的userInfo                  |            |
| destFile | 本地目標檔案                                                                     |            |
| srcPath  | 遠端來源路徑                                                                     |            |
| sizeNow  | 已傳輸大小                                                                       |            |
| sizeAll  | 總傳輸大小，-1代表未知大小                                                       |            |
| fileInfo | [其他檔案參數](#OnRemoteCameraListener-onThumbTransfer-FileInfo)                 | (Optional) |
| isIdr    | 是否為idr frame [(備註3.3.1)](#OnRemoteCameraListener-onThumbTransfer-Note3.3.1) |            |
| status   | [FNDataTransferStatus](#FNDataTransferStatus)                                    |            |

<a name="OnRemoteCameraListener-onThumbTransfer-Note3.3.1"></a>
**備註3.3.1:** &ensp;若為idr frame，需要另外轉檔後才能使用

<a name="OnRemoteCameraListener-onThumbTransfer-FileInfo"></a>
**其他檔案參數 (<HashMap<String, String\>)**

|                    Key (String)                    | Value Type |                                Description                                |  Unit |    Note    |
| -------------------------------------------------- | ---------- | ------------------------------------------------------------------------- | ----- | ---------- |
| [VALUE_FILE_RESOLUTION](#FNConstants-GeneralValue) | String     | 檔案解析度                                                                |       | (Optional) |
| [VALUE_FILE_DURATION](#FNConstants-GeneralValue)   | String     | 影片長度                                                                  | 秒(s) | (Optional) |
| [VALUE_FILE_FPS](#FNConstants-GeneralValue)        | String     | 影片FPS                                                                   |       | (Optional) |
| [VALUE_FILE_PERMISSION](#FNConstants-GeneralValue) | String     | 檔案權限 [(備註3.3.2)](#OnRemoteCameraListener-onThumbTransfer-Note3.3.2) |       | (Optional) |
| ...                                                | String     | 其他檔案資訊                                                              |       | (Optional) |

<a name="OnRemoteCameraListener-onFileTransfer-Note3.3.2"></a>
**備註3.3.2:** &ensp;[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)

**範例：**

``` java
@Override
public void onThumbTransfer(Object userInfo, File destFile, String srcPath, long sizeNow, long sizeAll, HashMap<String, String> fileInfo, boolean isIdr, FNDataTransferStatus status) {
    switch (status) {
        case DOWNLOADED: {
            fileInfo:
            {
                "resolution": "1920x1080",
                "duration": "30",
                "fps": "30",
                "permission": "readonly"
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

<a name="OnRemoteCameraListener-onCameraUnstableAndReconnectSuccess"></a>
## 3.4 - onCameraUnstableAndReconnectSuccess
連線不穩定，SDK內部自動斷線重連成功

### 特別注意
- 因為有完整斷線再次連線成功，所有傳輸都會停止

``` java
void onCameraUnstableAndReconnectSuccess();
```

**範例：**

``` java
@Override
public void onCameraUnstableAndReconnectSuccess() {
    // 相機連線不穩定，重新連線成功，刷新UI所有傳輸已停止
}
```

<a name="OnRemoteCameraListener-onDisconnected"></a>
## 3.5 - onDisconnected
連線不穩定，SDK內部已經斷線

### 特別注意
- 因為SDK內部已經斷線，必須重新連線才能繼續操作，請參考 [connect](#FNRemoteCamera-connect)

``` java
void onDisconnected();
```

**範例：**

``` java
@Override
public void onDisconnected() {
    // 相機連線不穩定，刷新UI已經斷線
}
```

<a name="FNDataTransferStatus"></a>
## 4. 傳輸狀態 - FNDataTransferStatus
檔案、縮圖傳輸狀態

```java
public enum FNDataTransferStatus {
    DOWNLOADING,
    DOWNLOADED,
    DOWNLOAD_STOP,
    DOWNLOAD_CANNOT_STOP,
    DOWNLOAD_FILE_CREATE_FAIL,
    DOWNLOAD_SOURCE_NOT_FOUND,
    DOWNLOAD_NOT_SUPPORT,
    DOWNLOAD_FAIL,
    UPLOADING,
    UPLOADED,
    UPLOAD_STOP,
    UPLOAD_CANNOT_STOP,
    UPLOAD_SOURCE_NOT_FOUND,
    UPLOAD_NOT_SUPPORT,
    UPLOAD_FAIL
}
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
FNRemoteDiscovery可搜尋所有可嘗試連線的裝置，需要透過 [FNReomteCamera] 連線成功才能知道是否為相機，預設只會透過WiFi連線搜尋

<a name="FNRemoteDiscovery-GeneralConstants"></a>
### 通用參數

``` java
public static final int CONNECTION_PROTOCOL_WIFI = 1 << 0;
public static final int CONNECTION_PROTOCOL_P2P = 1 << 1;
public static final int CONNECTION_PROTOCOL_BLE = 1 << 2;

public static final String KEY_IP = "IP";
public static final String KEY_MAC = "MAC";
public static final String KEY_SSID = "SSID";
public static final String KEY_TYPE = "TYPE";
public static final String KEY_MSG = "MSG";
public static final String KEY_NAME = "NAME";
public static final String KEY_UID = "UID";
public static final String KEY_PROTOCOL = "PROTOCOL";

public static final String TYPE_UNKNOWN = "UNKNOWN";
public static final String TYPE_AMBA = "AMBA";
public static final String TYPE_NOVATEK = "NOVATEK";
public static final String TYPE_OTUS = "OTUS";
public static final String TYPE_AIT = "AIT";
public static final String TYPE_ICATCH = "ICATCH";

public static final String PROTOCOL_WIFI = "WIFI";
public static final String PROTOCOL_P2P = "P2P";
public static final String PROTOCOL_BLE = "BLE";

public static final int DEFAULT_MIN_SCAN_PERIOD = 2000;  // 2 sec
```

<a name="FNRemoteDiscovery-getInstance"></a>
## 5.1 - getInstance
取得FNRemoteDiscovery唯一物件

``` java
// 任意線程使用
public static FNRemoteDiscovery getInstance(Context context);
```

|  Param  | Description |
| ------- | ----------- |
| context | app Context |

**範例：**

``` java
// 任意線程
FNRemoteDiscovery mRemoteDiscovery = FNRemoteDiscovery.getInstance(context);
```

<a name="FNRemoteDiscovery-setConnectionProtocol"></a>
## 5.2 - setConnectionProtocol
設置搜尋協議

### 特別注意
- 必須在 [registerListener](#FNRemoteDiscovery-registerListener) 前，或是 [unregisterListener](#FNRemoteDiscovery-unregisterListener) 所有 [OnRemoteDiscoveryListener](#OnRemoteDiscoveryListener) 後使用，方可生效

``` java
// 任意線程使用
public void setConnectionProtocol(int connectionProtocol);
```

|       Param        |                                                                       Description                                                                        |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| connectionProtocol | 搜尋協議，預設值為 [CONNECTION_PROTOCOL_WIFI](#FNRemoteDiscovery-GeneralConstants) &#124; [CONNECTION_PROTOCOL_P2P](#FNRemoteDiscovery-GeneralConstants) |

**範例：**

``` java
// 任意線程
mRemoteDiscovery.setConnectionProtocol(FNRemoteDiscovery.CONNECTION_PROTOCOL_WIFI | FNRemoteDiscovery.CONNECTION_PROTOCOL_P2P);
```

<a name="FNRemoteDiscovery-setScanPeriod"></a>
## 5.3 - setScanPeriod
設置掃描間隔

### 特別注意
- 掃描間隔最小值為 [DEFAULT_MIN_SCAN_PERIOD](#FNRemoteDiscovery-GeneralConstants)

``` java
// 任意線程使用
public void setScanPeriod(int scanPeriod);
```

|   Param    |                                    Description                                     |   Unit   |
| ---------- | ---------------------------------------------------------------------------------- | -------- |
| scanPeriod | 指定timeout，預設為 [DEFAULT_MIN_SCAN_PERIOD](#FNRemoteDiscovery-GeneralConstants) | 毫秒(ms) |

**範例：**

``` java
// 任意線程
mRemoteDiscovery.setScanPeriod(2000);
```

<a name="FNRemoteDiscovery-scanAllDevice"></a>
## 5.4 - scanAllDevice
掃描當前可嘗試連線裝置

### 特別注意
- 掃描時間設置太短可能掃描不到當前WiFi以外的裝置，不建議低於1秒，或是以 [registerListener](#FNRemoteDiscovery-registerListener) 長時間掃描代替
- 此API耗時，請勿在主線程使用

``` java
// 非主線程使用
public ArrayList<HashMap<String, String>> scanAllDevice(int scanTimeout);
```

|   Param    |                                    Description                                     |   Unit   |
| ---------- | ---------------------------------------------------------------------------------- | -------- |
| scanPeriod | 指定timeout，預設為 [DEFAULT_MIN_SCAN_PERIOD](#FNRemoteDiscovery-GeneralConstants) | 毫秒(ms) |

**命令回傳 (ArrayList<HashMap<String, String\>\>)**

|                     Key (String)                    | Value Type |                            Description                             |    Note    |
| --------------------------------------------------- | ---------- | ------------------------------------------------------------------ | ---------- |
| [KEY_IP](#FNRemoteDiscovery-GeneralConstants)       | String     | 裝置IP                                                             |            |
| [KEY_MAC](#FNRemoteDiscovery-GeneralConstants)      | String     | 裝置MAC                                                            |            |
| [KEY_SSID](#FNRemoteDiscovery-GeneralConstants)     | String     | 裝置WiFi SSID                                                      | (Optional) |
| [KEY_TYPE](#FNRemoteDiscovery-GeneralConstants)     | String     | 裝置廠商 [(備註5.4.1)](#FNRemoteDiscovery-scanAllDevice-Note5.4.1) | (Optional) |
| [KEY_MSG](#FNRemoteDiscovery-GeneralConstants)      | String     | 裝置訊息                                                           | (Optional) |
| [KEY_NAME](#FNRemoteDiscovery-GeneralConstants)     | String     | 裝置名稱、BLE名稱                                                  | (Optional) |
| [KEY_UID](#FNRemoteDiscovery-GeneralConstants)      | String     | 裝置UID                                                            | (Optional) |
| [KEY_PROTOCOL](#FNRemoteDiscovery-GeneralConstants) | String     | 搜尋協議 [(備註5.4.2)](#FNRemoteDiscovery-scanAllDevice-Note5.4.2) |            |

<a name="FNRemoteDiscovery-scanAllDevice-Note5.4.1"></a>
**備註5.4.1:** &ensp;[TYPE_UNKNOWN](#FNRemoteDiscovery-GeneralConstants)、[TYPE_AMBA](#FNRemoteDiscovery-GeneralConstants)、[TYPE_NOVATEK](#FNRemoteDiscovery-GeneralConstants)、[TYPE_OTUS](#FNRemoteDiscovery-GeneralConstants)、[TYPE_AIT](#FNRemoteDiscovery-GeneralConstants)、[TYPE_ICATCH](#FNRemoteDiscovery-GeneralConstants)  
<a name="FNRemoteDiscovery-scanAllDevice-Note5.4.2"></a>
**備註5.4.2:** &ensp;[PROTOCOL_WIFI](#FNRemoteDiscovery-GeneralConstants)、[PROTOCOL_P2P](#FNRemoteDiscovery-GeneralConstants)、[PROTOCOL_BLE](#FNRemoteDiscovery-GeneralConstants)

**範例：**

``` java
// 非主線程
ArrayList<HashMap<String, String>> deviceList = mRemoteDiscovery.scanAllDevice(1000);
deviceList:
[
    {
        "IP": "192.168.0.1",
        "MAC": "AA:BB:CC:DD:EE:FF",
        "SSID": "TestWiFi",
        "TYPE": "UNKNOWN",
        "PROTOCOL": "WIFI"
    },
    {
        "IP": "192.168.0.101",
        "MAC": "GG:HH:II:JJ:KK:LL",
        "MSG": "SDV360_T3",
        "TYPE": "OTUS",
        "UID": "zxcvbnmasdfghjkl",
        "PROTOCOL": "P2P"
    },
    {
        "IP": "ble:MM:NN:OO:PP:QQ:RR",
        "MAC": "MM:NN:OO:PP:QQ:RR",
        "NAME": "BLECamera",
        "TYPE": "AMBA",
        "PROTOCOL": "BLE"
    }
]
```

<a name="FNRemoteDiscovery-registerListener"></a>
## 5.5 - registerListener
註冊 [OnRemoteDiscoveryListener](#OnRemoteDiscoveryListener) 進行長時間監聽，可多人註冊，不使用時需主動取消註冊，請參考 [unregisterListener](#FNRemoteDiscovery-unregisterListener)

``` java
// 任意線程使用
public synchronized void registerListener(OnRemoteDiscoveryListener listener);
```

|  Param   |                          Description                           |
| -------- | -------------------------------------------------------------- |
| listener | 實例化 [OnRemoteDiscoveryListener](#OnRemoteDiscoveryListener) |

**範例：**

``` java
OnRemoteDiscoveryListener mRemoteDiscoveryListener = new OnRemoteDiscoveryListener() {
    @Override
    public void onDeviceListUpdated(ArrayList<HashMap<String, String>> deviceList) {

    }
};
// 任意線程
mRemoteDiscovery.registerListener(mRemoteDiscoveryListener);
```

<a name="FNRemoteDiscovery-unregisterListener"></a>
## 5.6 - unregisterListener
取消註冊 [OnRemoteDiscoveryListener](#OnRemoteDiscoveryListener)

``` java
// 任意線程使用
public synchronized void unregisterListener(OnRemoteDiscoveryListener listener);
```

|  Param   |                          Description                           |
| -------- | -------------------------------------------------------------- |
| listener | 實例化 [OnRemoteDiscoveryListener](#OnRemoteDiscoveryListener) |

**範例：**

``` java
// 任意線程
mRemoteDiscovery.unregisterListener(mRemoteDiscoveryListener);
```

<a name="FNRemoteDiscovery-startOtusP2pServer"></a>
## 5.7 - startOtusP2pServer
開啟Otus P2P服務器功能

``` java
// 任意線程使用
public void startOtusP2pServer(String domainName, OnOtusP2pListener listener);
```

|   Param    |                  Description                   |
| ---------- | ---------------------------------------------- |
| domainName | Otus 域名                                      |
| listener   | 實例化 [OnOtusP2pListener](#OnOtusP2pListener) |

**範例：**

``` java
String domainName = "domain_name";
OnOtusP2pListener mOtusP2pListener = new OnOtusP2pListener() {
    @Override
    public void onOtusP2pError(FNOtusP2pInfo info, int error) {

    }
});
// 任意線程
mRemoteDiscovery.startOtusP2pServer(domainName, mOtusP2pListener);
```

<a name="FNRemoteDiscovery-stopOtusP2pServer"></a>
## 5.8 - stopOtusP2pServer
關閉Otus P2P服務器功能

### 特別注意
- 關閉P2P服務器會導致正在使用P2P連線的裝置斷線

``` java
// 任意線程使用
public void stopOtusP2pServer();
```

**範例：**

``` java
// 任意線程
mRemoteDiscovery.stopOtusP2pServer();
```

<a name="FNRemoteDiscovery-setOtusP2pUids"></a>
## 5.9 - setOtusP2pUids
設置Otus P2P配對物件列表，讓Otus P2P服務器嘗試建立P2P通道

### 特別注意
- 重新設置配對列表，新列表多出來的 [FNOtusP2pInfo](#FNOtusP2pInfo) 配對物件將嘗試配對，缺少的將取消連線

``` java
// 任意線程使用
public void setOtusP2pUids(FNOtusP2pInfo... infos);
```

| Param |                 Description                  |
| ----- | -------------------------------------------- |
| infos | [FNOtusP2pInfo](#FNOtusP2pInfo) 配對物件列表 |

**範例：**

``` java
FNOtusP2pInfo info1 = new FNOtusP2pInfo("AA:BB:CC:DD:EE:FF", "zxcvbnmasdfghjkl", "12345678");
FNOtusP2pInfo info2 = new FNOtusP2pInfo("GG:HH:II:JJ:KK:LL", "qwertyuiopasdfgh");
// 任意線程
mRemoteDiscovery.setOtusP2pUids(info1, info2);
```

<a name="OnRemoteDiscoveryListener"></a>
## 6. 尋找設備監聽 - OnRemoteDiscoveryListener
OnRemoteDiscoveryListener將回傳所有可嘗試連線的裝置

<a name="OnRemoteDiscoveryListener-onDeviceListUpdated"></a>
## 6.1 - onDeviceListUpdated

``` java
void onDeviceListUpdated(ArrayList<HashMap<String, String>> deviceList);
```

|   Param    |                              Description                              |
| ---------- | --------------------------------------------------------------------- |
| deviceList | [裝置列表](#OnRemoteDiscoveryListener-onDeviceListUpdated-DeviceList) |

<a name="OnRemoteDiscoveryListener-onDeviceListUpdated-DeviceList"></a>
**裝置列表 (ArrayList<HashMap<String, String\>\>)**

|                     Key (String)                    | Value Type |                                   Description                                    |    Note    |
| --------------------------------------------------- | ---------- | -------------------------------------------------------------------------------- | ---------- |
| [KEY_IP](#FNRemoteDiscovery-GeneralConstants)       | String     | 裝置IP                                                                           |            |
| [KEY_MAC](#FNRemoteDiscovery-GeneralConstants)      | String     | 裝置MAC                                                                          |            |
| [KEY_SSID](#FNRemoteDiscovery-GeneralConstants)     | String     | 裝置WiFi SSID                                                                    | (Optional) |
| [KEY_TYPE](#FNRemoteDiscovery-GeneralConstants)     | String     | 裝置廠商 [(備註6.1.1)](#OnRemoteDiscoveryListener-onDeviceListUpdated-Note6.1.1) | (Optional) |
| [KEY_MSG](#FNRemoteDiscovery-GeneralConstants)      | String     | 裝置訊息                                                                         | (Optional) |
| [KEY_NAME](#FNRemoteDiscovery-GeneralConstants)     | String     | 裝置名稱、BLE名稱                                                                | (Optional) |
| [KEY_UID](#FNRemoteDiscovery-GeneralConstants)      | String     | 裝置UID                                                                          | (Optional) |
| [KEY_PROTOCOL](#FNRemoteDiscovery-GeneralConstants) | String     | 搜尋協議 [(備註6.1.2)](#OnRemoteDiscoveryListener-onDeviceListUpdated-Note6.1.2) |            |

<a name="OnRemoteDiscoveryListener-onDeviceListUpdated-Note6.1.1"></a>
**備註6.1.1:** &ensp;[TYPE_UNKNOWN](#FNRemoteDiscovery-GeneralConstants)、[TYPE_AMBA](#FNRemoteDiscovery-GeneralConstants)、[TYPE_NOVATEK](#FNRemoteDiscovery-GeneralConstants)、[TYPE_OTUS](#FNRemoteDiscovery-GeneralConstants)、[TYPE_AIT](#FNRemoteDiscovery-GeneralConstants)、[TYPE_ICATCH](#FNRemoteDiscovery-GeneralConstants)  
<a name="OnRemoteDiscoveryListener-onDeviceListUpdated-Note6.1.2"></a>
**備註6.1.2:** &ensp;[PROTOCOL_WIFI](#FNRemoteDiscovery-GeneralConstants)、[PROTOCOL_P2P](#FNRemoteDiscovery-GeneralConstants)、[PROTOCOL_BLE](#FNRemoteDiscovery-GeneralConstants)

**範例：**

``` java
@Override
public void onDeviceListUpdated(ArrayList<HashMap<String, String>> deviceList) {
    deviceList:
    [
        {
            "IP": "192.168.0.1",
            "MAC": "AA:BB:CC:DD:EE:FF",
            "SSID": "TestWiFi",
            "TYPE": "UNKNOWN",
            "PROTOCOL": "WIFI"
        },
        {
            "IP": "192.168.0.101",
            "MAC": "GG:HH:II:JJ:KK:LL",
            "MSG": "SDV360_T3",
            "TYPE": "OTUS",
            "UID": "zxcvbnmasdfghjkl",
            "PROTOCOL": "P2P"
        },
        {
            "IP": "ble:MM:NN:OO:PP:QQ:RR",
            "MAC": "MM:NN:OO:PP:QQ:RR",
            "NAME": "BLECamera",
            "TYPE": "AMBA",
            "PROTOCOL": "BLE"
        }
    ]
}
```

<a name="OnOtusP2pListener"></a>
## 7. Otus P2P服務器監聽 - OnOtusP2pListener
OnOtusP2pListener將回傳所有Otus P2P配對物件配對錯誤資訊

<a name="OnOtusP2pListener-onOtusP2pError"></a>
## 7.1 - onOtusP2pError

``` java
void onOtusP2pError(FNOtusP2pInfo info, int error);
```

| Param |                     Description                     |
| ----- | --------------------------------------------------- |
| info  | [Otus P2P配對物件](#FNOtusP2pInfo)                  |
| error | [Otus P2P ErrorCode](#FNConstants-OtusP2PErrorCode) |

**範例：**

``` java
@Override
public void onOtusP2pError(FNOtusP2pInfo info, int error) {
    info: ["mac": "AA:BB:CC:DD:EE:FF", "uid": "zxcvbnmasdfghjkl", "password": "12345678"]
    switch (error) {
        case FNConstants.OTUS_P2P_AUTH_ERROR: {
            // Otus P2P配對物件密碼錯誤
        }
    }
}
```

<a name="FNOtusP2pInfo"></a>
## 8. Otus P2P配對物件 - FNOtusP2pInfo
Otus P2P配對物件，將帶入 [setOtusP2pUids](#FNRemoteDiscovery-setOtusP2pUids) 讓Otus P2P服務器嘗試建立P2P通道

``` java
// 任意線程使用
public FNOtusP2pInfo(String mac, String uid);
public FNOtusP2pInfo(String mac, String uid, String password);
```

|  Param   |        Description        |
| -------- | ------------------------- |
| mac      | P2P配對MAC                |
| uid      | P2P配對UID                |
| password | P2P配對密碼，預設為空字串 |

**範例：**

``` java
// 任意線程
FNOtusP2pInfo info1 = new FNOtusP2pInfo("GG:HH:II:JJ:KK:LL", "qwertyuiopasdfgh");
FNOtusP2pInfo info2 = new FNOtusP2pInfo("AA:BB:CC:DD:EE:FF", "zxcvbnmasdfghjkl", "12345678");
```

<a name="FNConstants"></a>
## 9. 常用參數 - FNConstants

<a name="FNConstants-ErrorCode"></a>
## 9.1 ErrorCode

``` java
public static final int ERROR_UNDEFINED = -1;
public static final int ERROR_NOT_SUPPORT = -2;
public static final int ERROR_INVALID_TOKEN = -3;
public static final int ERROR_COMMAND_TIMEOUT = -4;
public static final int ERROR_SEND_COMMAND_ERROR = -5;
public static final int ERROR_RECEIVED_COMMAND_ERROR = -6;
public static final int ERROR_SESSION_START_FAIL = -7;
public static final int ERROR_REACH_MAX_CLIENT = -8;
public static final int ERROR_NO_MORE_SPACE = -9;
public static final int ERROR_FILE_READ_ONLY = -10;
public static final int ERROR_FILE_ERROR = -11;
public static final int ERROR_INVALID_PATH = -12;
public static final int ERROR_SYSTEM_BUSY = -13;
public static final int ERROR_CARD_ERROR = -14;
public static final int ERROR_CARD_REMOVED = -15;
public static final int ERROR_FW_ERROR = -16;
public static final int ERROR_HDMI_INSERTED = -17;
public static final int ERROR_CONFIG_FILE_NOT_EXIST = -18;
public static final int ERROR_DIR_EXIST = -19;
public static final int ERROR_FOLDER_FULL = -20;
public static final int ERROR_PERMISSION_DENIED = -21;
public static final int ERROR_AUTHENTICATION_FAILED = -22;
public static final int ERROR_DELETE_FAILED = -23;
public static final int ERROR_BATTERY_LOW = -24;
public static final int ERROR_PIV_NOT_ALLOWED = -25;
public static final int ERROR_FORCE_STOP = -26;
public static final int ERROR_READY_FOR_REBOOT = -27;
public static final int ERROR_FILE_DOWNLOADING = -28;
public static final int ERROR_MODE_ERROR = -29;
public static final int ERROR_RECORDING_OPERATION = -30;
public static final int ERROR_WIFI_DISABLED = -31;
```

<a name="FNConstants-NotificationID"></a>
## 9.2 Notification ID

``` java
public static final int NOTIFICATION_UNDEFINED = 0;
public static final int NOTIFICATION_NEW_MW_STATE_PREVIEW = 1;
public static final int NOTIFICATION_SESSION_DISCON_MANUAL_OP = 2;
public static final int NOTIFICATION_RES_HDMI_INSERT = 3;
public static final int NOTIFICATION_STORAGE_RUNOUT = 4;
public static final int NOTIFICATION_STORAGE_IO_ERROR = 5;
public static final int NOTIFICATION_MEMORY_RUNOUT = 6;
public static final int NOTIFICATION_REACH_INDEX_LIMIT = 7;
public static final int NOTIFICATION_REACH_FILE_LIMIT = 8;
public static final int NOTIFICATION_CARD_REMOVED = 9;
public static final int NOTIFICATION_CANNOT_ISSUE_PIV = 10;
public static final int NOTIFICATION_BOSS_BOOT_READY = 11;
public static final int NOTIFICATION_BOSS_NET_RECONNECTED = 12;
public static final int NOTIFICATION_FW_UPGRADE_COMPLETE = 13;
public static final int NOTIFICATION_GET_FILE_COMPLETE = 14;
public static final int NOTIFICATION_PUT_FILE_COMPLETE = 15;
public static final int NOTIFICATION_PUT_FILE_FAIL = 16;
public static final int NOTIFICATION_DISCONNECT_HDMI = 17;
public static final int NOTIFICATION_DISCONNECT_SHUTDOWN = 18;
public static final int NOTIFICATION_STARTING_VIDEO_RECORD = 19;
public static final int NOTIFICATION_VIDEO_RECORD_COMPLETE = 20;
public static final int NOTIFICATION_PHOTO_TAKEN = 21;
public static final int NOTIFICATION_CONTINUE_CAPTURE_START = 22;
public static final int NOTIFICATION_CONTINUE_CAPTURE_STOP = 23;
public static final int NOTIFICATION_CONTINUE_BURST_START = 24;
public static final int NOTIFICATION_CONTINUE_BURST_COMPLETE = 25;
public static final int NOTIFICATION_LOW_BATTERY_WARNING = 26;
public static final int NOTIFICATION_LOW_STORAGE_WARNING = 27;
public static final int NOTIFICATION_TIMELAPSE_VIDEO_STATUS = 28;
public static final int NOTIFICATION_TIMELAPSE_PHOTO_STATUS = 29;
public static final int NOTIFICATION_CAMERA_CONNECT_TO_PC = 30;
public static final int NOTIFICATION_LOG_UPDATED = 31;
public static final int NOTIFICATION_POWER_MODE_CHANGE = 32;
public static final int NOTIFICATION_VF_START = 33;
public static final int NOTIFICATION_VF_STOP = 34;
public static final int NOTIFICATION_AUTO_FILE_DELETE = 35;
public static final int NOTIFICATION_LOW_SPEED_CARD = 36;
public static final int NOTIFICATION_QUERY_SESSION_HOLDER = 37;
public static final int NOTIFICATION_MIC_ON = 38;
public static final int NOTIFICATION_MIC_OFF = 39;
public static final int NOTIFICATION_POWER_OFF = 40;
public static final int NOTIFICATION_REMOVE_BY_USER = 41;
public static final int NOTIFICATION_FILE_PROTECT_OFF = 42;
public static final int NOTIFICATION_FILE_PROTECT_ON = 43;
public static final int NOTIFICATION_AUTO_FILE_CYCLIC = 44;
public static final int NOTIFICATION_CHANGE_PHOTO_MODE = 45;
public static final int NOTIFICATION_CHANGE_VIDEO_MODE = 46;
public static final int NOTIFICATION_CHANGE_PLAYBACK_MODE = 47;
public static final int NOTIFICATION_CHANGE_PARKING_MONITOR_ON = 48;
public static final int NOTIFICATION_CHANGE_PARKING_MONITOR_OFF = 49;
public static final int NOTIFICATION_HEARTBEAT = 50;
public static final int NOTIFICATION_DISCONNECT = 51;
public static final int NOTIFICATION_LIVEVIEW_RESET = 52;
public static final int NOTIFICATION_CARD_INSERTED = 53;
public static final int NOTIFICATION_CARD_ERROR = 54;
public static final int NOTIFICATION_BATTERY_LEVEL_CHANGED = 55;
public static final int NOTIFICATION_PHOTO_SELFTIMER_COUNT = 56;
public static final int NOTIFICATION_CAR_GO_FORWARD = 57;
public static final int NOTIFICATION_CAR_GO_BACKWARD = 58;
public static final int NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE = 59;
public static final int NOTIFICATION_RECORD_FAIL = 60;
public static final int NOTIFICATION_CHECK_AUTO_RECORD = 61;
public static final int NOTIFICATION_REMIND_TO_STOP_DOWNLOAD_IN_LIVE_STREAMING = 62;
public static final int NOTIFICATION_EVENT_FOLDER_FULL = 63;
```

<a name="FNConstants-GeneralKey"></a>
## 9.3 General Key

``` java
public static final String KEY_ERROR_CODE = "errorCode";
public static final String KEY_TYPE = "type";
public static final String KEY_PARAMETER = "param";
public static final String KEY_PERMISSION = "permission";
public static final String KEY_SETTINGINFOS = "settinginfos";
public static final String KEY_OPTIONS = "options";
public static final String KEY_COUNT = "count";
public static final String KEY_DESCRIPTION = "description";
public static final String KEY_RTSP_TRANSPORT = "rtsp_transport";
public static final String KEY_LIMIT_LENGTH = "limit_length";
public static final String KEY_LIMIT_CHARACTER = "limit_character";
public static final String KEY_ALLOW_EMPTY_PASSWORD = "allow_empty_password";
```

<a name="FNConstants-GeneralValue"></a>
## 9.4 General Value

``` java
public static final String VALUE_PERMISSION_READONLY = "readonly";
public static final String VALUE_PERMISSION_SETTABLE = "settable";
public static final String VALUE_PERMISSION_MULTIPLE_SETTABLE = "multiple_settable";
public static final String VALUE_PERMISSION_WRITEONLY = "setonly";
public static final String VALUE_FILE_NAME = "name";
public static final String VALUE_FILE_PATH = "path";
public static final String VALUE_FILE_DATE = "date";
public static final String VALUE_FILE_SIZE = "size";
public static final String VALUE_FILE_RESOLUTION = "resolution";
public static final String VALUE_FILE_DURATION = "duration";
public static final String VALUE_FILE_FPS = "fps";
public static final String VALUE_FILE_PERMISSION = "permission";
public static final String VALUE_RTMP_TYPE_OFF = "off";
public static final String VALUE_RTMP_TYPE_YOUTUBE = "youtube";
public static final String VALUE_RTMP_TYPE_EASYLIVE = "easylive";
public static final String VALUE_RTMP_TYPE_FACEBOOK = "facebook";
public static final String VALUE_RTMP_STATUS_DISCONNECT = "disconnect";
public static final String VALUE_RTMP_STATUS_CONNECTING = "connecting";
public static final String VALUE_RTMP_STATUS_CONNECTED = "connected";
public static final String VALUE_RTMP_STATUS_RECONNECTING = "reconnecting";
public static final String VALUE_RTMP_STATUS_STREAMING_FAIL = "streaming_fail";
public static final String VALUE_P2P_TYPE_OFF = "off";
public static final String VALUE_P2P_TYPE_OTUS = "otus";
public static final String VALUE_P2P_STATUS_DISCONNECT = "disconnect";
public static final String VALUE_P2P_STATUS_CONNECTING = "connecting";
public static final String VALUE_P2P_STATUS_CONNECTED = "connected";
public static final String VALUE_P2P_STATUS_RECONNECTING = "reconnecting";
public static final String VALUE_P2P_STATUS_CONNECT_FAIL = "connect_fail";
public static final String VALUE_PUSH_NOTIFICATION_TYPE_IOS_PRODUCT = "ios_product";
public static final String VALUE_PUSH_NOTIFICATION_TYPE_IOS_DEVELOPMENT = "ios_development";
public static final String VALUE_PUSH_NOTIFICATION_TYPE_ANDROID_GOOGLE = "android_google";
public static final String VALUE_PUSH_NOTIFICATION_TYPE_ANDROID_BAIDU = "android_baidu";
```

<a name="FNConstants-GeneralParameter"></a>
## 9.5 General Parameter

``` java
public static final String PARAM_COMPLETE = "complete";
public static final String PARAM_RESET_IMMEDIATE = "reset_immediate";
public static final String PARAM_RESET_AFTER_DISCONNECT = "reset_after_disconnect";
public static final String PARAM_RESET_AFTER_CAMERA_WIFI_RESTART = "reset_after_camera_wifi_restart";
public static final String PARAM_RESET_AFTER_CAMERA_RESTART = "reset_after_camera_restart";
```

<a name="FNConstants-GeneralType"></a>
## 9.6 General Type

``` java
// Video Settings
public static final String TYPE_VIDEO_RESOLUTION = "video_resolution";
public static final String TYPE_VIDEO_QUALITY = "video_quality";
public static final String TYPE_VIDEO_TIMELAPSE = "video_timelapse";
public static final String TYPE_VIDEO_TIMELAPSE_DURATION = "video_timelapse_duration";
public static final String TYPE_VIDEO_SLOWMOTION = "video_slowmotion";
public static final String TYPE_VIDEO_STAMP = "video_stamp";
public static final String TYPE_VIDEO_STAMP_DATE = "video_stamp_date";
public static final String TYPE_VIDEO_STAMP_TIME = "video_stamp_time";
public static final String TYPE_VIDEO_STAMP_DRIVERID = "video_stamp_driverid";
public static final String TYPE_VIDEO_HDR = "video_hdr";
public static final String TYPE_VIDEO_AUDIO = "video_audio";
public static final String TYPE_VIDEO_MOTION_DET = "video_motion_det";
public static final String TYPE_AUTO_RECORD = "auto_record";
public static final String TYPE_VIDEO_CYCLIC = "video_cyclic";
public static final String TYPE_LIVE_RESOLUTION = "live_resolution";
public static final String TYPE_VIDEO_BITRATE = "video_bitrate";
public static final String TYPE_LIVE_BITRATE = "live_bitrate";
public static final String TYPE_PIP_STYLE = "pip_style";
public static final String TYPE_VIDEO_FISHEYE_MODE = "video_fisheye_mode";
public static final String TYPE_VIDEO_WDR = "video_wdr";

// Photo Settings
public static final String TYPE_PHOTO_RESOLUTION = "photo_resolution";
public static final String TYPE_PHOTO_QUALITY = "photo_quality";
public static final String TYPE_PHOTO_TIMELAPSE = "photo_timelapse";
public static final String TYPE_PHOTO_STAMP = "photo_stamp";
public static final String TYPE_PHOTO_STAMP_DATE = "photo_stamp_date";
public static final String TYPE_PHOTO_STAMP_TIME = "photo_stamp_time";
public static final String TYPE_PHOTO_STAMP_DRIVERID = "photo_stamp_driverid";
public static final String TYPE_CAPTURE_MODE = "capture_mode";
public static final String TYPE_CONTINUE_SHOT = "continue_shot";
public static final String TYPE_PHOTO_BURST = "photo_burst";
public static final String TYPE_PHOTO_SELFTIMER = "photo_selftimer";
public static final String TYPE_PHOTO_FISHEYE_MODE = "photo_fisheye_mode";
public static final String TYPE_PHOTO_WDR = "photo_wdr";
public static final String TYPE_PHOTO_EV = "photo_ev";

// GPS Settings
public static final String TYPE_GPS = "gps";
public static final String TYPE_GPS_VOICE = "gps_voice";
public static final String TYPE_FCWS = "fcws";
public static final String TYPE_LDWS = "ldws";

// Other Settings
public static final String TYPE_MODE = "mode";
public static final String TYPE_FISHEYE_MODE = "fisheye_mode";
public static final String TYPE_STAMP = "stamp";
public static final String TYPE_EV = "ev";
public static final String TYPE_DUAL_STREAMS = "dual_streams";
public static final String TYPE_CAMERA_CLOCK = "camera_clock";
public static final String TYPE_CAMERA_DATE = "camera_date";
public static final String TYPE_CAMERA_TIME = "camera_time";
public static final String TYPE_WIFI = "wifi";
public static final String TYPE_WIFI_SSID = "wifi_ssid";
public static final String TYPE_WIFI_PASSWORD = "wifi_password";
public static final String TYPE_WIFI_ENABLE = "wifi_enable";
public static final String TYPE_DRIVERID = "driverid";
public static final String TYPE_AUTO_POWEROFF = "auto_poweroff";
public static final String TYPE_SENSOR_SENSITIVITY = "sensor_sensitivity";
public static final String TYPE_TV_MODE = "tv_mode";
public static final String TYPE_FORMAT = "format";
public static final String TYPE_LANGUAGE = "language";
public static final String TYPE_CAMERA_RESET = "camera_reset";
public static final String TYPE_WIFI_RECONNECT = "wifi_reconnect";
public static final String TYPE_VIDEO_STREAM_TYPE = "video_stream_type";
public static final String TYPE_STREAM_TYPE = "stream_type";
public static final String TYPE_FILE_PROTECT = "file_protect";
public static final String TYPE_WIFI_STATION = "wifi_station";
public static final String TYPE_WIFI_STATION_SSID = "wifi_station_ssid";
public static final String TYPE_WIFI_STATION_PASSWORD = "wifi_station_password";
public static final String TYPE_WIFI_STATION_TIMEOUT = "wifi_station_timeout";
public static final String TYPE_WIFI_MODE = "wifi_mode";
public static final String TYPE_ZOOM_MAX = "zoom_max";
public static final String TYPE_ZOOM_CURRENT = "zoom_current";
public static final String TYPE_SENSOR_ROTATE = "sensor_rotate";
public static final String TYPE_BACK_SENSOR_ROTATE = "back_sensor_rotate";
public static final String TYPE_SHARPNESS = "sharpness";
public static final String TYPE_COLOR = "color";
public static final String TYPE_ISO = "iso";
public static final String TYPE_WB = "wb";
public static final String TYPE_VOLUME = "volume";
public static final String TYPE_PARKING_MONITOR = "parking_monitor";
public static final String TYPE_BUTTON_SOUND = "button_sound";
public static final String TYPE_RECORDING_SETTING = "recording_setting";
public static final String TYPE_HTTP_DOWNLOAD_PORT = "http_download_port";
public static final String TYPE_HTTP_PLAYBACK_PORT = "http_playback_port";
public static final String TYPE_VIDEO_DELAY_POWER_OFF = "video_delay_power_off";
public static final String TYPE_VIDEO_EV = "video_ev";
public static final String TYPE_AUTO_SCREEN_POWEROFF = "auto_screen_poweroff";
public static final String TYPE_UPDATE_FIRMWARE = "update_firmware";
public static final String TYPE_LIGHT_FREQUENCY = "light_frequency";
public static final String TYPE_RTMP_STREAM_ID = "rtmp_stream_id";
public static final String TYPE_RTMP_STREAM_ID_YOUTUBE = "rtmp_stream_id_youtube";
public static final String TYPE_RTMP_STREAM_ID_FACEBOOK = "rtmp_stream_id_facebook";
public static final String TYPE_RTMP_STREAM_ID_EASYLIVE = "rtmp_stream_id_easylive";
public static final String TYPE_RTMP_ENABLE = "rtmp_enable";
public static final String TYPE_RTMP_STATUS = "rtmp_status";
public static final String TYPE_STREAM_CHANNEL = "stream_channel";
public static final String TYPE_GPS_TIMEZONE = "gps_timezone";
public static final String TYPE_SPEED_WARNING = "speed_warning";
public static final String TYPE_PIP_ENABLE = "pip_enable";
public static final String TYPE_BACK_EV = "back_ev";
public static final String TYPE_STAMP_ISO = "stamp_iso";
public static final String TYPE_BONJOUR_DISCOVERY_NAME = "bonjour_discovery_name";
public static final String TYPE_POWER_VOICE = "power_voice";
public static final String TYPE_SOS = "sos";
public static final String TYPE_CHECK_AUTO_RECORD = "check_auto_record";
public static final String TYPE_STAMP_GPS = "stamp_gps";
public static final String TYPE_P2P_ENABLE = "p2p_enable";
public static final String TYPE_P2P_UID = "p2p_uid";
public static final String TYPE_P2P_STATUS = "p2p_status";
public static final String TYPE_P2P_PASSWORD = "p2p_password";
public static final String TYPE_STITCHIMG_MODE = "stitching_mode";
public static final String TYPE_RTSP_TRANSPORT = "rtsp_transport";
public static final String TYPE_P2P_DOMAIN_OTUS = "p2p_domain_otus";
public static final String TYPE_SCREEN_BRIGHTNESS = "screen_brightness";
public static final String TYPE_PUSH_NOTIFICATION = "push_notification";
public static final String TYPE_DEVICE_LOCATION = "device_location";

// Settings Info
public static final String TYPE_STATUS = "status";
public static final String TYPE_CARD_STATUS = "card_status";
public static final String TYPE_VIDEO_FREE = "video_free";
public static final String TYPE_PHOTO_FREE = "photo_free";
public static final String TYPE_CAMERA_FREE = "camera_free";
public static final String TYPE_CAMERA_TOTAL = "camera_total";
public static final String TYPE_BATTERY_LEVEL = "battery_level";
```

<a name="FNConstants-OtusP2PErrorCode"></a>
## 9.7 Otus P2P ErrorCode

``` java
public static final int OTUS_P2P_NOT_INITIALIZED = 0x80000000;
public static final int OTUS_P2P_EXCEED_MAX_SERVICE = 0x80000001;
public static final int OTUS_P2P_BIND_LOCAL_SERVICE = 0x80000002;
public static final int OTUS_P2P_LISTEN_LOCAL_SERVICE = 0x80000003;
public static final int OTUS_P2P_FAIL_CREATE_THREAD = 0x80000004;
public static final int OTUS_P2P_ALREADY_CONNECTED = 0x80000005;
public static final int OTUS_P2P_DISCONNECTED = 0x80000006;
public static final int OTUS_P2P_ALREADY_INITIALIZED = 0x80000007;
public static final int OTUS_P2P_INVALID_SID = 0x80000008;
public static final int OTUS_P2P_UID_UNLICENSE = 0x80000009;
public static final int OTUS_P2P_BIND_UID_NO_PERMISSION = 0x80000010;
public static final int OTUS_P2P_UID_NOT_SUPPORT_RELAY = 0x80000011;
public static final int OTUS_P2P_UID_NOT_SUPPORT_P2P = 0x80000012;
public static final int OTUS_P2P_DEVICE_NOT_ONLINE = 0x80000013;
public static final int OTUS_P2P_DEVICE_NOT_LISTENING = 0x80000014;
public static final int OTUS_P2P_NETWORK_UNREACHABLE = 0x80000015;
public static final int OTUS_P2P_FAILED_SETUP_CONNECTION = 0x80000016;
public static final int OTUS_P2P_LOGIN_FAILED = 0x80000017;
public static final int OTUS_P2P_EXCEED_MAX_SESSION = 0x80000018;
public static final int OTUS_P2P_CLIENT_NOT_SUPPORT = 0x80000019;
public static final int OTUS_P2P_INVALID_ARG = 0x80000020;
public static final int OTUS_P2P_SYSTEM_RESOURCE_LACK = 0x80000021;
public static final int OTUS_P2P_FAIL_RESOLVE_HOSTNAME = 0x80000022;
public static final int OTUS_P2P_FAIL_CREATE_MUTEX = 0x80000023;
public static final int OTUS_P2P_SETCALLBACK_NULL = 0x80000024;
public static final int OTUS_P2P_FAIL_GET_DNSIP = 0x80000025;
public static final int OTUS_P2P_FAIL_STOP_THREAD = 0x80000026;
public static final int OTUS_P2P_SERVICE_PROTOCOL_NOT_SUPPORT = 0x80000027;
public static final int OTUS_P2P_INVALID_PORTMAPPING_INDEX = 0x80000028;
public static final int OTUS_P2P_SDK_INCOMPATIBLE = 0x80000028;
public static final int OTUS_P2P_INVALID_OPTNAME = 0x8000002a;
public static final int OTUS_P2P_INVALID_OPT = 0x8000002b;
public static final int OTUS_P2P_EXPIRED = 0x8000002c;
public static final int OTUS_P2P_NEED_AUTH = 0x10000007;
public static final int OTUS_P2P_AUTH_ERROR = 0x10000008;
```
