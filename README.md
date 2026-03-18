# k8s-homework-9

## Задание 1

Для выполнения задания был использован kubespray.

В каталоге [playbook](https://github.com/RiteHist/k8s-homework-9/blob/main/playbook) были созданы следующие файлы:

- [requirements.yaml](https://github.com/RiteHist/k8s-homework-9/blob/main/playbook/requirements.yaml): для загрузки kubespray в виде коллекции
- [main.yaml](https://github.com/RiteHist/k8s-homework-9/blob/main/playbook/main.yaml): play, запускающий kubespray
- [inventory/group_vars/all.yaml](https://github.com/RiteHist/k8s-homework-9/blob/main/playbook/inventory/group_vars/all.yaml): файл переменных
- [inventory/inventory.ini](https://github.com/RiteHist/k8s-homework-9/blob/main/playbook/inventory/inventory.ini): inventory-файл со списком хостов и определением их в необходимые группы

Конечный результат выполнения комманды `ansible-playbook -i inventory/inventory.ini --become --become-user=root main.yaml` для запуска kubespray:

![alt text](https://github.com/RiteHist/k8s-homework-9/blob/main/media/1.PNG?raw=true)

Результат выполнения комманды `kubectl get nodes` на control plane ноде:

![alt text](https://github.com/RiteHist/k8s-homework-9/blob/main/media/2.PNG?raw=true)
