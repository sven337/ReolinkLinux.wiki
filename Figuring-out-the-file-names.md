File name pattern is Mp4Record/2024-08-12/RecM13_DST20240812_183729_183802_1F1EC20_7DD008.mp4

What do the values stand for?
https://github.com/starkillerOG/reolink_aio/blob/main/reolink_aio/typings.py#L402 has incomplete guesses. Let's improve on them.

# Current findings

"Rec" means record
M/S/E/C is stream type (see further down)
the next digit is "len_index", a weird internal name: 0 is the main lens (wide angle) and 1 is the telephoto lens
the one after is "version" (version of the file attributes logic, ie the version of the firmware that wrote the file)

The next items are obvious: the record date, prefixed by DST if daylight saving time was applicable, then start and end times

## Attributes 
The magic hex values contain the following in version 3:
                                     resolution_index_,tv_system,framerate,audio_index_,ai_pd,ai_fd,ai_vd,ai_ad,ai_other,encoder_type_index_,
                                     is_schedule_record,is_motion_record,is_rf_record,is_doorbell_press_record

indices are indices in internal tables, 3180x2160 resolution is index 51 for example

Here is the table of flags for version 3 of the firmware (files called Rec..**3**):

| Flag Name                  | Bit Position | Bit Size | Comments |
|----------------------------|--------------|----------|----------|
| resolution_index           | 21           | 7        |     index in internal resolution table (see below)     |
| tv_system                  | 20           | 1        |    unknown, always 1 on my Trackmix wifi      |
| framerate                  | 13           | 7        |    FPS figure      |
| audio_index                | 11           | 2        |  index in internal audio table (XXX figure it out)       |
| ai_pd                      | 10           | 1        |  Person Detected        |
| ai_fd                      | 9            | 1        |  Face Detected (? not on my Trackmix)        |
| ai_vd                      | 8            | 1        |  Vehicle Detected        |
| ai_ad                      | 7            | 1        |  Animal Detected       |
| encoder_type_index         | 5            | 2        |  index in internal encoder table (XXX figure out, easy)        |
| is_schedule_record         | 4            | 1        |  is this a scheduled record?        |
| is_motion_record           | 3            | 1        |  is this a motion detection record?        |
| is_rf_record               | 2            | 1        |  radio frequency = remote control? unsure        |
| is_doorbell_press_record   | 1            | 1        |  self explanatory        |
| ai_other                   | 0            | 1        |  unsure        |

```
# Function to decode hex values into individual flags
def decode_hex_to_flags(hex_value):
    flags_mapping = {
        'resolution_index': (21, 7),
        'tv_system': (20, 1),
        'framerate': (13, 7),
        'audio_index': (11, 2),
        'ai_pd': (10, 1),
        'ai_fd': (9, 1),
        'ai_vd': (8, 1),
        'ai_ad': (7, 1),
        'encoder_type_index': (5, 2),
        'is_schedule_record': (4, 1),
        'is_motion_record': (3, 1),
        'is_rf_record': (2, 1),
        'is_doorbell_press_record': (1, 1),
        'ai_other': (0, 1)
    }
    hex_value = int(hex_value, 16)  # Convert hex string to integer
    flag_values = {}
    for flag, (bit_position, bit_size) in flags_mapping.items():
        mask = ((1 << bit_size) - 1) << bit_position
        flag_values[flag] = (hex_value & mask) >> bit_position
    return flag_values
```

# Method/introduction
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

# `CSfmMp4RecFile::Print_file_attr`

Looking at it, there are 4 stream types:

|Label|Description from code                     | comment |
|-------|----------------------------------|---|
| M     | Main | H.265 4k                       | 
| S     | Sub | H.264 low res                    |
| E     | Extern | ? not on TrackMix Wifi  |
| C     | Crop |  ? not on TrackMix Wifi    |
| ?     | Invalid |  error case in Print_file_attr    |


2 encoder types (H264 and H265)

Lots of things to RE the file attr struct

# `CSfmMp4RecFile::Parse_file_name`

TBD

