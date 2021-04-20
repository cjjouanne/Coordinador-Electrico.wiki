## General Structure

```
├── coordinador/
│   │
│   ├── __init__.py
│   ├── forms.py
│   ├── models.py
│   ├── routes.py
│   └── templates/
│        │
│        ├── landing.html
│        ├── login.html
│        ├── mail.html
│        ├── register.html
│        └── subscribe.html
├── passenger_wsgi.py
├── requirements.txt
├── run.py
└── wsgi.py
```
### `run.py`, `wsgi.py` & `passenger_wsgi.py`
This files are used to execute the app in different environments. `run.py` is for development, and `wsgi.py` is for production. `passenger_wsgi.py` is only used on **CPanel** python production environment.


### `__init__.py`
In this file you init things such as database, mailing, cache, and some other config variables related directly to the app itself.

### `models.py`
In this file you add the models. Currently contains `User` and `Subscription` models.

### `forms.py`
Use `WTForms` in this file to create forms that are easy to validate. You can set parameters and validators according to your needs.

### `routes.py`
This file contains routes and other functions used to generate the views, get the required data, etc. This file also access to the `templates/` folder to load `.html` code for the views.

