# Python + Memcached: Efficient Caching in Distributed Applications  
> https://realpython.com/python-memcache-efficient-caching/  
  
(Python)어플리케이션을 짤 때 caching은 중요하다. Python은 built-in 같은 내장 cache를 제공하지만,  
local python process에 제한되어 있다는 한계를 가진다.  
cache된 내용을 네트워크로 공유해야하거나 하는 대형 application에는 내장 모듈만으로는 부족하다.  
오늘날에는 다양한 redis, memcached 같은 다양한 cache 옵션들이 있다.  
여기서는 memcached 이용할 것임.  

### Memcached  
  
Memcached는 기본적으로 python에서 제공하는 dictionary와 크게 다르지 않다.(다르긴 하다 ㅋㅋ)  
가장 큰 차이점을 들자면  
  
* Keys와 values는 byte 단위이고  
* Keys와 values 일정 expiration time이 지나면 없어진다.  
  
Key에 value를 assign하는 set과 key로부터 value를 가져오는 get이 기본적으로 쓰인다.  
이걸 python에서 쉽게 쓰기위해서는 pymemcache라는 python library를 사용할 수 있다.  

### 이렇게 간단하다고?  
  
`>>> from pymemcache.client import base`  
`>>> client = base.Client(('localhost', 11211))`  
`>>> client.set('some_key', 'some value')`  
`>>> client.get('some_key')`  

### Automatically Expiring Cached Data  
  
memcached에 데이터를 넣을 때, expiration time을 초 단위로 넣을 수 있다.  
이러한 Cache invalidation은 cache memory가 유한하다는 이유 및 데이터의 유효성 등을 위해 중요하다.  
Cache된 데이터가 살아있는 시간을 TTL이라고 표현한다.  
그렇기 떄문에 일반적으로 캐쉬된 데이터에 접근할 때에는 없을 수도 있다는 에외를 항상 유념해야 한다.