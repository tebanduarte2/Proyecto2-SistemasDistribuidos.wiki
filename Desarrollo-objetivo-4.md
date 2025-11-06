# arquitectura general

Intentamos con MySQL usando el chart de Bitnami, primero probando con EBS pero no teníamos permisos, luego intentamos con EFS que ya estaba creado y teníamos el ID, hicimos los PV y PVC correspondientes, y configuramos el MySQL con replicación (primary y secondary), pero al final los pods no arrancaban bien por temas de permisos y de almacenamiento, entonces no se pudo completar el despliegue. La intención era que la base de datos quedara corriendo dentro del clúster y nuestra app pudiera conectarse a ella como servicio, pero por estas limitaciones no se logró.
```bash
$ history
    1  aws eks update-kubeconfig --region us-east1-1 --name 
    2  aws eks update-kubeconfig --region us-east-1 --name 
    3  aws eks update-kubeconfig --region us-east-1 --name bookstore-eks
    4  helm repo add bitnami https://charts.bitnami.com/bitnami
    5  curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
    6  chmod 700 get_helm.sh
    7  ./get_helm.sh
    8  chmod 700 get_helm.sh
    9  helm repo add bitnami https://charts.bitnami.com/bitnami
   10  helm repo update
   11  kubectl get storageclass
   12  helm install bookstore-mysql bitnami/mysql   --set architecture=replication   --set auth.rootPassword=Root123!   --set auth.database=bookstore   --set primary.persistence.storageClass=gp2   --set secondary.persistence.storageClass=gp2
   13  kubectl get pods -o wide
   14  kubectl get pvc
   15  kubectl describe pvc data-bookstore-mysql-primary-0
   16  kubectl apply -k "github.com/kubernetes-sigs/aws-ebs-csi-driver/deploy/kubernetes/overlays/stable/?ref=master"
   17  kubectl get pods -n kube-system | grep ebs
   18  kubectl get pvc
   19  clear
   20  kubectl get nodes -o wide
   21  helm upgrade bookstore-mysql bitnami/mysql   --set architecture=replication   --set auth.rootPassword=Root123!   --set auth.database=bookstore   --set primary.persistence.storageClass=efs-sc   --set secondary.persistence.storageClass=efs-sc
   22  helm uninstall bookstore-mysql
   23  kubectl delete pvc data-bookstore-mysql-primary-0 data-bookstore-mysql-secondary-0
   24  helm uninstall bookstore-mysql
   25  kubectl delete pvc data-bookstore-mysql-primary-0 data-bookstore-mysql-secondary-0
   26  helm uninstall bookstore-mysql
   27  kubectl delete pvc data-bookstore-mysql-primary-0 data-bookstore-mysql-secondary-0
   28  helm install bookstore-mysql bitnami/mysql   --set architecture=replication   --set auth.rootPassword=Root123!   --set auth.database=bookstore   --set primary.persistence.storageClass=efs-sc   --set secondary.persistence.storageClass=efs-sc
   29  kubectl get pods -w
   30  kubectl get pvc
   31  kubectl describe pvc data-bookstore-mysql-primary-0
   32  nano pv-bookstore-mysql-primary.yaml
   33  nano pv-bookstore-mysql-secondary.yaml
   34  kubectl apply -f pv-bookstore-mysql-primary.yaml
   35  kubectl apply -f pv-bookstore-mysql-secondary.yaml
   36  kubectl get pv
   37  kubectl get pvc
   38  kubectl get pv
   39  nano pvc-bookstore-mysql-primary.yaml
   40  nano pvc-bookstore-mysql-secondary.yaml
   41  kubectl apply -f pvc-bookstore-mysql-primary.yaml
   42  kubectl apply -f pvc-bookstore-mysql-secondary.yaml
   43  kubectl get pvc
   44  helm uninstall bookstore-mysql
   45  kubectl delete pvc -l app.kubernetes.io/instance=bookstore-mysql
   46  helm install bookstore-mysql bitnami/mysql   --set architecture=replication   --set auth.rootPassword=Root123!   --set auth.database=bookstore   --set primary.persistence.existingClaim=pvc-bookstore-mysql-primary   --set secondary.persistence.existingClaim=pvc-bookstore-mysql-secondary
   47  kubectl get pods -w
   48  helm uninstall bookstore-mysql
   49  kubectl delete pod bookstore-mysql-primary-0 --force --grace-period=0
   50  kubectl delete pod bookstore-mysql-secondary-0 --force --grace-period=0
   51  nano mysql-primary.yaml
   52  kubectl apply -f mysql-primary.yaml
   53  nano mysql-secondary.yaml
   54  kubectl apply -f mysql-secondary.yaml