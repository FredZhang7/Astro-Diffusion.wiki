This wiki page explains the video settings in `DroneArgs` for generating videos from a drone's perspective.

<br>

### CFG Increase (float)
Classifier Free Guidance scale increase for image-to-image generations

Examples include `1.5` and `2`

<br>

### Blend Strength (int)
Strength of image blending between frames

Examples include `30` and `40`

<br>

### Zoom Factor (str)
Can be a number or a function of the frame number

Examples include `"1.01"` and `"abs(sin(t))+0.01"`

<br>

### Zoom Mode (str)
The direction in which the image is zoomed in

Options include `"top-left"`, `"top-right"`, `"bottom-left"`, `"bottom-right"`, `"mid-left"`, `"mid-right"`, `"top-mid"`, `"bottom-mid"`, and `"random"`

<br>

### Fly Mode (str)
Signals the drone to fly in a certain direction before colliding with large obstacles

Options include `"over"`, `"under"`, `"left"`, `"right"`, and `"random"`

<br>

### Fly Skip (int)
The number of frames that the drone continues to avoid large obstacles

Examples include `32` and `40`

<br>

### BBox Thres (float)
The accuracy of object recognition in the video

Examples include `0.9` and `0.95`

<br>

### Area Thres (int)
The size of objects considered large by the drone

Examples include `10000` pixels squared

<br>

### FPS (int)
The rate at which frames are displayed

Examples include `16` and `20`

<br>

### Superres Seconds (float)
The frequency at which super resolution is applied to a video frame

Examples include `1` and `1.2` seconds

<br>

### Superres Method (str)
The name of the super resolution model to be used

Options include `"R-ESRGAN General 4x V3"`, `"R-ESRGAN General WDN 4x V3"`, `"R-ESRGAN 4x+"`, `"R-ESRGAN 4x+ Anime6B"`, `"R-ESRGAN 2x+"`, `"ESRGAN 4x"`, and `"Swin2SR 4x"`

<br>

### Frames (int)
The total number of frames in the video and should be a multiple of the FPS

Examples include `400` and `2000`