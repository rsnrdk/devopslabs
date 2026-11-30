# Звіт до ЛР-3: розгортання застосунку в Kubernetes

- **Застосунок:** `nest-devops` (Nest.js + PostgreSQL), сторінка з версією і подом, ендпоінти `/version`, `/api/info`, `/health/live`, `/health/ready`.
- **Кластер:** minikube, драйвер docker.
- **Образи:** `ghcr.io/rsnrdk/nest-devops:1.0.0` і `:1.1.0`. Їх публікує CI за git-тегами `v1.0.0` і `v1.1.0`; тег `latest` не використовується.
- **Маніфести:** каталог [`k8s/`](../k8s), по одному файлу на об'єкт.

Нижче збережений вивід команд, знятий 2026-11-30 на кластері minikube.
Запити «з кластера» виконуються з тимчасового пода (busybox/curl): з Windows і драйвером docker NodePort напряму недоступний.
У браузері застосунок відкривається командою `minikube service nest-devops -n nest-devops`.

## 2. Локальний кластер

```console
$ minikube version
minikube version: v1.39.0
commit: 7a9f6a841470a207de8cf4bafcccee0969d8ba10
```

```console
$ kubectl get nodes -o wide
NAME       STATUS   ROLES           AGE     VERSION   INTERNAL-IP    EXTERNAL-IP   OS-IMAGE                         KERNEL-VERSION                              CONTAINER-RUNTIME
minikube   Ready    control-plane   4d11h   v1.37.0   192.168.49.2   <none>        Debian GNU/Linux 12 (bookworm)   6.18.58.1-microsoft-standard-WSL2 (amd64)   containerd://2.3.4
```

```console
$ kubectl get pods -n kube-system
NAME                               READY   STATUS    RESTARTS        AGE
coredns-559f6c778d-5h9qz           1/1     Running   1 (7m38s ago)   4d11h
etcd-minikube                      1/1     Running   1 (7m38s ago)   4d11h
kindnet-xqllx                      1/1     Running   1 (7m38s ago)   4d11h
kube-apiserver-minikube            1/1     Running   1 (7m38s ago)   4d11h
kube-controller-manager-minikube   1/1     Running   1 (7m38s ago)   4d11h
kube-proxy-qfkzz                   1/1     Running   1 (7m38s ago)   4d11h
kube-scheduler-minikube            1/1     Running   1 (7m38s ago)   4d11h
metrics-server-768f9f6999-v2g2w    1/1     Running   2 (6m58s ago)   4d11h
storage-provisioner                1/1     Running   2 (7m9s ago)    4d11h
```

```console
$ minikube addons list | grep -E "metrics-server|ingress "
│ ingress                     │ minikube │ enabled ✅ │ Kubernetes                             │
│ metrics-server              │ minikube │ enabled ✅ │ Kubernetes                             │
```


## 5. Розгортання застосунку


### a) Усі маніфести однією командою з каталогу

```console
$ kubectl apply -f k8s/
namespace/nest-devops created
configmap/nest-devops-config created
secret/nest-devops-secrets created
persistentvolumeclaim/nest-devops-postgres-data created
deployment.apps/nest-devops-postgres created
service/nest-devops-postgres created
deployment.apps/nest-devops created
service/nest-devops created
ingress.networking.k8s.io/nest-devops created
```


### b) Створені об'єкти: поди, Deployment, ReplicaSet, Service

```console
$ kubectl get pods,deployments,replicasets,services,ingress,pvc -n nest-devops
NAME                                        READY   STATUS    RESTARTS   AGE
pod/nest-devops-86b94b4b8f-26hfd            1/1     Running   0          8s
pod/nest-devops-86b94b4b8f-pn6hr            1/1     Running   0          8s
pod/nest-devops-postgres-7495f46cdd-2tchf   1/1     Running   0          8s

NAME                                   READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nest-devops            2/2     2            2           8s
deployment.apps/nest-devops-postgres   1/1     1            1           8s

NAME                                              DESIRED   CURRENT   READY   AGE
replicaset.apps/nest-devops-86b94b4b8f            2         2         2       8s
replicaset.apps/nest-devops-postgres-7495f46cdd   1         1         1       8s

NAME                           TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
service/nest-devops            NodePort    10.106.37.18     <none>        80:30080/TCP   8s
service/nest-devops-postgres   ClusterIP   10.109.178.158   <none>        5432/TCP       8s

NAME                                    CLASS   HOSTS               ADDRESS        PORTS   AGE
ingress.networking.k8s.io/nest-devops   nginx   nest-devops.local   192.168.49.2   80      8s

NAME                                              STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/nest-devops-postgres-data   Bound    pvc-8eff29de-12fd-4bb7-b6b5-2d18a90a4ac0   1Gi        RWO            standard       <unset>                 8s
```


### c) Застосунок працює

```console
$ wget -qO- http://nest-devops/api/info
{"version":"1.0.0","environment":"minikube","greeting":"Hello from Kubernetes","instance":"nest-devops-86b94b4b8f-26hfd"}
```

```console
$ wget -qO- http://nest-devops/ | grep -E '<h1>|version|served by|Total visits'
  <h1>Hello from Kubernetes</h1>
  <span class="version">v1.0.0</span>
    <p>This page was served by pod <code>nest-devops-86b94b4b8f-pn6hr</code></p>
    <p>Total visits: <b>1</b></p>
```

Через Ingress (запит до контролера ingress-nginx з заголовком `Host: nest-devops.local`):

```console
$ wget -qO- --header 'Host: nest-devops.local' http://ingress-nginx-controller.ingress-nginx/version
{"version":"1.0.0"}
```


### d) Значення з ConfigMap і Secret у контейнері

```console
$ kubectl exec -n nest-devops deploy/nest-devops -- printenv APP_ENV APP_GREETING DB_HOST DB_PORT DB_NAME DB_USER DB_PASSWORD ADMIN_TOKEN
minikube
Hello from Kubernetes
nest-devops-postgres
5432
app
app
minikube-db-password
minikube-admin-token
```

Secret справді використовується застосунком: без токена `DELETE /api/visits` відповідає 401, а з `ADMIN_TOKEN` із Secret — 200.

```console
$ curl -s -X DELETE http://nest-devops/api/visits
{"message":"Invalid admin token","error":"Unauthorized","statusCode":401}
```

```console
$ curl -s -X DELETE -H 'x-admin-token: minikube-admin-token' http://nest-devops/api/visits
{"deleted":1}
```


## 6. Керування життєвим циклом


### a) Самовідновлення

```console
$ kubectl get pods -n nest-devops -l app.kubernetes.io/name=nest-devops
NAME                           READY   STATUS    RESTARTS   AGE
nest-devops-86b94b4b8f-26hfd   1/1     Running   0          28s
nest-devops-86b94b4b8f-pn6hr   1/1     Running   0          28s
```

```console
$ kubectl delete pod -n nest-devops nest-devops-86b94b4b8f-26hfd
pod "nest-devops-86b94b4b8f-26hfd" deleted from nest-devops namespace
```

```console
$ kubectl get pods -n nest-devops -l app.kubernetes.io/name=nest-devops
NAME                           READY   STATUS    RESTARTS   AGE
nest-devops-86b94b4b8f-jjv97   1/1     Running   0          10s
nest-devops-86b94b4b8f-pn6hr   1/1     Running   0          38s
```

Deployment (через ReplicaSet) одразу створив новий под замість видаленого: бажана кількість реплік (2) відновлена.


### b) Масштабування і розподіл трафіку

```console
$ kubectl scale deployment nest-devops -n nest-devops --replicas=4
deployment.apps/nest-devops scaled
```

```console
$ kubectl get pods -n nest-devops -l app.kubernetes.io/name=nest-devops -o wide
NAME                           READY   STATUS    RESTARTS   AGE   IP            NODE       NOMINATED NODE   READINESS GATES
nest-devops-86b94b4b8f-bqckm   1/1     Running   0          7s    10.244.0.33   minikube   <none>           <none>
nest-devops-86b94b4b8f-jjv97   1/1     Running   0          17s   10.244.0.31   minikube   <none>           <none>
nest-devops-86b94b4b8f-pn6hr   1/1     Running   0          45s   10.244.0.25   minikube   <none>           <none>
nest-devops-86b94b4b8f-rjdgs   1/1     Running   0          7s    10.244.0.32   minikube   <none>           <none>
```

40 запитів до Service. Кожна відповідь каже, який под її обробив (`/api/info` відповідає з `Connection: close`, тож кожен запит — нове з'єднання і новий вибір пода):

```console
$ for i in $(seq 40); do wget -qO- http://nest-devops/api/info; echo; done | grep -o 'nest-devops-[a-z0-9-]*' | sort | uniq -c
      4 nest-devops-86b94b4b8f-bqckm
     14 nest-devops-86b94b4b8f-jjv97
     11 nest-devops-86b94b4b8f-pn6hr
     11 nest-devops-86b94b4b8f-rjdgs
```

```console
$ kubectl top pods -n nest-devops
NAME                                    CPU(cores)   MEMORY(bytes)   
nest-devops-86b94b4b8f-bqckm            82m          34Mi            
nest-devops-86b94b4b8f-jjv97            44m          33Mi            
nest-devops-86b94b4b8f-pn6hr            20m          34Mi            
nest-devops-86b94b4b8f-rjdgs            97m          34Mi            
nest-devops-postgres-7495f46cdd-2tchf   38m          41Mi            
```

```console
$ kubectl scale deployment nest-devops -n nest-devops --replicas=2
deployment.apps/nest-devops scaled
```


### c) Оновлення на версію 1.1.0 (rolling update) і e) доступність під час оновлення

Паралельно з оновленням під у кластері 60 секунд кожні 0.1 с запитує `/version` і рахує успішні й невдалі відповіді.

```console
$ kubectl set image deployment/nest-devops -n nest-devops app=ghcr.io/rsnrdk/nest-devops:1.1.0
deployment.apps/nest-devops image updated
```

```console
$ kubectl annotate deployment/nest-devops -n nest-devops kubernetes.io/change-cause='update to 1.1.0' --overwrite
deployment.apps/nest-devops annotated
```

```console
$ kubectl rollout status deployment/nest-devops -n nest-devops
Waiting for deployment "nest-devops" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "nest-devops" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "nest-devops" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "nest-devops" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "nest-devops" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "nest-devops" rollout to finish: 1 old replicas are pending termination...
deployment "nest-devops" successfully rolled out
```

```console
$ kubectl get replicasets -n nest-devops -l app.kubernetes.io/name=nest-devops
NAME                     DESIRED   CURRENT   READY   AGE
nest-devops-6bd9dc5876   2         2         2       13s
nest-devops-86b94b4b8f   0         0         0       87s
```

Результат навантаження під час оновлення (підряд однакові відповіді згорнуто, число зліва — кількість):

```console
$ kubectl logs loader -n nest-devops | uniq -c
    106 {"version":"1.0.0"}
      1 {"version":"1.1.0"}
      1 {"version":"1.0.0"}
      5 {"version":"1.1.0"}
      6 {"version":"1.0.0"}
      1 {"version":"1.1.0"}
      ... (версії чергуються, поки працюють старі й нові поди) ...
      1 OK=556 FAIL=0
```

Жодної невдалої відповіді (`FAIL=0`): нові поди отримують трафік лише після readiness-проби, а `maxUnavailable: 0` не дає прибрати старі поди раніше.


### d) Історія оновлень і відкат

```console
$ kubectl rollout history deployment/nest-devops -n nest-devops
deployment.apps/nest-devops 
REVISION  CHANGE-CAUSE
1         <none>
2         update to 1.1.0

```

```console
$ kubectl rollout undo deployment/nest-devops -n nest-devops
Warning: resource deployments/nest-devops was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.
deployment.apps/nest-devops rolled back
```

```console
$ kubectl rollout status deployment/nest-devops -n nest-devops
Waiting for deployment "nest-devops" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "nest-devops" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "nest-devops" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "nest-devops" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "nest-devops" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "nest-devops" rollout to finish: 1 old replicas are pending termination...
deployment "nest-devops" successfully rolled out
```

```console
$ kubectl rollout history deployment/nest-devops -n nest-devops
deployment.apps/nest-devops 
REVISION  CHANGE-CAUSE
2         update to 1.1.0
3         <none>

```

```console
$ wget -qO- http://nest-devops/version
{"version":"1.0.0"}
```


## 7. Діагностика


### a) Неіснуючий тег образу

```console
$ kubectl set image deployment/nest-devops -n nest-devops app=ghcr.io/rsnrdk/nest-devops:9.9.9
deployment.apps/nest-devops image updated
```

```console
$ kubectl get pods -n nest-devops -l app.kubernetes.io/name=nest-devops
NAME                           READY   STATUS             RESTARTS   AGE
nest-devops-59f5448f45-5f6r7   0/1     ImagePullBackOff   0          25s
nest-devops-86b94b4b8f-9xw4q   1/1     Running            0          35s
nest-devops-86b94b4b8f-ffjwg   1/1     Running            0          41s
```


### b) Причина: опис пода і події

```console
$ kubectl describe pod -n nest-devops nest-devops-59f5448f45-5f6r7   # розділ Events
Events:
  Type     Reason     Age                From               Message
  ----     ------     ----               ----               -------
  Normal   Scheduled  25s                default-scheduler  Successfully assigned nest-devops/nest-devops-59f5448f45-5f6r7 to minikube
  Normal   BackOff    24s                kubelet            spec.containers{app}: Back-off pulling image "ghcr.io/rsnrdk/nest-devops:9.9.9"
  Warning  Failed     24s                kubelet            spec.containers{app}: Error: ImagePullBackOff
  Normal   Pulling    12s (x2 over 25s)  kubelet            spec.containers{app}: Pulling image "ghcr.io/rsnrdk/nest-devops:9.9.9"
  Warning  Failed     12s (x2 over 24s)  kubelet            spec.containers{app}: Failed to pull image "ghcr.io/rsnrdk/nest-devops:9.9.9": rpc error: code = NotFound desc = failed to pull and unpack image "ghcr.io/rsnrdk/nest-devops:9.9.9": failed to resolve reference "ghcr.io/rsnrdk/nest-devops:9.9.9": ghcr.io/rsnrdk/nest-devops:9.9.9: not found
  Warning  Failed     12s (x2 over 24s)  kubelet            spec.containers{app}: Error: ErrImagePull
```

Причина у подіях: `ghcr.io/rsnrdk/nest-devops:9.9.9: not found`, такого тега в реєстрі немає. Старі поди продовжують обслуговувати запити, бо новий под ніколи не стає ready.


### c) Логи контейнера і вхід у контейнер

```console
$ kubectl logs -n nest-devops nest-devops-86b94b4b8f-9xw4q
[Nest] 1  - 11/30/2026, 11:20:46 AM     LOG [NestFactory] Starting Nest application...
[Nest] 1  - 11/30/2026, 11:20:46 AM     LOG [InstanceLoader] AppModule dependencies initialized +77ms
[Nest] 1  - 11/30/2026, 11:20:46 AM     LOG [RoutesResolver] AppController {/}: +8ms
[Nest] 1  - 11/30/2026, 11:20:46 AM     LOG [RouterExplorer] Mapped {/, GET} route +4ms
[Nest] 1  - 11/30/2026, 11:20:46 AM     LOG [RouterExplorer] Mapped {/version, GET} route +0ms
[Nest] 1  - 11/30/2026, 11:20:46 AM     LOG [RouterExplorer] Mapped {/api/info, GET} route +2ms
[Nest] 1  - 11/30/2026, 11:20:46 AM     LOG [RouterExplorer] Mapped {/api/visits, GET} route +0ms
[Nest] 1  - 11/30/2026, 11:20:46 AM     LOG [RouterExplorer] Mapped {/api/visits, DELETE} route +1ms
[Nest] 1  - 11/30/2026, 11:20:46 AM     LOG [RoutesResolver] HealthController {/health}: +0ms
[Nest] 1  - 11/30/2026, 11:20:46 AM     LOG [RouterExplorer] Mapped {/health/live, GET} route +1ms
[Nest] 1  - 11/30/2026, 11:20:46 AM     LOG [RouterExplorer] Mapped {/health/ready, GET} route +0ms
[Nest] 1  - 11/30/2026, 11:20:46 AM     LOG [NestApplication] Nest application successfully started +2ms
[Nest] 1  - 11/30/2026, 11:20:46 AM     LOG [Bootstrap] Listening on port 3000, version 1.0.0
[Nest] 1  - 11/30/2026, 11:20:50 AM     LOG [DatabaseService] Database schema is ready
```

Інтерактивний вхід: `kubectl exec -it -n nest-devops deploy/nest-devops -- sh`. Те саме неінтерактивно, щоб зберегти вивід:

```console
$ kubectl exec -n nest-devops nest-devops-86b94b4b8f-9xw4q -- sh -c 'whoami; hostname; ls /app; node -v'
node
nest-devops-86b94b4b8f-9xw4q
dist
node_modules
package.json
v24.22.3
```


### d) Виправлення

```console
$ kubectl rollout undo deployment/nest-devops -n nest-devops
Warning: resource deployments/nest-devops was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.
deployment.apps/nest-devops rolled back
```

```console
$ kubectl rollout status deployment/nest-devops -n nest-devops
deployment "nest-devops" successfully rolled out
```

```console
$ kubectl get pods -n nest-devops
NAME                                    READY   STATUS        RESTARTS   AGE
nest-devops-59f5448f45-5f6r7            0/1     Terminating   0          27s
nest-devops-86b94b4b8f-9xw4q            1/1     Running       0          37s
nest-devops-86b94b4b8f-ffjwg            1/1     Running       0          43s
nest-devops-postgres-7495f46cdd-2tchf   1/1     Running       0          2m55s
```

```console
$ wget -qO- http://nest-devops/health/ready
{"status":"ok","database":"up"}
```

