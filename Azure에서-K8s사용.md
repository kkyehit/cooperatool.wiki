## AKS 생성
### require
0. Azure cli를 설치한다.

1. Azure에 로그인
 

       az login

2. resource group 생성

       az group create --name=<RESOURCE-GROUP-NAME> --location=<region> --output table

3. cluster에 사용할 ssh-key 생성

       ssh-keygen -f ssh-key-<CLUSTER-NAME>

4. vnet과 subnet 생성
        
        az network vnet create --resource-group <RESOURCE-GROUP-NAME> --name <VNET-NAME> --address-prefixes 10.0.0.0/8 --subnet-name <SUBNET-NAME> --subnet-prefix 10.240.0.0/16

> --name : vent에 할당할 이름\
    --address-prefixes : vnet의 prefixes IP address\
    --subnet-name : subnet에 할당할 이름\
    --subnet-prefixes : subnet의 prefixes IP address ( CIDR format ) \

5. vnet id, subnet id 가져오기

       VNET_ID=$(az network vnet show --resource-group <RESOURCE-GROUP-NAME> --name <VNET-NAME> --query id --output tsv)

       SUBNET_ID=$(az network vnet subnet show --resource-group <RESOURCE-GROUP-NAME> --vnet-name <VNET-NAME> --name <SUBNET-NAME> --query id --output tsv)

6. service principal의 ID와 Password 가져오기

       SP_PASSWD=$(az ad sp create-for-rbac --name <SERVICE-PRINCIPAL-NAME> --role Contributor --scopes $VNET_ID --query password --output tsv)

       SP_ID=$(az ad sp show --id http://<SERVICE-PRINCIPAL-NAME> --query appId --output tsv)

7. AKS Cluster 생성

       az aks create 
           --name <CLUSTER-NAME> \
           --resource-group <RESOURCE-GROUP-NAME> \
           --ssh-key-value ssh-key-<CLUSTER-NAME>.pub \
           --node-count 3 \
           --node-vm-size Standard_D2s_v3 \
           --service-principal $SP_ID \
           --client-secret $SP_PASSWD \
           --dns-service-ip 10.0.0.10 \
           --docker-bridge-address 172.17.0.1/16 \
           --network-plugin azure --network-policy azure \
           --service-cidr 10.0.0.0/16 \
           --vnet-subnet-id $SUBNET_ID \
           --output table
 
> --name : cluster에 할당할 이름\
    --ssh-key-value : 생성한 ssh public key\
    --node-count : Kubernetes cluster에서 사용할 노드 수\
    --node-vm-size : 노드의 크기\
    --service-principal : service principal의 ID\
    --client-secret : service principal의 Passwork\
    --dns-service-ip : Kubernetes DNS service에 할당할 IP 주소\
    --docker-bridge-address : Docker bridge에 사용할 IP 주소 ( CIDR format )\
    --network-plugin : 사용할 Kubernetes network plugin.  위 예제에서는 azure의 network plugin사용.\
    --network-policy : 사용할 Kubernetes network policy. 위 예제에서는 azure의 network policy사용.\
    --service-cidr : service cluster에 할당할 IP대역 ( CIDR format )\
    --vnet-subnet-id : subnet의 ID\

* **AKS**가 만들어지면 **VMSS** (Virtual Machine Scale Set), **NSG** (Network Security Group), **LB**(LoadBalancer) 와 여기에 할당할 Public IP가 만들어진다.
* **Pod**들은 **VMSS**의 **VM**에서 구동되고 **NSG**를 통해 `auto scale out`, `auto scale in` 등의 정책을 부여할 수 있다.

## AKS 접속
0.  kubectl 설치

        az aks install-cli

1. 접속을 위한 credential 얻기

        az aks get-credentials \
             --name <CLUSTER-NAME> \
             --resource-group <RESOURCE-GROUP-NAME> \
             --output table
## ACR 생성
1. Azure Container Registry 생성

        az acr create 
            --resource-group <RESOURCE-GROUP-NAME>  \ 
            --name <CONTAINER-REGISTRY-NAME>   \ 
            --sku <Type>

2.  ACR에 로그인
    
        az acr login 
             --name  <registry-name>

3. docker image push
 
         docker -t <login-server>/<image-name>:<tag> .
         docker push <login-server>/<image-name>:<tag>

## AKS와 ACR 연결
    az aks update 
        -n <CLUSTER-NAME> \
        -g <RESOURCE-GROUP-NAME> \
        --attach-acr <CONTAINER-REGISTRY-NAME>

## Secret 생성


#### ref.
[aks with cli](https://zero-to-jupyterhub.readthedocs.io/en/latest/kubernetes/microsoft/step-zero-azure.html)

[acr](https://docs.microsoft.com/ko-kr/azure/container-registry/container-registry-get-started-azure-cli)
