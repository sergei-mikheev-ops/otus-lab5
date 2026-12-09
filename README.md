# ДЗ-5: GitLab Pipeline — создание и настройка хранилища в Kubernetes (Rook-Ceph)

Курс OTUS «DevOps. Профессиональный уровень», домашнее задание № 5.

## Задание

1. Написать GitLab Pipeline для деплоя хранилища в Kubernetes-кластере (Rook).
2. Учесть идемпотентность сборки.
3. Добавить оповещения об успешной и неуспешной сборке (e-mail).

## Адаптация под стенд

Вместо Yandex Cloud использован собственный кластер Proxmox + Kubernetes из ДЗ-4
(v1.36.4, 4 ВМ на Debian 13: 1 control-plane + 3 worker). Хранилище:
**Rook-Ceph 1.20.10** (Ceph Tentacle, образ `quay.io/ceph/ceph:v20.2.4`),
replica 3 / failureDomain host, raw-диски 20 GB на трёх worker'ах.

Базовая инфраструктура (ВМ, раннер, CI/CD-переменные) — в репозитории `otus/lab_4`
на лабораторном GitLab (192.168.102.111); в этом репозитории собрана полная
конфигурация решения ДЗ-5.

## Структура

```
├── .gitlab-ci.yml                          # pipeline: validate → plan → apply (manual) →
│                                           #   deploy → verify → prepare → storage → verify-storage
├── terraform/                              # ВМ: 4 ноды + raw-диски 20 GB под OSD
│                                           #   (провайдер bpg/proxmox 0.116.0, backend http)
├── ansible/
│   ├── group_vars/zz-overrides.yml         # containerd + calico
│   ├── verify.yml                          # assert: 4 ноды Ready
│   └── prepare-storage.yml                 # lvm2, модуль rbd, диск данных
│                                           #   (идемпотентен, в т.ч. после создания OSD)
├── rook/
│   ├── ceph-csi-drivers-values.yaml        # CSI-драйверы rbd/cephfs
│   ├── rook-ceph-cluster-values.yaml       # OSD на 3 worker'ах (deviceFilter),
│   │                                       #   filesystem/objectstore отключены
│   ├── test-pvc.yaml                       # тестовый PVC (StorageClass ceph-block)
│   └── test-pod.yaml                       # тест записи/чтения (WRITE_READ_MARKER_OK)
├── charts/                                 # чарты Rook v1.20.10 + ceph-csi-drivers 1.0.4
│                                           #   (закреплены; зависимости вложены — офлайн-установка)
└── tools/                                  # helm v3.22.2 (закреплён в репозитории)
```

## Закреплённые версии

| Компонент | Версия |
|---|---|
| Rook (чарты rook-ceph / rook-ceph-cluster) | v1.20.10 (официально k8s 1.31–1.37) |
| Ceph (образ) | quay.io/ceph/ceph:v20.2.4 |
| ceph-csi-drivers (чарт) | 1.0.4 |
| Helm | v3.22.2 (в `tools/`) |
| kubectl | v1.36.4 (в образе kubespray, равен версии кластера) |
| Terraform / провайдер | 1.12.2 / bpg/proxmox 0.116.0 |
| Kubespray | v2.32.0 |

Чарты и helm-бинарник закреплены в репозитории сознательно: внешние источники
(`get.helm.sh`, `charts.rook.io`) из лаборатории практически недоступны.

## Секреты

Все секреты — только в CI/CD-переменных GitLab (`TF_VAR_pve_token_secret` —
masked+protected, `K8S_SSH_PRIVATE_KEY` и `KUBECONFIG` — File, protected).
В репозитории секретов нет.

## Результат

Пайплайн #76 (пустой коммит — идемпотентность): все стадии зелёные.
Terraform «No changes» (exit 0), apply «0 added, 0 changed, 0 destroyed»,
helm-установка без изменения содержимого релизов. CephCluster рабочее состояние
без ERR (3 OSD up/in), StorageClass `ceph-block`: тестовый PVC Bound,
запись/чтение подтверждены (WRITE_READ_MARKER_OK).

Полный отчёт (ход выполнения, инциденты, компромиссы) — сдан отдельно на платформе.