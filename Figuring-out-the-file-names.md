File name pattern is Mp4Record/2024-08-12/RecM13_DST20240812_183729_183802_1F1EC20_7DD008.mp4

What do the values stand for?
https://github.com/starkillerOG/reolink_aio/blob/main/reolink_aio/typings.py#L402 has incomplete and partially incorrect guesses. Let's improve on them.

Blog post series at  https://serhack.me/articles/operating-system-reolink-rlc-810-a/ is a great start.
/mnt/app contains the different application files run on the camera:
```
./router &
./device &
./recorder &
./alarmcenter &
./netserver &
./netclient &
./upgrade &
./cloud &
./push &
./factory &
./rtsp &
./ftp &
./onvif &
```

"recorder" loads libStorageFileManager.so
Thankfully they left some symbols in. `CSfmMp4RecFile::Build_file_name` is the function of interest.
See also  `CSfmMp4RecFile::Print_file_attr`

Looking at it, there are 4 stream types:

|Label|Description from code                     | comment |
|-------|----------------------------------|---|
| M     | Main | HEVC 4k                       | 
| S     | Sub | H.264 low res                    |
| E     | Extern | ? not on TrackMix Wifi  |
| C     | Crop |  ? not on TrackMix Wifi    |
| ?     | Invalid |  error case in Print_file_attr    |




