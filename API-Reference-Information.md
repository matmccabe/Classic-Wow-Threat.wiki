# Classic Threat API

The ClassicThreat API works with [Warcraft Logs](https://www.warcraftlogs.com/) to pull logs from recent boss encounters. 

The ClassicThreat API functions from the front end in order to complete three primary functions: 

1. Retrieve log data from Warcraft Logs, which includes API authentication. 

2. Utilizing Warcraft Logs event data to calculate threat instead of damage and casts. Warcraft Logs provides information in the form of damage and casts. The API utilizes a collection of ability threat values and modifiers in order to convert the data into threat calculation. 

3. Cache the data in [redis](https://redis.io/) to provide additional calculations for graphs and rankings.


## Technology
ClassicThreat is developed using [FastAPI](https://github.com/tiangolo/fastapi) which has provided an asynchronous alternative to traditional Python Frameworks. 

The FastAPI web framework is used for building web APIs with Python 3.6+ based on standard Python type hints. 

**FastAPI** provides the following: 

* [OpenAPI](https://github.com/OAI/OpenAPI-Specification) for API creation, including declaration of path operations, parameters, body requests, security, etc.
*Automatic data model documentation with [JSONSchema](https://json-schema.org/), OpenAPI itself is based on JSON Schema. 
*Designed around these standards, after a meticulous study. Instead of an afterthought layer on top.
*This also allows using automatic **client code generation** in many languages. 

ClassicThreat has been designed with the **typehints** syntax which allows declaring the type of a variable. By declaring types for your variables, editors and tools can give you better support. 

Additional information regarding Python type hints can be found at the [FastAPI Python Types Into](https://fastapi.tiangolo.com/python-types/)

## Authentication 

You will need to have a [Warcraft Logs](https://www.warcraftlogs.com/) public key for the environment variable. 

## Developer requirements and information
* Python3.7.5
* NodeJS 13.5
* Docker/Docker-compose. 

### Building and running the backend 
A WCL public key is required for the environment variable. 

First, make a Python 3.7.5 virtual environment. 
```
$ (venv) cd backend
$ (venv) pip install -r requirements.txt
$ (venv) uvicorn main:app --reload
```
The backend API will now be running on ``` localhost:8000```

The local redis instance is not necessary to run the application. However, using a local cache is required for several of the application functions to operate as intended. 
Without the local cache, rankings will not process and the application will refetch events every time a calculation request is submitted. The local cache will also identify regressions since the calculations will process regardless of the existence of a chache or not, and the connections errors are swallowed.

### Building and running the frontend
First NodeJK and NPM will be required. 
```
$ cd tps-calc-ui
$ npm i
$ npm run serve
```
The front end will now be running on ```localhost:8000```. To point the front end at a different URL, just set the ```VUE_APP_API_URL``` environment variable.

Environment variables are used for API URLs and API keys, make either a global ```.env``` file or ```.env``` files for each environment at ```/backend/.env``` and ```tps-calc-ui/.env```, using ```.env.example``` as a reference for the variables needed to run the application. 



## API operations (in progress) 

* The API will return all information in JSON (JavaScript Object Notation) for the system. The system will provide output for character and boss information, threat calculation, and ranking. 

* Each API request will consist of a primary request and an asynchronous request allowed by FastAPI in order to fulfill API calls in a quicker manner.  



**Character and encounter information**

* GET requests will require `report_id`, `player_name`, and `boss_id`. 

* The JSON return output will contain `report_id`, `player_name`, `bosses=[boss_id]`. 

**Threat**

* GET require will require `threat_values`.

* The JSON return output will contain `Threat calculation succeeded`.

**Ranking**

* Primary request GET will require `/rankings`.

* The JSON return output will contain `Successful response`.







 