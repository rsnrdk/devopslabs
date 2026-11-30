# Звіт до ЛР-4: пакування застосунку в Helm-чарт

- **Чарт:** [`charts/nest-devops/`](../charts/nest-devops). Опис параметрів, різниця між `version` і `appVersion` та команди встановлення — у [README](../README.md#лр-4-helm-чарт).
- **Кластер:** minikube.

Нижче збережений вивід команд, знятий 2026-11-30.

## 1. Середовище

```console
$ helm version --short
v4.3.2+g8346aaa
```

```console
$ minikube status
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured

```

Маніфести з ЛР-3 розгорнуті й працюють:

```console
$ kubectl get deploy,svc -n nest-devops
NAME                                   READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nest-devops            2/2     2            2           19s
deployment.apps/nest-devops-postgres   1/1     1            1           19s

NAME                           TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
service/nest-devops            NodePort    10.109.235.193   <none>        80:30080/TCP   19s
service/nest-devops-postgres   ClusterIP   10.106.5.251     <none>        5432/TCP       19s
```

Видаляємо розгортання з ЛР-3, щоб імена об'єктів не конфліктували з релізом:

```console
$ kubectl delete -f k8s/
namespace "nest-devops" deleted
configmap "nest-devops-config" deleted from nest-devops namespace
secret "nest-devops-secrets" deleted from nest-devops namespace
persistentvolumeclaim "nest-devops-postgres-data" deleted from nest-devops namespace
deployment.apps "nest-devops-postgres" deleted from nest-devops namespace
service "nest-devops-postgres" deleted from nest-devops namespace
deployment.apps "nest-devops" deleted from nest-devops namespace
service "nest-devops" deleted from nest-devops namespace
ingress.networking.k8s.io "nest-devops" deleted from nest-devops namespace
```


## 2. Структура чарта

```console
$ find charts/nest-devops -type f | sort
charts/nest-devops/.helmignore
charts/nest-devops/Chart.yaml
charts/nest-devops/templates/NOTES.txt
charts/nest-devops/templates/_helpers.tpl
charts/nest-devops/templates/configmap.yaml
charts/nest-devops/templates/deployment.yaml
charts/nest-devops/templates/hook-pre-upgrade-db-check.yaml
charts/nest-devops/templates/ingress.yaml
charts/nest-devops/templates/postgres-deployment.yaml
charts/nest-devops/templates/postgres-pvc.yaml
charts/nest-devops/templates/postgres-service.yaml
charts/nest-devops/templates/secret.yaml
charts/nest-devops/templates/service.yaml
charts/nest-devops/templates/tests/test-connection.yaml
charts/nest-devops/values-dev.yaml
charts/nest-devops/values-minikube.yaml
charts/nest-devops/values-prod.yaml
charts/nest-devops/values.yaml
```

```console
$ cat charts/nest-devops/Chart.yaml
apiVersion: v2
name: nest-devops
description: Nest.js demo application with PostgreSQL (DevOps labs)
type: application
# version of the CHART itself: bump it when templates or default values change
version: 0.1.0
# version of the APPLICATION inside: the image tag used when image.tag is empty
appVersion: "1.0.0"
```


## 6. Два середовища


### b) Різниця між середовищами без встановлення в кластер

```console
$ helm template nest-devops charts/nest-devops -f charts/nest-devops/values-dev.yaml  > dev.yaml
$ helm template nest-devops charts/nest-devops -f charts/nest-devops/values-prod.yaml > prod.yaml
$ diff dev.yaml prod.yaml
< # Source: nest-devops/templates/secret.yaml
< # Values come from the chart values (secrets.*), nothing is hard-coded in this template.
< apiVersion: v1
< kind: Secret
< metadata:
<   name: nest-devops-secrets
<   labels:
<     helm.sh/chart: nest-devops-0.1.0
<     app.kubernetes.io/instance: nest-devops
<     app.kubernetes.io/part-of: nest-devops
<     app.kubernetes.io/managed-by: Helm
<     app.kubernetes.io/name: nest-devops
<     app.kubernetes.io/instance: nest-devops
<     app.kubernetes.io/component: app
<     app.kubernetes.io/version: "1.1.0"
< type: Opaque
< data:
<   DB_PASSWORD: "ZGV2LWRiLXBhc3N3b3Jk"
<   ADMIN_TOKEN: "ZGV2LWFkbWluLXRva2Vu"
< ---
<     app.kubernetes.io/version: "1.1.0"
>     app.kubernetes.io/version: "1.0.0"
<   APP_ENV: "dev"
<   APP_GREETING: "Hello from the dev environment"
>   APP_ENV: "prod"
>   APP_GREETING: "Hello from production"
<     app.kubernetes.io/version: "1.1.0"
>     app.kubernetes.io/version: "1.0.0"
<     app.kubernetes.io/version: "1.1.0"
>     app.kubernetes.io/version: "1.0.0"
<   replicas: 1
>   replicas: 3
<         app.kubernetes.io/version: "1.1.0"
>         app.kubernetes.io/version: "1.0.0"
<           image: "ghcr.io/rsnrdk/nest-devops:1.1.0"
>           image: "ghcr.io/rsnrdk/nest-devops:1.0.0"
<                 name: nest-devops-secrets
>                 name: nest-devops-prod-secrets
>               cpu: "1"
>               memory: 384Mi
>             requests:
<             requests:
<               cpu: 50m
<               memory: 96Mi
<                   name: nest-devops-secrets
>                   name: nest-devops-prod-secrets
<               cpu: 500m
<               memory: 512Mi
>               cpu: "1"
>               memory: 1Gi
<               cpu: 100m
<               memory: 128Mi
>               cpu: 250m
>               memory: 256Mi
> ---
> # Source: nest-devops/templates/ingress.yaml
> apiVersion: networking.k8s.io/v1
> kind: Ingress
> metadata:
>   name: nest-devops
>   labels:
>     helm.sh/chart: nest-devops-0.1.0
>     app.kubernetes.io/instance: nest-devops
>     app.kubernetes.io/part-of: nest-devops
>     app.kubernetes.io/managed-by: Helm
>     app.kubernetes.io/name: nest-devops
>     app.kubernetes.io/instance: nest-devops
>     app.kubernetes.io/component: app
>     app.kubernetes.io/version: "1.0.0"
> spec:
>   ingressClassName: nginx
>   rules:
>     - host: "nest-devops.prod.local"
>       http:
>         paths:
>           - path: /
>             pathType: Prefix
>             backend:
>               service:
>                 name: nest-devops
>                 port:
>                   name: http
<           echo "$version" | grep -q '"version":"1.1.0"'
<           echo "OK: version 1.1.0 is running"
>           echo "$version" | grep -q '"version":"1.0.0"'
>           echo "OK: version 1.0.0 is running"
<     app.kubernetes.io/version: "1.1.0"
>     app.kubernetes.io/version: "1.0.0"
```

Видно всі чотири обов'язкові відмінності: кількість реплік (1 і 3), ресурси, тег образу (1.1.0 і 1.0.0) та Ingress (є лише в prod). У prod чарт не створює Secret, а бере вже створений `nest-devops-prod-secrets`.


### c) Пріоритет значень

`values.yaml` < файли `-f` (кожен наступний перекриває попередній) < `--set`. Перевірка: prod-файл каже `tag: 1.0.0`, а `--set` його перекриває:

```console
$ helm template nest-devops charts/nest-devops -f charts/nest-devops/values-prod.yaml --set image.tag=1.1.0 | grep 'image: "ghcr'
          image: "ghcr.io/rsnrdk/nest-devops:1.1.0"
```


## 7. Перевірка та встановлення


### a) Перевірка чарта

```console
$ helm lint charts/nest-devops
==> Linting charts/nest-devops
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

```console
$ helm lint charts/nest-devops -f charts/nest-devops/values-prod.yaml
==> Linting charts/nest-devops
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```


### b) Згенеровані маніфести і порівняння з ЛР-3

```console
$ helm template nest-devops charts/nest-devops | grep -E '^kind:|^  name:' | paste - -
Secret nest-devops-secrets
ConfigMap nest-devops-config
PersistentVolumeClaim nest-devops-postgres-data
Service nest-devops-postgres
Service nest-devops
Deployment nest-devops
Deployment nest-devops-postgres
Pod nest-devops-test
Job nest-devops-pre-upgrade-db-check
```

```console
$ grep -hE '^kind:|^  name:' k8s/*.yaml | paste - -
Namespace nest-devops
ConfigMap nest-devops-config
Secret nest-devops-secrets
PersistentVolumeClaim nest-devops-postgres-data
Deployment nest-devops-postgres
Service nest-devops-postgres
Deployment nest-devops
Service nest-devops
Ingress nest-devops
```

Набір той самий: ConfigMap, Secret, PVC, 2 Deployment, 2 Service (Ingress у dev-значеннях вимкнений, `--set ingress.enabled=true` його додає). Namespace створює Helm прапорцем `--create-namespace`. Додатково чарт містить хук (Job) і тестовий под — вони не є частиною застосунку.


### c) Встановлення релізу у власний namespace

```console
$ helm install nest-devops charts/nest-devops -n nest-devops --create-namespace --wait
NAME: nest-devops
LAST DEPLOYED: Mon Nov 30 13:24:47 2026
NAMESPACE: nest-devops
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
NOTES:
nest-devops 1.0.0 is installed in namespace nest-devops (revision 1).

Wait until the pods are ready:
  kubectl get pods -n nest-devops -l app.kubernetes.io/instance=nest-devops -w

Open the application:
  minikube service nest-devops -n nest-devops

Check the release:
  helm test nest-devops -n nest-devops
```


### d) Релізи, статус і значення

```console
$ helm list -n nest-devops
NAME       	NAMESPACE  	REVISION	UPDATED                              	STATUS  	CHART            	APP VERSION
nest-devops	nest-devops	1       	2026-11-30 13:24:47.1568779 +0200 EET	deployed	nest-devops-0.1.0	1.0.0      
```

```console
$ helm status nest-devops -n nest-devops
NAME: nest-devops
LAST DEPLOYED: Mon Nov 30 13:24:47 2026
NAMESPACE: nest-devops
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
RESOURCES:
==> v1/Deployment
NAME          READY   UP-TO-DATE   AVAILABLE   AGE
nest-devops   1/1     1            1           8s
nest-devops-postgres   1/1   1     1     8s

==> v1/Pod(related)
NAME                          READY   STATUS    RESTARTS   AGE
nest-devops-b659f89c4-k96rq   1/1     Running   0          8s
nest-devops-postgres-78d7b86796-7vtqd   1/1   Running   0     8s

==> v1/Secret
NAME                  TYPE     DATA   AGE
nest-devops-secrets   Opaque   2      8s

==> v1/ConfigMap
NAME                 DATA   AGE
nest-devops-config   6      8s

==> v1/PersistentVolumeClaim
NAME                        STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
nest-devops-postgres-data   Bound    pvc-3affe959-5547-4b90-9e66-a35c31757c9a   1Gi        RWO            standard       <unset>                 8s

==> v1/Service
NAME                   TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
nest-devops-postgres   ClusterIP   10.107.251.225   <none>        5432/TCP   8s
nest-devops   NodePort   10.108.146.206   <none>   80:32338/TCP   8s


NOTES:
nest-devops 1.0.0 is installed in namespace nest-devops (revision 1).

Wait until the pods are ready:
  kubectl get pods -n nest-devops -l app.kubernetes.io/instance=nest-devops -w

Open the application:
  minikube service nest-devops -n nest-devops

Check the release:
  helm test nest-devops -n nest-devops
```

```console
$ helm get values nest-devops -n nest-devops
USER-SUPPLIED VALUES:
null
```

```console
$ kubectl get pods,svc,pvc -n nest-devops
NAME                                        READY   STATUS    RESTARTS   AGE
pod/nest-devops-b659f89c4-k96rq             1/1     Running   0          8s
pod/nest-devops-postgres-78d7b86796-7vtqd   1/1     Running   0          8s

NAME                           TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
service/nest-devops            NodePort    10.108.146.206   <none>        80:32338/TCP   8s
service/nest-devops-postgres   ClusterIP   10.107.251.225   <none>        5432/TCP       8s

NAME                                              STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/nest-devops-postgres-data   Bound    pvc-3affe959-5547-4b90-9e66-a35c31757c9a   1Gi        RWO            standard       <unset>                 8s
```


### e) Де Helm зберігає стан релізу

```console
$ kubectl get secrets -n nest-devops -l owner=helm
NAME                                TYPE                 DATA   AGE
sh.helm.release.v1.nest-devops.v1   helm.sh/release.v1   1      8s
```

```console
$ kubectl get secret sh.helm.release.v1.nest-devops.v1 -n nest-devops -o jsonpath='{.metadata.labels}'
{"modifiedAt":"1796037894","name":"nest-devops","owner":"helm","status":"deployed","version":"1"}
```

Кожна ревізія — окремий Secret типу `helm.sh/release.v1` у namespace релізу. Усередині стиснутий (gzip + base64) маніфест, значення й метадані цієї ревізії.


## 8. Життєвий цикл релізу


### a) Оновлення тегу образу через --set

```console
$ helm upgrade nest-devops charts/nest-devops -n nest-devops --reuse-values --set image.tag=1.1.0 --wait
Release "nest-devops" has been upgraded. Happy Helming!
NAME: nest-devops
LAST DEPLOYED: Mon Nov 30 13:24:56 2026
NAMESPACE: nest-devops
STATUS: deployed
REVISION: 2
DESCRIPTION: Upgrade complete
NOTES:
nest-devops 1.1.0 is installed in namespace nest-devops (revision 2).

Wait until the pods are ready:
  kubectl get pods -n nest-devops -l app.kubernetes.io/instance=nest-devops -w

Open the application:
  minikube service nest-devops -n nest-devops

Check the release:
  helm test nest-devops -n nest-devops
```

```console
$ wget -qO- http://nest-devops/version
{"version":"1.1.0"}
```


### b) Оновлення файлом значень іншого середовища (prod)

Prod-значення не містять паролів, тому Secret створюється окремо. `DB_PASSWORD` має збігатися з паролем, з яким уже ініціалізована база в PVC.

```console
$ kubectl create secret generic nest-devops-prod-secrets -n nest-devops --from-literal=DB_PASSWORD=dev-db-password --from-literal=ADMIN_TOKEN=prod-admin-token
secret/nest-devops-prod-secrets created
```

```console
$ helm upgrade nest-devops charts/nest-devops -n nest-devops -f charts/nest-devops/values-prod.yaml --wait
Release "nest-devops" has been upgraded. Happy Helming!
NAME: nest-devops
LAST DEPLOYED: Mon Nov 30 13:25:18 2026
NAMESPACE: nest-devops
STATUS: deployed
REVISION: 3
DESCRIPTION: Upgrade complete
NOTES:
nest-devops 1.0.0 is installed in namespace nest-devops (revision 3).

Wait until the pods are ready:
  kubectl get pods -n nest-devops -l app.kubernetes.io/instance=nest-devops -w

Open the application:
  1. Add "127.0.0.1 nest-devops.prod.local" to your hosts file
  2. Keep "minikube tunnel" running in a separate terminal
  3. Open http://nest-devops.prod.local

Check the release:
  helm test nest-devops -n nest-devops
```

```console
$ kubectl get deploy,ingress -n nest-devops
NAME                                   READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nest-devops            3/3     3            3           62s
deployment.apps/nest-devops-postgres   1/1     1            1           62s

NAME                                    CLASS   HOSTS                    ADDRESS        PORTS   AGE
ingress.networking.k8s.io/nest-devops   nginx   nest-devops.prod.local   192.168.49.2   80      27s
```

```console
$ wget -qO- http://nest-devops/api/info
{"version":"1.0.0","environment":"prod","greeting":"Hello from production","instance":"nest-devops-6c6c5dfc-b5mpc"}
```


### c) Історія ревізій

```console
$ helm history nest-devops -n nest-devops
REVISION	UPDATED                 	STATUS    	CHART            	APP VERSION	DESCRIPTION     
1       	Mon Nov 30 13:24:47 2026	superseded	nest-devops-0.1.0	1.0.0      	Install complete
2       	Mon Nov 30 13:24:56 2026	superseded	nest-devops-0.1.0	1.0.0      	Upgrade complete
3       	Mon Nov 30 13:25:18 2026	deployed  	nest-devops-0.1.0	1.0.0      	Upgrade complete
```

Що змінювалося:

- **1:** встановлення зі значеннями за замовчуванням (dev, 1 репліка, образ `1.0.0` з `appVersion`);
- **2:** `--set image.tag=1.1.0`, лише тег образу;
- **3:** `-f values-prod.yaml`: 3 репліки, більші ресурси, образ `1.0.0`, Ingress, зовнішній Secret, `APP_ENV=prod`.

```console
$ helm get values nest-devops -n nest-devops --revision 2
USER-SUPPLIED VALUES:
image:
  tag: 1.1.0
```

```console
$ helm get values nest-devops -n nest-devops --revision 3
USER-SUPPLIED VALUES:
config:
  environment: prod
  greeting: Hello from production
image:
  tag: 1.0.0
ingress:
  enabled: true
  host: nest-devops.prod.local
postgres:
  resources:
    limits:
      cpu: "1"
      memory: 1Gi
    requests:
      cpu: 250m
      memory: 256Mi
replicaCount: 3
resources:
  limits:
    cpu: "1"
    memory: 384Mi
  requests:
    cpu: 250m
    memory: 192Mi
secrets:
  existingSecret: nest-devops-prod-secrets
```


### d) Відкат

```console
$ helm rollback nest-devops 2 -n nest-devops --wait
Rollback was a success! Happy Helming!
```

```console
$ helm history nest-devops -n nest-devops
REVISION	UPDATED                 	STATUS    	CHART            	APP VERSION	DESCRIPTION     
1       	Mon Nov 30 13:24:47 2026	superseded	nest-devops-0.1.0	1.0.0      	Install complete
2       	Mon Nov 30 13:24:56 2026	superseded	nest-devops-0.1.0	1.0.0      	Upgrade complete
3       	Mon Nov 30 13:25:18 2026	superseded	nest-devops-0.1.0	1.0.0      	Upgrade complete
4       	Mon Nov 30 13:25:53 2026	deployed  	nest-devops-0.1.0	1.0.0      	Rollback to 2   
```

Відкат не видаляє історію: з'явилась нова ревізія 4 «Rollback to 2» з конфігурацією ревізії 2.

```console
$ kubectl get deploy nest-devops -n nest-devops -o jsonpath='{.spec.replicas} {.spec.template.spec.containers[0].image}'
1 ghcr.io/rsnrdk/nest-devops:1.1.0
```


## 9. Завдання на вибір (b): хук і тест релізу

**Хук** `templates/hook-pre-upgrade-db-check.yaml`: Job з `helm.sh/hook: pre-upgrade`. Перед кожним `helm upgrade` (але не перед `install` і не перед `rollback`) він перевіряє базу через `pg_isready`. Якщо база не відповідає, оновлення зупиняється. Після успіху Job видаляється (`hook-succeeded`), тож у кластері лишаються лише події:

```console
$ kubectl get events -n nest-devops | grep pre-upgrade-db-check
63s         Normal    Started                 pod/nest-devops-pre-upgrade-db-check-8p85n        Container started
63s         Normal    SuccessfulCreate        job/nest-devops-pre-upgrade-db-check              Created pod: nest-devops-pre-upgrade-db-check-8p85n
60s         Normal    Completed               job/nest-devops-pre-upgrade-db-check              Job completed
41s         Normal    SuccessfulCreate        job/nest-devops-pre-upgrade-db-check              Created pod: nest-devops-pre-upgrade-db-check-rt2hz
41s         Normal    Started                 pod/nest-devops-pre-upgrade-db-check-rt2hz        Container started
38s         Normal    Completed               job/nest-devops-pre-upgrade-db-check              Job completed
```

**Тест** `templates/tests/test-connection.yaml`: под з `helm.sh/hook: test`. Він перевіряє `/health/ready` і те, що `/version` повертає саме той тег, який розгорнув реліз:

```console
$ helm test nest-devops -n nest-devops
NAME: nest-devops
LAST DEPLOYED: Mon Nov 30 13:25:53 2026
NAMESPACE: nest-devops
STATUS: deployed
REVISION: 4
DESCRIPTION: Rollback to 2
TEST SUITE:     nest-devops-test
Last Started:   Mon Nov 30 13:26:01 2026
Last Completed: Mon Nov 30 13:26:03 2026
Phase:          Succeeded
```

Тест провалюється, якщо застосунок не готовий або в кластері працює не та версія, яку описує реліз, тому його запускають одразу після встановлення чи оновлення.


## 8 e) Видалення релізу однією командою

```console
$ helm uninstall nest-devops -n nest-devops --wait
release "nest-devops" uninstalled
```

```console
$ kubectl delete secret nest-devops-prod-secrets -n nest-devops
secret "nest-devops-prod-secrets" deleted from nest-devops namespace
```

```console
$ kubectl get all,pvc,secret,configmap,ingress,job -n nest-devops
NAME                         DATA   AGE
configmap/kube-root-ca.crt   1      93s
```

У namespace лишився тільки `kube-root-ca.crt`, який Kubernetes автоматично створює в кожному namespace. Secret `nest-devops-prod-secrets` створювався вручну поза чартом, тому й видаляється вручну.

