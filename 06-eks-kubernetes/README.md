# 06 - Kubernetes y Amazon EKS: monta tu flota, sabotéala y mira quién la repara

En este módulo creas un clúster de Kubernetes con **EKS Auto Mode**, publicas un juego en tres copias, borras una mientras funciona y ves cómo aparece otra. Al final lo borras todo.

No necesitas saber Kubernetes: cada palabra nueva se explica aquí abajo.

🎥 Videos en el canal **My IT Mentors**: https://www.youtube.com/@myitmentors

---

## Arquitectura

![Arquitectura del laboratorio](docs/architecture/arquitectura-eks.png)

El diagrama editable está en [`arquitectura-eks.drawio`](docs/architecture/arquitectura-eks.drawio).

1. **Tu orden llega al puente de mando:** «quiero 3 copias». Queda escrita.
2. **El puente reparte los pods** en un servidor. Si uno muere, cuenta 2 y crea otro.
3. **Quien juega entra por el puerto**, que lo manda a un pod sano.

| Palabra | Qué es | En el video |
|---|---|---|
| Contenedor | Tu aplicación empacada con todo lo que necesita | La caja |
| Pod | Una copia de tu aplicación funcionando | La plataforma con la caja |
| Nodo | El servidor donde corren los pods | El barco |
| Clúster | Los nodos y el control que los dirige | La flota |
| Deployment | El archivo donde dices cuántas copias quieres | La orden de carga |
| Service | Una dirección fija, aunque los pods cambien | El puerto |

---

## 💰 Costo: EKS no es gratis

Precios de us-east-1 consultados en diciembre de 2026:

| Qué | Por hora |
|---|---|
| Plano de control (el puente de mando) | $0.1000 |
| Servidor del juego `c7i-flex.large`, con la tarifa de Auto Mode, su IP y su disco | $0.1088 |
| Balanceador y sus dos IP públicas | $0.0325 |
| Servidor interno que pide `metrics-server`, un complemento que instala la consola | $0.0900 |
| **Total** | **unos $0.33** |

- **Una hora de práctica: unos 33 centavos.** Dos horas: unos 66.
- **Olvidado un mes: más de $240.**
- Los registros del plano de control que activa la consola se cobran aparte en CloudWatch; en una práctica corta son muy pocos.

**Aparta dos horas seguidas y no lo dejes a medias.** Confirma el precio vigente en https://aws.amazon.com/eks/pricing/

## Requisitos

- Un usuario IAM (no la cuenta raíz) con permisos de administrador para la práctica. Usa **el mismo** en la consola y en CloudShell: quien crea el clúster queda como su administrador.
- Región **us-east-1** (Norte de Virginia).
- No se instala nada: `kubectl` y la AWS CLI ya vienen en CloudShell.

## Archivos

| Archivo | Para qué se usa |
|---|---|
| `templates/1-base-red-y-roles.yaml` | La red y los dos roles. No cobra por hora |
| `templates/2-plan-b-cluster.yaml` | Opcional: crea el clúster si la consola te da problemas |
| `kubernetes/juego.yaml` | El juego: una página web guardada en un ConfigMap |
| `kubernetes/flota.yaml` | La orden: 3 copias y el balanceador |
| `kubernetes/flota-cualquier-kubernetes.yaml` | La misma orden sin nada propio de AWS |

---

## Pasos

### 1) La red y los roles (1 minuto)

1. **CloudFormation → Create stack → With new resources (standard)**.
2. **Upload a template file** → `1-base-red-y-roles.yaml` → **Next**.
3. **Stack name:** `eks-odyssey-base`. Deja las zonas como vienen.
4. Marca la casilla de recursos IAM → **Submit**. Espera `CREATE_COMPLETE`.

- **Por qué dos zonas:** EKS exige subnets en dos zonas distintas, como mínimo.
- **Por qué la etiqueta `kubernetes.io/role/elb`:** con ella Auto Mode sabe dónde poner un balanceador público.
- **Por qué subnets públicas:** para no pagar un NAT Gateway. En una empresa, los nodos van en subnets privadas.

> EKS no acepta la zona con ID `use1-az3`, y la letra cambia en cada cuenta. Míralo en **EC2 → Dashboard → Service health → Zones**. Si `us-east-1a` o `us-east-1b` es `use1-az3`, elige otra zona al crear el stack.

### 2) El clúster (10 a 15 minutos)

1. **EKS → Create cluster** → deja **Quick configuration (with EKS Auto Mode)**.
2. **Name:** `flota-skynet`. **Kubernetes version:** la más nueva.
3. **Cluster IAM role:** el que contiene `RolDelCluster`. **Node IAM role:** el que contiene `RolDelNodo`.
4. **VPC:** `eks-odyssey-vpc`. Las dos subnets se marcan solas.
5. **Create cluster**. Desde este clic se cobra.

### 3) Conéctate

Cuando diga **Active**, abre **CloudShell**:

```bash
aws eks update-kubeconfig --region us-east-1 --name flota-skynet
kubectl get nodes
```

Resultado esperado: `No resources found`. Sin carga no hay servidores. A los pocos minutos puede aparecer uno: es el de `metrics-server`, no el de tu juego.

### 4) Despliega el juego

En CloudShell: **Actions → Upload file** → sube `juego.yaml` y `flota.yaml`.

```bash
kubectl apply -f juego.yaml
kubectl apply -f flota.yaml
kubectl get pods
```

Los pods salen en **Pending**: esperan un servidor. En unos 30 segundos Auto Mode trae uno y pasan a **Running**.

```bash
kubectl get nodes
kubectl describe pod juego-xxxxxxxxxx-xxxxx   # el diario del pod: baja hasta Events
kubectl logs juego-xxxxxxxxxx-xxxxx           # lo que dice la aplicación por dentro
```

> **EC2 → Instances no muestra estos servidores:** AWS oculta por defecto los que administra. **Se cobran igual.** Para verlos: **EKS → flota-skynet → Compute → Nodes**.

### 5) Abre el juego

```bash
kubectl get service puerto
```

Copia **EXTERNAL-IP** y ábrela con `http://` (sin la s). Tarda unos 4 minutos en responder. La franja naranja dice **qué pod te atendió**: recarga varias veces y verás cómo cambia.

### 6) El sabotaje

Abre otra pestaña de CloudShell y deja la lista actualizándose sola:

```bash
kubectl get pods --watch
```

En la primera, borra uno de tus pods:

```bash
kubectl delete pod juego-xxxxxxxxxx-xxxxx
```

En unos dos segundos aparece otro, con **otro nombre**. El juego sigue funcionando. Sal del `--watch` con Ctrl+C.

**Por qué:** pediste 3 copias, había 2, Kubernetes creó una más.

### 7) Pide más copias de las que caben

```bash
kubectl scale deployment juego --replicas=6
kubectl scale deployment juego --replicas=30
kubectl get pods
kubectl get nodes
```

Con 6 no pasa nada: caben. Con 30 no, porque cada copia pide una décima de procesador y el servidor tiene dos. En la prueba, 15 funcionaron y 15 quedaron en **Pending** hasta que llegó otro servidor, unos 10 segundos después. Vuelve a 3 y, en uno o dos minutos, el sobrante se retira solo:

```bash
kubectl scale deployment juego --replicas=3
```

### 8) Publica una versión mala

```bash
kubectl set image deployment/juego juego=public.ecr.aws/docker/library/nginx:version-rota
kubectl get pods
```

El pod nuevo falla con `ErrImagePull` y **los tres anteriores siguen atendiendo**. Regresa a la versión buena:

```bash
kubectl rollout undo deployment/juego
```

Kubernetes muestra un aviso (`Warning`) sobre `kubectl apply`: en esta práctica no afecta.

---

## 🧹 Limpieza (obligatoria, en este orden)

1. **El juego y el balanceador:**
   ```bash
   kubectl delete -f flota.yaml -f juego.yaml
   kubectl get service
   ```
   Solo debe quedar `kubernetes`, que es interno.
2. **EC2 → Load Balancers:** comprueba que ya no está el de la práctica.
3. **EKS → Clusters → flota-skynet → Delete.** Espera a que desaparezca. Si usaste el plan B, borra el stack `eks-odyssey-cluster`.
4. **CloudWatch → Log groups:** borra `/aws/eks/flota-skynet/cluster`. No se borra con el clúster.
5. **CloudFormation → eks-odyssey-base → Delete.**
6. **Mañana:** en **Billing and Cost Management → Bills**, comprueba que EKS ya no suma horas.

**Por qué ese orden:** el balanceador lo creó Kubernetes. Si borras el clúster primero, puede quedar suelto y seguir cobrando.

---

## Plan B: crear el clúster con CloudFormation

Con el stack `eks-odyssey-base` creado, crea otro llamado `eks-odyssey-cluster` con `2-plan-b-cluster.yaml`. No uses los dos caminos a la vez. Este camino no instala `metrics-server` ni activa los registros, así que cuesta menos.

## Practica gratis en tu computadora

Los comandos de `kubectl` son los mismos en cualquier Kubernetes. Necesitas [minikube](https://minikube.sigs.k8s.io/docs/start/) y Docker:

```bash
minikube start
kubectl apply -f juego.yaml
kubectl apply -f flota-cualquier-kubernetes.yaml
minikube service puerto
```

`EXTERNAL-IP` se queda en `pending`: es normal, en tu computadora no hay un balanceador de nube. Para terminar: `minikube delete`.

| | AWS | Google Cloud | Azure | Tu computadora |
|---|---|---|---|---|
| Kubernetes listo para usar | EKS | GKE | AKS | minikube o kind |
| La nube cuida los nodos | Auto Mode | Autopilot | AKS Automatic | No: es tu máquina |
| kubectl, YAML, pods, deployments y services | Igual | Igual | Igual | Igual |

## Si algo falla

| Problema | Qué revisar |
|---|---|
| Los pods siguen en `Pending` | `kubectl describe pod` → **Events**. Si no hay capacidad de `c7i-flex.large`, borra las dos líneas de `nodeSelector` y aplica otra vez |
| Los pods quedan en `ContainerCreating` | Falta `kubectl apply -f juego.yaml` |
| `ImagePullBackOff` | El nombre o la versión de la imagen está mal |
| La página no abre | Espera unos minutos y comprueba que escribiste `http://` |
| La consola no te deja ver los pods | Entraste con un usuario distinto del que creó el clúster |
| El stack de la red no se borra | Queda un security group de EKS en `eks-odyssey-vpc`. Bórralo en **EC2 → Security Groups** y repite |

## 🎯 Reto

Borra **dos** pods en el mismo comando. Antes de darle Enter, escribe cuántos vas a ver un minuto después, y por qué. Cuéntanos en los comentarios.

## Documentación oficial

- EKS Auto Mode: https://docs.aws.amazon.com/eks/latest/userguide/automode.html
- Versiones de Kubernetes en EKS: https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html
- Conceptos de Kubernetes en español: https://kubernetes.io/es/docs/concepts/
