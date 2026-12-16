# Sistema de Registro y Analítica de Avistamientos ("Aves de Chile")

Aplicación web full-stack desarrollada en **Python (Flask)** y **MySQL** para la gestión, validación y visualización estadística de avistamientos de aves reportados por voluntarios a lo largo de Chile.

El sistema implementa un flujo completo de **ingesta de datos estructurados y multimedia**, validación en doble capa (cliente y servidor), consultas relacionales mediante **SQLAlchemy** y consumo asíncrono de datos (**Fetch API**) para tableros analíticos interactivos con **Highcharts**.

---

## 🛠️ Stack Tecnológico

* **Backend y Persistencia:** Python 3, Flask, SQLAlchemy, MySQL.
* **Frontend y Visualización:** HTML5 (estándar W3C), CSS3, JavaScript (ES6+, Fetch API / AJAX), Highcharts.
* **Calidad y Seguridad:** Validación de formularios en cliente y servidor, control de integridad referencial, sanitización de entradas contra inyección XSS y SQL, y control de versiones con Git.

---

## ⚙️ Funcionalidades Principales

### 1. Portada y Resumen Reciente
Despliega la navegación principal del sistema junto con un resumen estructurado de los últimos avistamientos ingresados en la base de datos.

![Portada del Sistema](docs/index.png)

### 2. Ingesta de Voluntarios y Avistamientos
Formularios web con reglas estrictas de validación en JavaScript (formato de contacto, fechas válidas, campos obligatorios) replicadas en el servidor con Flask antes de persistir en MySQL:
* **Registro de Voluntarios:** Almacena datos de identificación, ubicación geográfica normalizada (`región` y `comuna`) y marca temporal de registro.
* **Informe de Avistamientos:** Asocia cada reporte a un voluntario registrado, registra especie, fecha/hora y gestiona la carga segura de archivos multimedia (fotografías y videos) en el sistema de archivos vinculándolos en las tablas `avistamiento` y `registro`.

![Registro de Voluntario](docs/registro.png)

![Informar Avistamiento](docs/avist.png)

### 3. Listado Paginado y Comentarios Asíncronos
Consulta paginada de avistamientos desde MySQL con vista de detalle que despliega la evidencia multimedia asociada e incorpora un módulo de comentarios en tiempo real mediante llamadas asíncronas (`fetch`), sin recargar la página.

![Listado y Detalle de Avistamientos](docs/listado.png)

### 4. Módulo de Estadísticas e Indicadores
Endpoints dedicados en Flask que realizan agregaciones sobre la base de datos y entregan respuestas JSON consumidas de forma asíncrona para renderizar tres gráficos interactivos en **Highcharts**:
* **Serie temporal (Líneas):** Evolución de la cantidad de avistamientos registrados por día.
* **Distribución categórica (Torta):** Proporción total de avistamientos según tipo de ave.
* **Distribución geográfica (Barras):** Total de voluntarios registrados por comuna.

![Panel de Estadísticas](docs/stats.png)

## 🗄️ Estructura del Proyecto y Modelo de Datos

```text
aves-flask/
├── docs/
│   ├── avist.png
│   ├── index.png
│   ├── listado.png
│   ├── registro.png
│   └── stats.png
├── flaskapp/
│   ├── database/
│   │   ├── aves.sql
│   │   ├── region-comuna.sql
│   │   ├── tabla-comentario.sql
│   │   └── tarea2.sql
│   ├── static/
│   │   ├── css/
│   │   │   ├── avistamientos.css
│   │   │   ├── base.css
│   │   │   └── visualizar_avistamiento.css
│   │   ├── js/
│   │   │   ├── coments.js
│   │   │   ├── listado.js
│   │   │   ├── select.js
│   │   │   ├── stats.js
│   │   │   ├── validador_avistamientos.js
│   │   │   └── validador_registro.js
│   │   ├── uploads/
│   │   └── condor1.jpg
│   ├── templates/
│   │   ├── avistamiento.HTML
│   │   ├── base.HTML
│   │   ├── estadisticas.HTML
│   │   ├── index.HTML
│   │   ├── listado.HTML
│   │   ├── registro.HTML
│   │   └── visualizar_avistamiento.HTML
│   ├── utils/
│   │   └── validations.py
│   ├── app.py
│   ├── models.py
│   └── requeriments.txt
└── sql/
    ├── aves.sql
    ├── aves_chile.sql
    ├── region-comuna.sql
    └── tabla-comentario.sql
