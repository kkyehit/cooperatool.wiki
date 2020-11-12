### require
Azure cli를 설치한다.

1. Azure에 로그인
>> az login

2. resource group 생성
>> az group create --name=<RESOURCE-GROUP-NAME> --location=<region> --output table

3. cluster에 사용할 ssh-key 생성
>> ssh-keygen -f ssh-key-<CLUSTER-NAME>

4. vnet과 subnet 생성
>> az network vnet create --resource-group <RESOURCE-GROUP-NAME> --name <VNET-NAME> --address-prefixes 10.0.0.0/8 --subnet-name <SUBNET-NAME> --subnet-prefix 10.240.0.0/16
    --name : vent에 할당할 이름
    --address-prefixes : vnet의 prefixes IP address
    --subnet-name : subnet에 할당할 이름
    --subnet-prefixes : subnet의 prefixes IP address ( CIDR format ) 

5. vnet id, subnet id 가져오기
>> VNET_ID=$(az network vnet show --resource-group <RESOURCE-GROUP-NAME> --name <VNET-NAME> --query id --output tsv)
>> SUBNET_ID=$(az network vnet subnet show --resource-group <RESOURCE-GROUP-NAME> --vnet-name <VNET-NAME> --name <SUBNET-NAME> --query id --output tsv)

6. service principal의 ID와 Password 가져오기
>> SP_PASSWD=$(az ad sp create-for-rbac --name <SERVICE-PRINCIPAL-NAME> --role Contributor --scopes $VNET_ID --query password --output tsv)
>> SP_ID=$(az ad sp show --id http://<SERVICE-PRINCIPAL-NAME> --query appId --output tsv)

7. AKS Cluster 생성
>> az aks create --name <CLUSTER-NAME> --resource-group <RESOURCE-GROUP-NAME> --ssh-key-value ssh-key-<CLUSTER-NAME>.pub \
    --node-count 3 --node-vm-size Standard_D2s_v3 --service-principal $SP_ID --client-secret $SP_PASSWD --dns-service-ip 10.0.0.10 \
    --docker-bridge-address 172.17.0.1/16 --network-plugin azure --network-policy azure --service-cidr 10.0.0.0/16 --vnet-subnet-id $SUBNET_ID \
    --output table

[aks with cli](https://zero-to-jupyterhub.readthedocs.io/en/latest/kubernetes/microsoft/step-zero-azure.html)