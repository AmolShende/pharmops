#Install HELM on loptop windows 11

winget install Helm.Helm
helm version

#Install  ArgoCD CLI

mkdir C:\Tools\ArgoCD
cd C:\Tools\ArgoCD

#Download ArgoCD latest
$version = (Invoke-RestMethod https://api.github.com/repos/argoproj/argo-cd/releases/latest).tag_name

$url = "https://github.com/argoproj/argo-cd/releases/download/" + $version + "/argocd-windows-amd64.exe"

Invoke-WebRequest -Uri $url -OutFile "argocd.exe"

#Add Argo CD to PATH

[Environment]::SetEnvironmentVariable(
    "Path",
    "$([Environment]::GetEnvironmentVariable('Path','User'));C:\Tools\ArgoCD",
    "User"
)

#Check ArgoCD installed

argocd version --client

#On PowerShell

.\argocd.exe version --client


#Kubectl Install on windows11
winget install -e --id Kubernetes.kubectl

#To check kubectl is installed
kubectl version --client

# Kubectl command completion.
echo 'source <(kubectl completion bash)' >> ~/.bashrc
source ~/.bashrc

#Helm command completion
echo 'source <(helm completion bash)' >> ~/.bashrc
source ~/.bashrc

## Port forwarding stop
netstat -ano | findstr LISTENING             # Shows forwarded port along with process ID
Stop-Process -Id 23132 -Force
