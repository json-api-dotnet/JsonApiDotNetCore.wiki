### GET TodoItems

Request:

```
curl -X GET 
  -H "Content-Type: application/vnd.api+json" 
  "http://localhost:5000/api/v1/todo-items/"
```

200 Response:

```
{
  "links": {
    "self": "http://localhost:5000/api/v1/todo-items/"
  },
  "data": [
    {
      "type": "todo-items",
      "id": "2",
      "attributes": {
        "name": "Something To Do"
      },
      "relationships": {
        "owner": {
          "links": {
            "self": "http://localhost:5000/api/v1/todo-items/2/relationships/owner",
            "related": "http://localhost:5000/api/v1/todo-items/2/owner"
          }
        }
      },
      "links": {
        "self": "http://localhost:5000/api/v1/todo-items/2"
      }
    }
  ]
}
```

### Get People/{id}
Request:

```
curl -X GET 
  -H "Content-Type: application/vnd.api+json" 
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
      "name": "Captain Obvious"
    },
    "relationships": {
      "todo-items": {
        "links": {
          "self": "http://localhost:5000/api/v1/people/1/relationships/todo-items",
          "related": "http://localhost:5000/api/v1/people/1/todo-items"
        }
      }
    },
    "links": {
      "self": "http://localhost:5000/api/v1/people/1"
    }
  }
}
```

### GET People/{id}/todo-items

Request:

```
curl -X GET 
  -H "Content-Type: application/vnd.api+json" 
  "http://localhost:5000/api/v1/people/1/todo-items"
```

200 Response:

```
{
  "links": {
    "self": "http://localhost:5000/api/v1/people/1/todo-items"
  },
  "data": [
    {
      "type": "todoItems",
      "id": "2",
      "attributes": {
        "name": "Something To Do"
      },
      "relationships": {
        "owner": {
          "links": {
            "self": "http://localhost:5000/api/v1/todo-items/2/relationships/owner",
            "related": "http://localhost:5000/api/v1/todo-items/2/owner"
          }
        }
      },
      "links": {
        "self": "http://localhost:5000/api/v1/todo-items/2"
      }
    }
  ]
}
```
