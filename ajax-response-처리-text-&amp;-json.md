### response text 형태
![image](https://user-images.githubusercontent.com/118089135/233758035-1b2b8fa4-1cff-40e3-b93d-406e0e6d8432.png)
---
![image](https://user-images.githubusercontent.com/118089135/233759851-60b9df80-c42f-45bb-8f46-c94eed1f7cf8.png)


### response json 형태
![image](https://user-images.githubusercontent.com/118089135/233758094-fdfb877a-31ed-488d-a6d5-1da911c038df.png)
---
![image](https://user-images.githubusercontent.com/118089135/233759661-28d86a25-6794-4097-b356-d78d5fc44ede.png)
---
![image](https://user-images.githubusercontent.com/118089135/233759733-361faee7-91f2-4d98-8ad2-ba421e1d1c0f.png)


### 첨부 파일 있을 시
```
processData 란?
기본값은 true다.

ajax 통신을 통해 데이터를 전송할때, 기본적으로 key와 value값을 Query String으로 변환해서 보낸다. 

데이터 값에 따라 (key=value&key=value) 또는 (key:value, key:value) 이런 식으로 보내게되는데,
이때 이 processData가 false로 되어 있으면 Query String으로 설정하지 않는다.

processData는 파일 전송 시에 사용한다고 한다.

그래서 processData를 false하고 데이터를 보낸 후 피들러를 확인해보면 [object object]로 찍힌다.

processData값을 지워서 해결했다.
```