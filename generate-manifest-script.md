* CloudFoundry Deploy를 위한 Deployment manifest 파일 생성에 시간을 절약하기 위해 OSS CF에서는 유용한 script를 제공한다

* script의 위치는 cf-release/scripts 이다

* generate_deployment_manifest

* 사전조건은 spiff가 설치되어 있어야 된다

* Spiff : To create a valid deployment file for the full deployment of CloudFoundry it is necessary to use Spiff. Spiff is a “A declarative YAML templating system tuned for BOSH deployment manifests.” 
spiff is a command line tool and declarative YAML templating system, specially designed for generating BOSH deployment manifests.

*  사용법은 Ex) mysql-broker/instance manifest 생성 

./generate_deployment_manifest aws templates/sample_stubs/cf-mysql-aws-stub.yml > cf-mysql-aws.yml

***

if [ "$infrastructure" != "aws" ] && \
    [ "$infrastructure" != "openstack" ] && \
    [ "$infrastructure" != "warden" ] && \
    [ "$infrastructure" != "vsphere" ] ; then
  echo "usage: ./scripts/generate_deployment_manifest <aws|openstack|warden|vsphere> [stubs...]" 1>&2
                    scripts/generate_deployment_manifest INFRASTRUCTURE MANIFEST-STUB > cf-deployment.yml
  exit 1
fi

spiff merge \
  "${templates}/cf-deployment.yml" \
  "${templates}/cf-resource-pools.yml" \
  "${templates}/cf-jobs.yml" \
  "${templates}/cf-lamb.yml" \
  "${templates}/cf-properties.yml" \
  "${templates}/cf-infrastructure-${infrastructure}.yml" \
  "$@"





