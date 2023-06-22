# Server - Documentation

You will find the Server - code in the _server_ branch

## Technical Info

The Server is implemented in Django.
MySql is used as database.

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