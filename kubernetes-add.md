# How to add a machine to an existing Kubernetes cluster

After have created a Kubernetes cluster (see [here](kubernets-setup)), you can add a machine to the cluster in this way:

## Requirements

- A container runtime (like Docker) installed on each machine. If you don't have it, follow this [guide](docker) to install it.
- To use the docker images pre-built for the CPSwarm project, you need a (free) DockerHub account, (if you don't have it, please visit https:/hub.docker.com/signup, to create it) and you need to send your Docker ID to davide.conzon@linksfoundation.com so it can be added to the CPSwarm organisation.

as sudo

``` bash
apt-get update && apt-get install -y apt-transport-https curl
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb http://apt.kubernetes.io/ kubernetes-xenial main
EOF
apt-get update
apt-get install -y --allow-change-held-packages kubelet kubeadm kubectl 
apt-mark hold kubelet kubeadm kubectl
```

then as user

``` bash
sudo swapoff -a
```
(kubernetes to work properly requires the swap turned off, you can do this running this command everytime you start the node or you can make it permanent modifyig the file and to make that change permanent, edit /etc/fstab and remove or comment-out the swap entry).

Then to join the cluster you need to run the command that you can obtain running on the Master

``` bash
sudo kubeadm token create --print-join-command
```
