##
This webpage discusses the technology used in this ClassicThreat application. 

* [Python3.7.5](https://www.python.org/) - The entire backend is writen in Python 3.7.5, using FastAPI as the API framework.
* [FastAPI](https://github.com/tiangolo/fastapi) - A powerful, completely async alternative to some of the more traditional Python frameworks
* [Redis](https://redis.io/) - Used to cache report results (possibly for future analysis) to improve performance primarily
* [VueJS/Quasar ](https://vuejs.org/)- A powerful and easy-to-use modern web dev framework
  node.js - To support the frontend
* [AWS ECS](https://aws.amazon.com/ecs/) - The entire application is hosted in ECS, with a service for the front end, backend, and redis server to provide 
  autoscaling and scalability as needed since this does some pretty hefty calculations