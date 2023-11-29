### WWDDC
Direct Access to Video Encoding and Decoding
https://developer.apple.com/wwdc14/513

### Introduction
Hardware encode and decode can improve user experience
- Better performance 
- Increased efficiency 
- Extend battery life

### Case Study
Displaying an H.264 stream in a layer in your application

### Media Interface Focus
<img width="1308" alt="스크린샷 2023-11-29 오전 10 18 31" src="https://github.com/forusoul70/WWDC/assets/10733969/da712bd7-e7fd-4270-a80f-68ad2b233e04">

### The Cast of Characters

<img width="485" alt="스크린샷 2023-11-29 오전 11 31 07" src="https://github.com/forusoul70/WWDC/assets/10733969/700b6906-05f2-41ed-869e-02d37c40d781">

- CVPixelBuffer

<img width="459" alt
="스크린샷 2023-11-29 오전 10 29 18" src="https://github.com/forusoul70/WWDC/assets/10733969/df18c5d7-ddd6-4908-9bef-60f9fa4d2ea9">

- CVPixelBufferPool

<img width="717" alt="스크린샷 2023-11-29 오전 10 34 20" src="https://github.com/forusoul70/WWDC/assets/10733969/effa0bf4-b07a-425a-9d6e-ed930bbd5c48">

- pixelBufferAttributes

<img width="646" alt="스크린샷 2023-11-29 오전 10 43 12" src="https://github.com/forusoul70/WWDC/assets/10733969/3d7e0ff4-866c-4894-b47c-68b124b5b500">

- CMTime

<img width="683" alt="스크린샷 2023-11-29 오전 10 44 48" src="https://github.com/forusoul70/WWDC/assets/10733969/f354c6db-6e9a-4dd3-b534-365fbdc9de73">


- CMBlockBuffer, CMSampleBuffer

<img width="876" alt="스크린샷 2023-11-29 오전 10 55 27" src="https://github.com/forusoul70/WWDC/assets/10733969/15692a2d-be4f-4c4c-b2ec-0dbc68a418b4">

- CMVideoFormatDescription

<img width="663" alt="스크린샷 2023-11-29 오후 12 28 45" src="https://github.com/forusoul70/WWDC/assets/10733969/8fe1b357-95b5-4fb0-a675-765e4b9fdac1">


- CMTime, CMTimeBase
<img width="1362" alt="스크린샷 2023-11-29 오전 10 58 37" src="https://github.com/forusoul70/WWDC/assets/10733969/d7dac2ef-43bb-46f1-a54e-3563e6f2d415">

### Case Overview
<img width="1406" alt="스크린샷 2023-11-29 오전 11 33 17" src="https://github.com/forusoul70/WWDC/assets/10733969/c7d7af81-a36f-4d6e-bd76-bb877645b2bd">


### AVSampleBufferDisplayLayer
- It can take a sequence of compressed frames and display it in a layer inside of your application.

<img width="1320" alt="스크린샷 2023-11-29 오전 11 45 56" src="https://github.com/forusoul70/WWDC/assets/10733969/33acfa56-b8fe-4402-b96b-765810ccc2a2">

### H.246 Syntax
- Interfaces that deal with CMSampleBuffers, Core Media and AVFoundation exclusively want the data packaged in MPEG-4 packaging
<img width="813" alt="스크린샷 2023-11-29 오전 11 53 08" src="https://github.com/forusoul70/WWDC/assets/10733969/b56dc312-4c87-4890-bc2c-9cf7a80b0080">

<img width="1352" alt="스크린샷 2023-11-29 오후 12 27 09" src="https://github.com/forusoul70/WWDC/assets/10733969/81841a8a-6268-4c38-b273-39160a60f3bd">


- Network Abstraction Layer (NAL)

<img width="1227" alt="스크린샷 2023-11-29 오전 11 54 40" src="https://github.com/forusoul70/WWDC/assets/10733969/6958fc06-cef6-4462-9c92-7af62f937f6a">

- Parameter sets: SPS and PPS

 
<img width="1286" alt="스크린샷 2023-11-29 오전 11 59 47" src="https://github.com/forusoul70/WWDC/assets/10733969/8cc36dfb-4779-444e-ba11-e164d0a63759">


- Building a CMSampleBuffer

<img width="1111" alt="스크린샷 2023-11-29 오후 12 25 03" src="https://github.com/forusoul70/WWDC/assets/10733969/d7ce1101-09fc-4901-8e4d-f0e7119efa0d">

<img width="1387" alt="스크린샷 2023-11-29 오후 12 26 11" src="https://github.com/forusoul70/WWDC/assets/10733969/d01bc80d-58ed-4523-a76d-0c990b60fca7">

- AVSampleBufferDisplayLayer and Time

<img width="1286" alt="스크린샷 2023-11-29 오후 12 31 34" src="https://github.com/forusoul70/WWDC/assets/10733969/f16e98bc-6f5e-476f-a666-3353d2f60a82">

- Feeding AVSampleBufferDisplayLayer

<img width="1241" alt="스크린샷 2023-11-29 오후 12 32 17" src="https://github.com/forusoul70/WWDC/assets/10733969/acdc7736-33a3-4ee8-bc01-1256b675be8b">


<img width="1390" alt="스크린샷 2023-11-29 오후 12 32 45" src="https://github.com/forusoul70/WWDC/assets/10733969/69a55e27-e183-4c81-89f8-3759d381145f">






