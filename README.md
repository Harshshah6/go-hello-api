# Go Hello API

A simple RESTful API built with **Go** and **Gin Gonic**. This project demonstrates basic CRUD operations on a slice (in-memory storage) to mock database interactions for managing album data.

## Features

* CRUD operations (Create, Read, Update, Delete)
* In-memory storage for mock database
* Built using the [Gin Gonic framework](https://github.com/gin-gonic/gin)

---

## Installation & Development

### 1. Clone the repository

```bash
git clone https://github.com/harshshah6/go-hello-api
```

### 2. Navigate to the project directory and install dependencies

```bash
cd go-hello-api
go get .
```

### 3. Run the application

```bash
go run .
```

The server will start on **port 8080**.

---

## API Endpoints

The API provides the following routes:

### **1. Get all albums**

* **Endpoint:** `/albums`
* **Method:** `GET`
* **Description:** Retrieve a list of all albums.

```bash
curl http://localhost:8080/albums
```

### **2. Create a new album**

* **Endpoint:** `/albums`
* **Method:** `POST`
* **Description:** Create a new album by sending album data in the request body.

```bash
curl -X POST http://localhost:8080/albums -d '{"title": "Album Title", "artist": "Artist Name"}' -H "Content-Type: application/json"
```

### **3. Get a specific album**

* **Endpoint:** `/albums/:id`
* **Method:** `GET`
* **Description:** Retrieve a specific album by its ID.

```bash
curl http://localhost:8080/albums/1
```

### **4. Update an album**

* **Endpoint:** `/albums/:id`
* **Method:** `PUT`
* **Description:** Update the album with the given ID by providing new data in the request body.

```bash
curl -X PUT http://localhost:8080/albums/1 -d '{"title": "Updated Album Title", "artist": "Updated Artist Name"}' -H "Content-Type: application/json"
```

### **5. Delete an album**

* **Endpoint:** `/albums/:id`
* **Method:** `DELETE`
* **Description:** Delete the album with the given ID.

```bash
curl -X DELETE http://localhost:8080/albums/1
```

---

## Technologies Used

* **Go (Golang)** – Programming language
* **Gin Gonic** – Web framework
* **In-Memory Data Storage** – Simple mock database using Go slice

---

## License

This project is open-source and available under the MIT License.