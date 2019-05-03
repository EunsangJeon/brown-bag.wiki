# INTRO
https://github.com/EunsangJeon/BrownBag/wiki/_new
최근 페이지에서 특정 위치에 Button JSX Object를 놓을 일이 있었는데,
기존에 row, col 이용해서 하는 방식으로는 원하는 모습으로 나오지 않았음.  
(row 와 col에 대한 간단한 설명 https://www.tutorialspoint.com/html/html_layouts.htm)

희원님 조언으로 css를 통해 직접 position을 줄 수 있어서 그걸 소개해 보려고 마음먹게 됨.

### Keyword:  
* html?  
* css?  
* JSX?  
* row & col?  

# HOW DO I DEMONSTRATE?

그런데 또 간단히 내용만 설명하기에는 분량이 짧아서 직접 render된 페이지를 보여주려고  
그나마 익숙한 react 이용하려 했으나.. 80포트가 아니면 굳이 결재를 받아야 하는 애로사항이 있어서  
express를 이용해서 80포트로 간단히 static file hosting하기로 결정.(on EC2).  
(https://dev.to/loujaybee/using-create-react-app-with-express)  
(https://www.valentinog.com/blog/react-webpack-babel/)  
  
-> AWS EC2(OS: AWS Linux 2) 위에서 구현해보니 node 설치하고 root 권한으로 express 호스팅 시 sudo가 node / npm을 못찾는 issue 가 있음: 심볼릭 링크 걸어서 해결(sudo ln -s 설치된노드위치/bin/node usr/bin/node, bin/npm, lib/npm, lib/node)  
  
### Keyword:  
* babel?  
* webpack?  
* react?  
* express?  
* node?  


# CSS position  
  
https://developer.mozilla.org/ko/docs/Web/CSS/position  
three@211255.onefour

### Keyword:  
* relative?  
* abolute?  
* Fixed?  
* Sticky?  
