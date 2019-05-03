# How does IPv4 Subnetting Work?  
https://serverfault.com/questions/49765/how-does-ipv4-subnetting-work/49836  
(Network: CIDR and Subnetting 와 겹치는 부분은 생략했습니다)  
  
### Subnet의 존재 이유
  
IP subnets는 router가 패킷을 적절한 목적지(destination)으로 보내기 위해 존재한다.  
  
### How a Router Works?
  
나는 라우터이고 어떤 패킷이 내부 망에서 192.168.10.2에 전달돼야 한다고 하자.  
나는 두 개의 ehternet과 접해 있다.  
Ethernet0 - 192.168.20.1, subnet mask /24  
(network id는 192.168.20.0 이겠죠?)  
Ethernet1 - 192.168.10.1, subnet mask /24  
(network id는 192.168.20.0 이겠죠?)    
어디로 보내야 할까??  
`11000000.10101000.00001010.00000010`  
`11000000.10101000.00010100.00000000`  
`!!!!!!!!.!!!!!!!!.!!!????!.xxxxxxxx`  
`11000000.10101000.00001010.00000010`  
`11000000.10101000.00001010.00000000`  
`!!!!!!!!.!!!!!!!!.!!!!!!!!.xxxxxxxx`  

### 하지만 모르는 ip로 패킷을 보내야한다면??  
  
나는 라우터이다.  
ethernet 0으로, 192.168.20.13라는 아이가  
192.168.30.46라는 ip로 패킷을 배달해달라고 요청을 하였다. 어떻게 될까??  
->  "Destination network unreachable".  
그런데 전체적으로 보니 아래와 같은 상황이라고 해보자!  
Ethernet0(192.168.20.1/24)| ROUTER A |Ethernet1(192.168.10.1/24)  
Ethernet0(192.168.10.254/24)| ROUTER B |Ethernet1(192.168.30.254/24)  
내 친구 Router B는 network id 192.168.30.0 에 패킷을 보내줄 수 있을 것 같은데??  
-> Router table에 정보를 추가하면 된다! 나는 Router B에게 주면 Router B가 패킷을 전달해 줄 것이니까!  
Network ID: 192.168.30.0 (11000000.10101000.00011110.00000000) - subnet mask /24 - Accessible via 192.168.10.254  

### 와.. 근데 이건 진짜 모르는 IP 인데??  
  
하지만 위의 상황에서 갑자기 라우터인 나한테, 172.16.31.92에 패킷을 전해달라는 부탁이 왔다..  
라우팅 테이블을 뒤져봐도 없어서 192.168.20.254/24 라는 답변을 할 수 밖에 없었다.
-> 인터넷으로 통하는 default gateway  
아까 있었던 Router B라는 친구 외에 Router C라는 친구가 있었다고 하자.  
Ethernet0(10.35.1.1/30)| ROUTER C |Ethernet1(192.168.20.254/24)  
그리고 저 10.35.1.1/30 이 친구가 internet으로 라우팅 하는 방법을 안다면?!  
당연히 "Destination network unreachable" 라고 바로 던지기 보다는 저 친구에게 패킷을 일단 부탁해보면 되지 않을까?  
-> Network ID: 0.0.0.0 (00000000.00000000.00000000.00000000) - subnet mask /0 - Destination router: 192.168.20.254  
-> 0개의 비트가 맞는지 확인???  
-> 이 방법을 통해 최종적으로 192.168.20.254에 패킷 전달을 부탁할 수 있게 된다.  
