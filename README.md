# Flask API Template

Template básico para crear APIs REST con Flask usando una estructura modular y escalable.

## ¿Qué es?

Un proyecto base de Flask organizado con las mejores prácticas para desarrollar APIs REST. Te permite empezar rápidamente cualquier proyecto sin configurar todo desde cero.

## Estructura del Proyecto

```
template-flask-api/
├── src/                    # Código fuente principal
│   ├── models/             # Modelos de datos (tablas, esquemas)
│   ├── routes/             # Endpoints de la API (rutas HTTP)
│   ├── services/           # Lógica de negocio
│   ├── __init__.py         # Configuración de la app Flask
│   └── extensions.py       # Inicialización de librerías (DB, CORS, etc.)
├── .env                    # Variables de entorno (claves secretas, URLs BD)
├── .gitignore              # Archivo que Git no realizará seguimiento
├── config.py               # Configuraciones por entorno (dev, test, prod)
├── requirements.txt        # Dependencias de Python
└── run.py                  # Archivo para ejecutar la aplicación
```

## ¿Cómo funciona?

- **models/**: Aquí defines tus tablas y estructuras de datos
- **routes/**: Aquí creas los endpoints (GET, POST, PUT, DELETE)
- **services/**: Aquí pones la lógica compleja (validaciones, procesamiento)
- **extensions.py**: Configura una sola vez todas las librerías que uses
- **config.py**: Diferentes configuraciones según el entorno

## Instalación Rápida

```bash
git clone <tu-repo>
cd template-flask-api
pip install -r requirements.txt
python run.py
```

Listo. Tu API estará en `http://localhost:5000`