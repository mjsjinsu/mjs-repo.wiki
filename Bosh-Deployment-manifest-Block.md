# 1. Deployment : CloudFoudnry에서의 deployment는 IaaS상의 VM과 persistent disk의 모음(정의)이다

* Deployment는 여러 개의 section(block)으로 구성되어 있다
* Deployment Identification/Releases/Network/Resource/Resource Pool/Disk Pools/Compilation/Update/Jobs/Properties Block
* deployment : VM과 persistent disk의 모음이다         
* deployment는 여러 개의 section(block)으로 구성되어 있다

`Deployment Identification/Releases/Network/Resource/Resource Pool/Disk                Pools/Compilation/Update/Jobs/Properties Block`
***


>                    
> Manifest 파일의 각 block 리소스 설명
> 	- Deployment manigest는 yaml 형식으로 component와 properties 정의한다

> 1. Deployment Identification 
> 	- Deployment의 name과 Director의 uuid 정의
> 		○ name(string, 필수): CF deployment 이름이며 자유롭게 지정 가능
> 		○ director_uuid(string, 필수): The director uuid, "bosh status --uuid"
> 		
> name: my-redis-deployment
> director_uuid: cf8dc1fc-9c42-4ffc-96f1-fbad983a6ce6
> 2. Releases
> 	- Bosh deploy 시 사용할 Release의 name 및 version 지정
> 		○ name(string, 필수): cf
> 		○ version(string, 필수): latest or 숫자
> name: cf
> version: lates
> 3. networks(openstack 기준)
> 	- manual, dynamic, and vip type을 지원
> 		○ name(string, 필수)
> 		○ type(string, 필수) : manual, dynamic, vip
> 		○ subnets(hash, 필수) : openstack private network 선언
> 			§ range(string, 필수): subnet IP range 선언(CIDR range 형태)
> 			§ gateway(string, 필수)
> 			§ dns(array, 옵션)
> 			§ reserved(array, 옵션) : BOSH does not assign IPs from this range to any VM
> 			§ static : BOSH 가 static 하게 할당할 IP 대역으로 반드시 이 대역에 선언한 IP만 job에서 지정하여 사용할 수 있다
> 			§ cloud_properties
> 				□ net_id(string, 필수) : vm이 생성될 subnet ID
> 				□ security_groups(Array, 옵션): vm security_group 선언
> networks:
> - name: cf1
>   subnets:
>   - cloud_properties:
>       net_id: 635271dd-ece3-4f55-9aea-18fb12044870
>       security_groups:
>       - default
>     dns:
>     - 192.168.10.104
>     - 8.8.8.8
>     gateway: 10.10.5.1
>     range: 10.10.5.0/24
>     reserved:
>     - 10.10.5.130 - 10.10.5.254
>     static:
>     - 10.10.5.2 - 10.10.5.30
>   type: manual

> 4. properties
> 	-  Bosh deployment 시 job에서 global하게 사용할 properties, configuration  
> 		○ Passwords/Account names/Shared secrets/Host names/IP addresses/Port numbers
> properties:
>   redis:
>     max_connections: 10

> 5. resource_pools
> 	- Deployment에서 사용할 Resource(stemcell, networks, zone, flavor)등을 선언
> 		○ name(string, 필수) : resource name
> 		○ network(string, 필수) : network block에서 선언한 network name 사용
> 		○ size(integer, 옵션) :resource pool VM 숫자 선언
> 		○ stemcell(hash, 필수) : 사용할 Resource pool에서 사용할 stemcell 선언
> 			§ name(string, 필수) : stemcell 이름
> 			§ version(string, 필수) : stemcell 버전    
> 		○ cloud_properties(hash, 옵션)
> 			§ instance_type : flavor 선언
> 			§ availability_zone : AZ Zone 선언
> 		○ env(hash, 옵션) : VM에서 사용할 환경 변수 선언
> 			
> - cloud_properties:
>     instance_type: m1.small
>     availability_zone: openpaas
>   env:
>     bosh:
>       password: $BnHCNJA5DKKkSG$Z.3c2KDP8QfE42DXX8IPNkpU42kdxIvc0y6tbOwtOJw4uGBJOZEOY2dozjxWuZ7UnfCJJ6T2x.WsUlwupjPL/.
>   name: small_z1
>   network: cf1
>   stemcell:
>     name: bosh-openstack-kvm-ubuntu-trusty-go_agent
>     version: latest
> 6. disk pools
> 	- Deployment 시 사용할 disk_pool 선언
> 		○ name
> 		○ disk_size : BOSH creates a persistent disk of that size in megabytes and attaches it to each job instance VM
> 		○ cloud_properties : type, iops
> disk_pools:
> - name: disks
>   disk_size: 40_000

> 7. update
> 	- This specifies instance update properties
> 		○ canaries(integer, 필수) : canary instances 숫자
> 		○ max_in_flight(interge, 필수) : non-canary instances 최대 숫자
> 		○ true(옵션) : If disabled (set to false), deployment jobs will be deployed in parallel, otherwise - sequentially 
> update:
>   canaries: 1
>   canary_watch_time: 30000-600000
>   max_in_flight: 1
>   serial: true
>   update_watch_time: 5000-600000

> 8. Compilation Block
> 	- VM Compilation 위한 VM
> 		○ workes(integer, 필수): 최대 compilation VM 숫자
> 		○ network(string, 필수): Networks block에서 선언된 name 사용
> 		○ reuse_compilation_vm : If false, BOSH creates a new compilation VM for each new package compilation and destroys the VM
> compilation:
>   cloud_properties:
>     instance_type: m1.medium
>   network: cf1
>   reuse_compilation_vms: true
>   workers: 6

> 9. JOB