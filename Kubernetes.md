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


### Kubenetes(k8s) 구성요소[link](https://kubernetes.io/ko/docs/concepts/overview/components/)
- k8s를 배포하면 Kubenetes Cluster를 얻는다.  
- Kubenetes Cluster는 node의 집합으로 한 개 이상의 Worker node로 구성된다. (node는 container화 된 application을 실행한다.)  
- Woker Node는 kubernetes에서 배포하는 최소 단위인 Pod를 실행한다. ( pod는 하나 이상의 Container로 구성되어 있다. )
- Control plain은 Worker node와 pod을 관리한다. 실제 운영 환경에서는 control plain과 worker node가 여러개로 구성되어 있어 내결함성과 고가용성이 제공된다.  
- control plain은 스케쥴링과 같은 Cluster에 대한 전반적인 결정을 수행하고 Cluster event 를 감지하고 반응한다.
  - deployment의 replicas 필드에 대한 요구 조건이 충족되지 않을 경우 새로운 pod를 구동시키는 것이 Cluster event의 예다.
- control plain은 cluster에 모든 노드에서 동작할 수 있지만 보통 하나의 노드에 control plain 구성요소를 모두 실행시키고 나머지 노드에서 사용자의 Container를 실행하도록 구성한다.
#### Control plain 구성요소
##### kube-apiserver 
 kube API server는 k8s clusert API를 노출하여 사용할 수 있게 해주는 일종의 control plain의 front-end이다. Cluster로 요청이 왔을때 그 요청이 유효한지 검증하는 역할을 하며 k8s로의 모든 요청은 kube-apiserver를 통해서 다른 곳으로 전달되도록 되어 있다. 모든 구성요소들은 kube-apiserver을 거쳐야 통신할 수 있다. kubeclt도 내부적으로 kube-apiserver를 사용한다고 한다.

##### etcd 
 etcd은 모든 cluster 데이터를 가지고 있는 k8s 저장소로 키-값 저장소이다. etcd에는 모든 object(pod, rc, service, secret 등)가 분산 저장된다.

##### kube-controller-manager
 kube-controller-manager는 Controller를 구동하는 역할을 한다. 각 Controller들은 논리적으로는 개별 프로세스이지만 복잡도를 줄이기 위해서 하나의 바이너리 파일로 컴파일되어 있고, 하나의 단일 프로세스로 실행된다. 클러스터내에서 새로운 컨트롤러가 사용될때는 그 컨트롤러에 해당하는 구조체가 만들어진 다음에 그걸 kube-controller-manager가 관리하는 큐에 넣어서 실행하는 방식으로 작동한다.
  - Controller
    - 노드 컨트롤러(node controller): 노드가 다운되었을 때 이를 알리고 대응하는 역할이다.
    - 레플리케이션 컨트롤러(replication controller): 시스템의 모든 레플리케이션 컨트롤러 오브젝트에 대해 알맞은 수의 pod들을 유지시켜 주는 역할이다.
    - 엔드포인트 컨트롤러(endpoint controller): 엔드포인트 오브젝트를 채운다(즉, Service와 pod를 연결시킨다.)
    - 서비스 어카운트 & 토큰 컨트롤러(service account & token controller): 새로운 네임스페이스에 대한 기본 계정과 API 접근 토큰을 생성한다.

##### cloud-controller-manager
 cloud-controller-manager는 클라우드별 컨트롤 로직을 포함한다. 쿠버네티스의 컨트롤러들을 클라우드 벤더의 서비스와 연계해서 사용하기 위해서 사용한다. 클라우드 제공자 전용 컨트롤러만 실행하고 클라우드 환경이 아니라면 Cluster에 포함되자 않는 구성요소이다.
 cloud-controller-manager는 kube-controller-manager와 마찬가지로 논리적으로 독립적인 여러 컨트롤 루프가 하나의 바이너리 파일로 컴파일되어 있고, 하나의 단일 프로세스로 실행된다.
다음 컨트롤러들은 클라우드 제공 사업자의 의존성을 가질 수 있다.
  - 노드 컨트롤러(node controller): 노드가 응답을 멈춘 후 클라우드 상에서 삭제되었는지 판별하기 위해 클라우드 제공 사업자에게 확인하는 것  
  - 라우트 컨트롤러(route controller): 기본 클라우드 인프라에 경로를 구성하는 것  
  - 서비스 컨트롤러(service controller): 클라우드 제공 사업자 로드밸런서를 생성, 업데이트 그리고 삭제하는 것  
  - 볼륨 컨트롤러(Volume Controller) : 클라우드 서비스에서 볼륨을 생성해서 노드에 붙이고 마운트해서 볼륨을 관리하는데 사용

##### Scheduler
 Scheduler는 Pod가 스케줄될 수 있는 모든 노드의 목록을 얻은 후 우선순위를 정한다.
우선순위를 정할 때 다음을 확인한다. 
  1. 노드가 포드의 하드웨어 리소스 요청을 이행할수 있는지
  2. 노드에 리소스가 부족한지(메모리나 디스크 상태)
  3. 노드가 포드 스펙의 노드 셀렉터에 맞는 라벨을 가질 수 있는지
  4. 특정 호스트 포트에 바인딩 된 경우, 해당 노드에 포트가 이미 사용되고 있는지
  5. 포드가 특정 볼륨 유형을 요청하는 경우 이 볼륨을 노드가 마운트 할 수 있는지

#### Node 구성 요소
- Node 구성 요소는 모든 node에서 동작하며 pod와 실행환경을 관리한다.  
##### kubelet
 Kubelet은 파드 스펙(PodSpec)의 집합을 받아서 Container가 해당 파드 스펙에 따라 동작하는 것을 확실히 한다. 즉, pod 내부의 Container가 실행되는 것을 직접적으로 관리하는 역할이다. node 내부에 Container를 모두 관리하는 것이 아니라 kubenetes에 의해 생성되는 container만 관리한다.

##### kube-proxy
 kube-proxy는 클러스터의 각 노드에서 실행되는 네트워크 프록시로, 쿠버네티스의 서비스 개념의 구현부이다. 
 kube-proxy는 노드의 네트워크 규칙을 유지 관리한다. 이 네트워크 규칙이 내부 네트워크 세션이나 클러스터 바깥에서 파드로 네트워크 통신을 할 수 있도록 해준다. 커넥션 포워딩을 하기도 한다.
 즉, kube-proxy는 kubenetes cluster 내부의 가상 네트워크가 동작할 수 있게 하는 실질적인 역할을 하는 프로세스이다.  

##### 컨테이너 런타임
 컨테이너 런타임은 Docker와 같은 컨테이너 실행을 담당하는 소프트웨어이다. k8s는 docker를 비롯하여 rkt, runc같은 런타임도 지원한다. 그외에도 컨테이너에 관한 표준을 제정하는 역할을 하는 OCI(Open Container Initiative, https://www.opencontainers.org/)의 런타임 규격(runtime-spec)을 구현하고 있는 컨테이너 런타임이라면 쿠버네티스에서 사용할 수 있다.


출처 : [쿠버네티스 구성요소-아리수](https://arisu1000.tistory.com/27828)  
[Kubernetes 체험기 #3-가그린먼트](https://brainbackdoor.tistory.com/107)

