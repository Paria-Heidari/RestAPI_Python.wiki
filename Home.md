Welcome to the RestAPI_Python wiki!

Requirments:

* [Installing dependencies](#Installing-dependencies)
* [Create a Virtual Environment](#create-a-virtual-environment)
* [Create routes](#Create-routes)
* [Debugging react-native code](#Debugging-react-native-code)
* [Steps](#Steps)
* [Creating Mobile ToDo App](#Creating-Mobile-ToDo-App)


# Installing dependencies
* Python
* Flask
* Flask-Restful
* Jsonify
* datetime

# Create a Virtual Environment
After creating the virtual environment, installing the packages after activation.

* In the project directory
> `virtualenv venv`
> `source venv/bin/activate`
> `pip install flask flask-jsonpify flask-sqlalchemy flask-restful`

# Create routes

* http://localhost:5001/measure/all Shows all the meters in an "in-memory array".

<img width="250" alt="all" src="https://github.com/Paria-he/RestAPI_Python/blob/master/img/allm.png">

* http://localhost:5001/measure/meters/2aea445 Shows details of meters whose meter_id is "2aea444".

<img width="250" alt="all" src="https://github.com/Paria-he/RestAPI_Python/blob/master/img/meter_id.png">

* http://localhost:5001/measure/meters/customer/nsd98f Shows details of meters whose meter_id is "nsd99f".

<img width="250" alt="all" src="https://github.com/Paria-he/RestAPI_Python/blob/master/img/customer_id.png">

* http://localhost:5001/measure/query?From=2018-08-09&to=2018-08-16 There is a query that shows usages of a week for all meters. The format of the date should be "%Y-%m-%d".
<img width="800" alt="all" src="https://github.com/Paria-he/RestAPI_Python/blob/master/img/allmeter.png">

* http://localhost:5001/measure/query/eachM?eterID=2aea445&From=2018-08-09&to=2018-08-16 Shows usage of a week for all meters. The format of the date should be "%Y-%m-%d".
<img width="800" alt="all" src="https://github.com/Paria-he/RestAPI_Python/blob/master/img/each_meter.png">


