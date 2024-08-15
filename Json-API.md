There's a PDF with the documentation but it is not great.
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
``

To get the complete list of CGI procs in Ghidra:
```
base_address = toAddr(0x001305ec)
offset = 0x38
num_addresses = 148

for i in range(num_addresses):
    address = base_address.add(i * offset)
```
'Login'
'Logout'
'GetAbility'
'GetTime'
'SetTime'
'GetAutoMaint'
'SetAutoMaint'
'GetPerformance'
'Restore'
'Reboot'
'Shutdown'
'HeartBeat'
'GetHddInfo'
'Format'
'GetDevInfo'
'GetEnc'
'SetEnc'
'GetRtspUrl'
'GetImage'
'SetImage'
'GetIsp'
'SetIsp'
'Snap'
'onvifSnapPic'
'GetOsd'
'SetOsd'
'GetMask'
'SetMask'
'Preview'
'rtmp=start'
'rtmp=stop'
'rtmp=auth'
'GetPtzPreset'
'SetPtzPreset'
'GetPtzPatrol'
'SetPtzPatrol'
'PtzCtrl'
'GetPtzSerial'
'SetPtzSerial'
'GetPtzTattern'
'SetPtzTattern'
'GetZoomFocus'
'StartZoomFocus'
'GetAutoFocus'
'SetAutoFocus'
'GetLocalLink'
'SetLocalLink'
'GetDdns'
'SetDdns'
'TestEmail'
'TestFtp'
'GetNtp'
'SetNtp'
'GetNetPort'
'SetNetPort'
'GetUpnp'
'SetUpnp'
'GetP2p'
'SetP2p'
'GetWifi'
'SetWifi'
'TestWifi'
'ScanWifi'
'GetPush'
'SetPush'
'GetPushCfg'
'SetPushCfg'
'GetCloud'
'SetCloud'
'GetCloudSchedule'
'SetCloudSchedule'
'UpgradePrepare'
'Upgrade'
'CheckFirmware'
'UpgradeOnline'
'UpgradeStatus'
'GetAutoUpgrade'
'SetAutoUpgrade'
'GetNorm'
'SetNorm'
'GetCrop'
'SetCrop'
'Search'
'Download'
'Playback'
'GetIrLights'
'SetIrLights'
'GetPowerLed'
'SetPowerLed'
'GetUser'
'AddUser'
'DelUser'
'ModifyUser'
'GetOnline'
'Disconnect'
'GetMdState'
'GetDevName'
'SetDevName'
'GetWifiSignal'
'GetRecV20'
'SetRecV20'
'GetEmailV20'
'SetEmailV20'
'GetFtpV20'
'SetFtpV20'
'GetPushV20'
'SetPushV20'
'GetAudioAlarmV20'
'SetAudioAlarmV20'
'GetCloudScheduleV20'
'SetCloudScheduleV20'
'GetMdAlarm'
'SetMdAlarm'
'GetWhiteLed'
'SetWhiteLed'
'GetAiState'
'GetChannelstatus'
'GetPtzCheckState'
'PtzCheck'
'GetAiAlarm'
'SetAiAlarm'
'SetAlarmArea'
'GetAudioCfg'
'SetAudioCfg'
'GetPtzGuard'
'SetPtzGuard'
'GetAiCfg'
'SetAiCfg'
'GetAiDenoise'
'SetAiDenoise'
'AudioAlarmPlay'
'ImportCertificate'
'GetCertificateInfo'
'CertificateClear'
'Analysis'
'GetSysCfg'
'SetSysCfg'
'ExportImg'
'ImportImg'
'DeleteImg'
'GetPtzTraceSection'
'SetPtzTraceSection'
'GetPtzCurPos'
'TestWebHook'
'GetWebHook'
'SetWebHook'
'GetAuthorization'
'SetAuthorization'


##  Search
Function `cgi_find_j2s` handles the Search API?
Stream types are "main", "sub" and "autotrack" -- I did not know that one, after testing it appears to be "sub" on channel1 only (so redundant with searching channel1).


