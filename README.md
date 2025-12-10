📌 Project Overview
This project is a full-stack PDF File Manager that allows users to:
 Upload PDF documents
 View all uploaded documents
 Download any document
 Delete documents
The project is built using:
 Frontend: React.js
 Backend: Spring Boot (Java)
 Database: MySQL
 File Storage: Local uploads/ directory
The goal of this assignment is to demonstrate the ability to build a simple yet complete fullstack system with file handling, database integration, and API-driven communication.
🚀 How to Run the Project Locally
🖥 1. Backend Setup (Spring Boot)
Step 1 — Configure application.properties
Make sure these values exist:
spring.datasource.url=jdbc:mysql://localhost:3306/documents_db?createDataba
seIfNotExist=true
spring.datasource.username=root
spring.datasource.password=root
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
server.port=1212
file.upload-dir=C:/Users/Lenovo/Documents/uploads
Step 2 — Create Upload Directory
Create folder:
C:/Users/Lenovo/Documents/uploads
Step 3 — Run Backend
Using Maven:
mvn spring-boot:run
Backend runs at:
👉 http://localhost:1212
🌐 2. Frontend Setup (React)
Step 1 — Install dependencies
npm install
Step 2 — Start frontend
npm start
Frontend runs at:
👉 http://localhost:3000
🔗 API Documentation (with example
CURL & Postman)
Below are all backend endpoints with sample requests.
📤 1. Upload PDF File
Endpoint
POST /documents/upload
Postman Setup
 Method: POST
 URL: http://localhost:1212/documents/upload
 Body → form-data →
Key: file → Type: File
Example cURL
curl -X POST http://localhost:1212/documents/upload \
 -F "file=@C:/path/to/sample.pdf"
📄 2. Get All Documents
Endpoint
GET /documents
Example CURL
curl http://localhost:1212/documents
Example Response
[
 {
 "id": 1,
 "filename": "sample.pdf",
 "filesize": 20480,
 "createdAt": "2025-02-03T10:45:23"
 }
]
⬇️ 3. Download Document
Endpoint
GET /documents/{id}
Example CURL
curl -O http://localhost:1212/documents/1
Postman
 Method: GET
 Automatically downloads file

🗑 4. Delete Document
Endpoint
DELETE /documents/{id}
Example CURL
curl -X DELETE http://localhost:1212/documents/3
Postman
 Method: DELETE
📁 Database Structure
Table: documents
Column Type
id BIGINT (PK)
filename VARCHAR
filepath VARCHAR
filesize BIGINT
created_at DATETIME
🎯 Conclusion
This project demonstrates a full-stack implementation including:
✔ File upload with validation
✔ Local file storage
✔ REST APIs for CRUD operations
✔ React frontend with table UI
✔ MySQL metadata handling
