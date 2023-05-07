 
![](https://github.com/SteveJustin1963/tec-EYE/blob/master/pics/pinout1.png)
![](https://github.com/SteveJustin1963/tec-EYE/blob/master/pics/CCD.jpg)
![image](https://user-images.githubusercontent.com/58069246/212500085-2060f0c6-c37e-4ae9-bb69-3b08d08ecb71.png)


The ADNS-2610 is an optical mouse sensor chip and it is designed to track the movement of a surface, and it can be used to capture basic images with very limited resolution and image quality compared to a typical camera. The ADNS-2610 sensor is based on optical navigation technology and (performs cross-correlation image processing in order to estimate movements on the X,Y plane), which measures changes in position by optically acquiring `sequential surface images (frames)` and mathematically determining the `direction and magnitude` of movement. It is designed to track movement rather than capturing still images, it would require additional hardware and software modifications to repurpose the ADNS2610 as a camera.

## other optical mouse sensor chips 
that compare to the ADNS2620, some of them are:
- ADNS-3050: A high-performance optical mouse sensor that offers a resolution of up to 2000 cpi and a frame rate of up to 2000 fps. It also features a larger sensor area and a built-in motion processor.
- ADNS-5020: A high-resolution optical mouse sensor that offers a resolution of up to 6500 cpi and a frame rate of up to 1000 fps.
- ADNS-7020: A high-performance optical mouse sensor that offers a resolution of up to 12000 cpi and a frame rate of up to 1000 fps. It also features a built-in motion processor and a small form factor.
- ADNS-9800: A high-performance laser mouse sensor that offers a resolution of up to 8200 cpi and a frame rate of up to 12000 fps. It also features a built-in motion processor and a small form factor.
- PMW3389: A high-performance gaming mouse sensor that offers a resolution of up to 16000 cpi and a frame rate of up to 12000 fps. It also features a built-in motion processor and a small form factor.

All of the above chips are comparable to the ADNS2620 in terms of resolution, frame rate and other features, but are generally more advanced and expensive.

##  iterate
- For vision perhaps we want to recognise, edges, tone, changes between pixels and apply this to AI or motor control. 
- the 2610 has some embedded DSP cct to process depth and speed. this feature has been exploited in some drone projects, investigate and apply
- DIY Microscopy with the Optical Mouse Lens, also a drop of water on the lense cover of say iphone or ipad
- repurpose the micro prisms


##  Ref
- http://codinglab.blogspot.com/2009/06/nintendods-uses-optical-mouse-as-camera.html
- https://alumni.media.mit.edu/~mellis/
- https://blog.kitware.com/diy-microscopy-optical-mouse-lens-ipad/
- https://en.wikipedia.org/wiki/Odometry
- https://github.com/Tom101222/Adns-3050-Optical-Sensor
- https://hackaday.com/2009/06/05/ds-optical-mouse-camera/
- https://hackaday.com/2013/04/03/adding-an-optical-mouse-sensor-to-an-autonomous-vehicle/
- https://hackaday.com/2016/11/21/diy-optical-sensor-breakout-board-makes-diy-optical-mouse/
- https://link.springer.com/chapter/10.1007/978-3-540-89393-6_9
- https://www.homofaciens.de/technics-base-circuits-computer-mouse_en.htm
- https://www.sparkfun.com/products/retired/10026
- https://www.youtube.com/watch?v=smxNdfO1eBw
- seach for camera module in https://www.aliexpress.com, some for under $2 !
- https://github.com/Leoneq/adns2610

