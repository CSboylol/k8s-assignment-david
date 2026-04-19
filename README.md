# Kubernetes Assignment - David

This repository contains my solutions for the Kubernetes assignment.

## Completed Tasks

1. Created an NGINX pod:
   - Name: `nginx-pod-david`
   - Image: `nginx:alpine`

2. Created a Redis messaging pod:
   - Name: `messaging`
   - Image: `redis:alpine`
   - Label: `tier=msg`

3. Created a namespace:
   - `apx-x998-david`

4. Exported the list of nodes in JSON format:
   - File: `/tmp/nodes-david`

5. Created `messaging-service` imperatively using `kubectl expose`

6. Created `messaging-service` declaratively using YAML

7. Created a deployment:
   - Name: `hr-web-app`
   - Image: `kodekloud/webapp-color`
   - Replicas: `2`

8. Created a static pod on the control-plane node:
   - Name: `static-busybox`
   - Image: `busybox`
   - Command: `sleep 1000`

9. Created a pod in namespace `finance-david`:
   - Name: `temp-bus`
   - Image: `redis:alpine`

10. Created a PersistentVolume:
   - Name: `pv-analytics`
   - Capacity: `100Mi`
   - AccessMode: `ReadWriteMany`
   - HostPath: `/pv/data-analytics`

## Repository Files

- `README.md`
- `commands-yourname.txt`
- `manifests/messaging-service.yaml`
- `manifests/pv-analytics.yaml`
- `manifests/static-busybox.yaml`
