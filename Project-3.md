**Kubernetes Setup:**

We have used terraform and OpenStack CLI for creating the instances.
Ansible playbooks is used to connect the instances and run it to setup kubernetes.
Connect the master node and run the yaml files for running deployment and services.


We have used a remote machine with ubuntu image.
After opening the terminal, write the following commands:

1. Create SSH Key
sudo su
ssh-keygen

2.Download the openrc file from below link:
https://docs.jetstream-cloud.org/ui/cli/openrc/
Run the following command:
source <openrc.sh>

3.Once the Kubernetes is successfully installed in the cluster, we have to start the deployment and the services.

4. Once the setup is done we can test using below command.
ssh ubuntu@$IP
sudo su
kubectl get all