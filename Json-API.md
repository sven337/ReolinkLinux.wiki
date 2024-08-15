There's a PDF with the documentation https://drive.google.com/drive/folders/1qvKcKswNJP_-G0tTbs_JQOuO67QqujfB but it is not great and outdated.
Let's look at the real code - cgiserver.cgi.

Some [vulnerabilities](https://talosintelligence.com/vulnerability_reports/TALOS-2021-1421) have been found before.

Looks like the tool is built with libjson:
```
  __assert_fail("type_ == nullValue || type_ == objectValue","/home/lgb/ipc_v18/opensource/libjson/src/json_value.cpp",1065,
                "const Json::Value& Json::Value::operator[](const char*) const");
```

Let us find what version of libjson, get it built and loaded up in Ghidra for best identification.
Seems like they used buildroot.org to build a GCC 6 version, sadly that doesn't build on my modern system.
##  List of API functions

0x1305EC contains the table of CGI procedures.
id, name, then 3 function pointers, an unknown digit, and one more function pointer.

```
struct cgi_proc_entry {
    int id;
    char name[32];
    undefined *field2_0x24;
    undefined *field3_0x28;
    undefined *field4_0x2c;
    dword field5_0x30;
    undefined *field6_0x34;
};
```

To get the complete list of CGI procs in Ghidra.

```
base_address = toAddr(0x001305ec)
offset = 0x38
num_addresses = 148

for i in range(num_addresses):
    address = base_address.add(i * offset)
```

There are 148 procs supported in the firmware.

```
'AddUser'
'Analysis'
'AudioAlarmPlay'
'CertificateClear'
'CheckFirmware'
'DelUser'
'DeleteImg'
'Disconnect'
'Download'
'ExportImg'
'Format'
'GetAbility'
'GetAiAlarm'
'GetAiCfg'
'GetAiDenoise'
'GetAiState'
'GetAudioAlarmV20'
'GetAudioCfg'
'GetAuthorization'
'GetAutoFocus'
'GetAutoMaint'
'GetAutoUpgrade'
'GetCertificateInfo'
'GetChannelstatus'
'GetCloud'
'GetCloudSchedule'
'GetCloudScheduleV20'
'GetCrop'
'GetDdns'
'GetDevInfo'
'GetDevName'
'GetEmailV20'
'GetEnc'
'GetFtpV20'
'GetHddInfo'
'GetImage'
'GetIrLights'
'GetIsp'
'GetLocalLink'
'GetMask'
'GetMdAlarm'
'GetMdState'
'GetNetPort'
'GetNorm'
'GetNtp'
'GetOnline'
'GetOsd'
'GetP2p'
'GetPerformance'
'GetPowerLed'
'GetPtzCheckState'
'GetPtzCurPos'
'GetPtzGuard'
'GetPtzPatrol'
'GetPtzPreset'
'GetPtzSerial'
'GetPtzTattern'
'GetPtzTraceSection'
'GetPush'
'GetPushCfg'
'GetPushV20'
'GetRecV20'
'GetRtspUrl'
'GetSysCfg'
'GetTime'
'GetUpnp'
'GetUser'
'GetWebHook'
'GetWhiteLed'
'GetWifi'
'GetWifiSignal'
'GetZoomFocus'
'HeartBeat'
'ImportCertificate'
'ImportImg'
'Login'
'Logout'
'ModifyUser'
'Playback'
'Preview'
'PtzCheck'
'PtzCtrl'
'Reboot'
'Restore'
'ScanWifi'
'Search'
'SetAiAlarm'
'SetAiCfg'
'SetAiDenoise'
'SetAlarmArea'
'SetAudioAlarmV20'
'SetAudioCfg'
'SetAuthorization'
'SetAutoFocus'
'SetAutoMaint'
'SetAutoUpgrade'
'SetCloud'
'SetCloudSchedule'
'SetCloudScheduleV20'
'SetCrop'
'SetDdns'
'SetDevName'
'SetEmailV20'
'SetEnc'
'SetFtpV20'
'SetImage'
'SetIrLights'
'SetIsp'
'SetLocalLink'
'SetMask'
'SetMdAlarm'
'SetNetPort'
'SetNorm'
'SetNtp'
'SetOsd'
'SetP2p'
'SetPowerLed'
'SetPtzGuard'
'SetPtzPatrol'
'SetPtzPreset'
'SetPtzSerial'
'SetPtzTattern'
'SetPtzTraceSection'
'SetPush'
'SetPushCfg'
'SetPushV20'
'SetRecV20'
'SetSysCfg'
'SetTime'
'SetUpnp'
'SetWebHook'
'SetWhiteLed'
'SetWifi'
'Shutdown'
'Snap'
'StartZoomFocus'
'TestEmail'
'TestFtp'
'TestWebHook'
'TestWifi'
'Upgrade'
'UpgradeOnline'
'UpgradePrepare'
'UpgradeStatus'
'onvifSnapPic'
'rtmp=auth'
'rtmp=start'
'rtmp=stop'
```

## Undocumented API functions 
Of these, here is the list of procs that are **not** documented in the PDF.

| Function Name | Comment |
|---------------|---------|
| Analysis | |
| DeleteImg | |
| ExportImg | |
| GetAiDenoise | |
| GetAudioCfg | |
| GetAuthorization | |
| GetCloud | |
| GetCloudSchedule | |
| GetCloudScheduleV20 | |
| GetNorm | known by reolinkapipy |
| GetPerformance | known by reolinkapipy |
| GetPtzCurPos | |
| GetPtzTraceSection | |
| GetWebHook | |
| HeartBeat | |
| ImportCertificate | |
| ImportImg | |
| Preview | |
| SetAiDenoise | |
| SetAudioCfg | |
| SetAuthorization | |
| SetCloud | |
| SetCloudSchedule | |
| SetCloudScheduleV20 | |
| SetNorm | |
| SetPtzTraceSection | |
| SetWebHook | |
| Shutdown | |
| TestWebHook | |
| onvifSnapPic  |
| rtmp=auth | |
| rtmp=start | |
| rtmp=stop | |

##  Search
Function `cgi_find_j2s` handles the Search API?
Stream types are "main", "sub" and "autotrack" -- I did not know that one, after testing it appears to be "sub" on channel1 only (so redundant with searching channel1).


