# How to add a machine to an existing Kubernetes cluster

After have created a Kubernetes cluster (see [here](kubernets-setup)), you can add a machine to the cluster in this way:

## Requirements

- A container runtime (like Docker, version suggested by kubernetes: 18.09) installed on each machine. If you don't have it, follow this [guide](docker) to install it.
- If you want to be able to update the docker images pre-built for the CPSwarm project, you need a (free) DockerHub account, (if you don't have it, please visit https:/hub.docker.com/signup, to create it) and you need to send your Docker ID to davide.conzon@linksfoundation.com so it can be added to the CPSwarm organisation.

## Instructions

as root (after run sudo su)

``` bash
swapoff -a
```
This is used to turn of swapping, which is a pre-requisite of Kubernetes to work. If done in this way, this instruction has to be run at every restart of the machine. To make it permanent, you need to modify 

``` bash
/etc/fstab 
```

removing any reference to swap.


Then if you are joining a new cluster and you have already an installion of Kubernetes done on your PC, you need to run:

``` bash
kubeadm reset
rm -rf $HOME/.kube/*
apt-get purge kubeadm kubectl kubelet kubernetes-cni kube*
rm -rf /opt/cni/bin/*
apt-get autoremove -y
```

Then you can start the installation, running these commands

``` bash
apt-get update && apt-get install -y apt-transport-https curl
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb http://apt.kubernetes.io/ kubernetes-xenial main
EOF
apt-get update
```

currently the dashboard is not supported in kubernetes version 1.16, if you want to use the dashboard install the previous kubernetes version, with these instructions:

``` bash
apt-mark unhold kubelet && apt-get update && apt-get install -y kubelet=1.15.5-00 && apt-mark hold kubelet
apt-mark unhold kubectl && apt-get install -y kubectl=1.15.5-00 && apt-mark hold kubectl
apt-mark unhold kubeadm && apt-get install -y kubeadm=1.15.5-00 && apt-mark hold kubeadm
```

instead to install the latest version

``` bash
apt-get install -y --allow-change-held-packages kubelet kubeadm kubectl 
apt-mark hold kubelet kubeadm kubectl
```

then as user (run exit, to exit from root)


(kubernetes to work properly requires the swap turned off, you can do this running this command everytime you start the node or you can make it permanent modifyig the file and to make that change permanent, edit /etc/fstab and remove or comment-out the swap entry).

Then to join the cluster you need to run the command that you can obtain running on Master node

``` bash
sudo kubeadm token create --print-join-command
```

If executing this instruction you recceive a warning about the cfgroup driver, you can open

``` bash
/var/lib/kubelet/kubeadm-flags.env
```

and replace

``` bash
KUBELET_KUBEADM_ARGS="--cgroup-driver=cgroupf
``` 

with

``` bash
KUBELET_KUBEADM_ARGS="--cgroup-driver=systemd
``` 

and then run

``` bash
systemctl daemon-reload
systemctl restart kubelet
``` 


