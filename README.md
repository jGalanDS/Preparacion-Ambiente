# Guía paso a paso (OCI) para incio de laboratorios.



Aquí aprenderás a:

1. Generar una credencial.
1. Crear un **compartment** llamado `ora26ai`
2. Crear las **políticas** solicitadas
3. Crear una **base de datos** usando la opción **Developer** (minimiza costos)

---

## 0) Requisitos previos

- Tener una cuenta con acceso a OCI: https://cloud.oracle.com
- Tener permisos para crear compartments, políticas y base de datos
- Iniciar sesión en la **Consola de OCI**

> SOLO se debe usar la region de `US Midwest (Chicago)`. https://docs.oracle.com/en-us/iaas/Content/General/Concepts/regions.htm
> 

### Solo como referencia, el nombre tecnico de la region es llamada dentro de OCI

```text
us-chicago-1 
```

---

## Paso 1: Creación del api key

Para crear el api key, podemos usar el siguiente paso a paso [Creación de un api key paso a paso](../utils/Creación%20de%20credenciales.md)

Al agregar la key podremos ver los detalles de la configuración

```yaml
[DEFAULT]
user=ocid1.user...
fingerprint=a8::::
tenancy=ocid1.tenancy...
region=us-chicago-1
```

Estos datos nos servirán para la configuración en la app


## 2) Crear el compartment `ora26ai`

1. En la consola de OCI, abre el menú principal (ícono ☰).
2. Ve a **Identity & Security** → **Compartments**.
3. Haz clic en **Create Compartment**.
</aside>

![image.png](images/image.png)
4. Completa:
Aquí podemos crear el compartment con los siguientes datos:

```sql
Name: ora26ai
Description: Compartment para recursos de AI
```
   - **Name**: `ora26ai`
   - **Description**: `Compartment para recursos de AI ` 
   - **Parent Compartment**: normalmente `root` 
5. Haz clic en **Create Compartment**.


<aside>
💡





![image.png](images/image%201.png)

✅ Resultado esperado: aparece un compartment nuevo llamado **ora26ai**.

</aside>

---

## 3) Crear las políticas solicitadas

Las políticas se crean en:

**Identity & Security** → **Policies** → **Create Policy**

### 2.1 Crear política para administrar recursos en ora26ai

1. En **Policies**, selecciona el compartment  ( `root`).
2. Clic en **Create Policy**.

En la página principal de las políticas podemos hacer clic en Create Policy

![image.png](images/image%202.png)
3. Define:
   - **Name**: `Manage-All-Resources` 
   - **Description**: `Permite gestión total en compartment`
4. En el editor de reglas, pega exactamente:

```text
Allow any-user to manage all-resources in compartment ora26ai
allow any-user TO {AUTHENTICATION_INSPECT, DOMAIN_INSPECT, DOMAIN_READ, DYNAMIC_GROUP_INSPECT, GROUP_INSPECT, GROUP_MEMBERSHIP_INSPECT, USER_INSPECT, USER_READ} IN TENANCY where all {request.principal.type='aidataplatform'}
allow any-user to {TAG_NAMESPACE_USE} in tenancy where all {request.principal.type = 'aidataplatform'}  
```
5. Clic en **Create**.




---

## 4) Crear una base de datos con opción **Developer** 



1. Ve al menú ☰ → **Oracle Database**.
2. Entra a **Autonomous Database**.
3. Verifica que estás en el compartment **ora26ai** .
4. Haz clic en **Create Autonomous Database**.

</aside>

Es importante seleccionar nuestro compartment, una vez seleccionado procedemos a la creación.

![image.png](images/image%204.png)
5. Completa los campos básicos:
```sql
Workload type: Transaction Processing
Database version: 26ai ⚠️ Importante. Muchas características de IA están soportadas desde la versión 23ai
ECPU Count: 4 Recomendamos un número mayor a 2
Storage: Desde 512GB será suficiente para el demo
Access type: Secure Access from Everywhere
```
Los demás campos pueden quedar por defecto, una vez seleccionada la contraseña, la página de la base de datos entrará en estado Provisioning, el cuál tardará al rededor de 5 minutos.

![Screenshot 2026-01-19 at 12.11.56 PM.png](images/image%2035.png)

✅ Resultado esperado: base de datos creada en `ora26ai` con configuración de costo mínimo tipo **Developer**.

---

## 4) Validación 

- En **Compartments**, existe `ora26ai`.
- En **Policies**, existen 3 políticas con las sentencias exactas.
- En **Autonomous Database**, ves tu base en estado `Available` (o `Provisioning` al inicio).

---



