Credentials are unfamiliar for cloud beginners who use cloud management consoles for the first time.

I hope this article will be helpful to those who are having trouble creating credentials.

This article was written based on [poc-farmoni's README](https://github.com/cloud-barista/poc-farmoni), and I would like to express my gratitude to the contributors, @powerkimhub, @seokho-son, and @jihoon-seo.

## 클라우드 인증 키 생성 및 설정
#### AWS 인증 키 생성 및 설정
- 참고: https://docs.aws.amazon.com/ko_kr/sdk-for-go/v1/developer-guide/setting-up.html
- AWS 콘솔 접속. https://console.aws.amazon.com/iam/home?region=ap-northeast-2#
- IAM 사용자 추가 및 인증 키 (.csv) 다운로드
- `~/.aws/credentials` 파일 생성
```
[default]
aws_access_key_id = <YOUR_ACCESS_KEY_ID>
aws_secret_access_key = <YOUR_SECRET_ACCESS_KEY>
```

- VM SSH 접속을 위한 키 생성
  - https://ap-northeast-2.console.aws.amazon.com/ec2/v2/home?region=ap-northeast-2#KeyPairs:sort=keyName
  - ~/.aws/ 에 vm ssh 접속 키 저장
- Security Group 생성 시, TCP 2019번 포트를 0.0.0.0/0 에 대해 개방

#### GCE 인증 키 생성 및 설정
- 관련 정보: https://github.com/danackerson/googleComputeEngine
- 프로젝트 생성
  - https://console.cloud.google.com/projectselector2/home/dashboard?organizationId=0&supportedpurview=project&authuser=2
- API 접속을 위한 서비스 계정 생성
  - 프로젝트 설정으로 이동
  - IAM 및 서비스계정 -> 서비스 계정 선택
  - https://console.cloud.google.com/iam-admin/serviceaccounts?authuser=2&project=your-project-name&supportedpurview=project
  - 키 생성 및 다운로드
    - 예: `~/.gcp/gcp-etri-jhseo-test-ed06e580674a.json`
- VM SSH 접속을 위한 키 생성
```Shell
# ssh-keygen -t rsa -f ~/.gcp/gce-vm-key -C <username>
# chmod 400 ~/.gcp/gce-vm-key
# cat ~/.gcp/gce-vm-key.pub
```
- 해당 퍼블릭 키를 GCE에 등록
- 에이전트 통신을 위한 방화벽 추가
  - https://console.cloud.google.com/networking/firewalls/list?authuser=2&project=[my-project-name]&supportedpurview=project&firewallTablesize=50
  
#### Azure 인증 키 생성 및 설정
- Azure CLI 인증 키 설정
```Shell
# curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
# az login
# mkdir ~/.azure
# cd ~/.azure
# az ad sp create-for-rbac --sdk-auth > azure.auth
```

- VM SSH 접속 키
```Shell
# cp ~/.gcp/gce-vm-key ~/.azure/azure-vm-key
# cp ~/.gcp/gce-vm-key.pub ~/.azure/azure-vm-key.pub
# ssh -i “~/.azure/azure-vm-key" <username>@<VM IP addr>
```
