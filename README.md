# Liquidación de horas · Cruzar la Línea

App web para el coordinador: carga de horas mensuales de los Hermanos Mayores por tipo de hora y por casa, valores por mes, panel con totales y reporte en Excel.

- **Página:** se publica gratis con **GitHub Pages**.
- **Datos y acceso:** se guardan en **Firebase** (Firestore + inicio de sesión con email y contraseña). En este repositorio **no hay datos**: las horas y los sueldos quedan solo en Firebase, protegidos por las reglas de seguridad.

---

## Puesta en marcha (una sola vez, unos 15 minutos)

### 1. Crear el proyecto de Firebase

1. Entrá a <https://console.firebase.google.com> con tu cuenta de Google y tocá **Crear un proyecto** (por ejemplo `cruzar-liquidacion`). Google Analytics no hace falta.
2. **Firestore:** menú *Compilación → Firestore Database → Crear base de datos*. Elegí la ubicación `southamerica-east1 (São Paulo)` y **modo de producción**.
3. **Reglas:** en Firestore, pestaña **Reglas**, borrá lo que hay, pegá el contenido del archivo [`firestore.rules`](firestore.rules) de este repositorio y tocá **Publicar**.
4. **Inicio de sesión:** menú *Compilación → Authentication → Comenzar → Correo electrónico/contraseña → Habilitar*. Guardá.
5. **Bloquear registros nuevos** (importante): en *Authentication → Configuración → Acciones del usuario*, **destildá "Habilitar la creación (registro)"**. Así nadie puede crearse una cuenta desde afuera.
6. **Crear tu usuario:** en *Authentication → Usuarios → Agregar usuario*, poné tu email y una contraseña.
7. **Autorizarte como coordinador:** en *Firestore → Datos → Iniciar colección*, nombre de colección `coordinadores`. Como **ID del documento** escribí tu email **en minúsculas** (por ejemplo `coordinador@gmail.com`). Agregá un campo cualquiera, por ejemplo `nombre` = tu nombre, y guardá.
   Para sumar otro coordinador: repetí los pasos 6 y 7 con su email.

### 2. Conectar la app con Firebase

1. En Firebase: ⚙ *Configuración del proyecto → General → Tus apps →* ícono **`</>`** (Web). Poné un nombre y registrá la app (sin Hosting).
2. Copiá los valores que muestra (`apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`) en el archivo [`firebase-config.js`](firebase-config.js) de este repositorio y guardá el cambio (se puede editar directo en GitHub con el lápiz ✏️).
   Estos valores no son secretos: lo que protege los datos son las reglas del paso 1.3.
3. En Firebase: *Authentication → Configuración → Dominios autorizados → Agregar dominio*: `TU-USUARIO.github.io`.

### 3. Publicar con GitHub Pages

En este repositorio: *Settings → Pages → Build and deployment*: **Source: Deploy from a branch**, **Branch: `main`** y carpeta **`/ (root)`** → *Save*.
En uno o dos minutos la app queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

### 4. Cargar los datos que ya tenías

Entrá a la app con tu usuario → **Ajustes → Copia de seguridad → Importar copia…** y elegí el archivo `copia-inicial-cruzar-la-linea.json` (te lo pasaron aparte; **no lo subas al repositorio**). Carga los 11 Hermanos Mayores, las 2 casas, las horas y los valores de diciembre 2026.

---

## Uso diario

| Necesito… | Dónde |
|---|---|
| Ver cuánto se paga en el mes | **Panel** (filtros por mes, casa y Hermano Mayor) |
| Cargar o corregir horas | **Horas del mes → Cargar horas** / **Horas de …** (lista con filtros) |
| Empezar un mes nuevo | **Horas de …** → *Copiar del mes anterior* |
| Cambiar el valor de la hora | **Valores** (se guardan por mes) |
| Reporte para pagar | **Panel → Liquidación → Generar Excel** |
| Cambiar mi contraseña | **Ajustes** |
| Me olvidé la contraseña | En la pantalla de ingreso: *Olvidé mi contraseña* (llega un correo) |
| Cerrar el mes | **Panel → Liquidación → Liquidación vigente → Cerrar liquidación** (queda fija y se pasa al mes siguiente) |
| Ver un mes ya cerrado | **Panel → Liquidación → Liquidación cerrada** (buscar por mes) |
| Copia de seguridad | **Ajustes → Descargar copia** (recomendado una vez por mes) |

## Archivos

```
index.html           La app
firebase-config.js   Datos de conexión a tu proyecto de Firebase (completar)
firestore.rules      Reglas de seguridad para pegar en Firestore
firebase.bundle.js   Librería de Firebase 13.4.0 (incluida para no depender de otros sitios)
exceljs.min.js       Librería para generar el Excel (ExcelJS 4.4.0)
logo.png             Logo de Cruzar la Línea
```

## Costos

El plan gratuito de Firebase (Spark) alcanza de sobra para este uso: hasta 50.000 lecturas y 20.000 escrituras por día. GitHub Pages es gratis para repositorios públicos.
