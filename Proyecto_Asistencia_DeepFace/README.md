# 🎓 Sistema de Asistencia Estudiantil con DeepFace

Sistema de control de asistencia para estudiantes mediante reconocimiento facial en tiempo real. Está construido con Python, DeepFace, OpenCV, Jupyter Notebook y SQLite. Permite organizar la asistencia por materia y sesión de clase, evitar registros duplicados y exportar reportes.

## 📋 Contenido del Proyecto

| Módulo | Archivo / Carpeta | Descripción |
|--------|-------------------|-------------|
| Interfaz y lógica | `asistencia_estudiantes_deepface.ipynb` | Código del sistema: configuración, base de datos, registro, reconocimiento facial, asistencia y reportes |
| Fotografías | `dataset/` | Fotografías de referencia autorizadas, organizadas por matrícula |
| Base de datos | `database/` | Almacenamiento SQLite de estudiantes, materias, clases y asistencias |
| Reportes | `reportes/` | Archivos Excel generados por sesión |
| Capturas | `capturas/` | Carpeta para capturas auxiliares |
| Dependencias | `requirements.txt` | Librerías necesarias para ejecutar el proyecto |

## 📂 Estructura

```text
Proyecto_Asistencia_DeepFace/
├── dataset/
│   └── MATRICULA_Nombre_Apellido/
│       └── foto1.jpg
├── database/
│   └── asistencia.db           # Se crea al ejecutar el notebook
├── reportes/                   # Reportes Excel generados
├── capturas/                   # Capturas auxiliares
├── asistencia_estudiantes_deepface.ipynb
├── requirements.txt
└── README.md
```

## 🚀 Instalación

Se recomienda utilizar Python 3.10 o superior y un entorno virtual.

```bash
# Entrar a la carpeta del proyecto
cd Proyecto_Asistencia_DeepFace

# Crear un entorno virtual
python -m venv .venv

# Activar el entorno virtual en Windows
.venv\\Scripts\\activate

# Activar el entorno virtual en macOS o Linux
source .venv/bin/activate

# Instalar dependencias
pip install -r requirements.txt
```

## ▶️ Ejecución

Inicia Jupyter Notebook desde la carpeta del proyecto:

```bash
jupyter notebook
```

Abre `asistencia_estudiantes_deepface.ipynb` y ejecuta sus celdas en orden.

Flujo básico de uso:

1. Registra estudiantes en la base de datos desde las funciones del notebook.
2. Coloca las fotografías autorizadas en `dataset/`, dentro de una carpeta cuyo nombre comience con la matrícula. Ejemplo: `dataset/2026001_Ana_Lopez/foto1.jpg`.
3. Registra las materias y crea una sesión indicando grupo, fecha y horario.
4. Construye o actualiza la galería facial ejecutando `construir_galeria()`.
5. Selecciona la sesión de clase en la interfaz del notebook e inicia la cámara.
6. Consulta las asistencias y exporta el reporte Excel de la sesión.

## 📊 Funcionalidades

- Registro de estudiantes mediante matrícula, nombre y apellido.
- Organización de materias, grupos y sesiones de clase.
- Captura y procesamiento de fotografías de referencia.
- Reconocimiento facial mediante DeepFace y el modelo FaceNet512.
- Captura de video mediante OpenCV.
- Registro de asistencia con fecha y hora.
- Prevención de registros duplicados por estudiante y sesión.
- Consulta de asistencias por clase.
- Exportación de reportes a Excel.
- Interfaz interactiva dentro de Jupyter Notebook.

## 🛠️ Tecnologías

- **Python 3.10+** — Lenguaje principal.
- **Jupyter Notebook** — Entorno de ejecución.
- **DeepFace** — Representación y comparación facial.
- **OpenCV** — Captura y procesamiento de video.
- **SQLite** — Base de datos local.
- **pandas** — Consulta y manipulación de registros.
- **NumPy** — Operaciones numéricas y comparación de embeddings.
- **Matplotlib** — Visualización de datos.
- **ipywidgets** — Controles interactivos dentro de Jupyter.
- **openpyxl** — Exportación de reportes Excel.
- **tf-keras** — Compatibilidad del backend de DeepFace.

## 🔐 Consideraciones de privacidad y seguridad

- Utilizar fotografías únicamente con autorización informada.
- Ofrecer un método alternativo de registro de asistencia.
- Restringir el acceso a las fotografías, embeddings y base de datos.
- Definir políticas de conservación y eliminación de datos biométricos conforme a la normativa aplicable.
- El prototipo no incorpora detección de vida (anti-spoofing); por tanto, una fotografía o un video podrían engañar al sistema.
- El umbral de reconocimiento es experimental y debe calibrarse con datos de prueba. No debe utilizarse como única prueba de identidad o asistencia.

## 📄 Licencia

Uso académico y educativo. Antes de distribuir o desplegar el sistema, revisar las licencias de las dependencias y establecer las condiciones de uso de los datos biométricos.
