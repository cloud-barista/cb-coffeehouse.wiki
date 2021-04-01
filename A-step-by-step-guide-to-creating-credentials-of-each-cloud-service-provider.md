Note - This article was written on April 1, 2021. You can freely improve this article whenever you want.

Credentials are unfamiliar for cloud beginners who use cloud management consoles for the first time :sweat:

I hope this article will be helpful to those who are having trouble creating credentials. :sunglasses:

**This article was written based on [poc-farmoni's README](https://github.com/cloud-barista/poc-farmoni), and I would like to express my gratitude to the contributors, <ins>[powerkimhub](https://github.com/powerkimhub), [seokho-son](https://github.com/seokho-son), and [jihoon-seo](https://github.com/jihoon-seo)</ins>.**

## A step-by-step guide to creating credentials of each cloud service provider
### Amazon Web Services (AWS)
Official link: https://docs.aws.amazon.com/ko_kr/sdk-for-go/v1/developer-guide/setting-up.html

1. Sign In to the Console

2. Open the [IAM console](https://console.aws.amazon.com/iam/home)
![image](https://user-images.githubusercontent.com/7975459/113285829-5e981e80-9326-11eb-8ead-4e589612fc20.png)

3. Choose your IAM user name (not the check box).
If the IAM user name doesn't exist, please add it.
![image](https://user-images.githubusercontent.com/7975459/113286508-44127500-9327-11eb-892e-134dcc4e921c.png)

4. Open the Security credentials tab, and then choose Create access key.
![image](https://user-images.githubusercontent.com/7975459/113286791-a4091b80-9327-11eb-8e61-ef875c6439de.png)

5. To see the new access key, choose Show. Your credentials resemble the following:
- Access key ID: AKIAIOSFODNN7EXAMPLE
- Secret access key: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

6. To download the key pair, choose Download .csv file. Store the keys
![image](https://user-images.githubusercontent.com/7975459/113286963-df0b4f00-9327-11eb-8ccc-0a43690e4fdc.png)

### Google Cloud Platform (GCP)
Official link: https://github.com/danackerson/googleComputeEngine

1. Sign In to the Console

2. Create a project
![image](https://user-images.githubusercontent.com/7975459/113289811-ae2d1900-932b-11eb-87c3-3568039469cf.png)

3. Create a new Account including the roles "Compute Admin" & "Service Account User"
![image](https://user-images.githubusercontent.com/7975459/113289956-e7658900-932b-11eb-9a39-17302954fa36.png)
![image](https://user-images.githubusercontent.com/7975459/113290257-57740f00-932c-11eb-85c3-0636c6ffdaf3.png)

4. Choose the created service account
![image](https://user-images.githubusercontent.com/7975459/113290442-9bffaa80-932c-11eb-84db-2983b89261f7.png)

5. Open the KEYS tab, choose ADD KEY, and choose CREATE (The private key is automatically saved to your computer.)
![image](https://user-images.githubusercontent.com/7975459/113290653-e97c1780-932c-11eb-81f3-4dbf559f30b3.png)


# To be updated soon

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
