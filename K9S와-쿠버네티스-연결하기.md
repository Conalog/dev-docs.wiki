> macOS

<details>

<summary>Azure 환경에서 설정</summary>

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
   `az aks get-credentials --admin --name <MyManagedCluster> --resource-group <MyResourceGroup>` <br/>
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

</details>

# Prerequisite
- [Homebrew](https://brew.sh/)
- Xcode 명령줄 도구 (`sudo xcode-select --install`)

# TL;DR

```sh
brew update &&
brew install kubectl &&
brew install kubectx &&
brew install --cask gcloud-cli &&
gcloud components install gke-gcloud-auth-plugin &&
gcloud auth login &&
gcloud container clusters get-credentials tg900-cluster --region asia-northeast3 --project patch2-the-new-era &&
gcloud container clusters get-credentials ied-cluster --region asia-northeast3 --project patch2-the-new-era &&
gcloud container clusters get-credentials mgmt-cluster --region asia-northeast3 --project patch2-the-new-era &&
brew install derailed/k9s/k9s
```

# kubernetes 관리 도구 설치

- kubectl 설치
    - kubernetes cluster를 조작 할 수 있는 cli tool
        ```sh
        brew install kubectl
        ```
- (권장) kubectx 설치
    - 다중 kubernetes cluster context 환경에서 context 변경을 쉽게 할 수 있도록 해줍니다
        ```sh
        brew install kubectx
        ```

# GCP cli 세팅

- `gcloud` 설치
    - [docs](https://docs.cloud.google.com/sdk/docs/install-sdk?hl=ko)를 참고해서 tar.gz 파일 다운로드 & install script 실행 또는
        ```sh
        brew update && brew install --cask gcloud-cli
        ```
- gcloud kube auth plugin 설치
    ```sh
    gcloud components install gke-gcloud-auth-plugin
    ```
- gcloud auth
    ```sh
    gcloud auth login
    ```
- gcp admin에서 cluster 연결
    - [admin console](https://console.cloud.google.com/kubernetes/list/overview?project=patch2-the-new-era)에서 연결 명령 확인 또는
        ```sh
        gcloud container clusters get-credentials tg900-cluster --region asia-northeast3 --project patch2-the-new-era # tg900
        gcloud container clusters get-credentials ied-cluster --region asia-northeast3 --project patch2-the-new-era # ied
        gcloud container clusters get-credentials mgmt-cluster --region asia-northeast3 --project patch2-the-new-era # mgmt
        ```

# k9s 설치
- cluster에 배포된 리소스 확인하는 TUI 모니터링 대시보드
    ```sh
    brew install derailed/k9s/k9s
    ```