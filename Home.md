Welcome to the FastAPI documentation made by me...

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



