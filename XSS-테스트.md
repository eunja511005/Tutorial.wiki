### Board 메뉴
```
  - 제목에서 아래 내용 입력 하면 Board 리스트 화면 이동시 alert 창 뜸
  - 본문에 입력하면 써머노트에서 막아 주는 거 같음
```
```
<script>alert('1')</script>
<script>alert(document.cookie)</script>
<body onload=alert('something')>;
<b onmouseover=alert('XSS testing!')></b>
```
![image](https://user-images.githubusercontent.com/118089135/235283092-4bb1cd3d-7e88-4fe2-8fda-b67293e7986d.png)

### form 태그에서도 자동으로 막아 주나?
![image](https://user-images.githubusercontent.com/118089135/235283269-920aad5e-0f88-49af-880c-0610aac2aa26.png)
