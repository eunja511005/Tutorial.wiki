# 이클립스 실행
![image](https://user-images.githubusercontent.com/118089135/201506576-908b6992-30d2-4b16-83dd-5516c939e573.png)
---
![image](https://user-images.githubusercontent.com/118089135/201506590-4e44d1a8-cbb4-40cf-a32e-ffda27a05461.png)
---
---
# 초기 프로젝트 열기
![image](https://user-images.githubusercontent.com/118089135/201506623-b0472fec-5381-4db0-9af5-724670eea7a4.png)
---
![image](https://user-images.githubusercontent.com/118089135/201506648-6dea53ee-acb8-42b1-874e-073ef17eabc8.png)
---
### 아래와 같이 maven 자동 실행 됨
![image](https://user-images.githubusercontent.com/118089135/201506668-2c0a1cb0-e26a-4b9f-a02f-332d1e673cb2.png)
---
---
# 초기 프로젝트 실행
![image](https://user-images.githubusercontent.com/118089135/201506771-068ef8f3-db5c-4e37-bc76-f071289a74bd.png)
---
![image](https://user-images.githubusercontent.com/118089135/201506792-e2a9dd28-89b1-4e74-a13f-7659f15da85e.png)
---
![image](https://user-images.githubusercontent.com/118089135/201506822-9da6c194-714d-4ad5-9dbf-7119c2ab2167.png)
---
![image](https://user-images.githubusercontent.com/118089135/201506834-58f66950-43bd-4299-a3f8-0bfee2537e4c.png)
---
![image](https://user-images.githubusercontent.com/118089135/201506996-bd7a2384-5485-4994-af27-2743735acec4.png)
---
---
# Hello World 실행
```
package com.eun.tutorial.controller;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class MainController {
	
	@RequestMapping
	public String helloWorld() {
		return "Hello World!!";
	}

}
```
![image](https://user-images.githubusercontent.com/118089135/201507027-020b2fc7-4781-4a14-aa61-20f2e27b908b.png)

