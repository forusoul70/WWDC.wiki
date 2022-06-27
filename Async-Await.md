### 서버에서 썸네일을 받아 ui 로 그리는 작업을 생각해보자
1. 순서
- 서버에서 이미지 데이터를 받아옴 (fetchThumbnail)
- 받은 데이터를 view 의 크기에 받게 이미지를 decoding (prepareThumbnail)
- view 에 이미지를 전달 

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





