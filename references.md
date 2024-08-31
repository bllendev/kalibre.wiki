## To See Reference Kalibre Django Documents
- $ docker compose up --build -d
- $ docker compose exec web python manage.py migrate
- $ docker compose exec web python manage.py createsuperuser
- navigate to [Kalibre Local Admin](http://127.0.0.1:8000/admin/) and login using your superuser credentials you just entered (or already have previously created/saved)
- navigate to [Kalibre Local Admin Documentation](http://127.0.0.1:8000/admin/doc/)

### docs
- relies on [The Django admin documentation generator](https://docs.djangoproject.com/en/5.1/ref/contrib/admin/admindocs/#module-django.contrib.admindocs)