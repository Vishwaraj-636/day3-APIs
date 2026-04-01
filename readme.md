# Learning GET and POST APIs

This project covers the basics of creating RESTful APIs using Node.js and Express, testing them with Postman, and using `nodemon` for a smoother development workflow.

## Prerequisites

Ensure you have [Node.js](https://nodejs.org/) installed on your system.

## Getting Started

1. **Initialize the project:**
   ```bash
   npm init -y
   ```

2. **Install Express:**
   ```bash
   npm install express
   ```

3. **Running the server with Nodemon:**
   Instead of restarting the server manually after every change, use `nodemon`. You can run it without installing globally using `npx`:
   ```bash
   npx nodemon index.js
   ```

## Understanding HTTP Methods

### 1. GET Request
Used to **retrieve** data from the server.
```javascript
app.get('/api/data', (req, res) => {
    res.send("Data fetched successfully");
});
```

### 2. POST Request
Used to **send** data to the server (e.g., submitting a form or creating a user).
```javascript
app.use(express.json()); // Middleware to parse JSON bodies

app.post('/api/data', (req, res) => {
    const incomingData = req.body;
    res.json({
        message: "Data received!",
        data: incomingData
    });
});
```

## Testing with Postman

Postman is a tool used to test your API endpoints without building a frontend.

1. **Open Postman** and create a new Request.
2. **For GET:**
   - Set the method to `GET`.
   - Enter URL: `http://localhost:3000/api/data`.
   - Click **Send**.
3. **For POST:**
   - Set the method to `POST`.
   - Enter URL: `http://localhost:3000/api/data`.
   - Go to the **Body** tab, select **raw**, and choose **JSON**.
   - Enter your data:
     ```json
     {
       "name": "John Doe",
       "role": "Developer"
     }
     