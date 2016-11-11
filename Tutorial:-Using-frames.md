## Requirements
You should have completed [Getting Started](Getting-Started).

## Capture Callbacks
Before starting your FrameGrabber, you should specify a CaptureCallback. Every time the FrameGrabber gets a frame available for processing, it will invoke the `nextFrame(VideoFrame)` method on your callback.