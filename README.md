# Clinic Appointment API

This project is a simple Clinic Appointment API built using FastAPI and Docker.

## Laboratory Context

This project was developed in an offline Windows 11 laboratory environment.

Python was not installed directly on the computer. The application was executed using Docker and a
prebuilt Docker image named clinic-fastapi-base:1.0.

## Features

- Create clinic appointments

- View all appointments

- View one appointment

- Update appointment details
- Cancel appointments

## Technologies Used

- Python

- FastAPI

- Docker

- Git

## How to Run

docker compose up -- build

Open http://localhost:8000/docs.

## Authentication

This API utilizes **Bearer Token Authentication** to secure specific endpoints. For development and testing purposes, the authentication system is currently simplified.

---

### 1. Test Credentials

You can authenticate and test the API using the following pre-configured administrative account:

| Field | Value |
| :--- | :--- |
| **Username** | `admin` |
| **Password** | `clinic123` |

---

### 2. Authentication Flow

To access secured data, follow this multi-step flow within the API or your API client:

#### Step A: Generate an Access Token
Send a `POST` request to the `/login` endpoint with the test credentials in the request body.

* **Endpoint:** `POST http://localhost:8000/login`
* **Sample Request Body:**
  ```json
  {
    "username": "admin",
    "password": "clinic123"
  }
