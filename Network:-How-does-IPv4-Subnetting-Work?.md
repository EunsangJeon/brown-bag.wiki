How does IPv4 Subnetting Work?  
https://serverfault.com/questions/49765/how-does-ipv4-subnetting-work/49836  
(Network: CIDR and Subnetting 와 겹치는 부분은 생략했습니다)  
  
- Subnet의 존재 이유
  
IP subnets는 router가 패킷을 적절한 목적지(destination)으로 보내기 위해 존재한다.  
  
- How a Router Works?
  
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

- 하지만 모르는 ip로 패킷을 보내야한다면??  
  
나는 라우터이다.  
ethernet 0으로, 192.168.20.13라는 아이가  
192.168.30.46라는 ip로 패킷을 배달해달라고 요청을 하였다. 어떻게 될까??  
->  "Destination network unreachable".  
`               Interface                      Interface`  
               `Ethernet1                      Ethernet1`  
               `192.168.10.1/24                192.168.30.254/24`  
     `__________  V                  __________  V`  
    `|          | V                 |          | V`  
`----| ROUTER A |------- /// -------| ROUTER B |----`  
  `^ |__________|                 ^ |__________|`  
  `^                              ^`  
`Interface                      Interface`  
`Ethernet0                      Ethernet0`  
`192.168.20.1/24                192.168.10.254/24`  