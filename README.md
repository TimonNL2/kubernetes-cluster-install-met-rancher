# Kubernetes Cluster Installatie met Rancher

## Introductie

Deze handleiding beschrijft stap voor stap hoe je een volledig functioneel Kubernetes cluster opzet met Rancher als management platform. Je leert hoe je een high-availability Kubernetes cluster bouwt met meerdere master nodes en worker nodes, waarbij HAProxy wordt gebruikt als load balancer voor de control plane.

### Wat ga je maken?

In deze guide bouw je een production-ready Kubernetes cluster met de volgende componenten:
- Een HAProxy load balancer voor high availability
- Een Kubernetes cluster met 3 master nodes (control plane)
- 3 worker nodes voor het draaien van workloads
- Calico als netwerk plugin
- Rancher als cluster management interface

### Wat is het resultaat?

Na het doorlopen van deze handleiding heb je een volledig werkend Kubernetes cluster met:
- High availability voor de control plane via meerdere master nodes
- Load balancing via HAProxy
- Een gebruiksvriendelijke webinterface via Rancher voor cluster management
- Een schaalbare infrastructuur voor het draaien van containerized applicaties

## Vereisten

Voor deze installatie heb je de volgende infrastructuur nodig:

- **7 Ubuntu servers** in totaal:
  - 1 server voor de Load Balancer (HAProxy)
  - 3 servers voor Master Nodes (Control Plane)
  - 3 servers voor Worker Nodes
- Minimaal 2 CPU cores en 4GB RAM per server (aanbevolen)
- Ubuntu 20.04 LTS of hoger
- Root of sudo toegang op alle servers
- Netwerk connectiviteit tussen alle servers

## Loadbalancer

### Installeer HAProxy

```bash
sudo apt update && sudo apt install -y haproxy
```

### Configureer HAProxy

Bewerk de configuratie:

```bash
sudo nano /etc/haproxy/haproxy.cfg
```

Voeg de volgende configuratie toe:

```
frontend kubernetes-frontend
    bind <ip-loadBalancer>:6443
    mode tcp
    option tcplog
    default_backend kubernetes-backend

backend kubernetes-backend
    mode tcp
    balance roundrobin
    option tcp-check
    server master-1 <Ip-Master-1>:6443 check
    server master-2 <Ip-Master-2>:6443 check
    server master-3 <Ip-Master-3>:6443 check
```

### Herstart en activeer HAProxy

```bash
sudo systemctl restart haproxy
sudo systemctl enable haproxy
```

### Verifieer

```bash
nc <ip-loadBalancer> -v
```

## Stap 2: Bereid alle nodes voor (behalve Load Balancer)

### Schakel Swap uit

```bash
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab
```

### Configureer Kernel Parameters

```bash
cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
sudo sysctl --system
```

### Laad vereiste Kernel Modules

```bash
sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/modules-load.d/containerd.conf
overlay
br_netfilter
EOF
```

## Stap 3: Voeg Kubernetes Repository toe

```bash
sudo mkdir -p -m 755 /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.33/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.33/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

## Stap 4: Installeer Kubernetes Componenten

```bash
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

## Stap 5: Installeer en configureer Container Runtime (containerd)

```bash
sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd

containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

sudo systemctl restart containerd
sudo systemctl enable containerd
```

Activeer kubelet:

```bash
sudo systemctl enable kubelet
```

## Stap 6: Initialiseer Kubernetes Control Plane

Voer dit uit op één control plane node:

```bash
sudo kubeadm init \
  --control-plane-endpoint "<IP-Master-1>:6443" \
  --upload-certs \
  --pod-network-cidr=10.244.0.0/16
```

Bewaar het join commando uit de output.



## Stap 7: Configureer kubectl op Primary Master

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

## Stap 8: Voeg extra nodes toe

Gebruik de output gegevens van stap 6

### Voorbeeld voor Masters

```bash
kubeadm join 192.168.2.10:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane --certificate-key <cert-key>
```

### Voorbeeld voor Workers

```bash
kubeadm join 192.168.2.10:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

## Stap 9: Installeer Network Plugin (Calico)

Voer uit op Primary-Master-Node:

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml
```

Controleer status:

```bash
kubectl get nodes
```

Als een node NotReady is, herstart kubelet:

```bash
sudo systemctl restart kubelet
```

## Stap 10: Verifieer ETCD Cluster

### Installeer etcd client

```bash
sudo apt update && sudo apt install -y etcd-client
```

### Controleer members

```bash
ETCDCTL_API=3 etcdctl member list \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

## Rancher installeren

### Vereisten

- 3 Masters
- 3 Workers
- Kubectl

### Stap 1: Installeer Helm

Installeer Helm op de primary master node:

```bash
sudo snap install helm --classic
```

Controleer de installatie:

```bash
helm version
```

### Stap 2: Installeer cert-manager (VEREIST - voor Rancher)

Cert-manager moet **ALTIJD** vóór Rancher geïnstalleerd worden om certificaatproblemen te voorkomen.

#### Stap 2.1: Installeer cert-manager CRDs

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.crds.yaml
```

#### Stap 2.2: Voeg Jetstack Helm Repository toe

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
```

#### Stap 2.3: Installeer cert-manager via Helm

```bash
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --version v1.13.0
```

**Let op:** De `--set crds.enabled=true` is niet nodig omdat we de CRDs al handmatig hebben geïnstalleerd in stap 2.1.

#### Stap 2.4: Verifieer dat cert-manager volledig draait

Wacht tot alle cert-manager pods de status "Running" hebben:

```bash
kubectl get pods -n cert-manager
```

Je moet 3 pods zien:
- cert-manager
- cert-manager-cainjector
- cert-manager-webhook

Wacht tot alle pods READY zijn (dit kan 1-2 minuten duren):

```bash
kubectl wait --for=condition=ready pod -l app.kubernetes.io/instance=cert-manager -n cert-manager --timeout=300s
```

Controleer of cert-manager correct werkt:

```bash
kubectl get certificate -A
kubectl get issuer -A
```

### Stap 3: Voeg de Rancher Helm Repository toe

```bash
helm repo add rancher-latest https://releases.rancher.com/server-charts/latest
helm repo update
```

### Stap 4: Maak de namespace voor Rancher aan

```bash
kubectl create namespace cattle-system
```

### Stap 5: Installeer Rancher met NodePort

Installeer Rancher **met expliciet NodePort type** om direct toegang te hebben zonder Ingress of LoadBalancer:

```bash
helm install rancher rancher-latest/rancher \
  --namespace cattle-system \
  --set hostname=rancher.local \
  --set replicas=1 \
  --set ingress.enabled=false \
  --set tls=external \
  --set service.type=NodePort \
  --set bootstrapPassword=admin
```

**Belangrijke parameters:**
- `hostname=rancher.local`: Een dummy hostname (niet kritisch zonder Ingress)
- `ingress.enabled=false`: Geen Ingress gebruiken
- `tls=external`: Rancher genereert zelf een self-signed certificaat
- `service.type=NodePort`: Service direct toegankelijk via Node IP + NodePort
- `bootstrapPassword=admin`: Eerste login wachtwoord (wijzig na login!)

### Stap 6: Wacht tot Rancher volledig draait

Controleer of de Rancher pods draaien:

```bash
kubectl get pods -n cattle-system
```

Wacht tot alle Rancher pods de status "Running" hebben:

```bash
kubectl wait --for=condition=ready pod -l app=rancher -n cattle-system --timeout=600s
```

### Stap 7: Controleer Rancher Service en verkrijg NodePort

Bekijk de Rancher service om het NodePort nummer te vinden:

```bash
kubectl get svc rancher -n cattle-system
```

Verkrijg het exacte NodePort nummer voor HTTPS toegang:

```bash
kubectl get svc rancher -n cattle-system -o jsonpath='{.spec.ports[?(@.port==443)].nodePort}'
```

Dit commando geeft een nummer tussen 30000-32767, bijvoorbeeld: `32443`

### Stap 8: Open Rancher in de Browser

1. **Bepaal het IP-adres van je primary master node:**
   ```bash
   hostname -I | awk '{print $1}'
   ```

2. **Open Rancher in je browser:**
   
   Ga naar: `https://<Primary-Master-IP>:<NodePort>`
   
   **Voorbeeld:** Als je primary master IP `192.168.1.100` is en het NodePort `32443`:
   ```
   https://192.168.1.100:32443
   ```

3. **Accepteer de self-signed certificate waarschuwing** in je browser
   - Chrome/Edge: Klik op "Advanced" en dan "Proceed to ... (unsafe)"
   - Firefox: Klik op "Advanced" en dan "Accept the Risk and Continue"

4. **Login met:**
   - Bootstrap wachtwoord: `admin` (zoals ingesteld in stap 5)
   - Je wordt gevraagd een nieuw wachtwoord in te stellen

## Troubleshooting / Debug Commando's

Als Rancher niet bereikbaar is, gebruik dan de volgende commando's om te debuggen:

### Controleer Rancher Pods Status

```bash
kubectl get pods -n cattle-system
kubectl describe pod -l app=rancher -n cattle-system
```

### Controleer Rancher Logs

```bash
kubectl logs -n cattle-system -l app=rancher --tail=100
```

### Controleer Rancher Service

```bash
kubectl get svc rancher -n cattle-system
kubectl describe svc rancher -n cattle-system
```

### Controleer cert-manager Status

```bash
kubectl get pods -n cert-manager
kubectl get certificate -A
kubectl get certificaterequest -A
```

### Controleer cert-manager Logs (bij certificaatproblemen)

```bash
kubectl logs -n cert-manager -l app=cert-manager --tail=100
kubectl logs -n cert-manager -l app=webhook --tail=100
```

### Test NodePort Connectiviteit

Vanaf de master node zelf:

```bash
# Verkrijg het NodePort
NODEPORT=$(kubectl get svc rancher -n cattle-system -o jsonpath='{.spec.ports[?(@.port==443)].nodePort}')
echo "NodePort: $NODEPORT"

# Test connectiviteit
curl -k https://localhost:$NODEPORT
```

### Controleer Firewall (indien connectiviteit problemen)

Als je Rancher niet kunt bereiken vanaf je werkstation, controleer dan de firewall:

```bash
# Ubuntu/Debian - Check firewall status
sudo ufw status

# Open NodePort indien nodig (vervang 32443 met jouw actuele NodePort)
sudo ufw allow 32443/tcp
```

### Volledig overzicht van alle Rancher resources

```bash
kubectl get all -n cattle-system
kubectl get all -n cert-manager
```
