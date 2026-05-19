# Laboratorio Flask MVC y Arquitectura en Capas

Aplicación web de gestión de productos construida con Python y Flask, aplicando el patrón MVC y arquitectura en capas de forma incremental a lo largo de tres actividades.

## Requisitos

- Python 3.10 o superior
- Git
- Navegador web moderno

## Estructura del proyecto

```
lab_flask_mvc/
├── actividad1/   # App monolítica (todo en un archivo)
├── actividad2/   # Refactorización a patrón MVC
└── actividad3/   # Arquitectura en capas completa
```

---

## Actividad 1 — Primera aplicación Flask

Aplicación monolítica con tres rutas básicas. Toda la lógica, los datos y el HTML conviven en un único archivo `app.py`.

### Instalación

```bash
cd actividad1
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate

pip install -r requirements.txt
```

### Ejecución

```bash
python app.py
```

Abrir en el navegador: [http://127.0.0.1:5000](http://127.0.0.1:5000)

### Rutas disponibles

| Ruta | Método | Descripción |
|------|--------|-------------|
| `/` | GET | Página de bienvenida |
| `/productos` | GET | Lista todos los productos |
| `/productos/agregar` | GET / POST | Formulario para agregar un producto |

### Limitaciones identificadas

- Sin separación de responsabilidades: lógica, datos y presentación en el mismo archivo.
- HTML embebido como strings de Python.
- Datos almacenados en una variable global en memoria.
- Difícil de mantener y escalar.

---

## Actividad 2 — Patrón MVC con Blueprints

Refactorización de la app monolítica aplicando MVC: modelo como clase Python, vistas con plantillas Jinja2 y controlador como Blueprint de Flask.

### Estructura

```
actividad2/
├── app.py
├── requirements.txt
└── tienda/
    ├── __init__.py          # Application factory
    ├── models/
    │   └── producto.py      # Modelo: datos y lógica de dominio
    ├── controllers/
    │   └── producto_controller.py  # Controlador: rutas (Blueprint)
    └── templates/
        ├── base.html        # Layout compartido
        └── productos/
            ├── lista.html   # Vista: catálogo
            └── formulario.html  # Vista: formulario de alta
```

### Instalación

```bash
cd actividad2
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate

pip install -r requirements.txt
```

### Ejecución

```bash
python app.py
```

Abrir en el navegador: [http://127.0.0.1:5000](http://127.0.0.1:5000)

### Rutas disponibles

| Ruta | Método | Descripción |
|------|--------|-------------|
| `/` | GET | Página de bienvenida |
| `/productos/` | GET | Catálogo con tabla HTML (plantilla Jinja2) |
| `/productos/agregar` | GET / POST | Formulario de alta de producto |

### Mejoras respecto a Actividad 1

- El modelo `Producto` encapsula los datos y las operaciones del dominio.
- Las vistas usan plantillas Jinja2 con herencia (`base.html`).
- El controlador es un Blueprint reutilizable y registrable en la app.
- `create_app()` como application factory facilita pruebas y configuración.

---

## Actividad 3 — Arquitectura en capas (Repositorio + Servicios)

Arquitectura profesional con separación completa de responsabilidades: modelo de dominio puro, repositorio para acceso a datos, servicio para lógica de negocio y controlador delgado.

### Estructura

```
actividad3/
├── app.py
├── config.py
├── requirements.txt
└── tienda/
    ├── __init__.py              # Application factory con Config
    ├── exceptions.py            # Excepciones del dominio
    ├── models/
    │   └── producto.py          # Entidad pura (dataclass)
    ├── repositories/
    │   └── producto_repository.py  # Acceso a datos (en memoria)
    ├── services/
    │   └── producto_service.py  # Lógica de negocio y validaciones
    ├── controllers/
    │   └── producto_controller.py  # Rutas delgadas (Blueprint)
    └── templates/
        ├── base.html
        └── productos/
            ├── lista.html
            └── formulario.html  # Incluye mensajes flash
```

### Instalación

```bash
cd actividad3
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate

pip install -r requirements.txt
```

### Ejecución

```bash
python app.py
```

Abrir en el navegador: [http://127.0.0.1:5000](http://127.0.0.1:5000)

### Rutas disponibles

| Ruta | Método | Descripción |
|------|--------|-------------|
| `/` | GET | Página de bienvenida |
| `/productos/` | GET | Catálogo de productos |
| `/productos/agregar` | GET / POST | Formulario con validación y mensajes de error |

### Validaciones implementadas

| Caso | Comportamiento |
|------|---------------|
| Producto válido | Redirige al catálogo con mensaje de éxito |
| Nombre vacío o menor a 2 caracteres | Muestra error en el formulario |
| Precio negativo o cero | Muestra error en el formulario |
| Precio no numérico | Muestra error en el formulario |

### Mejoras respecto a Actividad 2

- El modelo `Producto` es un `@dataclass` puro, sin lógica de almacenamiento.
- El repositorio encapsula el acceso a datos: cambiar a SQLite no afecta al servicio ni al controlador.
- El servicio centraliza todas las validaciones y reglas de negocio.
- El controlador solo orquesta: recibe, llama al servicio, devuelve la vista.
- Las excepciones de dominio (`ErrorValidacion`, `ProductoNoEncontrado`) desacoplan las capas.
- `SECRET_KEY` configurada para soporte de sesiones y mensajes flash.

---

## Tecnologías

- [Python 3.10+](https://www.python.org/)
- [Flask 3.x](https://flask.palletsprojects.com/)
