# Post Microservice

A lightweight microservice that fetches post data from the JSONPlaceholder API.

## Features

- **External API Integration**: Fetches posts from JSONPlaceholder
- **RESTful API**: Simple GET endpoint for retrieving posts
- **Error Handling**: Proper error responses for failed requests

## Dependencies

- **express**: Web framework for Node.js
- **axios**: HTTP client for making external API requests
- **nodemon**: Development tool for hot reloading

## Configuration

- **Port**: 3005
- **External API**: https://jsonplaceholder.typicode.com

## API Endpoints

### GET /posts/:id

Fetches a post by ID from JSONPlaceholder.

**Parameters:**
- `id` (path parameter): Post ID (1-100)

**Example Request:**
```bash
curl http://localhost:3005/posts/1
```

**Success Response (200):**
```json
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
  "body": "quia et suscipit\nsuscipit recusandae consequuntur..."
}
```

**Error Responses:**
- `404 Not Found`: Post not found
- `500 Internal Server Error`: Server error or external API failure

## Running the Service

### With Docker

```bash
docker build -t post-microservice .
docker run -p 3005:3005 post-microservice
```

### Locally

```bash
npm install
npm run dev
```

## Development

Use nodemon for development with hot reloading:

```bash
npm run dev
```

The service will automatically restart when you make changes to the code.

## Testing

Test the endpoint with curl:

```bash
# Fetch a specific post
curl http://localhost:3005/posts/1

# Test with different IDs
curl http://localhost:3005/posts/42
```

## Author

Efrain Guerrero
