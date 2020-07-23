
# **Airbnb_clone**

## **API Documentation**

### Requirements

python version 2.7 or more

python --version

### Running Server
* git clone https://github.com/smullalkar/Airbnb_clone.git
* cd /Airbnb_clone/server

* go to /Airbnb_clone/server/instance

## write to config.py
* SECRET_KEY = 'some_key'
* SQLALCHEMY_DATABASE_URI = 'mysql://root:Password@localhost/DB_name' 

### Execute following commands in the terminal
* virtualenv venv
* source venv/bin/activate
* pip3 install requiremnts.txt
* export FLASK_APP=run.py
* export FLASK_ENV=development
* flask db init
* flask db migrate
* flask db upgrade
* flask run


