# 05 - Clases de S3 y Glacier: congela, restaura y automatiza

Subes tres archivos a tres clases distintas, intentas abrir uno congelado, lo restauras y creas la regla que hace ese trabajo por ti.

🎥 Canal **My IT Mentors**: https://www.youtube.com/@myitmentors

![Clases de S3](docs/architecture/clases-s3-glacier.png)

El diagrama editable está en [`clases-s3-glacier.drawio`](docs/architecture/clases-s3-glacier.drawio).

## 💰 Costo

Alrededor de **1 centavo de dólar** con los tres archivos de la carpeta `archivos/`, incluida la restauración rápida. Precios de us-east-1.

## Requisitos

- Una cuenta de AWS con permisos sobre S3 y CloudShell.
- Región **us-east-1**.

## Pasos

### 1) Crea el bucket
1. **S3 → Create bucket**.
2. Nombre: `boveda-skynet-` y unos números tuyos. Debe ser único.
3. Deja lo demás como viene: acceso público bloqueado, ACL desactivadas y cifrado activo. Versionamiento: **Disable**.
4. **Create bucket**.

### 2) Sube tres archivos a tres clases
Entra al bucket → **Upload** → agrega el archivo → **Properties** → **Storage class** → **Upload**. Uno a la vez:

| Archivo | Clase |
|---|---|
| `standard.png` | Standard |
| `instant.png` | Glacier Instant Retrieval |
| `flexible.png` | Glacier Flexible Retrieval (formerly Glacier) |

### 3) Cambia la clase de un archivo
Selecciona `standard.png` → **Actions → Edit storage class → Standard-IA → Save changes**.

### 4) Abre los dos archivos de Glacier
1. `instant.png` → **Download**. Baja al instante.
2. En **CloudShell**, pide el otro (cambia el nombre del bucket):

```bash
aws s3api get-object --bucket boveda-skynet-0000 --key flexible.png flexible.png
```

Resultado esperado: error **`InvalidObjectState`**. El archivo existe y tienes permiso, pero está congelado.

### 5) Restaura
1. Selecciona `flexible.png` → **Actions → Initiate restore**.
2. Días disponible: **1**. Velocidad: **Expedited retrieval**.
3. **Initiate restore**. Tarda de 1 a 5 minutos.

> ⚠️ **No uses «Purchase PCUs».** Es capacidad reservada y cuesta $100 al mes.

| Velocidad | Flexible | Deep Archive |
|---|---|---|
| Expedited | 1 a 5 minutos | No existe |
| Standard | 3 a 5 horas | 12 horas |
| Bulk | 5 a 12 horas, recuperación gratis | 48 horas |

Cuando diga que la restauración está completa, descárgalo. La clase sigue siendo Glacier: lo que recibes es una **copia temporal**, y mientras exista pagas por las dos.

Para regresarlo de forma permanente a Standard, una vez restaurado, en CloudShell:

```bash
aws s3api copy-object --bucket boveda-skynet-0000 --key flexible.png \
  --copy-source boveda-skynet-0000/flexible.png --storage-class STANDARD
```

El botón **Copy** de la consola no acepta archivos restaurados de Flexible ni de Deep Archive.

### 6) Crea la regla
**Management → Create lifecycle rule**

- Nombre: `congelar-registros`. Alcance: prefijo `logs/`.
- **Transition current versions:** Standard-IA a los 30 días, Glacier Flexible a los 90, Glacier Deep Archive a los 180.
- **Expire current versions:** 365 días.

Una segunda regla, `borrar-subidas-incompletas`, para todo el bucket: **Delete incomplete multipart uploads** a los **7 días**. Elige «todo el bucket» y marca la casilla de confirmación.

La regla no actúa al momento. Trabaja por días y puede tardar más de uno.

**Plan B:** [`templates/boveda-ciclo-de-vida.yaml`](templates/boveda-ciclo-de-vida.yaml) crea otro bucket con las dos reglas ya puestas.

### 7) Limpieza
1. Selecciona el bucket → **Empty** → confirma por escrito.
2. **Delete** → escribe el nombre.
3. Si usaste la plantilla: **CloudFormation → Delete**, con el bucket vacío.

## ¿Qué clase elijo?

1. ¿Cada cuánto lo abro? Seguido: Standard. Una vez al mes: Standard-IA. Cada tres meses: Glacier Instant. Una vez al año: Flexible. Casi nunca: Deep Archive. No sé: Intelligent-Tiering.
2. ¿Cuánto puedo esperar? Si nada, ni Flexible ni Deep Archive.
3. ¿Lo puedo volver a crear? Solo entonces, One Zone-IA.

⚠️ Con millones de archivos pequeños, Glacier puede salir **más caro** que Standard. Júntalos antes en archivos grandes.
