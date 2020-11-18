[쿠버네티스란 무엇인가](https://kubernetes.io/ko/docs/concepts/overview/what-is-kubernetes/)  

## Kubernetes
Kubernetes는 컨테이너화된 서비스들을 관리하는 오픈소스 플랫폼이다. Kubernetes는 그리스어로 키잡이라는 뜻이고 2014년 Google이 Open Source화 했다.  
### 배포 방법의 역사
초기에는 Application을 `물리 서버`에 배포했다. 그러나 한 `물리 서버`에서 여러 Application의 Resource 한계를 정의할 방법이 없었기에, Resource 할당의 문제가 발생했다. `물리 서버` 하나에서 여러 Application을 실행하면, 그 중 Resource 전부를 차지하는 Application이 있을 수 있고, 이로인해 다른 Application의 성능이 저하될 수 있었다. 이에 대한 해결책으로 서로 다른 여러 `물리 서버`에서 각 Application을 실행할 수 있지만 이 방법은 Resource가 충분히 활용되지 않는다. 따라서 `물리 서버`를 많이 유지하기 위해 많은 비용이 들었다.  

이러한 물리 서버 배포 방식의 단점을 해결하기 위해 `가상화(Virtualize)된 배포 방식`이 사용되었다. `가상화 기술`을 사용하면 하나의 물리 서버에서 여러 `가상 시스템 (VM)`을 실행할 수 있다. 따라서 물리 서버에서 Resource를 보다 효율적으로 활용할 수 있으며, 쉽게 Application을 추가하거나 업데이트할 수 있고 하드웨어 비용을 절감할 수 있다. 또한, `VM`은 가상화된 하드웨어 상에서 자체 운영체제를 포함하는 하나의 `완전한 가상 컴퓨터`이다. 따라서 VM간에 Application이 격리된다. 이로인해 각각의 Application의 정보를 다른 Application에서 자유롭게 액세스 할 수 없게 되므로 일정 수준의 보안성을 제공한다.

`Container`는 `VM`과 유사하지만  애플리케이션 간에 운영체제(OS)를 공유하여 Application이 격리되는 속성을 완화시킨다. OS가 공유되므로 Container는 OS에 비해 가볍다고 여겨진다. 하지만 VM과 마찬가지로 Container에는 자체 파일 시스템, CPU, 메모리, 프로세스 공간 등이 있다. 그리고 기본 Infra와의 종속성을 끊었기 때문에, 클라우드나 OS 배포본에 모두 이식할 수 있다.
이러한 특징으로 `VM Image`를 사용하는 것에 비해 `Container Image` 생성이 보다 쉽고 효율적이다.

## Kubernetes가 필요한 이유
`Container`는 Application을 Packaging하고 실행하는 좋은 방법이다. 프로덕션 환경에서는 Application을 실행하는 Container를 관리하고 가동 중지 시간이 없는지 확인해야한다. 만약 Container가 다운되면 Container를 다시 시작해야한다. 이 문제를 처리하기 위해 `Kubernetes`가 필요하다. `Kubernetes`는 분산 시스템을 탄력적으로 실행하기 위한 프레임워크를 제공한다. Application의 확장과 장애 조치를 처리하고, 배포 패턴 등을 제공한다. 
### Kubernetes가 제공하는 기능 
|기능|설명|
|--|--|
|`Service Discovery`와 `Load Balancing`| `Kubernetes`는 DNS 이름을 사용하거나 자체 IP 주소를 사용하여 Container를 노출할 수 있다. <br> 만약 Container에 대한 트래픽이 많으면, `Kubernetes`는 네트워크 트래픽을 `Load Balancing`하고 배포하여 안정적인 배포가 가능하다.|
|`Storage Orchestration`|`Kubernetes`를 사용하면 로컬 저장소, public 클라우드 공급자 등과 같이 원하는 `저장소 시스템`을 자동으로 탑재 할 수 있다.|
|자동화된 `Roll out`과 `Roll back`| `Kubernetes`를 사용하여 배포된 컨테이너의 원하는 상태를 기록할 수 있고 현재 상태를 원하는 상태로 변경할 수 있다. <br>예를 들어 `Kubernetes`를 자동화해서 배포용 새 컨테이너를 만들고, 기존 컨테이너를 제거하고, 모든 리소스를 새 컨테이너에 적용할 수 있다.|
|자동화된 `빈 패킹(bin packing)`|Container화된 작업을 실행하는데 사용할 수 있는 `Kubernetes Cluster node`를 제공한다.<br> 각 Container가 필요로 하는 CPU와 메모리(RAM)를 `Kubernetes`에게 지시하면 `Kubernetes`는 Container를 node에 맞추어서 Resource를 가장 잘 사용할 수 있도록 해준다.|
|`자동화된 복구(self-healing)`|`Kubernetes`는 실패한 Conatiner를 다시 시작하고, Container를 교체하며, 사용자가 정의한 상태 검사에 응답하지 않는 Container를 죽인다. 이러한 과정은 Service 준비가 끝날 때까지 클라이언트에게 보여주지 않는다.|
|`시크릿(Secret)`과 `구성 관리(Config Map)`|`Kubernetes`를 사용하면 `암호`, `OAuth 토큰` 및 `SSH 키`와 같은 중요한 정보를 저장하고 관리 할 수 있다. <br> Container를 재구성 하지 않고, 또 `Secret`을 노출하지 않고 `Secret` 및 `Application 구성`을 배포하고 업데이트 할 수 있다.|


 
 


