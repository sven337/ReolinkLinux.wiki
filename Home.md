# Welcome to the ReolinkLinux wiki!
**Making Reolink stuff suck less on Linux.**

* HomeAssistant integration works but has limitations.
* Official Windows client does not run through Wine at all
* Web interface is not able to stream high-res H.265 videos, and its video browser sucks
* Mobile app has a good video browser, but I don't want to use my phone

# Reolink Video Review GUI

[https://github.com/ReolinkCameraAPI/reolinkapipy](https://github.com/ReolinkCameraAPI/reolinkapipy) exposes Python bindings of the API
I used that to implement a GUI https://github.com/ReolinkCameraAPI/reolinkapipy/pull/77

![rvrg](https://github.com/user-attachments/assets/8fca87c6-7ed9-4b9a-88c0-403851b94471)


This Python program is a graphical user interface designed for reviewing and managing video files from Reolink security cameras. It provides a convenient way to browse, play, and analyze recorded video footage.

## Features

1. **Video File Management**
   - Connects to a Reolink camera to retrieve video files of the past day
   - Allows manual addition of video files through a file dialog
   - Displays video files in a sortable table with detailed information

2. **Video Playback**
   - Built-in video player with play/pause functionality
   - Seek bar for easy navigation within videos, defaults to seeking 5s in the video
   - Adjustable playback speed (0.5x to 3.0x), defaults to 2x
   - Option to open videos in external MPV player

3. **Video Information Display**
   - Shows start date/time, end time, and channel for each video
   - Indicates trigger types (person, vehicle, pet, motion, scheduled)

4. **Asynchronous Download Management**
   - Automatically and asychronously downloads video files from the camera
   - Shows download status (queued, downloading, completed) in the UI
   - Handles existing files to avoid unnecessary downloads

5. **Configuration**
   - Reads camera connection details from camera.cfg

## Intended Use Case

This application is designed for Linux users of Reolink security cameras who need to efficiently review recorded footage from their cameras and quickly identify and play specific video segments based on time or trigger type.

## Dependencies

The application relies on several Python libraries and modules:

- PyQt6 for the graphical user interface
- [reolinkapipy](https://github.com/ReolinkCameraAPI/reolinkapipy) for communicating with Reolink cameras
- Standard Python libraries

## Usage

To use the application:

1. Set up the `camera.cfg` file:
```
[camera]
ip=192.168.1.100
username=admin
password=your_password_here
video_storage_dir=/tmp
```

2. Run the script, which will connect to the camera and retrieve motion events for the past 24h
3. Use the GUI to browse, sort, and play video files
4. Optionally, add more video files using the "Open Videos" button

## Future work ideas

- custom date searches instead of hardcoded 24h
- make channel 1 visually subordinate to channel 0
- expose missing flags in the UI (doorbell, rf trigger)
- support loading file characteristics from a text file instead of having to have the real video on disk
- support comments/annotation (such as a "interesting" checkbox saved in the text file)
- ... 
