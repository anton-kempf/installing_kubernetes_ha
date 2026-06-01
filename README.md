# Установка Kubernetes-кластера (kubeadm) --- HA режим

## Цель работы

Развернуть Kubernetes-кластер с использованием kubeadm и containerd.

## Итоговая архитектура

### Control-plane (HA)

-   master1 (192.168.56.11)
-   master2 (192.168.56.12)
-   master3 (192.168.56.13)

### Worker nodes

-   worker1 (192.168.56.21)
-   worker2 (192.168.56.22)

### CRI

-   containerd

### CNI

-   Calico

![1](./img/1.png)
![2](./img/2.png)

------------------------------------------------------------------------

## Выполненные задания

### Задание 1

Базовая установка Kubernetes-кластера kubeadm (1 master + workers в
лабораторных итерациях).

### Задание 2\* (HA кластер --- выполнено)

Развёрнут HA Kubernetes cluster: - 3 control-plane nodes - stacked etcd
cluster (3 members) - 2 worker nodes - Calico networking

------------------------------------------------------------------------




