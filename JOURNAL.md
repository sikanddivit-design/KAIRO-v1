---
title: "KAIRO-v1"
github: "https://github.com/sikanddivit-design/KAIRO-v1"
description: "KAIRO-v1 is a gesture-controlled ducted FPV drone ecosystem with a custom ESP32-S3 flight controller, wearable IMU finger-ring/wrist controller (KAIRO Band), low-latency 5.8GHz FPV headset (KAIRO Visor), and live Ice-Cyan telemetry app (KAIRO Studio). I am building this I feel like creating a drone will be a cool project to do and I can apply my knowledge of Aerospace Engineering in order to create something I'll be able to use to have fun year-round, something that I'll never get bored of."
created_at: "2026-12-07"
total_time: "9h"
---

# December 8, 2026: Designed & routed the PCB Wearable Gesture Control for drone
<!-- fabricate:entry 5525 -->

I started and finished designing plus routing the PCB for the wrist/gesture controller. I ran the DRC and it returned with 0 errors. I wired the Raspberry Pi Pico W (A1), added headers for the 6-axis IMU (J1) and the two finger-ring trigger buttons (J2), threw on a WS2812B Ice-Cyan status LED (D1), and finished it off with a bottom-layer ground pour.

![](https://fabricate.hackclub-assets.com/ea84e201baec3d849db4d95ae8df8bf782c442b79d2d4dffda23b9a76dc0cabd/image-png/Screenshot%202026-12-08%20215229.png)
![](https://fabricate.hackclub-assets.com/22a58e86ba2a0669504b6851e776017094293f010c1f7c0a0ae1e0e46b5e88c7/image-png/Screenshot%202026-12-08%20215546.png)
![](https://fabricate.hackclub-assets.com/836674253f6b73bea1acd749aff5c79b67c0698657fcfd23495e9bb25a8bbee5/image-png/Screenshot%202026-12-08%20215621.png)

**Total time spent: 1h 30m**

# December 11, 2026: Made the CAD for the band (controller)
<!-- fabricate:entry 5935 -->

I imported the PCB for the band that I made last time into Fusion 360 and modeled the enclosure for this. The enclosure was made up of 3 parts which were- Band_Bottom, Band_Top, and Finger_Ring. I built out the bottom tray of the band with cleareance below it for a 1S LiPo battery, side watch-strap lugs, and a micro-USB cutout aligned with the Pico W. I then modeled the gray top/cover with a small 3mm light window over the status LED, front cable notch and the embossed KAIRO-v1 branding. Lastly I made an ergonomic index-finger ring with angled pockets for the two thumb trigger buttons to control the drone.

![](https://fabricate.hackclub-assets.com/5e2e897e4667ad67c998c82453830c76d31dcfefe9714c6e596bf1d6a5403f74/image-png/Screenshot%202026-12-11%20123411.png)
![](https://fabricate.hackclub-assets.com/ce3eee2bea74bc673d5beb4a87e72e698d624f18e76563d3092231df72c82078/image-png/Screenshot%202026-12-11%20123455.png)

**Total time spent: 2h**

# December 12, 2026: Made the CAD for the headset (camera feed viewer)
<!-- fabricate:entry 6090 -->

I modeled the Visor FPV headset assembly in Fusion 360. For this I used a 3-peice design which included- Visor_Front_Shell, Visor_Face_Gasket, and Visor_Light_Bar. The shell for this headset was designed around a 4.3" 800×480 LCD screen and a 55mm-spaced Fresnel lens slot, added side head-strap slots, a top SMA antenna port. To make it feel more custom and less generic, I added a contoured matte-black face gasket with a nose-bridge cutout, and an Ice-Cyan front light bar above the embossed KAIRO-v1 branding.  

![](https://fabricate.hackclub-assets.com/d002ac274711677bef129e73aba656a1bcbe297aeb6e54c92a51f761f072e8ec/image-png/Screenshot%202026-12-12%20180103.png)
![](https://fabricate.hackclub-assets.com/a8b52f2338e9d928685b5254926e97271c1a2dc6bb2be9cf7ebcd13803539368/image-png/Screenshot%202026-12-12%20180115.png)
![](https://fabricate.hackclub-assets.com/2cabff20edf08413ec6b3cba19a742a960b13f53ca200cf94579b7a55f6f88e3/image-png/Screenshot%202026-12-12%20180127.png)
![](https://fabricate.hackclub-assets.com/e9950671ccc03a69ba8dd8b2240902a0906405b648cf6ba2f391ea479db32fd7/image-png/Screenshot%202026-12-12%20180137.png)

**Total time spent: 2h**

# December 13, 2026: Built drone and band firmware plus the KAIRO Studio HUD app
<!-- fabricate:entry 6202 -->

I wrote the firmware for both the wrist controller (kairo_band) and the flight controller (kairo_fc) and built out the web HUD. To design the interface of my app, I took inspiration from DJI's layout and tried to make it more beginner-friendly. In the HUD, I incorporated things such as a live external 5.8GHz FPV camera feed selector, a 3D perspective artificial horizon, a bottom attitude & wrist-heading compass, motor output bars, PID tuning drawer, and a LOG CSV telemetry exporter for testing.

![](https://fabricate.hackclub-assets.com/670e2e80deb685b6a39ed799cd5dd7b8431a125a08a745010b357821c37d23d3/image-png/Screenshot%202026-12-13%20184435.png)

**Total time spent: 3h 30m**
