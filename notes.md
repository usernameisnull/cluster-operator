## helm仓库
- http_proxy=http://windows:7890 https_proxy=http://windows:7890 helm pull oci://registry-1.docker.io/bitnamicharts/rabbitmq-cluster-operator --version 4.4.34

## bitnami带来的问题
安装bitnami的charts会报镜像找不到, https://hub.docker.com/r/bitnami/rabbitmq-cluster-operator/tags 这里确实没有镜像了
```go
Events:
  Type     Reason     Age                  From               Message
  ----     ------     ----                 ----               -------
  Normal   Scheduled  3m24s                default-scheduler  Successfully assigned mcamel-system/rocketmq-operator-rabbitmq-cluster-operator-6bcdc77cdf-p7fnm to worker04
  Warning  Failed     2m                   kubelet            Failed to pull image "docker.io/bitnami/rabbitmq-cluster-operator:2.16.1-debian-12-r0": Error response from daemon: Get "https://registry-1.docker.io/v2/": net/http: request canceled while waiting for connection (Client.Timeout exceeded while awaiting headers)
  Normal   Pulling    78s (x4 over 3m24s)  kubelet            Pulling image "docker.io/bitnami/rabbitmq-cluster-operator:2.16.1-debian-12-r0"
  Warning  Failed     63s (x3 over 3m8s)   kubelet            Failed to pull image "docker.io/bitnami/rabbitmq-cluster-operator:2.16.1-debian-12-r0": Error response from daemon: Get "https://registry-1.docker.io/v2/": context deadline exceeded
  Warning  Failed     63s (x4 over 3m8s)   kubelet            Error: ErrImagePull
  Warning  Failed     36s (x6 over 3m7s)   kubelet            Error: ImagePullBackOff
  Normal   BackOff    22s (x7 over 3m7s)   kubelet            Back-off pulling image "docker.io/bitnami/rabbitmq-cluster-operator:2.16.1-debian-12-r0"

root in 󱃾 a223(mcamel-system) /tmp
➜ docker pull docker.io/bitnami/rabbitmq-cluster-operator:2.16.1-debian-12-r0
Error response from daemon: manifest for bitnami/rabbitmq-cluster-operator:2.16.1-debian-12-r0 not found: manifest unknown: manifest unknown
```

## 商业版本的chart和镜像
https://app-catalog.vmware.com/bitnami/apps?filters%5Bname%5D=rabbitmq 

## 改用如下镜像替代
- m.daocloud.io/docker.io/rabbitmq:4.1.4-alpine

## 镜像 & Dockerfile
- https://github.com/rabbitmq/rabbitmq-server/tree/main/packaging/docker-image
- 带-management后缀的和不带这个后缀的有什么区别: https://github.com/rabbitmq/rabbitmq-server/discussions/14737#discussioncomment-14696751