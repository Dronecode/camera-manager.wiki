# Extending Camera Streaming Daemon
## Create a Custom Video Stream
StreamManager class keeps a list of Stream elements, each one representing a single available video stream. These Stream objects are used by AvahiPublisher and RTSPServer classes to perform the advertisement and streaming. Camera Streaming Daemon only provides a single implementation for the Stream abstract class, using V4l, but it is not hard to create a custom implementation for a video stream not using V4l.

All that is necessary to do is to implement Stream methods get_path, get_name and get_gstreamer_pipeline and add the new stream object to the StreamManager stream list using the add_stream method. Optionally method get_formats can be implemented, to add support for multiple formats and frame sizes.

In the [samples directory](https://github.com/01org/camera-streaming-daemon/tree/master/samples) there is one [sample](https://github.com/01org/camera-streaming-daemon/blob/master/samples/stream_custom.cpp) of a dummy implementation of the stream abstract class and a [main](https://github.com/01org/camera-streaming-daemon/blob/master/samples/main_sample_custom.cpp) file using it. It is a good starting point to extend the Camera Streaming Daemon capabilities.

