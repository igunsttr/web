HOW TO : 
1.install microsoft VCC terbaru, di https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170
2. tentukan direktori proyek, misal di d:/web

-----Ketikkan di Cmd------
cd d:
cd web
python -m  install django
python -m  install pillow
python -m install django-tinymce
python -m pip install django-jazzmin

django-admin startproject namaproyek
python manage.py makemigrations namaproyek
python manage.py migrate namaproyek
python manage.py createsuperuser
python manage.py runserver

website django databable: https://pypi.org/project/django-ajax-datatable/
Website plugin django:  https://djangopackages.org/
url plugin export import https://django-import-export.readthedocs.io/
Django plugin styling https://grappelliproject.com/
Template admin: https://django-jazzmin.readthedocs.io/
Datatable for django : https://pypi.org/project/django-ajax-datatable/
