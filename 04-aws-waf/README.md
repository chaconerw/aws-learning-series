# 04 - AWS WAF: protege tu página de una inyección SQL

En este módulo atacas **tu propia página** con una inyección SQL, ves cómo entrega todos los datos y luego la proteges con **AWS WAF** sin cambiar una sola línea de código.

🎥 Videos en el canal **My IT Mentors**: https://www.youtube.com/@myitmentors

---

## Arquitectura

![Arquitectura del laboratorio](docs/architecture/arquitectura-waf.png)

El diagrama editable está en [`arquitectura-waf.drawio`](docs/architecture/arquitectura-waf.drawio).

1. **La búsqueda normal pasa.** WAF la revisa, el balanceador la recibe y el servidor muestra 1 cliente.
2. **El ataque llega a WAF.** Sin WAF, la página mostraría los 6 clientes.
3. **WAF responde 403.** La petición nunca llega al servidor.

> ⚠️ La página es vulnerable **a propósito** y todos los datos son inventados. Prueba estos ataques solo contra tu propio laboratorio: hacerlo contra páginas ajenas es ilegal en muchos países.

---

## Requisitos

- Una cuenta de AWS con permisos para CloudFormation, EC2, balanceadores, SSM (solo lectura de parámetros) y WAF.
- Región **us-east-1** (Norte de Virginia).
- **Una VPC que ya exista** con dos subnets públicas en zonas distintas y una subnet privada. En los videos usamos **skynet**. El servidor no necesita salida a internet, así que no hace falta un NAT Gateway.
- Tu IP pública: https://checkip.amazonaws.com

## 💰 Costos

Este laboratorio cuesta centavos **si borras todo al terminar**. Cobran el balanceador, el servidor `t3.micro`, las IP públicas del balanceador y AWS WAF.

| AWS WAF hasta el 31 de enero de 2027 | Desde el 1 de febrero de 2027 |
|---|---|
| $5 al mes por web ACL, cobrado por hora | $0.01 por hora por recurso protegido |
| $1 al mes por regla o grupo de reglas, cobrado por hora | Reglas y grupos que no son premium: incluidos |
| $0.60 por millón de peticiones | $0.60 por millón de peticiones |

Confirma el precio vigente en https://aws.amazon.com/waf/pricing/

## Archivos

| Archivo | Para qué se usa |
|---|---|
| `templates/01-buscador-vulnerable.yaml` | Crea el balanceador, el servidor privado y los security groups sobre tu VPC |
| `templates/02-waf-plan-b.yaml` | Opcional: crea la web ACL si la consola te da problemas |

---

## Pasos

### 1) Crear la página vulnerable

1. **CloudFormation → Create stack → With new resources (standard)**.
2. **Choose an existing template → Upload a template file** → sube `01-buscador-vulnerable.yaml` → **Next**.
3. **Stack name:** `skynet-waf`.
4. Llena los parámetros:

| Parámetro | Qué elegir |
|---|---|
| `VpcId` | Tu VPC (`skynet`) |
| `SubnetPublicaA` | Subnet pública de la zona 1a |
| `SubnetPublicaB` | Subnet pública de la zona 1b. El balanceador exige dos zonas |
| `SubnetPrivadaA` | Subnet privada, donde vive el servidor |
| `IpPermitida` | Tu IP pública terminada en `/32`. Solo tú podrás abrir la página |
| `LatestAmiId` | No la cambies |

5. **Next → Next → Submit** y espera `CREATE_COMPLETE` (unos tres minutos).
6. Pestaña **Outputs** → abre `URLDelBuscador`.

> **Si Chrome muestra un aviso de «conexión no segura»**: es normal. El laboratorio usa HTTP, sin certificado. Elige **Continuar al sitio**.

### 2) Probar sin protección

| Escribe en el buscador | Resultado esperado |
|---|---|
| `Sarah` | 1 cliente |
| `' OR '1'='1` | **6 clientes**: el ataque funcionó |

La página muestra la consulta SQL que se ejecutó. Mira cómo tu texto cambió la pregunta. El security group solo acepta tu IP y aun así el ataque entró: mira **por dónde** entras, no **qué traes**.

### 3) Crear la web ACL

La consola nueva la llama **protection pack (web ACL)**. Es lo mismo.

1. **WAF & Shield → Protection packs (web ACLs) → Create protection pack (web ACL)**.
2. **App category:** `E-commerce & transaction platforms`. Deja **App focus** en `Both API and web`.
3. **Add resources → Add regional resources** → marca `skynet-waf-alb` → **Add**.
4. **Choose initial protections → Build your own pack from all of the protections AWS WAF offers**.
5. **AWS-managed rule group → Next → SQL database → Add rule**.
6. **Name:** `guardian-skynet` → **Create protection pack (web ACL)**.

> AWS cambia la consola con frecuencia. Si un botón tiene otro nombre, busca la misma idea: recurso, regla, crear.

### 4) Repetir el ataque

Espera uno o dos minutos y vuelve a probar:

| Escribe en el buscador | Resultado esperado |
|---|---|
| `' OR '1'='1` | **403 Forbidden** |
| `Sarah` | 1 cliente: el usuario normal no nota nada |

Para ver las pruebas: en tu protection pack, **View dashboard, logs and sampled requests** → abre **Sampled requests** abajo. Verás a Sarah en `ALLOW`, el ataque en `BLOCK` y la regla que lo detuvo.

### 5) El segundo ataque

Escribe esto en el buscador:

```html
<script>document.body.innerHTML='<h1>HACKEADO</h1>'</script>
```

La página desaparece: es un **cross-site scripting (XSS)**. La regla de SQL no lo detiene porque busca otra cosa.

1. En tu protection pack: **Manage rules → Add rule → AWS-managed rule group → Next**.
2. **Core rule set → Add rule**.
3. Espera uno o dos minutos y repite el script: ahora responde **403**.

### 6) Limpieza (obligatoria)

1. **WAF:** en tu protection pack, **Manage resources** → selecciona `skynet-waf-alb` → **Disassociate** → escribe `disassociate`.
2. **Actions → Delete protection pack (web ACL)** → escribe `delete`.
3. **CloudFormation:** selecciona `skynet-waf` → **Delete stack** → escribe `skynet-waf`.
4. Comprueba que ya no aparecen el protection pack, el stack ni el balanceador. El servidor puede verse un rato como `Terminated`: ya no cobra.
5. Opcional: CloudFormation guarda tu plantilla en un bucket `cf-templates-…`. Puedes borrar **solo ese archivo**.

Tu VPC queda intacta.

---

## Plan B: crear WAF con CloudFormation

1. Copia `ArnDelBalanceador` de los **Outputs** de `skynet-waf`.
2. Crea otro stack, `skynet-waf-guardian`, con `02-waf-plan-b.yaml` y pega ese valor.
3. Para limpiar, borra **primero** `skynet-waf-guardian` y después `skynet-waf`.

El plan B crea solo la regla de SQL. El **Core rule set** agrégalo desde la consola (paso 5).

## Si algo falla

| Problema | Qué revisar |
|---|---|
| La página no abre | Tu IP pudo cambiar: el security group solo acepta la que escribiste en `IpPermitida` |
| La página da error 503 o 502 | El servidor todavía está arrancando. Espera uno o dos minutos |
| El stack falla al crear el balanceador | Las dos subnets públicas están en la misma zona, o alguna no es pública |
| El ataque todavía funciona después de crear WAF | Espera dos minutos y comprueba que `skynet-waf-alb` aparezca en **Manage resources** |
| El balanceador no sale en la lista de recursos | Estás en otra región. Cambia a us-east-1 |
| WAF no te deja borrar el protection pack | Falta desconectar el balanceador (paso 6.1) |

## ⚠️ WAF no arregla tu código

WAF es una capa más. La solución de fondo es no pegar nunca lo que escribe el usuario dentro del SQL:

```python
# Mal
sql = "SELECT * FROM clientes WHERE nombre = '" + nombre + "'"

# Bien
db.execute("SELECT * FROM clientes WHERE nombre = ?", (nombre,))
```

Y limpiar todo lo que se devuelve a la página:

```python
# Mal
cuerpo += "Buscaste: " + nombre

# Bien
cuerpo += "Buscaste: " + html.escape(nombre)
```

**Consejo para tu trabajo:** una regla nueva empieza en modo **Count**. Observa unos días, confirma que no afecta a clientes reales y después pásala a **Block**.

## 🎯 Reto

Agrega una regla que bloquee a quien haga demasiadas visitas en pocos minutos. Pista: se llama **rate-based rule** y está en **Add rule → Custom rule**. Cuéntanos en los comentarios qué límite elegiste y por qué.

## Documentación oficial

- AWS WAF: https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html
- Consola nueva, primeros pasos: https://docs.aws.amazon.com/waf/latest/developerguide/setup-iap-console.html
- Grupos de reglas administradas: https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups.html
- Reglas por cantidad de visitas: https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html
