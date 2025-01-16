> macOS

## 도구 설치
1. Azure CLI 설치 <br/>
   `brew install azure-cli`
2. kubectx 설치 <br/>
   `brew install kubectx`
3. k9s 설치 <br />
   `brew install k9s`

## 설정하기
1. **Azure에 로그인** <br/>
   다음 명령어를 실행하면 브라우저 창이 열리며, 로그인 절차를 진행할 수 있습니다.<br/>
   `az login` <br/><br/>
2. **쿠버네티스 클러스터 엑세스 자격 증명 가져오기**<br/>
   관리되는 Azure Kubernetes Service (AKS) 클러스터에 연결하기 위해 자격 증명을 가져옵니다. <br/>
   `az aks get-credentials --admin --name <MyManagedCluster>. --resource-group <MyResourceGroup>` <br/>
   - MyManagedCluster : AKS 클러스터의 이름 (Azure에서 확인 가능)<br/>
     경로: [Microsoft Azure](https://portal.azure.com/) -> 모든 리소스 -> 클러스터 이름<br/>
   - MyResourceGroup : 클러스터가 속한 리소스 그룹의 이름<br/>
     경로: [Microsoft Azure](https://portal.azure.com/) -> 모든 리소스 -> 리소스 그룹 이름<br/>

## 실행
1. k9s 실행<br/>
   쿠버네티스 클러스터 탐색 가능 <br/>
   `k9s` <br/><br/>
2. kubectx로 쿠버네티스 클러스터 전환 <br/>
   `kubectx`
