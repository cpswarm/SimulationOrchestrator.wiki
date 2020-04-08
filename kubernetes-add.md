# How to add a machine to an existing Kubernetes cluster

After have created a Kubernetes cluster (see [here](kubernets-setup)), you can add a machine to the cluster in this way:

## Requirements

- A container runtime (like Docker, version suggested by kubernetes: 18.09) installed on each machine. If you don't have it, follow this [guide](docker) to install it.
- If you want to be able to update the docker images pre-built for the CPSwarm project, you need a (free) DockerHub account, (if you don't have it, please visit https:/hub.docker.com/signup, to create it) and you need to send your Docker ID to davide.conzon@linksfoundation.com so it can be added to the CPSwarm organisation.

## Instructions

as root (after running `sudo su`)

``` bash
swapoff -a
```
(kubernetes to work properly requires the swap turned off, you can do this running this command every time you start the node or you can make it permanent modifying the file and to make that change permanent, edit `/etc/fstab` file and remove or comment-out the swap entry).

Then if you are joining an existing cluster and you have already an installation of Kubernetes done on your PC, you need to run the following commands to uninstall them, otherwise, skip them:

``` bash
kubeadm reset
apt-get purge kubeadm kubectl kubelet kubernetes-cni kube*
rm -rf /opt/cni/bin/*
apt-get autoremove
```

Then you can restart the installation, running these commands:

``` bash
apt-get update && apt-get install -y apt-transport-https curl
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb http://apt.kubernetes.io/ kubernetes-xenial main
EOF
apt-get update
```

currently the dashboard is not supported in kubernetes version 1.16, if you want to use the dashboard, please install the previous kubernetes version, with these instructions:

``` bash
apt-mark unhold kubelet && apt-get update && apt-get install -y kubelet=1.15.5-00 && apt-mark hold kubelet
apt-mark unhold kubectl && apt-get install -y kubectl=1.15.5-00 && apt-mark hold kubectl
apt-mark unhold kubeadm && apt-get install -y kubeadm=1.15.5-00 && apt-mark hold kubeadm
```

instead, to install the latest version, run:

``` bash
apt-get install -y --allow-change-held-packages kubelet kubeadm kubectl 
apt-mark hold kubelet kubeadm kubectl
```

then to work as a user (please run `exit`, to exit from root mode)

Then to join an existing cluster, you need to ask for the command (which starts with `sudo kubeadm join ...`) from the person who obtained by running the following instruction when creating the Kubernetes cluster:

``` bash
sudo kubeadm token create --print-join-command
```

If after executing the `sudo kubeadm join ...` instruction, you receive a warning about the detected cgroupf driver is `cgroupfs`, but the recommended driver is `systemd`, you can ignore this warning, it's just because the docker's default cgroup driver is `cgroupfs`, and kubelet will align with it by default to avoid problems on different OS. Optionally, to remove the warning, you can first of all check that your docker has the default cfgroups with the command:

``` bash
docker info |grep -i cgroup
```

then, open the file:

``` bash
/var/lib/kubelet/kubeadm-flags.env
```

to replace

``` bash
KUBELET_KUBEADM_ARGS="--cgroup-driver=cgroupf
``` 

with

``` bash
KUBELET_KUBEADM_ARGS="--cgroup-driver=systemd
``` 

and then run:

``` bash
systemctl daemon-reload
systemctl restart kubelet
``` 
To check kubelet's log, run:
``` bash
sudo journalctl -xeu kubelet
```
## Restart Kubelet
``` bash
sudo service kubelet restart
sudo service kubelet status
```
## Troubleshooting

1. When executing the `sudo kubeadm join ...` instruction, in case that you get an error saying that kubeadm join failed because it can not run with swap on, then following the steps:

   ``` bash
   sudo kubeadm reset
   sudo kubeadm join [api-server-endpoint] [--token] [--discovery-token-ca-cert-hash] --ignore-preflight- errors=Swap
   ``` 
1. If the node doesn't work in case cluster upgraded or the token used to join the cluster has expired, you can generate a new join token on Kubernetes master, then run the following commands on node machine to rejoin:

   ``` bash
   sudo kubeadm reset
   sudo swapoff -a
   sudo kubeadm join [api-server-endpoint] [--token] [--discovery-token-ca-cert-hash] --ignore-preflight-errors=Swap
   ``` 

To join the cluster after restarting the machine, Please run:

``` bash
sudo swapoff -a
```