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

### Building Prod
Building prod will require:

```$ docker-compose up --build```