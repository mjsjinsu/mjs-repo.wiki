* CloudFoundry 내부의 NATS message bus를 통해 각 component는 message를 pub/sub하는 구조이다
* 여기서 NATS를 통해 이뤄지는 메세지를 이용하여 중간에 sub하여 활용할 수 있다
예를 들어 Cloud Foundry resources 상태(available memory/disk on your DEA/runner vms) 등

1. dependecies 패키지 설치

  `# gem install yaml2json`

  `# gem install nats --pre && sudo apt-get install socat`

2. NAT But IP 획득

_MBUS=`cat cf-deployment.yml | yaml2json | jq -r '.properties.nats | "nats://\(.user):\(.password)@\(.address):\(.port)"'`_  

3. nats-sub 를 통해 dea message 구독

 `# nats-sub -s $MBUS dea.advertise` 

 `# socat EXEC:"nats-sub -r -s '$MBUS' 'dea.advertise'",pty,ctty STDIO | jq -r '"\(.id) disk:\(.available_disk) memory:\(.available_memory) apps:\(reduce .app_id_to_count[] as $i (0; . + $i))"'`

 `# watch "socat EXEC:'timeout 6 nats-sub -r -s \"$MBUS\" \"dea.advertise\"',pty,ctty STDIO | jq -r '\"\(.id) disk:\(.available_disk) memory:\(.available_memory) apps:\(reduce .app_id_to_count[] as \$i (0; . + \$i))\"' | sort -n | uniq | column -s' ' -t" `


