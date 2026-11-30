# Implementación del Upgrade Plan (`PLATFORM-MIGRATION-PLAN.md`) — Parcial 3

## Herramientas usadas en el entorno dividido (Daniel y Alexis)

- **Multipass:** motor de máquinas virtuales en Windows usado por separado entre Daniel (`k3s-node-1` y `k3s-node-2`) y Alexis (`k3s-node-3`).
- **Tailscale:** red malla (*mesh network*) usada para conectar de forma segura los nodos entre computadoras distintas, permitiendo que `k3s-node-3` se comunicara con los nodos de Daniel y mantuviera el estado `Ready` en el clúster.
- **K3s:** distribución ligera de Kubernetes (`v1.31.2+k3s1`) que unificó los 3 nodos (`k3s-node-1`, `k3s-node-2` y `k3s-node-3`) bajo un mismo clúster para correr los pods, servicios, almacenamiento y cargas de trabajo.
- **kubectl:** herramienta de línea de comandos usada para consultar el estado de los nodos y pods (`kubectl get nodes`, `kubectl get pods -A -o wide`), revisar logs, reiniciar despliegues y abrir accesos locales (`kubectl port-forward`) hacia la tienda (`store-web` en `localhost:8080`) y Grafana.
- **Git y GitHub (`tuxtter/distributedsystems`):** repositorio base (fork) donde se mantuvieron el código, manifiestos y documentación del proyecto sincronizados entre ambos.
- **FluxCD:** operador GitOps (`flux-system`) encargado de reconciliar de forma declarativa el estado del clúster a partir del repositorio en Git.
- **GitHub Actions y GHCR:** automatización de construcción y publicación de imágenes de contenedor para los servicios (`store-api`, `store-web`, `store-worker`) hacia el registro de GitHub.
- **Stack de monitoreo en `monitoring` (`loki-stack`, Prometheus, Loki y Grafana):** herramientas para recolectar métricas de nodos y contenedores, centralizar logs y visualizar tableros y consultas en Grafana.
- **Componentes del stack `store` (`MariaDB`, `MongoDB`, `RabbitMQ`, `Redis`, `store-api`, `store-web` y `store-worker`):** servicios de base de datos relacional y documental, cola de mensajería asíncrona, caché en memoria, API, interfaz web y trabajadores que validaron el funcionamiento y las pruebas del sistema.
- **Docker Compose:** entorno de desarrollo local previo al traslado a Kubernetes.
- **Minikube:** alternativa local de clúster para pruebas rápidas de un solo desarrollador.
- **Terraform (y OpenTofu):** herramienta de infraestructura como código (*IaC*) contemplada en el plan para aprovisionar nodos, K3s, almacenamiento y el *bootstrap* de FluxCD.
- **NATS JetStream:** alternativa a RabbitMQ mencionada en el plan para mensajería/colas.
- **OpenTelemetry (OTel Collector, `@opentelemetry/sdk-node`, `ngx_otel_module`, `@opentelemetry/sdk-trace-web` y Grafana LGTM con Tempo y Mimir):** stack de observabilidad unificada (métricas, logs y trazas) planteado en el plan.
- **Nagios:** monitoreo externo de caja negra (*black-box*) contemplado en el plan para revisiones fuera del clúster.
- **Wazuh:** plataforma de seguridad (IDS de host/contenedor, FIM, detección de vulnerabilidades y auditoría) contemplada en el plan.
- **Controles y herramientas nativas de Kubernetes / seguridad y pruebas del plan:** Traefik, MetalLB, HPA, *PodDisruptionBudgets*, *NetworkPolicies*, KEDA, `kubeconform`, Trivy, `cosign`, SBOM, OIDC, SOPS (age) / External Secrets, *Pod Security Admission* (`restricted`), RBAC, `kube-bench`, `cert-manager`, Kyverno, Dependabot, Chaos Mesh / Litmus y HAProxy / Keepalived.

**Repositorio base (fork del proyecto del profesor):** `tuxtter/distributedsystems` (`D:\distributedsystems`)  
**Entorno:** K3s (`v1.31.2+k3s1`) sobre Multipass (`k3s-node-1`, `k3s-node-2` y `k3s-node-3` conectados entre Daniel y Alexis)  
**Alcance implementado:** Fases **0 a 8** (implementación funcional y ligera adaptada al entorno de laboratorio).

---

## Contexto, arquitectura general y criterio de implementación

Partimos de hacer un **fork del repositorio del profesor** (`tuxtter/distributedsystems`) para trabajar sobre nuestra propia copia local en `D:\distributedsystems`, tomando como referencia el upgrade plan (`PLATFORM-MIGRATION-PLAN.md`) que establece la hoja de ruta para evolucionar el sistema distribuido hacia una arquitectura basada en **Kubernetes (K3s)** con enfoque declarativo y automatizado.

El sistema original abarca distintos módulos funcionales del dominio de tienda y catálogo (interfaz web, API de aplicación, procesamiento en segundo plano mediante colas, almacenamiento relacional y documental, caché y componentes de infraestructura y monitoreo). Migrar este conjunto a Kubernetes implica coordinar múltiples capas:

1. **Preparación de código y contenedores (Fase 0):** separar responsabilidades, externalizar configuración por variables de entorno y dejar listos los scripts y definiciones de contenedor.
2. **Infraestructura y clúster base (Fase 1):** levantar y administrar el clúster K3s (`v1.31.2+k3s1`) sobre la máquina virtual `k3s-node-1` con Multipass, manteniendo la base declarativa de Terraform en `infra/terraform/`.
3. **Cargas de trabajo y datos en Kubernetes (Fase 2):** desplegar servicios, controladores y persistencia en el namespace `store`, verificando su comunicación interna y su alineación con el esquema de base de datos.
4. **Mensajería y procesamiento asíncrono (Fase 3):** operar el broker de colas y el worker consumidor para desacoplar operaciones que no deben bloquear la respuesta principal.
5. **Integración y entrega continua — CI/CD (Fase 4):** estructurar workflows en GitHub Actions y validar dependencias, paquetes y scripts de los servicios.
6. **Entrega continua declarativa — GitOps con FluxCD (Fase 5):** sincronizar el estado deseado del repositorio hacia el clúster mediante controladores en `flux-system`, `GitRepository` y `Kustomization`.
7. **Observabilidad y monitoreo (Fase 6):** centralizar métricas, paneles en **Grafana**, revisión de reglas de chequeo en Nagios y trazas/encabezados en el código.
8. **Seguridad en el clúster (Fase 7):** aplicar controles nativos como `Pod Security Admission` (`restricted`) e inspeccionar permisos RBAC.
9. **Puesta en marcha y validación (Fase 8):** verificar recuperación ante fallos de pods, pruebas acotadas desde `resilience-lab/` y persistencia/esquema de datos.

A lo largo de todo el proceso aplicamos un criterio pragmático: partimos de una VM con **`3.3Gi` de RAM total** y cuidamos los recursos para que al final nos quedaran **`~2.0Gi` disponibles**, implementando cada fase de manera funcional y verificable sin sobrecargar el entorno con variantes pesadas o réplicas múltiples innecesarias.

## Funcionamiento de la tienda (store-web) y trazas en vivo con cache hit en Redis
<img width="1896" height="1035" alt="image" src="https://github.com/user-attachments/assets/5a7d382b-00ca-4595-a753-6bb8af2626a3" />


---

## Fase 0 — Prerrequisitos, configuración 12-factor y contenedores

### Lo que hicimos
* Tomamos el código base del fork del proyecto del profesor y organizamos los módulos principales en `application/` (`index.js`, `init-db.js`, `Dockerfile`, `package.json`), `web/` (`catalog.js`, `Dockerfile`) y `worker/` (`index.js`, `Dockerfile`, `package.json`), manteniendo una separación clara entre la capa web/catálogo, la lógica de negocio y API, la inicialización de datos y el procesamiento en segundo plano.
* Configuramos el uso de variables de entorno para resolver hosts, puertos, credenciales o cadenas de conexión hacia bases de datos, caché y broker de mensajería sin incrustar valores fijos dependientes de una sola máquina, permitiendo que cada componente se adapte a su entorno de ejecución.
* Revisamos la sintaxis de los archivos JavaScript clave (`application/index.js`, `application/init-db.js` y `worker/index.js`) para descartar errores de sintaxis antes de construir o ejecutar los servicios, verificando también la coherencia de los scripts y dependencias declaradas en cada `package.json`.
* Preparamos y revisamos los `Dockerfile` de cada servicio (`application/Dockerfile`, `web/Dockerfile` y `worker/Dockerfile`) para asegurar la empaquetación limpia de dependencias, archivos de aplicación y comandos de inicio en contenedores.
* **Simplificaciones aplicadas:** no se exigió una estandarización exhaustiva de todos los endpoints avanzados ni el uso de imágenes minimalistas *distroless* o *scratch* complejas en cada componente, priorizando contenedores prácticos y fáciles de depurar en el laboratorio.

### Comandos de referencia
```powershell
cd D:\distributedsystems
node -c application/index.js
node -c application/init-db.js
node -c worker/index.js
Select-String -Path .\application\index.js -Pattern "healthz|readyz|process\.env"
```

---

## Fase 1 — Infraestructura como Código (IaC) y Clúster K3s

### Lo que hicimos
* Instalamos, iniciamos y operamos el clúster K3s (`v1.31.2+k3s1`) sobre la máquina virtual `k3s-node-1` administrada mediante Multipass, asegurando que el entorno base quedara disponible y respondiendo a las consultas administrativas del clúster.
* Supervisamos el estado del servicio `k3s`, el comportamiento del API server y la salud general del nodo para mantener el clúster estable durante el despliegue y las pruebas de las fases posteriores.
* Revisamos y mantuvimos la estructura de Terraform en `infra/terraform/` (`modules`, `envs/dev`, `envs/prod`), comprobando el formato de los archivos y la validez sintáctica de la configuración como base de infraestructura como código del repositorio.
* Verificamos el estado de los nodos del clúster (`kubectl get nodes -o wide`) para confirmar la versión de K3s, la condición `Ready` y la conectividad del nodo de trabajo.
* **Simplificaciones aplicadas:** no se levantó un clúster multi-nodo completo en alta disponibilidad ni se mantuvieron encendidos todos los nodos en simultáneo cuando eso afectaba la estabilidad del entorno de pruebas, ni se ejecutó un ciclo completo de aprovisionamiento remoto con estado compartido externo.

### Comandos de referencia
```powershell
multipass exec k3s-node-1 -- free -h
multipass exec k3s-node-1 -- sudo kubectl get nodes -o wide --kubeconfig=/etc/rancher/k3s/k3s.yaml

cd D:\distributedsystems\infra\terraform
terraform fmt -check -recursive
terraform validate
```

Clúster Distribuido en K3s: Despliegue Remoto y Alta Disponibilidad
<img width="1917" height="706" alt="Captura de pantalla 2026-11-29 201039" src="https://github.com/user-attachments/assets/78aed978-6ebd-4cb7-8cfc-19c8d7c3c90e" />


---

## Fase 2 — Workloads y capa de datos en Kubernetes

### Lo que hicimos
* Desplegamos los componentes de aplicación, interfaz web y procesamiento asíncrono en el namespace `store` (`store-api`, `store-web` y `store-worker`), definiendo sus objetos `Service` para permitir la resolución interna por DNS dentro del clúster y la comunicación ordenada entre capas.
* Desplegamos los servicios de persistencia y caché en el mismo namespace `store` (`mariadb-0`, `mongodb-0`, `rabbitmq-0` y `redis`), articulándolos con el esquema de base de datos definido en `database/catalog.sql`, los scripts de inicialización y los manifiestos ubicados en `deploy/` y `clusters/`.
* Revisamos el estado de los `Deployment`, `StatefulSet`, `Service` y `Pod` en `store` para comprobar que las cargas alcanzaran un estado operativo (`Running` y listas para atender tráfico) sin quedar atrapadas en errores de imagen, configuración o montaje.
* Ejecutamos pruebas HTTP internas desde un pod efímero dentro del namespace `store` hacia `store-web` y `store-api` para validar que los servicios respondieran correctamente en sus puertos/rutas internos y medir sus tiempos de respuesta sin fallos de conexión.
* **Simplificaciones aplicadas:** no se desplegaron clústeres de bases de datos en alta disponibilidad (como MariaDB Galera, MongoDB ReplicaSet o Redis Sentinel), ni se aplicaron `NetworkPolicy` estrictas, `HPA` o `PDB` completos ni la totalidad de *overlays* productivos del plan.

### Comandos de referencia
```powershell
multipass exec k3s-node-1 -- sudo kubectl get deploy,statefulset,svc,pods -n store --kubeconfig=/etc/rancher/k3s/k3s.yaml
multipass exec k3s-node-1 -- sudo kubectl run curl-check --rm -i --restart=Never -n store --image=curlimages/curl:8.10.1 --kubeconfig=/etc/rancher/k3s/k3s.yaml -- sh -c "curl -s -o /dev/null -w 'store-web: %{http_code} (%{time_total}s)\n' http://store-web:80; curl -s -o /dev/null -w 'store-api: %{http_code} (%{time_total}s)\n' http://store-api:3000/healthz"
```

---

Evidencia Fase 2: Despliegue Activo de Microservicios (Deployments), Bases de Datos (StatefulSets) y Servicios en el Clúster K3s
<img width="1205" height="687" alt="image" src="https://github.com/user-attachments/assets/e2d6c4c1-0ddb-46d6-8aa7-e9208a0b2dea" />


## Fase 3 — Colas de mensajería y procesamiento asíncrono

### Lo que hicimos
* Desplegamos y verificamos `rabbitmq-0` y `store-worker` en el namespace `store` para implementar el procesamiento asíncrono de eventos y tareas en segundo plano, evitando que operaciones diferidas bloquearan el flujo principal de respuesta de la aplicación.
* Revisamos y ajustamos la lógica de integración entre productores y consumidores en `application/index.js` y `worker/index.js`, asegurando que el worker pudiera conectarse al broker, escuchar las colas correspondientes y procesar los mensajes recibidos.
* Consultamos las colas existentes, el número de mensajes y los consumidores activos en RabbitMQ mediante `rabbitmqctl list_queues` para verificar que el broker y los consumidores estuvieran correctamente vinculados.
* Inspeccionamos los registros recientes de `store-worker` (`kubectl logs`) para comprobar la conexión activa al broker, el procesamiento de mensajes y la ausencia de excepciones no controladas o bucles de reinicio (*CrashLoopBackOff*).
* **Simplificaciones aplicadas:** se utilizó una instancia única de RabbitMQ (`rabbitmq-0`) en lugar de un clúster de 3 réplicas con *quorum queues*, y no se implementó autoescalado basado en colas con KEDA ni una infraestructura compleja de *dead-letter queues*, reintentos con *backoff* o calentamiento de caché avanzado.

### Comandos de referencia
```powershell
multipass exec k3s-node-1 -- sudo kubectl get pods -n store -l "app.kubernetes.io/name=rabbitmq" --kubeconfig=/etc/rancher/k3s/k3s.yaml
multipass exec k3s-node-1 -- sudo kubectl exec -n store rabbitmq-0 --kubeconfig=/etc/rancher/k3s/k3s.yaml -- rabbitmqctl list_queues name messages consumers
multipass exec k3s-node-1 -- sudo kubectl logs -n store deploy/store-worker --tail=30 --kubeconfig=/etc/rancher/k3s/k3s.yaml
```

---

Verificación de Colas (reviews.queue y reviews.dlq) y Logs de Escucha en store-worker
<img width="737" height="385" alt="image" src="https://github.com/user-attachments/assets/ecb583f5-84fe-4ab5-9869-8112f0ce2686" />

Estado Activo (1/1 Running) del Broker rabbitmq-0 y Réplicas de store-worker
<img width="741" height="391" alt="image" src="https://github.com/user-attachments/assets/f5412e45-1e03-4926-979b-239c8dd8a78b" />



## Fase 4 — CI/CD con GitHub Actions

### Lo que hicimos
* Configuramos y revisamos el flujo de automatización de construcción en `.github/workflows/build-images.yml` dentro de nuestro fork para estandarizar la compilación/construcción de imágenes de los servicios del proyecto y dejar documentado el flujo de integración continua.
* Verificamos los archivos `package.json`, la resolución e instalación de dependencias mediante `npm` y los scripts o pruebas definidos en `application/` y `worker/` para detectar problemas de dependencias o errores de ejecución de forma temprana.
* Revisamos la consistencia entre los cambios realizados en el código fuente, los `Dockerfile` y los manifiestos del repositorio para mantener alineada la evolución de los servicios con el entorno desplegado.
* **Simplificaciones aplicadas:** no se incluyeron todas las etapas avanzadas del plan ideal, como escaneo con Trivy integrado obligatoriamente en el pipeline, firmas criptográficas de imágenes con `cosign`, generación de SBOM, federación OIDC completa o suites exhaustivas de pruebas automatizadas.

### Comandos de referencia
```powershell
cd D:\distributedsystems
Get-Content .\.github\workflows\build-images.yml
cd .\application; npm install --no-audit --no-fund; npm test --if-present
cd ..\worker; npm install --no-audit --no-fund; npm test --if-present
```

---

Validación de Integración Continua (CI/CD): Compilación y Publicación Automatizada en GitHub Actions y GHCR
<img width="1600" height="658" alt="image" src="https://github.com/user-attachments/assets/f0fc9904-207a-486d-b4e4-d58ec4b4e44e" />

Comprobar en el Clúster que los Pods usan las Imágenes de GHCR
<img width="1917" height="608" alt="image" src="https://github.com/user-attachments/assets/43e71441-761f-4192-b79a-b153e768f80f" />

Comprobar que el Nodo Remoto (k3s-node-3) tiene las Imágenes Descargadas en containerd
<img width="1917" height="410" alt="image" src="https://github.com/user-attachments/assets/f10a3194-6076-4bde-8b74-8f3d7a7c0a03" />





## Fase 5 — GitOps con FluxCD

### Lo que hicimos
* Instalamos, verificamos y operamos los componentes de FluxCD en el namespace `flux-system` para establecer un flujo de sincronización declarativa donde el estado del clúster se gestiona a partir de nuestro fork en GitHub.
* Inspeccionamos los objetos `GitRepository` y `Kustomization` en `flux-system` para verificar el enlace con el repositorio, la ruta de los manifiestos en `clusters/` y `deploy/` y la reconciliación hacia el namespace `store`.
* Comprobamos el estado de los pods de los controladores de FluxCD (`Running`) y revisamos los mensajes de reconciliación para asegurar que los cambios declarativos se aplicaran de forma ordenada.
* **Simplificaciones aplicadas:** no se implementó todo el flujo multi-entorno completo ni la automatización de actualización de imágenes (`ImageRepository`, `ImagePolicy` e `ImageUpdateAutomation`), ni cifrado/gestión con SOPS o External Secrets ni alertas externas de reconciliación.

### Comandos de referencia
```powershell
multipass exec k3s-node-1 -- sudo kubectl get pods -n flux-system --kubeconfig=/etc/rancher/k3s/k3s.yaml
multipass exec k3s-node-1 -- sudo kubectl get gitrepository,kustomization -n flux-system --kubeconfig=/etc/rancher/k3s/k3s.yaml
```

---
Despliegue Activo (1/1 Running) de los Controladores GitOps de FluxCD (helm, kustomize, notification y source)
<img width="1140" height="374" alt="image" src="https://github.com/user-attachments/assets/b2f29d4a-2d7d-4b4a-b011-cc4a15f92384" />

Vinculación y Sincronización (READY: True) del GitRepository en GitHub con el Clúster K3s
<img width="1600" height="176" alt="image" src="https://github.com/user-attachments/assets/c8369cf2-f704-47c2-8334-711843896469" />

Reconciliación Automática (Applied revision) y Jerarquía de Dependencias (dependsOn) en FluxCD
<img width="1600" height="838" alt="image" src="https://github.com/user-attachments/assets/2dce2c16-53b2-4a77-af06-300452e8ff76" />


## Fase 6 — Observabilidad y monitoreo

### Lo que hicimos
* Desplegamos y verificamos los pods y servicios de monitoreo en el namespace `monitoring`, incluyendo **Grafana** para la visualización de paneles, métricas y seguimiento del estado del clúster y de las cargas desplegadas en `store`.
* Utilizamos **Grafana** para consultar tableros y métricas del entorno, revisar el comportamiento de los servicios y observar cómo respondían los componentes durante la operación y las pruebas.
* Revisamos las definiciones de hosts, servicios y comandos de chequeo en `nagios/architecture.cfg` para contrastar las reglas de supervisión y chequeos definidos en el proyecto.
* Buscamos referencias y rastros de trazado o encabezados (`trace`, `otel`, `opentelemetry`, `x-trace`) en `application/index.js` y `web/catalog.js` para identificar el nivel de trazabilidad presente en el código.
* **Simplificaciones aplicadas:** no se desplegó el stack LGTM completo (como Tempo y Mimir) ni instrumentación OpenTelemetry integral en todos los servicios o alertas SLO / *burn-rate* exhaustivas, conservando un monitoreo ligero con **Grafana** y los componentes esenciales acordes al entorno.

### Comandos de referencia
```powershell
multipass exec k3s-node-1 -- sudo kubectl get pods,svc -n monitoring --kubeconfig=/etc/rancher/k3s/k3s.yaml

cd D:\distributedsystems
Select-String -Path .\nagios\architecture.cfg -Pattern "define host|define service|check_command"
Select-String -Path .\application\index.js,.\web\catalog.js -Pattern "trace|otel|opentelemetry|x-trace" -CaseSensitive:$false
```

---
Acceso Autenticado al Panel Central de Observabilidad en Grafana (admin)
<img width="1600" height="854" alt="image" src="https://github.com/user-attachments/assets/93f1c781-ac3e-4ae4-a504-86fd44fea0ba" />

Consulta de Logs Centralizados en Loki para el Espacio de Nombres {namespace="store"}
<img width="1600" height="892" alt="image" src="https://github.com/user-attachments/assets/62125641-01a9-4ee0-a1a3-b12721b9aed5" />

Inspección Detallada de Trazas y Registros Estructurados (JSON) de Microservicios en Loki
<img width="1600" height="901" alt="image" src="https://github.com/user-attachments/assets/524a03de-e28f-4764-bafc-0f1103a78488" />

Filtrado Temporal y Análisis de Eventos en Vivo dentro de Grafana Explore
<img width="1600" height="789" alt="image" src="https://github.com/user-attachments/assets/f3d6d270-a1ac-4add-8fc3-e4435e8bd2a0" />

Monitoreo de Disponibilidad (up) y Métricas de Contenedores (mariadb, mongodb, rabbitmq) en Prometheus
<img width="1600" height="879" alt="image" src="https://github.com/user-attachments/assets/259f9a1b-e5d8-4975-a0d0-19deb1c1035e" />

Consulta PromQL Agregada (sum(up)) y Series Temporales del Clúster K3s en Prometheus
<img width="1600" height="895" alt="image" src="https://github.com/user-attachments/assets/5450d749-6f40-4ae1-8070-d9c9aa1da657" />

En el clúster de 3 nodos (`k3s-node-1`, `k3s-node-2` y `k3s-node-3`) los agentes desplegados como `DaemonSet` en el namespace `monitoring` son **6 pods en total** (1 por nodo de cada tipo), sin agentes de Wazuh ni OTel Collector desplegados en este entorno:

* **Agentes de métricas de nodo (`loki-stack-prometheus-node-exporter` — 3 pods):** recolectan métricas de hardware y sistema operativo de cada máquina (CPU, memoria, disco y red) y las exponen para Prometheus/Grafana en cada nodo:
  * `loki-stack-prometheus-node-exporter-zhssr` en `k3s-node-1`
  * `loki-stack-prometheus-node-exporter-rr5tl` en `k3s-node-2`
  * `loki-stack-prometheus-node-exporter-c6zv8` en `k3s-node-3`
* **Agentes de recolección de logs (`loki-stack-promtail` — 3 pods):** leen y envían los registros de los contenedores y del nodo hacia Loki para su consulta y filtrado en **Grafana**:
  * `loki-stack-promtail-7rp7b` en `k3s-node-1`
  * `loki-stack-promtail-l8zgk` en `k3s-node-2`
  * `loki-stack-promtail-w5dm6` en `k3s-node-3`

En la siguiente captura se muestran las pruebas y la verificación del monitoreo y los agentes en el clúster:

<img width="1634" height="716" alt="image" src="https://github.com/user-attachments/assets/c91aba95-75c2-4f9c-b551-88b57bf37f9c" />



## Fase 7 — Seguridad en Kubernetes

### Lo que hicimos
* Aplicamos y verificamos las etiquetas de `Pod Security Admission` (`pod-security.kubernetes.io/audit=restricted` y `pod-security.kubernetes.io/warn=restricted`) sobre el namespace `store` para auditar y emitir advertencias cuando alguna carga no cumpla con el perfil restringido.
* Inspeccionamos los recursos `Role`, `RoleBinding` y `ClusterRoleBinding` vinculados al namespace `store` y a los componentes del proyecto para revisar los permisos configurados dentro del clúster y detectar asignaciones amplias o innecesarias.
* Revisamos la configuración general de los manifiestos y servicios para evitar exposiciones innecesarias o configuraciones inseguras evidentes dentro del alcance del laboratorio.
* **Simplificaciones aplicadas:** no se desplegó Wazuh completo con agentes en todo el clúster, ni auditorías CIS automatizadas (`kube-bench`), `cert-manager`/mTLS completo o políticas de admisión basadas en firma criptográfica.

### Comandos de referencia
```powershell
multipass exec k3s-node-1 -- sudo kubectl get ns store --show-labels --kubeconfig=/etc/rancher/k3s/k3s.yaml
multipass exec k3s-node-1 -- sudo kubectl get role,rolebinding -n store --kubeconfig=/etc/rancher/k3s/k3s.yaml
multipass exec k3s-node-1 -- sudo kubectl get clusterrolebinding --kubeconfig=/etc/rancher/k3s/k3s.yaml | Select-String "store|wazuh|cert-manager"
```

---
Aplicación de Estándares de Seguridad (pod-security.kubernetes.io/warn=restricted y audit=restricted) en el Namespace store
<img width="562" height="290" alt="image" src="https://github.com/user-attachments/assets/7bf7e075-8994-4582-adce-13a8f8e9129e" />

Verificación de Etiquetas de Seguridad Restringida y GitOps (--show-labels) en el Namespace store
<img width="742" height="387" alt="image" src="https://github.com/user-attachments/assets/b980c0f9-c9ce-4904-9760-832e4105e452" />

Estabilidad de Microservicios (1/1 Running) y Consumo de Memoria (free -h) tras el Endurecimiento de Seguridad
<img width="745" height="387" alt="image" src="https://github.com/user-attachments/assets/033bc17a-863f-4582-a84e-17e2d6993e6e" />



## Fase 8 — Puesta en marcha y validación

### Lo que hicimos
* Ejecutamos pruebas de recuperación ante la caída controlada de un pod en el namespace `store` para verificar que el controlador correspondiente creara una nueva réplica, pasara a `Running` y mantuviera la disponibilidad del servicio sin afectar la estabilidad del clúster.
* Revisamos los escenarios documentados en `resilience-lab/TEST-PLAN.md` y realizamos pruebas de carga y respuesta acotadas vigilando en paralelo el comportamiento de los pods y el estado del nodo.
* Comprobamos el esquema base en `database/catalog.sql` y los objetos `PersistentVolumeClaim` (`PVC`) en el namespace `store` para verificar la persistencia de datos y la base de respaldo/recuperación del sistema.
* **Simplificaciones aplicadas:** las validaciones se realizaron de forma ligera y acotada al entorno de pruebas, sin desplegar Chaos Mesh o Litmus completos, sin ejecutar un corte paralelo pesado con ponderaciones DNS ni retirar componentes heredados fuera de nuestro entorno de laboratorio.

### Comandos de referencia
```powershell
multipass exec k3s-node-1 -- sudo kubectl get pvc -n store --kubeconfig=/etc/rancher/k3s/k3s.yaml
multipass exec k3s-node-1 -- sudo kubectl get events -n store --sort-by=.lastTimestamp --kubeconfig=/etc/rancher/k3s/k3s.yaml | Select-Object -Last 15
```

Evidencia Desempeño 1 (Daniel - k3s-node-1): Comparativa de Latencia Cache Miss (MariaDB) vs. Cache Hit (Redis)
<img width="1111" height="407" alt="Captura de pantalla 2026-11-29 144952" src="https://github.com/user-attachments/assets/b5f3e9f4-848f-4bb2-9601-8e9a0b21a80f" />
Esta prueba evaluó el impacto de la memoria caché distribuida en los tiempos de respuesta del catálogo de productos mediante consultas consecutivas al endpoint /products/cheapest de store-api. En la primera solicitud (Cache Miss), el sistema consultó directamente la base de datos relacional MariaDB y almacenó el resultado en Redis con un tiempo de vida (TTL) de 60 segundos; en las peticiones subsecuentes (Cache Hit), la respuesta se sirvió directamente desde memoria, demostrando una reducción significativa en la latencia de lectura y liberando carga de procesamiento sobre MariaDB.


Evidencia Desempeño 2 (Alexis - k3s-node-3): Validación de SLO de Disponibilidad (100 Peticiones HTTP vía Red Mesh)
<img width="1917" height="485" alt="Captura de pantalla 2026-11-29 211838" src="https://github.com/user-attachments/assets/a8c8c0db-5ed1-49e1-be24-9fb2cda53179" />
Para validar la estabilidad y disponibilidad de la interfaz de programación bajo ráfagas de tráfico concurrente, se ejecutó una batería automatizada de 100 peticiones HTTP consecutivas contra el servicio store-api. La prueba verificó el código de estado de cada respuesta, confirmando un cumplimiento del 100% de respuestas exitosas (HTTP 200) sin errores de conexión, rechazos ni tiempos de espera agotados.

Evidencia Desempeño 3 (Daniel - k3s-node-1): Throughput Asíncrono en RabbitMQ (reviews.queue / DLQ) y Persistencia en MongoDB
<img width="1923" height="711" alt="image" src="https://github.com/user-attachments/assets/317dad2b-195c-4abe-ad37-4a319f7472f2" />
Esta evaluación comprobó el desacoplamiento entre la recepción de reseñas de usuarios y su almacenamiento definitivo en disco mediante el envío masivo de solicitudes POST hacia /products/{sku}/reviews. La API encoló los mensajes de forma inmediata en reviews.queue devolviendo respuestas HTTP 202 (Accepted), mientras que los trabajadores (store-worker) consumieron y persistieron los 25 registros en la colección product_reviews de MongoDB sin pérdida de mensajes ni acumulación en la cola de mensajes muertos (reviews.dlq).


Evidencia Desempeño 4 (Alexis - k3s-node-3): Estadísticas de Aciertos (keyspace_hits) y Llaves Activas en Redis
<img width="1917" height="1010" alt="image" src="https://github.com/user-attachments/assets/238ff523-5bd4-43c1-8b2a-022acff05c20" />
Mediante la inspección directa de las métricas internas del motor Redis (INFO stats y KEYS), se auditó el comportamiento operativo del almacenamiento en caché tras las cargas de trabajo. Los resultados registraron 398 aciertos de espacio de claves (keyspace_hits) frente a solo 6 fallos (keyspace_misses), alcanzando una efectividad del 98.5%, con cero expulsiones de claves por falta de memoria (evicted_keys: 0) y confirmando la expiración automática de llaves tras cumplir su ciclo de vida.

Evidencia Desempeño 5 (Daniel - k3s-node-1): Prueba de Resiliencia (Pod Kill) y Autorrecuperación Automática
<img width="1923" height="383" alt="image" src="https://github.com/user-attachments/assets/5136ac4d-18a6-44b1-a1bc-c0646202e7b5" />
Para comprobar la tolerancia a fallos a nivel de contenedor, se ejecutó la eliminación forzada e inmediata (Pod Kill) de las réplicas activas de store-api dentro del namespace store. El controlador ReplicaSet de Kubernetes detectó la caída al instante y desplegó automáticamente dos nuevos pods en estado Running, distribuyéndolos en alta disponibilidad entre k3s-node-1 y k3s-node-3 sin intervención manual.


Evidencia Desempeño 6 (Alexis - k3s-node-3): Métricas de Saturación de CPU y Memoria RAM en Nodos y Pods
<img width="1917" height="492" alt="image" src="https://github.com/user-attachments/assets/21dc850c-10b6-42dd-bead-81acb4ddb886" />
A través del servidor de métricas del clúster (kubectl top nodes y kubectl top pods), se auditaron los niveles de utilización de cómputo y memoria en los tres nodos maestros/trabajadores y en los contenedores de la aplicación. Los nodos operaron en un rango saludable de entre 5% y 9% de CPU y entre 53% y 56% de memoria RAM, descartando cuellos de botella o condiciones de saturación de hardware bajo carga.

Evidencia Desempeño 7 (Daniel - k3s-node-1): Prueba de Respaldo (Backup) de MariaDB y Definiciones de RabbitMQ
<img width="1923" height="410" alt="image" src="https://github.com/user-attachments/assets/010c9b4a-b26d-4e65-9dd5-f69f0d0b38e3" />
Esta prueba validó los procedimientos de continuidad operativa mediante la generación de copias de seguridad consistentes de los componentes críticos de estado y mensajería. Se ejecutó un volcado lógico completo de todas las bases de datos de MariaDB utilizando mariadb-dump, obteniendo un archivo íntegro de 3.1 MB, y simultáneamente se exportó la definición completa de topología, colas, intercambios y enlaces de RabbitMQ en formato JSON.


Evidencia Desempeño 8 (Alexis - k3s-node-3): Auditoría de Estado GitOps (FluxCD) y Estándares de Seguridad (PSA restricted)
<img width="1917" height="560" alt="image" src="https://github.com/user-attachments/assets/e94a7a47-49ff-4fa8-9782-cfa133702967" />
Se verificó el estado de reconciliación continua de los controladores GitOps (GitRepository y Kustomizations) en el clúster, confirmando que todos los manifiestos de infraestructura y aplicación (flux-system, platform-data, platform-rabbitmq y store-apps) se encontraban sincronizados con el repositorio remoto en Git. Asimismo, se auditó la configuración de etiquetas Pod Security Admission (PSA) en los namespaces para garantizar la aplicación de políticas de seguridad restrictivas.

Evidencia Desempeño 9 (Daniel - k3s-node-1): Validación de Idempotencia en Cola de Reseñas (RabbitMQ + MongoDB)
<img width="1916" height="471" alt="image" src="https://github.com/user-attachments/assets/ec7c0498-012b-4445-b285-6d27736d6342" />
Con el objetivo de asegurar la consistencia de datos frente a posibles reintentos de entrega de mensajes, se registró el conteo inicial de documentos en la colección storedb.product_reviews de MongoDB (25 registros) y se envió una reseña controlada a través de la API. Tras el procesamiento asíncrono por parte de los consumidores concurrentes, se confirmó un incremento exacto de una unidad (26 documentos totales), demostrando que no se generan registros duplicados.



Evidencia Desempeño 10 (Alexis - k3s-node-3): Corrección Automática de Desviación (Drift Correction) con FluxCD
<img width="1917" height="535" alt="image" src="https://github.com/user-attachments/assets/a9c86677-0b49-4eab-bdea-f80704a296a8" />
Para demostrar la capacidad de autocuración declarativa de la arquitectura GitOps, se provocó una desviación manual escalando el despliegue store-api de 2 a 3 réplicas directamente sobre el clúster. Al forzar el ciclo de reconciliación de FluxCD, el sistema detectó la discrepancia respecto al estado deseado definido en Git y revirtió automáticamente el despliegue a sus 2 réplicas originales.

Evidencia Desempeño 11 (Daniel - k3s-node-1): Prueba de Respaldo y Restauración Completa (Backup & Restore) en MongoDB
<img width="1923" height="620" alt="image" src="https://github.com/user-attachments/assets/6ca90000-b385-4390-95d7-5cd8da9aa2e3" />
Esta prueba comprobó la recuperabilidad total del almacén documental mediante la extracción de una copia binaria de la base de datos storedb con mongodump y su posterior restauración destructiva controlada utilizando mongorestore --drop. El proceso finalizó con cero fallos y restauró íntegramente los 26 documentos de la colección product_reviews, validando la integridad de los datos tras un escenario de pérdida total.


Evidencia Desempeño 12 (Alexis - k3s-node-3): Simulación de Aislamiento de Nodo (Cordon/Uncordon) y Continuidad de Servicio
<img width="1917" height="597" alt="image" src="https://github.com/user-attachments/assets/0136e38e-e9a3-4931-8eb1-b82602bca169" />
Finalmente, se simuló una ventana de mantenimiento planificado marcando el nodo k3s-node-3 como no planificable (SchedulingDisabled) mediante el comando cordon. Durante el aislamiento del nodo se verificó que el punto de salud /health de store-api continuaba respondiendo correctamente sin degradación del servicio apoyándose en el resto del clúster, para posteriormente reincorporar el nodo con uncordon y confirmar su retorno a estado Read



