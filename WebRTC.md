![image](https://github.com/user-attachments/assets/ea42f3ae-aa93-482d-bd0e-c7b59ade0c36)

### 1:1 
1. Socket을 생성해서 시그널링 서버에 연결
2. `RTCPeerConnection` 객체를 생성
3. 로컬 스트림을 가져와 비디오 요소에 연결

상대방 방 입장시 offer를 생성, LocalDescription 설정 후 상대에게 전송
offer를 받을 경우 answer를 생성하여 전송
* 먼저 들어온 사람이 offer를 던짐
answer를 통해 remote description이 설정된 경우 ICE 후보자에 추가
* remote description 설정 딜레이 경우 큐에 저장했다가 처리

ICE 후보가 생성되면, 상대에게 전송


### Mesh
1. Socek을 생성해서 시그널링 서버에 연결
로컬 스트림을 가져와 비디오 요소에 연결
참가자가 많을 경우를 대비하여 `Map<peerId, RTCPeerConnection>`으로 여러 RTCPeerConnection을 관리
B가 입장하면 입장을 알리고 A는 B와의 RTCPeerConnection을 생성, offer 생성하여 B에게 전송
B는 A의 offer를 setRemoteDescription, answer를 생성하여 A에게 전송
A는 B에게 받은 answer를 setRemoteDescriptionrmf
c가 경우, a와 b는 각각 offer를 C에게 제공하고, 각각 answer를 받아 연결