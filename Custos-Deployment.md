1. Create a project named: CustosDeploymentProject
2. Create 4 instances
<img width="798" alt="Screen Shot 2022-05-06 at 3 50 58 PM" src="https://user-images.githubusercontent.com/84322105/167218584-e12d4de7-7851-4d49-9da1-9ea3167baae9.png">
<img width="1244" alt="Screen Shot 2022-05-06 at 5 21 21 PM" src="https://user-images.githubusercontent.com/84322105/167218589-4c62bbfb-fa54-42e8-999b-0191c2b5ef59.png">

3. In one instance, install Rancher by following [this](https://github.com/airavata-courses/terra/wiki/Installing-Rancher---Step--1) link.
4. Remember, you are working on Jetstream 1, so you need to run the following commands:
   a. sudo adduser <username>
   b. passwd <username>
5. Now, we will set up a master-worker K8s cluster using Rancher. Please follow [this](https://github.com/airavata-courses/terra/wiki/Step-2:-Setting-up-Kubernetes-cluster-using-Rancher) link.
6. Choose the calico network when adding nodes to the cluster.
7. Now, login to the master node.
8. Create Namespaces : Custos, Keycloak, Vault
9. Install helm by following [this](https://helm.sh/docs/intro/install/) link
10. Go to https://github.com/airavata-courses/Viyad.git
11. cd custos/deployment_files/

On all the nodes
```
sudo mkdir /bitnami

sudo mkdir /bitnami/mysql

sudo mkdir /bitnami/postgresql

sudo mkdir /hashicorp

sudo mkdir /hashicorp/consul

sudo mkdir /hashicorp/consul/data

chmod 777 -R /hashicorp
```
Make sure all permissions for hashicorp/consul/data directories are changed. 
A few additional folders will be formed in the following steps, but they will all be created in the master node.

12. Deploy cert-manager

```
    cd cert-manager

    kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.8.0/cert-manager.yaml

    kubectl get all -n cert-manager

    kubectl apply -f issuer.yaml
```

13. All of the pods should be running at this point. If not, an error will occur, thus review the kubectl logs to troubleshoot the problem.
14. Deploy keycloak
```
    1. kubectl apply -f keycloak/pv.yaml
    2. kubectl apply -f keycloak/pv1.yaml
    3. kubectl apply -f keycloak/pv2.yaml
    4. helm install keycloak-db-postgresql bitnami/postgresql -f postgresql-values.yaml -n keycloak --version 10.12.3
```
15. Install OLM
```

    kubectl create -f https://raw.githubusercontent.com/operator-framework/operator-lifecycle-manager/master/deploy/upstream/quickstart/crds.yaml

    kubectl create -f https://raw.githubusercontent.com/operator-framework/operator-lifecycle-manager/master/deploy/upstream/quickstart/olm.yaml

    git clone https://github.com/keycloak/keycloak-operator

    cp operator.yaml keycloak-operator/deploy/

    cd keycloak-operator

    make cluster/prepare

    kubectl apply -f deploy/operator.yaml -n keycloak

    cd ..

    kubectl apply -f keycloak-db-secret.yaml -n keycloak

    kubectl apply -f custos-keycloak.yaml -n keycloak

    kubectl apply -f ingress.yaml -n keycloak (Replace hostname in ingress.yaml)
```
16. Get the password by using following commands:
```
    kubectl get secret credential-custos-keycloak -o yaml -n keycloak
```
17. Deploy Vault
```
    sudo mkdir -P /hashicorp/consul/data
    chmod -R 777 /hashicorp

    
     kubectl apply -f vault/pv.yaml
     kubectl apply -f vault/pv1.yaml
     kubectl apply -f vault/storage.yaml

     helm install consul hashicorp/consul --version 0.31.1 -n vault --values vault/consul-config.yaml

     helm install vault hashicorp/vault --namespace vault -f values.yaml --version 0.10.0
```
18. Deploy MySQL
 ```   
    kubectl apply -f custos/pv.yaml
    kubectl apply -f custos/pv1.yaml
    kubectl apply -f custos/pv2.yaml
    helm install mysql bitnami/mysql -f values.yaml -n custos --version 8.8.8
```
19. Deploy custos
    Working on dependencies issues.
    
20. Credit:
    Thanks to Team Terra and ADS Team










