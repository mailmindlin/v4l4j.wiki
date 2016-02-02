### Requirements
When you start this tutorial, it is assumed that you have already completed [Installation](Installation).

### Initializing the Video Device
All interaction with the webcam or other video source is done through the `VideoDevice` object. To connect to a camera, type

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

A VideoDevice has two types of formats:
 - Native formats
   - No guarantees as to whether your preferred format is available on any given `VideoDevice`
   - Faster to read, as no conversion takes place
   - Usually `YUYV` or `MJPEG`
 - Converted formats
   - These are a bit slower, because conversion has to happen (However, I'm working on making it really fast)
   - More standardized (you get to pick what you want, and be secure that you can get it).
   - Includes `MJPEG`, `RGB`, `YUV`, `BGR`, `YVU`

To print out all the native formats:

    for (ImageFormat format : formats.getNativeFormats()) {
        System.out.println("Native format: " + format);
        
        ResolutionInfo resolutions = format.getResolutionInfo();
        for (DiscreteResolution resolution : resolutions.getDiscreteResolutions()) {
            System.out.println("Resolution available: " + resolution.getWidth() + "x" + resolution.getHeight());
            
            FrameInterval intervals = resolution.getInterval();
            for (DiscreteInterval interval : intervals.getDiscreteIntervals()) {
                float fps = ((float) interval.getDenom()) / ((float) interval.getNum());
                System.out.println("-> " + fps + " FPS");
            }
        }
    }

Because that was a lot, let's go through it:

First, we loop through the available native formats, and print them. Note that these aren't the only formats that you can use (far from it!), but they are the ones that the video device supports without internal conversion.

    for (ImageFormat format : formats.getNativeFormats()) {
        System.out.println("Native format: " + format);

Now, we loop through all the available resolutions (for the format), and print them as `WIDTHxHEIGHT`.

        ResolutionInfo resolutions = format.getResolutionInfo();
        for (DiscreteResolution resolution : resolutions.getDiscreteResolutions()) {
            System.out.println("Resolution available: " + resolution.getWidth() + "x" + resolution.getHeight());

We end with going through the frame intervals for each resolution. Each discrete interval is represented as a fraction of a second, so an interval for 1 frame per 40ms would be `1/25`. To calculate the FPS, you do the inverse of the interval, so `25/1 = 25 FPS`.

            FrameInterval intervals = resolution.getInterval();
            for (DiscreteInterval interval : intervals.getDiscreteIntervals()) {
                float fps = ((float) interval.getDenom()) / ((float) interval.getNum());
                System.out.println("-> " + fps + " FPS");