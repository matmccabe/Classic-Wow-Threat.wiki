## Technologies
This webpage discusses the technology used in this ClassicThreat application. 

* [Python3.7.5](https://www.python.org/) - The entire backend is written in Python 3.7.5, using FastAPI as the API framework.
* [FastAPI](https://github.com/tiangolo/fastapi) - FastAPI is a modern, fast(high-performance), web framework for building APIs with PYthon 3.6+ based on 
  standard Python type hints. 
* [Redis](https://redis.io/) - Redis is an open-source data structure used to cache data for review and performance analysis. 
* [VueJS/Quasar ](https://vuejs.org/)- Web development framework. 
* [node.js](https://nodejs.org/en/) - JavaScript runtime built on Chrome V8's JavaScript engine for front end support. 
* [AWS ECS](https://aws.amazon.com/ecs/) - The entire application is hosted in ECS, with service for front end, backend, and Redis server to provide 
  autoscaling and scalability as needed in order to support large calculations. 

## Developer Requirements and Information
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

### Building and Running the Frontend
First NodeJK and NPM will be required. 
```
$ cd tps-calc-ui
$ npm i
$ npm run serve
```
The front end will now be running on ```localhost:8000```. To point the front end at a different URL, just set the ```VUE_APP_API_URL``` environment variable.

Environment variables are used for API URLs and API keys, make either a global ```.env``` file or ```.env``` files for each environment at ```/backend/.env``` and ```tps-calc-ui/.env```, using ```.env.example``` as a reference for the variables needed to run the application. 

### Building Prod
Building prod will require:

```$ docker-compose up --build```