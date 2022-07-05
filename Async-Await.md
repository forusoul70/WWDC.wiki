### Session title
Meet Swift Async Algorithms (WWDC 2022 https://developer.apple.com/videos/play/wwdc2022/110355/). 


Swift concurrency: Behind the scenes (WWDC 2021 https://developer.apple.com/videos/play/wwdc2021/10254/)

  
### 서버에서 썸네일을 받아 ui 로 그리는 작업을 생각해보자
1. 순서
- 서버에서 이미지 데이터를 받아옴
- 받은 데이터를 view 의 크기에 받게 이미지를 decoding
- view 에 이미지를 전달 
- callstak 상으로 fetchThumbnail -> prepareThumbnail

2. 그외 신경써야하는 것 
- 각 스텝별로 에러 처리

### synchronous vs asynchronous (by complete handler)
<img width="780" alt="스크린샷 2022-06-27 오후 12 38 07" src="https://user-images.githubusercontent.com/10733969/175855502-9ff3be23-219b-47e5-a8e5-3291f92e2289.png">

### asynchronous (by complete handler) 의 문제점

<img width="680" alt="스크린샷 2022-06-27 오후 12 42 01" src="https://user-images.githubusercontent.com/10733969/175855858-35781350-1052-4df5-a850-eb08215ebd1f.png">

<img width="680" alt="스크린샷 2022-06-27 오후 12 54 01" src="https://user-images.githubusercontent.com/10733969/175856833-e0c9e518-72f4-435c-bd5a-92fb25845c99.png">


### async/wait
<img width="680" alt="스크린샷 2022-06-27 오후 1 03 22" src="https://user-images.githubusercontent.com/10733969/175857677-38b29008-9f19-41c5-9b96-861c27eae652.png">
<img width="771" alt="스크린샷 2022-06-27 오후 1 08 42" src="https://user-images.githubusercontent.com/10733969/175858243-be5d5159-b1b3-4916-91df-b8d1206bfc2d.png">
<img width="680" alt="스크린샷 2022-06-27 오후 1 05 27" src="https://user-images.githubusercontent.com/10733969/175857972-630dba3a-09ae-421f-8cfb-beba0291ba46.png">

### What's new in WWDC 2022

![ezgif-3-13cd60fd5d](https://user-images.githubusercontent.com/10733969/177231102-5727f6a2-84f0-4627-a84a-414d7d71624f.gif)

![ezgif-3-878296431f](https://user-images.githubusercontent.com/10733969/177231295-5a3e19d6-05e2-4c41-906d-94720fa9b7ee.gif)




### 성능 관점에서 볼때
1. GCD thread explosion
<img width="716" alt="스크린샷 2022-06-27 오후 1 57 23" src="https://user-images.githubusercontent.com/10733969/175863104-8b5d626c-8573-4308-a3fd-ab747f17ca72.png">
<img width="860" alt="스크린샷 2022-06-27 오후 1 52 58" src="https://user-images.githubusercontent.com/10733969/175862660-082020ef-ba6d-4f98-8a4c-ae3d986d0077.png">
<img width="860" alt="스크린샷 2022-06-27 오후 1 55 34" src="https://user-images.githubusercontent.com/10733969/175862905-e4a62d16-3258-406a-9cc5-80409a4f445c.png">
   
    
### Now you might ask, what's so bad about having a lot of threads in our application?
1. 메모리
<img width="860" alt="스크린샷 2022-06-27 오후 2 08 08" src="https://user-images.githubusercontent.com/10733969/175864264-45929695-07cd-4a86-b719-ab82eaecd0ed.png">

2. 스케줄링
<img width="860" alt="스크린샷 2022-06-27 오후 2 14 14" src="https://user-images.githubusercontent.com/10733969/175864800-f6096db0-e59c-4d88-88c4-980707b51d82.png">


### async/await 의 접근법
<img width="860" alt="스크린샷 2022-06-27 오후 2 17 34" src="https://user-images.githubusercontent.com/10733969/175865518-c96c61fc-8b76-41bd-8242-f8f7329ff61e.png">

### How Make it possible ?
![스크린샷 2022-07-04 오전 11 01 32](https://user-images.githubusercontent.com/10733969/177068814-a4501a34-8ff2-4894-88e5-5c8d38d3b6a4.png)
![스크린샷 2022-07-04 오전 11 03 01](https://user-images.githubusercontent.com/10733969/177068928-d76a34ef-b5e2-4d2f-8c87-8e1016cced13.png)
![스크린샷 2022-07-04 오전 11 03 52](https://user-images.githubusercontent.com/10733969/177069011-8b0f72a5-1b98-4cb8-a8a7-fd1d72952eb5.png)
![스크린샷 2022-07-04 오전 11 05 57](https://user-images.githubusercontent.com/10733969/177069154-c17a4e4b-7547-4d7b-9ea2-8922257b529a.png)

