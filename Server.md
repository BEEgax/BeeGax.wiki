# Server - Documentation

You will find the Server - code in the _server_ branch

## Technical Info

The Server is implemented in Django.
MySql is used as database.

### Django

For working with the server, you need 

Django is a Content-Management-System
it provides a webserver for serving a website and an ORM for manipulating data in a database.

In Django you can create apps.
We have one app for the API and an app for the frontend.

### Data model

**Hive**
- name CharField
- location CharField
- hardware_api_key CharField

**Measurement**
- value FloatField
- value_type IntegerField
- date PositivBigIntegerField
- hive ForeignKey(Hive) ON DELETE CASCADE

### Communication

The hardware send data to the server and the server to the frontend by a REST-Framework

In the api app there is a file named **views.py**
in this file there are the functions that handle request at the REST URLs.

API URLs are the following:

- api/hive/ - get all hives, post hive
- api/hive/hive_id - get, patch, delete specific hive
- api/measurement - all measurements
- api/measurement/hive_id - all measurements of a hive
- api/measurement/hive_id/starttime/endtime - measurements in a specific timeframe of a hive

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