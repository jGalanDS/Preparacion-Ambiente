# Guía paso a paso (OCI) para incio de laboratorios.



Aquí aprenderás a:

1. Crear un **compartment** llamado `AIDP`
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

## 1) Crear el compartment `AIDP`

1. En la consola de OCI, abre el menú principal (ícono ☰).
2. Ve a **Identity & Security** → **Compartments**.
3. Haz clic en **Create Compartment**.
4. Completa:
   - **Name**: `AIDP`
   - **Description**: `Compartment para recursos de AI Data Platform` 
   - **Parent Compartment**: normalmente `root` 
5. Haz clic en **Create Compartment**.

✅ Resultado esperado: aparece un compartment nuevo llamado **AIDP**.

---

## 2) Crear las políticas solicitadas

Las políticas se crean en:

**Identity & Security** → **Policies** → **Create Policy**

### 2.1 Crear política para administrar recursos en AIDP

1. En **Policies**, selecciona el compartment  ( `root`).
2. Clic en **Create Policy**.
3. Define:
   - **Name**: `AIDP-Manage-All-Resources` 
   - **Description**: `Permite gestión total en compartment AIDP`
4. En el editor de reglas, pega exactamente:

```text
Allow any-user to manage all-resources in compartment AIDP
allow any-user TO {AUTHENTICATION_INSPECT, DOMAIN_INSPECT, DOMAIN_READ, DYNAMIC_GROUP_INSPECT, GROUP_INSPECT, GROUP_MEMBERSHIP_INSPECT, USER_INSPECT, USER_READ} IN TENANCY where all {request.principal.type='aidataplatform'}
allow any-user to {TAG_NAMESPACE_USE} in tenancy where all {request.principal.type = 'aidataplatform'}  
```
5. Clic en **Create**.


---

## 3) Crear una base de datos con opción **Developer** 



1. Ve al menú ☰ → **Oracle Database**.
2. Entra a **Autonomous Database**.
3. Verifica que estás en el compartment **AIDP** .
4. Haz clic en **Create Autonomous Database**.
5. Completa los campos básicos:
   - **Display name**: por ejemplo `adb-aidp-dev`
   - **Database name**: por ejemplo `AIDPDEV`
   - **Workload type**: el que necesites (Data Warehouse)
6. En opciones de cómputo/licenciamiento, selecciona la opción de **Developer** 
7. Define credenciales de administrador (usuario ADMIN y contraseña segura `***************`).
8. Haz clic en **Create Autonomous Database**.

✅ Resultado esperado: base de datos creada en `AIDP` con configuración de costo mínimo tipo **Developer**.

---

## 4) Validación 

- En **Compartments**, existe `AIDP`.
- En **Policies**, existen 3 políticas con las sentencias exactas.
- En **Autonomous Database**, ves tu base en estado `Available` (o `Provisioning` al inicio).

---



