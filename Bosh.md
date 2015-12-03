# Bosh 

ENG Ver) 
* _BOSH was developed to deploy Cloud Foundry PaaS, it can also be used to deploy almost any other software (Hadoop, for instance)_

KOR Ver)
* _Cloud 환경의 VM deploy/managing 및 Software 배포 오픈소스 platform_

bosh를 통해 다량의 VM을 deploy하고 software를 provisioning

* Multiple IaaS 지원
* CPI(Cloud Provider interface) : Bosh를 통해 IaaS 인프라의 API를 호출 할 수 IaaS의 추상화 인터페이스(–AWS, OpenStack, vSphere, vCloud, etc CPI) –Additional IaaS 인프라를 사용하기 위해선 CPI 필요
* Bosh는 IaaS 상의 instance(VM)들을 Stemcell을 통해 deploy 수행

CF는 컴포넌트들이 독립적이고 확장적인 구조이기 때문에 bosh를 통해 중앙에서 설치/관리/운영