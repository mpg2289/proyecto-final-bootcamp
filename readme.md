# 📦 Proyecto Final – App Web de Control de Stock y Proveedores

Aplicación web desarrollada en Python (Django) como proyecto final de bootcamp.
Está orientada a pequeñas y medianas empresas que necesitan un sistema sencillo pero completo para gestionar inventario, proveedores y análisis de ventas.

---

## ✨ Funcionalidades principales

- 👤 Usuario Administrador

    * Control total sobre la aplicación

    * CRUD de productos (añadir, editar, borrar)

    * CRUD de proveedores

    * Consulta de gráficas de ventas y beneficios

    * Avisos de stock bajo

- 👥 Usuario Cliente

    * Visualización del stock de productos

    * Consulta de proveedores

    * Gráficas de ventas por producto

    * Interfaz intuitiva y responsive

---

## 📊 Características globales

- Sistema de autenticación y autorización

- Diferenciación de roles (admin / cliente)

- Visualización gráfica de datos

- Base de datos SQLite3

---

## 🛠️ Tecnologías utilizadas

- Python 3.11.4

- Django 5.1.1

- SQLite3

- Bootstrap + Django Templates

- JavaScript (para gráficas)

---

## 🖥️ Capturas de pantalla

### 📌 Página de inicio
![Pantalla principal](capturas/pagina_inicio.png)

### 📌 Página inicio de sesión
![Inicio de sesión](capturas/inicio_sesion.png)

### 📌 Página vista admin
![Vista del admin](capturas/vista_admin.png)

### 📌 Detalle productos
![Detalle productos](capturas/productos.png)

### 📌 Detalle proveedores
![Detalle proveedores](capturas/proveedores.png)

### 📌 Gráfica de beneficios
![Gráfica de beneficios](capturas/beneficios.png)

### 📌 Gráfica de ventas
![Gráfica de ventas](capturas/ventas.png)

### 📌 Vista cliente
![Vista cliente](capturas/vista_cliente.png)

### 📌 Panel admin
![Panel admin](capturas/panel_admin.png)

### 📌 Panel admin
![Panel admin](capturas/panel_admin2.png)

### 📌 Panel admin
![Panel admin](capturas/panel_admin3.png)

### 📌 Panel admin
![Panel admin](capturas/panel_admin4.png)

---

## ⚙️ Cómo ejecutar el proyecto

> Asegúrate de tener Python 3.11 (o superior) instalado.

### 1. Clona el repositorio

git clone https://github.com/mpg2289/proyecto-final-bootcamp
cd EmpresaSuministros

### 2. Creacion y activación del entorno virtual

python -m venv venv

> En Windows
venv\Scripts\activate
> En Mac/Linux
source venv/bin/activate

### 3. Instala las dependencias

pip install -r requirements.txt

### 4. Aplica migraciones

python manage.py migrate


### 5. Ejecuta el servidor

python manage.py runserver
👉 Accede en: http://127.0.0.1:8000

---

### 🔑 Credenciales de ejemplo

- Administrador

    * Usuario: admin

    * Contraseña: HolaMundo1

- Cliente

    * Usuario: cliente

    * Contraseña: HolaMundo2

---

### 📖 Posibles mejoras

🎨 Mejoras en el diseño UX/UI

⚡ Optimización de consultas y rendimiento

🌐 Integración con APIs externas (ERP, análisis de ventas)

📱 Versión móvil o app nativa

---

🙋‍♀️ Autor

Desarrollado por María Padrino
💼 LinkedIn www.linkedin.com/in/mariapguerra89
 • 📧 mariapg289@gmail.com
