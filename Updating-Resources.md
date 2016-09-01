### PATCH People/{id}

```
curl 
  -X PATCH 
  -H "Content-Type: application/vnd.api+json"
  -d '{
    "data": {
      "type": "people",
      "id": "1",
      "attributes": {
        "name": "John Doe"
      }
    }
  }' 
  "http://localhost:5000/api/v1/people/1"
```

200 Response:
```
{
  "links": {
    "self": "http://localhost:5000/api/v1/people/1"
  },
  "data": {
    "type": "people",
    "id": "1",
    "attributes": {
      "name": "John Doe"
    },
    "relationships": {
      "todoItems": {
        "self": "http://localhost:5000/api/v1/people/1/relationships/todoItems",
        "related": "http://localhost:5000/api/v1/people/1/todoItems"
      }
    },
    "links": {
      "self": "http://localhost:5000/api/v1/people/1"
    }
  }
}
```