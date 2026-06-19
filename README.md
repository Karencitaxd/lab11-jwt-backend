# Lab 11 - JWT Backend

Backend Django con autenticación JWT para el Laboratorio 11 de Desarrollo de Aplicaciones Web.

## Tecnologías
- Python 3.9
- Django 4.2
- Django REST Framework
- SimpleJWT

## Instalación
```bash
python3 -m venv env
source env/bin/activate
pip install -r requirements.txt
python3 manage.py migrate
python3 manage.py runserver
```

## Endpoints
- POST /api/token/ - Obtener token JWT
- GET /api/saludo/ - Endpoint protegido
- GET/POST /api/productos/ - CRUD Productos
