Django CRUD Backend

This repository contains the backend API for a CRUD (Create, Read, Update, Delete) application built with Django REST Framework. It serves as the API for a React frontend, enabling management of resources such as products, users, or items.

✨ Features

RESTful API endpoints for CRUD operations

JWT-based authentication and authorization

Data validation and error handling

CORS enabled for frontend integration

Easily extensible models and serializers

🛠️ Tech Stack
Category	Technology
Backend	Django 4.x
API	Django REST Framework (DRF)
Database	PostgreSQL / SQLite
Authentication	JWT (djangorestframework-simplejwt)
Development	Python 3.x
⚙️ Setup Instructions

1️⃣ Clone the repository

git clone https://github.com/yourusername/django_crud_backend.git
cd django_crud_backend


2️⃣ Create a virtual environment and activate it

python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows


3️⃣ Install dependencies

pip install -r requirements.txt


4️⃣ Configure .env or settings.py

Set your database credentials

Set SECRET_KEY and other environment variables

5️⃣ Run migrations

python manage.py migrate


6️⃣ Run the development server

python manage.py runserver


Backend runs on:
➡️ http://127.0.0.1:8000/

🔌 API Endpoints
Method	Endpoint	Description
GET	/items/	List all items
POST	/items/	Create a new item
GET	/items/<id>/	Retrieve a specific item
PUT	/items/<id>/	Update a specific item
DELETE	/items/<id>/	Delete a specific item



🧑‍💻 Developer

Tayo Popoola — Backend Developer (Django / REST API)
📧 GitHub -[ Backend](https://github.com/tmp-cloud7/django-crud-backend)
