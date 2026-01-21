# FastApi Learning

- we need a server to run FastApi [Unicorn]

- we will create a virtual environment `python -m venv name `

-activate it using `name\Scripts\Activate`

- use `pip list ` to check all the packages installed

-`pip install fastapi uvicorn `

- run the server using `uvicorn main:app --reload`

- we write the routes in decorators using @app.method(post,get,put,delete)

### pydantic

- It is a data validation library

### models

- we define the structure of our data in models

## Swagger

- we get inbuilt swagger in our fastapi just write `url/docs`

## Dynamic routes

-use {name} in decorators for dynamic routes
