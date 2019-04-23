CIDR and Subnetting  
http://www.itgeared.com/articles/1347-cidr-and-subnetting-tutorial/

- Class A, B, C

Class A는 0.0.0.0 ~ 127.255.255.255 까지. Network 8bit, Host 24 bit.  
Class B는 10.0.0.0 ~ 191.255.255.255 까지. Network 16bit, Host 16 bit.  
Class C는 192.0.0.0 ~ 223.255.255.255 까지. Network 24bit, Host 8 bit.  
일부 ip들은 예약되어 사용되어진다.  
인터넷 초창기에는 이 규칙에 의거해 네트워크가 구성되었으나 ip가 낭비되고 있다는 지적이 나오게 된다.(실제로도 부족)  
이유는 네트워크 비트를 8, 16, 24로 딱딱 나누고 있기 때문.

- CIDR(Classless Inter-Domain Routing)

CIDR는 이러한 ip의 낭비를 해결하기 위해 등장한 개념.  
네트워크 비트를 얼마나 할당할지를 아이피 맨 끝에 /n(n은 31이하의 자연수) 로 표기할 수 있다.  
예를 들어 192.168.1.0/24 이라는 CIDR표기는  
이 ip에서 앞의 24비트가 네트워크, 뒤의 5비트가 호스트 부분이며
만약 ISP provider가 나에게 이만큼 대역을 할당해주면 나는 2^8-2(254) 개의 ip를 사용할 수 있음을 알 수 있다.

- Subnetting