# ☸️ Домашнее задание 1.4: Развертывание приложения в Kubernetes

[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![MicroK8s](https://img.shields.io/badge/MicroK8s-4B0082?style=for-the-badge&logo=ubuntu&logoColor=white)](https://microk8s.io/)
[![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/)

## 📖 О проекте

В рамках данного домашнего задания было развернуто приложение, состоящее из двух контейнеров: **Nginx** (frontend) и **Multitool** (backend). 

**Цели работы:**
- Создать `Deployment` с двумя контейнерами и 3 репликами.
- Обеспечить внутренний доступ к приложениям через `Service` типа `ClusterIP`.
- Обеспечить внешний доступ через `Service` типа `NodePort`.
- Настроить маршрутизацию трафика через `Ingress` по путям `/` и `/api`.

---

## 📂 Структура репозитория

| Файл | Описание |
| :--- | :--- |
| `deployment.yaml` | Манифест Deployment с двумя контейнерами (Nginx и Multitool) |
| `service-clusterip.yaml` | Service типа ClusterIP для доступа внутри кластера |
| `service-nodeport.yaml` | Service типа NodePort для доступа снаружи |
| `service-frontend.yaml` | Service типа ClusterIP для маршрутизации Ingress к Nginx |
| `service-backend.yaml` | Service типа ClusterIP для маршрутизации Ingress к Multitool |
| `ingress.yaml` | Манифест Ingress для маршрутизации по путям `/` и `/api` |
| `1.PNG`, `2.PNG` | Скриншоты, подтверждающие работоспособность |

---

## 🚀 Развертывание

### Предварительные требования
- Установленный кластер Kubernetes (в данном случае используется **MicroK8s**).
- Включенный Ingress-контроллер:
  ```bash
  microk8s enable ingress
