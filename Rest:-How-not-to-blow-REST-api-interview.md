# 어떻게 REST API를 설명할 것인가?  
> https://medium.com/future-vision/the-principles-of-rest-6b00deac91b3  
  
## 일단, REST가 뭔데?  
  
* Representational State: 서버나 DB에서 가져오는 대상의 현재의 상태  
* Transfer: 전송 ㅋㅋ  
  
## REST API의 5가지 원칙  
  
* Contract first approach / Uniform Resource identifiers: 하나의 주소에서는 하나의 대상을 가져와야한다.  
e.g. 만약 /products/v1/laptop/samsung/notepen 에 접근한다면 항상 삼성 노트펜 노트북에 대한 정보를 줘야한다는 것이다.  
Tip) 왠만한 웹사이트들은 developer.xxx.xx/를 통해 API를 제공한다고 한다.  
* Statelessness: API는 자신 서버나 DB의 object들의 state는 관리할 수 있지만,  
그 object를 내려주는 대상인 client에 대한 state를 관리하면 안된다.    
* Client-Server model: 문자 그대로.  
* Caching: 이것도. ㅋㅋ.    
* Layered architecture: 보통은 데이터저장소 -> 서버 -> API Gateway 등의 단계로 layer를 두고 서비스가 제공된다.    