# proyecto-de-3-etapas
# 📌 Proyecto: Aplicación Web con Modelo de 3 Capas

## 🧠 Descripción

Este proyecto consiste en el desarrollo de una aplicación web simple utilizando el modelo de **arquitectura de 3 capas**, con el objetivo de demostrar el flujo completo desde la interfaz de usuario hasta la persistencia de datos en una base de datos.

Se utilizó:

* Node.js
* Express
* MySQL
* HTML

---

## 🎯 Objetivo

Implementar una solución funcional que permita registrar solicitudes mediante un formulario web, procesarlas en el backend y almacenarlas en una base de datos.

---

## 🧱 Estructura del Proyecto

```
proyecto/
│
├── app.js
├── public/
│   └── index.html
├── package.json
```

---

## 🧩 Arquitectura de 3 Capas

### 🎨 Capa de Presentación

* Archivo: `public/index.html`
* Contiene el formulario donde el usuario ingresa:

  * Nombre
  * Correo
  * Mensaje

---

### ⚙️ Capa de Negocio

* Archivo: `app.js`
* Implementada con Express
* Se encarga de:

  * Recibir datos del formulario
  * Validar campos
  * Procesar la solicitud
  * Enviar respuesta al usuario

---

### 💾 Capa de Datos

* Base de datos: MySQL
* Tabla: `solicitudes`
* Se encarga de:

  * Almacenar los datos enviados
  * Consultar registros

---

## 🗄️ Base de Datos

### Crear base de datos:

```sql
CREATE DATABASE solicitudes_db;
USE solicitudes_db;
```

### Crear tabla:

```sql
CREATE TABLE solicitudes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    correo VARCHAR(100),
    mensaje TEXT
);
```

---

## ⚙️ Instalación y Ejecución

### 1. Clonar el repositorio

```
git clone https://github.com/TU_USUARIO/proyecto-3-capas.git
cd proyecto-3-capas
```

### 2. Instalar dependencias

```
npm install
```

### 3. Configurar conexión a MySQL

Editar el archivo `app.js` y colocar la contraseña correcta:

```js
password: 'TU_PASSWORD'
```

### 4. Ejecutar el proyecto

```
node app.js
```

### 5. Abrir en navegador

```
http://localhost:3000
```

---

## 🧪 Funcionamiento

1. El usuario accede al formulario web
2. Ingresa los datos solicitados
3. La información se envía al servidor (POST)
4. El backend procesa y valida los datos
5. Se guardan en la base de datos
6. Se muestra un mensaje de confirmación

---

## 📸 Evidencia del Funcionamiento

Se incluyen capturas de:

* Formulario en ejecución
* Mensaje de confirmación
* Registros almacenados en la base de datos (SELECT)

---

## 📊 Consulta de datos

```sql
SELECT * FROM solicitudes;
```

---

## 🚀 Tecnologías utilizadas

* Node.js
* Express
* MySQL
* HTML
* Visual Studio Code

---

## ✅ Conclusión

Este proyecto demuestra la implementación básica del modelo de 3 capas, separando correctamente la presentación, la lógica de negocio y el acceso a datos, logrando una aplicación funcional y estructurada.
