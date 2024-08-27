File name pattern is Mp4Record/2024-08-12/RecM13_DST20240812_183729_183802_1F1EC20_7DD008.mp4

What do the values stand for?

# File name structure for cameras

| stream type | len_index | version | date | start time | end time | attributes | file size | 
|-|-|-|-|-|-|-|-|
| M | 1| 3 | DST20240812 | 183729 | 183802 | 1F1EC20 |7DD008 |


## Stream type

|Label|Stream type                     | comment |
|-------|----------------------------------|---|
| M     | Main | H.265 4k                       | 
| S     | Sub | H.264 low res                    |
| E     | Extern | ? not on TrackMix Wifi  |
| C     | Crop |  ? not on TrackMix Wifi    |
| ?     | Invalid |  error case in Print_file_attr    |


## Len_index

The next digit (RecM**1**3) is "len_index", a weird internal name: 0 is the main lens (wide angle) and 1 is the telephoto lens

## Version 
The one (RecM1**3**) after is "version" (version of the file attributes logic, ie the version of the firmware that wrote the file). 

The next items are obvious: the record date, prefixed by DST if daylight saving time was applicable, then start and end times

## Attributes 
The magic hex values contain the following as of version 3 (files called Rec..**3**):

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
| is_schedule_record         | 4            | 1        |  is this a scheduled record? added in version 1       |
| is_motion_record           | 3            | 1        |  is this a motion detection record? added in version 1       |
| is_rf_record               | 2            | 1        |  radio frequency = remote control? unsure, added in version 1        |
| is_doorbell_press_record   | 1            | 1        |  self explanatory, added in version 3       |
| ai_other                   | 0            | 1        |  unsure, added in version 2       |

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

### Resolution table

```
resolution_dict = {
    0: (704, 480), 1: (704, 240), 2: (352, 480), 3: (352, 240),
    4: (176, 120), 5: (1024, 768), 6: (1280, 720), 7: (1280, 800),
    8: (1280, 1024), 9: (1366, 768), 10: (1400, 1050), 11: (1400, 900),
    12: (1600, 900), 13: (1600, 1200), 14: (1680, 1050), 15: (1920, 1080),
    16: (1920, 1200), 17: (2048, 1152), 18: (1280, 960), 19: (960, 540),
    20: (800, 600), 21: (640, 360), 22: (1280, 960), 23: (480, 270),
    24: (480, 256), 25: (320, 180), 26: (320, 240), 27: (854, 480),
    28: (640, 480), 29: (640, 352), 30: (2560, 1600), 31: (1280, 960),
    32: (2048, 1536), 33: (512, 384), 34: (2304, 1296), 35: (1152, 648),
    36: (768, 432), 37: (2512, 1520), 38: (1536, 1536), 39: (1024, 576),
    40: (928, 512), 41: (2560, 1440), 42: (896, 512), 43: (720, 416),
    44: (1280, 720), 45: (2560, 1944), 46: (1290, 960), 47: (1280, 960),
    48: (1280, 720), 49: (1920, 1080), 50: (3072, 2048), 51: (3840, 2160),
    52: (3072, 1728), 53: (2592, 1944), 54: (2560, 1920), 55: (1440, 1080),
    56: (896, 672), 57: (4096, 3072), 58: (848, 480), 59: (896, 504),
    60: (4096, 2784), 61: (4512, 2512), 62: (4608, 1728), 63: (1536, 672),
    64: (4960, 1408), 65: (1536, 512), 66: (4608, 1296), 67: (4096, 1536),
    68: (4096, 2512), 69: (1536, 576), 70: (1536, 432), 71: (2560, 2560),
    72: (2048, 2048), 73: (1024, 1024), 74: (3200, 3200), 75: (2688, 1520),
    76: (2880, 1620), 77: (2880, 1616), 78: (7680, 2160), 79: (4096, 1152),
    80: (2160, 7680), 81: (2560, 720), 82: (1920, 2560), 83: (480, 640),
    84: (672, 896), 85: (5120, 1552), 86: (4096, 1248), 87: (1920, 576)
}
```

## File size

The last group of hex digits is simply the size of the file.

# Method and data sources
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

"recorder" loads **libStorageFileManager.so**
Thankfully they left some symbols in. `CSfmMp4RecFile::Build_file_name`, `CSfmMp4RecFile::Print_file_attr` and others are very interesting.

2 encoder types (H264 and H265)


# Filename structure for Reolink Home Hub

```
"/mnt/sda/<UID>-<NAME>/Mp4Record/2024-08-27/RecM02_DST20240827_090302_090334_0_800_800_033C820000_61B6F0.mp4"

First I thought the last 6 chars would be the tags so I made a list of those tags for diffrent events:

21DCCD - 001000011101110011001101 - pet + person
182721 - 000110000010011100100001 - person
18DF13 - 000110001101111100010011 - motion + person
188FF9 - 000110001000111111111001 - pet
17DD6E - 000101111101110101101110 - pet
156701 - 000101010110011100000001 - motion
1F25E5 - 000111110010010111100101 - motion
RecC02_DST20240623_163915_163926_0_380_200_033C800000_8655E.mp4
RecE02_DST20240623_163915_163925_0_780_438_033C820000_F6362.mp4
RecM02_DST20240623_163915_163924_0_F00_870_033C820000_34B93A.mp4
RecS02_DST20240623_163915_163924_0_380_200_033C800000_7EB2A.mp4

```

Let's look at libStorageFileManager.so from the home hub firmware

After end time is animal type.

What follows is the resolution W and H.
Then two hex values

| stream type | len_index | version | date | start time | end time | animal type | width | height | attributes | filesize |
|-|-|-|-|-|-|-|-|-|-|-|
| C | 0| 2 | DST20240812 | 183729 | 183802 | 0 | 380 | 200 | 033C800000 | 8655E |

## Valid attributes for Reolink home hub

Files have a few more attributes than cameras, but the defines are the same.

| Name | Hex Value | Specific to Hub (vs. camera) |
|------|-----------|-----|
| ATTR_UID | 1 | 
| ATTR_HAS_STREAM_TYPE | 2 |
| ATTR_HAS_ENCODER_TYPE | 4 |
| ATTR_HAS_LEN_INDEX | 8 |
| ATTR_HAS_DATE | 10 |
| ATTR_HAS_START_TIME | 20 |
| ATTR_HAS_END_TIME | 40 |
| ATTR_HAS_DST | 80 |
| ATTR_TV_SYSTEM | 100 |
| ATTR_HAS_RESOLUTION | 200 |
| ATTR_HAS_FRAMERATE | 400 |
| ATTR_HAS_AUDIO | 800 |
| ATTR_HAS_AI | 1000 |
| ATTR_HAS_STORAGETYPE | 2000 |
| ATTR_HAS_VERSION | 4000 |
| ATTR_HAS_DIRECTORY | 8000 |
| ATTR_HAS_NAME | 10000 |
| ATTR_HAS_SIZE | 20000 |
| ATTR_HAS_SCHEDULE_RECORD | 40000 |
| ATTR_HAS_MOTIONDETECTION_RECORD | 80000 |
| ATTR_HAS_RF_RECORD | 100000 |
| ATTR_HAS_AI_OTHER | 200000 |
| ATTR_HAS_DOORBELL_RECORD | 400000 |
| ATTR_HAS_PICTURE_LAYOUT | 800000 |✓|
| ATTR_HAS_ANIMAL_TYPE | 1000000 |✓|
| ATTR_HAS_FILE_TYPE | 2000000 |✓|
| ATTR_HAS_PACKAGE_DELIVERED | 4000000 |✓|
| ATTR_HAS_PACKAGE_TAKENAWAY | 8000000 |✓|
| ATTR_HAS_PACKAGEEVENT | 10000000 |✓|
| ATTR_HAS_UPLOADFLAG | 20000000 |✓|

## Version

There are different possible versions.
```
   if (gSfm_storage_task == 1) 
     Use CSfmMp4RecFile::m_latest_version_hb  = 2
   else 
     Use  CSfmMp4RecFile::m_latest_version = 8
```
Plus of course if the file attributes specify a version directly (?).

## Animal type

4 byte integer. There is a build animal type string function, but I do not know what animal types are recognized.
Value was 0 in the examples given to me.

## Hex1
### First character
**0**33C800000

0, or can be the "animal type string" build from the animal type integer described above.

| animal type flag  | then add this letter |
| - |-|
| 0x1 | S |
| 0x2 | B |
| 0x4 | b |
| 0x8 | F |
| 0x10 | D |
| 0x20 | R |
| 0x40 | T |
| 0x80 | W |

No idea what they stand for.

### The rest is a hex attribute string. 

There are three possibilities: version 2, v6 and v7.
v6 and v7 correspond to version tags (in the filename) of 0 and 1, respectively. I have not seen them and therefore could not test them.
The examples given to me were all version 2.

```
    flags_mapping_v7 = {          
        'resolution_index': (31, 7),          
        'tv_system': (30, 1),          
        'framerate': (23, 7),          
        'audio_index': (21, 2),          
        'ai_pd': (20, 1),  # person detection          
        'ai_fd': (19, 1),  # face detection          
        'ai_vd': (18, 1),  # vehicle detection          
        'ai_ad': (17, 1),  # animal detection          
        'encoder_type_index': (15, 2),          
        'is_schedule_record': (14, 1),          
        'is_motion_record': (13, 1),          
        'is_rf_record': (12, 1),          
        'is_doorbell_record': (11, 1),          
        'is_ai_other_record': (10, 1),          
        'picture_layout_index': (3, 7),          
        'package_delivered': (2, 1),          
        'package_takenaway': (1, 1),          
        'package_event': (0, 1)          
    }          
         

    flags_mapping_v6 = {  
        'resolution_index': (30, 7),  
        'tv_system': (29, 1),  
        'framerate': (22, 7),    
        'audio_index': (20, 2),  
        'ai_pd': (19, 1),  # person detection  
        'ai_fd': (18, 1),  # face detection     
        'ai_vd': (17, 1),  # vehicle detection  
        'ai_ad': (16, 1),  # animal detection  
        'encoder_type_index': (14, 2),  
        'is_schedule_record': (13, 1),  
        'is_motion_record': (12, 1),  
        'is_rf_record': (11, 1),  
        'is_doorbell_record': (10, 1),  
        'is_ai_other_record': (9, 1),    
        'picture_layout_index': (2, 7),  
        'package_delivered': (1, 1),  
        'package_takenaway': (0, 1),  
    }  

flags_mapping_v2 = {
        'resolution_index': (32,    7),
        'tv_system': (31,           1),
        'framerate': (24,           7),
        'audio_index': (22,         2),
        'ai_pd': (21,               1),  # person detection
        'ai_fd': (20,               1),  # face detection
        'ai_vd': (19,               1),  # vehicle detection
        'ai_ad' : (18 ,             1),
        'ai_other' : (16,           2), 
        'encoder_type_index': (15,  1),
        'is_schedule_record' : (14, 1),
        'is_motion_record': (13,    1),
        'is_rf_record': (12,        1),
        'is_doorbell_record': (11,  1),
        'picture_layout_index': (4, 7),
        'package_delivered' : (3,   1),
        'package_takenaway': (2,    1),
        'package_event' : (1,       1),
        'upload_flag' : (0,         1),
}


def decode_hex_to_flags(hex_value):  
    hex_value = int(hex_value, 16)  
    flag_values = {}  
  
    for flag, (bit_position, bit_size) in flags_mapping.items():  
        mask = ((1 << bit_size) - 1) << bit_position  
        flag_values[flag] = (hex_value & mask) >> bit_position  
  
    return flag_values  
```

```
In [19]: decode_hex_to_flags('033C800000')
Out[19]: 
{'resolution_index': 3,
 'tv_system': 0,
 'framerate': 60,
 'audio_index': 2,
 'ai_pd': 0,
 'ai_fd': 0,
 'ai_vd': 0,
 'ai_ad': 0,
 'ai_other': 0,
 'encoder_type_index': 0,
 'is_schedule_record': 0,
 'is_motion_record': 0,
 'is_rf_record': 0,
 'is_doorbell_record': 0,
 'picture_layout_index': 0,
 'package_delivered': 0,
 'package_takenaway': 0,
 'package_event': 0,
 'upload_flag': 0}

In [20]: decode_hex_to_flags('033C820000')
Out[20]: 
{'resolution_index': 3,
 'tv_system': 0,
 'framerate': 60,
 'audio_index': 2,
 'ai_pd': 0,
 'ai_fd': 0,
 'ai_vd': 0,
 'ai_ad': 0,
 'ai_other': 2,
 'encoder_type_index': 0,
 'is_schedule_record': 0,
 'is_motion_record': 0,
 'is_rf_record': 0,
 'is_doorbell_record': 0,
 'picture_layout_index': 0,
 'package_delivered': 0,
 'package_takenaway': 0,
 'package_event': 0,
 'upload_flag': 0}

```


# RE ideas

- figure out the audio table (what for?)
- figure out the full/real API
- what does the "action" value for "Search" mean? reolinkapipy uses 1 but the PDF says 0
- can we delete files remotely
- confirm that Search cannot span more than one day
- security holes? e.g. enable SSH remotely or serve files directly via HTTP...