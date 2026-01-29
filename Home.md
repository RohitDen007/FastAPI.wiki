Welcome to the FastAPI documentation made by me...

## # everytime U open your folder remember to go into your env mode, which you can go by -:

## # venv\Scripts\activate.bat

## # ALso to start the webserver so that then you can send the HTTP REQUEST FROM POSTMAN u need to do this:-

## # uvicorn main:app --reload 

The simplest FastAPI file could look like this:

from fastapi import FastAPI

app = FastAPI()

[Below lines are the Path Operations-:]
@app.get("/")  [these are the decorators, where .get is a http method, there are other types of http request methods too]
async def root():  [ this is just a simple function which has a return value]
    return {"message": "Hello World"}
<img width="1263" height="642" alt="image" src="https://github.com/user-attachments/assets/6c875f7c-9779-4997-a3b6-bc68e65f7573" />

[I am using Postman to handle HTTP requests so that I dont have to use my web browser each time]
HTTP GET VS POST REQUESTS-:
<img width="1302" height="715" alt="image" src="https://github.com/user-attachments/assets/52e4dd81-b58c-49fd-ae8a-63e08cfbab6e" />


[SENDING THE DATA, EXTRACTING THE DATA AND THEN SENDING IT BACK TO THE USER-:]

@app.post("/createposts")
def create_posts(payLoad: dict = Body(...)):
    print(payLoad)
    return {"new_post": f"title {payLoad['title']} content: {payLoad['content']}"}

[As all JSON files are treated as Dictionaries in python]

[WHY WE NEED SCHEMA?]
<img width="1252" height="462" alt="image" src="https://github.com/user-attachments/assets/24752c7e-bcba-405b-977b-dcb9905ebfbc" />

[SO WE NEED TO IMPORT THIS LIBRARY FOR CREATING A SCHEMA THAT WE WANT]
from pydantic import BaseModel


[With this you can generate an output in the terminal + web server + in the form of dictionary]
@app.post("/createposts")
def create_posts(post: Post):
    print(post)
    print(post.dict())
    return {"data": post}

[CRUD APP - CREATE READ UPDATE DELETE]
<img width="1256" height="676" alt="image" src="https://github.com/user-attachments/assets/9aa63c61-73c5-437a-96ae-bf6c53da4493" />

PATH PARAMETERS
#Now to retrieve a specific post by id

@app.get("/posts/{id}")
def get_post(id: int):
    post = find_post(id)
    return {"post_detail": post}

from typing import Optional
from random import randrange

aLSO GLOBALLY DEFINE THIS 
def find_post(id):
    for p in my_posts:
        if p['id'] == id:
            return p


ALWAYS REMEMBER THE ORDER IS SUPER IMP IT MATTERS AS IT LOOKS FROM A TOP-DOWN APPROACH





