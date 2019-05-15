# Socket Programming in Python  
소켓 프로그래밍 기초
> https://realpython.com/python-sockets/

### Background
* 1971: ARPANET
* 1983: Berkeley sockets(Berkeley Software Distribution (BSD))
* 1990년대 www의 발전으로 소켓 프로그램의 api도 나날이 발전했다. 물론 저수준(low-level)은 옛 모습 그대로 남아있으나.

### TCP Sockets
실습에 사용될 소켓은 TCP 프로토콜을 사용. UDP에 TCP는 아래와 같은 장점을 가진다.
* Reliable: 손실된 패킷이 있다면 재전송
* Has in-order data delivery: 데이터를 받는 입장에서, 데이터를 보낸 곳에서 보낸 순서대로 받을 수 있다.  
  
전체적인 TCP에서의 통신 흐름은 아래와 같다.  
`SERVER............`  
`..................`  
`socket............`   
`..|...............`  
`.bind.......CLIENT`   
`..|...............` :server creating listening socket  
`listen......socket`  
`..|............|..`  
`accept.........|..`  
`..|............|..`  
`..|<------>connect` :establishing connection, three-way handshake  
`..|............|..`    
`..|............|..`     
`{recv<-------send}` :client sending data, server receiving data  
`{.|............|.}`  
`{send------->recv}` :server sending data, client receiving data   
`..|............|.}`   
`.recv<-------close` :client sending message  
`..|...............`  
`close.............`  

### Echo Server / Echo Client 

코드를 봅시다.

### 통신중인 프로세스를 확인하고 싶다면?  
* netstat -an  
* lsof -i -n  
  
다양한 옵션이 있으니 이건 시간을 두고 찾아보자.  
  
### localhost(127.0.0.1)?  
  
Loopback interface / Ethernet interface

### 위의 echo 통신의 문제점?

* How do we handle multiple connections concurrently?  
  -> Asynchronous I/O(python 3.4부터 사용), thread 등이 일반적으로 사용  
  -> 이 예제에서는 select()(Selectors 이용)를 사용  
* We need to call send() and recv() until all data is sent or received.  
  -> 오늘 이 시간에는 여기까지는 보지 않을 것입니다. 원문을 참고하세요 :)  

### Multi-Connection Server and Client  
  
코드를 봅시다.  
  
### 그 밖에  
  
* ping 은 host가 죽었는지 살았는지 ICMP 프로토콜을 이용해서 네트워크릍 통해 확인  
* wireshark로 자세하게 통신 과정을 trace 할 수도 있음 (ex: tshark -i lo0 'tcp port 65432')