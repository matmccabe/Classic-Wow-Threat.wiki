# Classic Threat API

The Classic Threat API works with [Warcraft Logs](https://www.warcraftlogs.com/) to pull logs from recent boss encounters. 

## Technology
Classic Threat is developed using [FastAPI](https://github.com/tiangolo/fastapi) which has provided for an asynchronous alternative to traditional Python Frameworks. 

The FastAPI web framework is used for building web APIs with Python 3.6+ based on standard Python type hints. 

**Fast API** gives the following: 

* [OpenAPI](https://github.com/OAI/OpenAPI-Specification) for API creation, including declaration of path operations, parameters, body requests, security, etc.
*Automatic data model documentation with [JSONSchema](https://json-schema.org/), OpenAPI itself is based on JSON Schema. 
*Designed around these standards, after a meticulous study. Instead of an afterthought layer on top.
*This also allows using automatic **client code generation** in many languages. 

ClassicThreat has been designed with the **typehints** syntax which allows declaring the type of a cariable. By declaring types for you variables, editors and tools can give you better support. 

Additional information regarding Python type hints can be found at the [FastAPI Python Types Into](https://fastapi.tiangolo.com/python-types/)

## API Operations

* The Classic Threat API will request valuable information from Warcraft Logs in order to parse in-depth information. The API with return all information 
  in JSON (JavaScript Object Notation) for the system. The system will provide output for character and boss information, threat calculation, and 
  ranking. 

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







 