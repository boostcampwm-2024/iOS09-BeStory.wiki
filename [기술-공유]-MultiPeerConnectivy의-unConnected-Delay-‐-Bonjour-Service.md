|발표자|정석영|
|---|---|

# 문제
MultiPeerConnectivity에서 공식 문서에선 다음과 같이 표기되어 있다. 
> If the app moves into the background, the framework stops advertising and browsing and disconnects any open sessions. Upon returning to the foreground, the framework automatically resumes advertising and browsing, but the developer must reestablish any closed sessions.
> <br><출처: [애플 공식문서](https://developer.apple.com/documentation/multipeerconnectivity)>

즉, lost가 되었을 때, 모든 session을 unConnected를 한다. 
<br>하지만, 테스트 해본 결과 아래처럼 lost가 되어진 상태에서 session을 통해 데이터가 전달되는 것을 볼 수 있다.

https://github.com/user-attachments/assets/a866b976-2490-4dc5-b3d9-ed75034ee25e

이에 대해 좀 더 찾아 본 결과 다음과 같다.
> Because there is a delay between when a host leaves a network and when the underlying Bonjour layer detects that it has left, the fact that your app has not yet received a disappearance callback does not guarantee that it can communicate with the peer successfully.
> <br><출처: [애플 공식문서](https://developer.apple.com/documentation/multipeerconnectivity/mcnearbyservicebrowserdelegate/browser(_:lostpeer:))>

즉, Bonjour Layer가 detect하는 시점과 network layer를 떠난 시점 사이에 딜레이가 존재한다. 
<br>이에 대해 테스트 해본 결과, 아래와 같이 lost가 좀 지나고 unConnected가 되는 것을 알 수 있다. 

https://github.com/user-attachments/assets/ef06874b-2bbd-4f92-aa5f-59b87f76bb33



# 과정 (Bonjour Service)
Delay가 나는 이유를 알아보기 위해 Bonjour Layer가 어떤방식으로 동작을 알아보자.

Bonjour Service는 TCP/IP 기반으로 P2P Connection 기능을 제공하고, 

### Operation
다음과 같은 3가지 Operation은 제공한다.
- publication 
- discovery 
- resolution


# 결론
~~~~ 이런 저런 이유로 딜레이가 된다. 

따라서 이벤트 흐름을 다음과 같이 변경했음.

