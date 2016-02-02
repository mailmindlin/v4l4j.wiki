### Requirements
When you start this tutorial, it is assumed that you have already completed [Installation](Installation).

### Initializing the Video Device
All interaction with the webcam or other video source is done through the `VideoDevice` object. To connect to a camera, use
    VideoDevice device = new VideoDevice("/dev/video0");
If your device is not at `/dev/video0`, replace it with the path to the camera.

From the VideoDevice, you can:
 - detect the supported resolutions and framerates with a `DeviceInfo` object
 - access its controls with a `ControlList`
 - capture video with a `FrameGrabber`
 - control whatever tuners the device may have with a `TunerList`

### Gathering Resolution & Framerate Information
Now that you have your VideoDevice, it's time to figure out what resolutions are supported, and at what framerates. To do this, you must first get a `DeviceInfo` object:
    DeviceInfo info = device.getDeviceInfo();
From the `DeviceInfo` object, you can get many different attributes about the device, but first, we should to find out what formats are supported by the device:
    ImageFormatList formats = info.getFormatList();

    
