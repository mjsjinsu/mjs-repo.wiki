#stemcell
* Bosh agent가 설치된 OS 이미지이며 bosh에 의해 제어됨 
* Minimum OS 구조(최소 util 설치)
* Bosh 유저 사이에서 공유가 가능함 

#Release
* Software 배포를 위한 source files, configuration files, installation scripts 등

#Deployment
* An encapsulation of software and configuration that BOSH can deploy to the cloud

#bosh-lite
* bosh의 lightweight 버전으로 IaaS의 VM 환경없이 로컬의 vagrant 환경에서 system을 deploy 할 수 있다
* Warden BOSH Cloud Provider Interface (CPI) to deploy Cloud Foundry in a VM

#micro-bosh(Director VM)
* single vm으로 구성된 bosh(All in one)로 Cloud Foundy를 deploy하거나 IaaS상에 소프트웨어를 deploy 할 수 있다

#stemcell
* Bosh agent가 설치된 OS 이미지이며 bosh에 의해 제어됨
* Minimum OS 구조(최소 util 설치), stemcell에는 특정 소프트웨어가 설치될 정보를 가지고 있지 않고 pure한 이미지 이며Bosh 유저 사이에서 공유가 가능함

#Inner Shell
* CloudFoundry에서의 Inner Shell 이란 application과 service가 구동되어지는 환경이다
* Bosh는 apps/service에 대해서 제어가 불가능

#Bosh Outer shell
* The outer shell is in the BOSH name. It's called the B.osh O.uter SH.ell - and it is for installing / managing / orchestrating complex distributed systems on vSphere, OpenStack, AWS, or other infrastructures.

#Director
* Bosh의 main component로 orchestrator of deployments

#bosh-init
* Director를 생성하고 관리하기 위한 binary(tool)

#Canary
* other instance
Canary instances are instances updated before other instances. Any update error in a canary instance causes the deployment to stop. Since only canaries are affected before an update stops, problem packages or jobs are prevented from taking over all job instances.