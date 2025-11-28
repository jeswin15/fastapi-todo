📘 FastAPI Todo API

This project marks the beginning of my journey learning FastAPI.
The aim was simple:

✔ Understand FastAPI fundamentals

✔ Build a functional backend API

✔ Connect the API with a PostgreSQL database

✔ Deploy it live on Render

✔ Test all routes successfully using Postman

I successfully achieved all of these! 🚀

🌐 Live API URL

The API is deployed on Render:

👉 https://fastapi-todo-1ff7.onrender.com

Swagger documentation:

👉 https://fastapi-todo-1ff7.onrender.com/docs

You may test the complete working of this API using Swagger UI or Postman.

| Component   | Technology |
| ----------- | ---------- |
| Framework   | FastAPI    |
| Language    | Python     |
| Database    | PostgreSQL |
| ORM         | SQLAlchemy |
| Deployment  | Render     |
| API Testing | Postman    |


Below are the available routes in this API.
You can test all of them live:

| Method     | Endpoint              | Description        |
| ---------- | --------------------- | ------------------ |
| **GET**    | `/todos`              | Get All Todos      |
| **POST**   | `/todos`              | Create a Todo      |
| **GET**    | `/todo_one/{todo_id}` | Get One Todo by ID |
| **PUT**    | `/todos/{todo_id}`    | Update a Todo      |
| **DELETE** | `/todos/{todo_id}`    | Delete a Todo      |


You may test the working of each API directly using the live URL or through Postman.

📦 Features

Add new Todo

Retrieve all Todos

Retrieve a specific Todo

Update Todo details

Delete Todo

PostgreSQL database integration

Auto-generated documentation with Swagger


