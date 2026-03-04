# Guía paso a paso (OCI) para inicio de laboratorios

Aquí aprenderás a:

1. Generar una credencial.
2. Crear un **compartment** llamado `ora26ai`.
3. Crear las **políticas** solicitadas.
4. Crear una **base de datos** usando la opción **Developer** (minimiza costos).

---

## 0) Requisitos previos

- Tener una cuenta con acceso a OCI: https://cloud.oracle.com
- Tener permisos para crear compartments, políticas y base de datos.
- Iniciar sesión en la **Consola de OCI**.
- Tener instalado **Visual Studio Code (VS Code)**: https://code.visualstudio.com/
- Instalar desde el **Marketplace de VS Code** la _extensión_ **Oracle SQL Developer**.
- Instalar la _extensión_ **Cline** en VS Code.

> Solo se debe usar la región `US Midwest (Chicago)`: https://docs.oracle.com/en-us/iaas/Content/General/Concepts/regions.htm

### Referencia: nombre técnico de la región en OCI

```text
us-chicago-1
```

---

## 1) Creación del API key

Para crear el API key, usa esta guía paso a paso: [Creación de credenciales](utils/Creación%20de%20credenciales.md).

Al crear la key, podrás ver los detalles de configuración:

```yaml
[DEFAULT]
user=ocid1.user...
fingerprint=a8::::
tenancy=ocid1.tenancy...
region=us-chicago-1
```

> Copia el contenido de la credencial en un bloc de notas.


---

## 2) Crear el compartment `ora26ai`

1. En la consola de OCI, abre el menú principal (ícono ☰).
2. Ve a **Identity & Security** → **Compartments**.
3. Haz clic en **Create Compartment**.

![Pantalla de creación de compartment](images/image.png)

4. Completa los siguientes datos:

```text
Name: ora26ai
Description: Compartment para recursos de AI
Parent Compartment: root
```

5. Haz clic en **Create Compartment**.

![Resultado de compartment creado](images/image%201.png)

✅ Resultado esperado: aparece un compartment nuevo llamado **ora26ai**.

### 2.1) Obtener el Compartment ID

Necesitarás el **Compartment ID** de `ora26ai` para configurar la aplicación posteriormente.

### 2.2) Obtener el ID del compartment

1. Ve a **Identity & Security** → **Compartments**.
2. Busca y selecciona el compartment `ora26ai`.
3. En los detalles, copia el valor de **OCID**.

<details>
<summary>📸 Obtener Compartment ID </summary>

![comparment.png](images/comparment.png)

</details>


### 2.3) Guarda el ID en tus notas

Copia el **Compartment ID** y guárdalo en un archivo de notas o editor de texto. Lo necesitarás en pasos posteriores.

---

## 3) Crear las políticas solicitadas

Las políticas se crean en:

**Identity & Security** → **Policies** → **Create Policy**

### 3.1 Crear política para administrar recursos en `ora26ai`

1. En **Policies**, selecciona el compartment `root`.
2. Haz clic en **Create Policy**.

![Pantalla principal de políticas](images/image%202.png)

3. Define:
   - **Name**: `Manage-All-Resources`
   - **Description**: `Permite gestión total en compartment`
4. En el editor de reglas, pega exactamente:

```text
Allow any-user to manage all-resources in compartment ora26ai
allow any-user TO {AUTHENTICATION_INSPECT, DOMAIN_INSPECT, DOMAIN_READ, DYNAMIC_GROUP_INSPECT, GROUP_INSPECT, GROUP_MEMBERSHIP_INSPECT, USER_INSPECT, USER_READ} IN TENANCY where all {request.principal.type='aidataplatform'}
allow any-user to {TAG_NAMESPACE_USE} in tenancy where all {request.principal.type='aidataplatform'}
```

5. Haz clic en **Create**.

---

## 4) Crear una base de datos con opción **Developer**

1. Ve al menú ☰ → **Oracle Database**.
2. Entra a **Autonomous Database**.
3. Verifica que estás en el compartment **ora26ai**.
4. Haz clic en **Create Autonomous Database**.

Es importante seleccionar el compartment correcto antes de continuar.

![Selección de compartment](images/image%204.png)

5. Completa los campos básicos:

```text
Workload type: Transaction Processing
Database version: 26ai (importante: varias funciones de IA están disponibles desde 23ai)
ECPU Count: 4 (recomendado mayor a 2)
Storage: 512 GB es suficiente para el demo
Access type: Secure Access from Everywhere
```

Los demás campos pueden quedar por defecto. Una vez seleccionada la contraseña, la base de datos entrará en estado `Provisioning`, lo cual tardará alrededor de 5 minutos.

![Resultado de creación de base de datos](images/image%2035.png)

✅ Resultado esperado: base de datos creada en `ora26ai` con configuración de costo mínimo tipo **Developer**.

---

## 5) Validación

- En **Compartments**, existe `ora26ai`.
- En **Policies**, existen 3 políticas con las sentencias exactas.
- En **Autonomous Database**, ves tu base en estado `Available` (o `Provisioning` al inicio).
- Blog de Notas con las credenciales y compartmen ID asi:
```yaml
[DEFAULT]
user=ocid1.user...
fingerprint=a8::::
tenancy=ocid1.tenancy...
region=us-chicago-1
compartment_id = ocid1.compartment.oc1..a
```
---







