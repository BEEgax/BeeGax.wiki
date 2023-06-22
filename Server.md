# Server - Documentation

You will find the Server - code in the _server_ branch

## Technical Info

The Server is implemented in Django.
MySql is used as database.

## Setup

### Application

1. Clone the repository and select the _server_ branch.
2. Create venv and activate it:
```
python -m venv venv
source venv/bin/activate
```
3. Install dependencies:
```
pip install -r requirements.txt
```
4. Run server:
```
cd beescasite
python manage.py runserver 0.0.0.0:8000
```

After that the server will run on port **8000**


