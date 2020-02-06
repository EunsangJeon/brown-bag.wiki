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
이러한 Cache invalidation은 cache memory가 유한하다는 이유 때문에 중요하다.  
(TTL 때문에 만료가 됐든, 메모리가 다 차서 최근 쿼리된 데이터로 대체되었든 찾고자 하는 캐쉬가 hit 하지 못할 수 있음)  
그렇기 떄문에 일반적으로 캐쉬된 데이터에 접근할 때에는 없을 수도 있다는 에외를 항상 유념해야 한다.  
  
### Warming Up a Cold Cache  
  
cache서버를 한 곳에서 다른 곳으로 옮겼다고 생각해보자.  
만약 한 번에 옮긴다면, cache가 되어있지 않기 때문에 원격 db나 api등 원래 데이터가 있는 곳으로 트래픽이 몰릴 것이다.  
그것을 막기위해 cache를 도입했을 것이기 때문에 이것을 피하는 것이 바람직한 상황일 것임은 분명하다.  
  
### Check And Set  
  
사실 이렇게 쓰는 케이스가 많은지 잘 모르겠지만(여기서는 캐쉬를 사용한 누적 사용자의 수라고 나타나있기는 함)  
def on_visit(client):  
&nbsp; &nbsp; result = client.get('visitors')  
&nbsp; &nbsp; if result is None:  
&nbsp; &nbsp; &nbsp; &nbsp; result = 1  
&nbsp; &nbsp; else:  
&nbsp; &nbsp; &nbsp; &nbsp; result += 1  
&nbsp; &nbsp; client.set('visitors', result)  
  
위의 방식으로 몇번 cache가 call됐는지를 계산하면 안된다.  
아직 업데이트가 안된 cache를 다른 프로세스에서 사용하는 경욱 발생할 수 있다.  
따라서 아래처럼 CAS operation을 사용해야 한다.  
  
def on_visit(client):  
&nbsp; &nbsp; while True:  
&nbsp; &nbsp; &nbsp; &nbsp; result, cas = client.gets('visitors')  
&nbsp; &nbsp; &nbsp; &nbsp; if result is None:  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; result = 1  
&nbsp; &nbsp; &nbsp; &nbsp; else:  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; result += 1  
&nbsp; &nbsp; &nbsp; &nbsp; if client.cas('visitors', result, cas):  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; break  
  
