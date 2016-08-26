The following are requests that can be made against the included sample application.

### GET TodoItems

Request:

```
curl -X GET 
  -H "Content-Type: application/vnd.api+json" 
  "http://localhost:5000/api/v1/todoItems/"
```

200 Response:

```
{
  "links": {
    "self": "http://localhost:5000/api/v1/todoItems/"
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
          "self": "http://localhost:5000/api/v1/todoItems/2/relationships/owner",
          "related": "http://localhost:5000/api/v1/todoItems/2/owner"
        }
      },
      "links": {
        "self": "http://localhost:5000/api/v1/todoItems/2"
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

### GET People/{id}/TodoItems

Request:

```
curl -X GET 
  -H "Content-Type: application/vnd.api+json" 
  "http://localhost:5000/api/v1/people/1/todoItems"
```

200 Response:

```
{
  "links": {
    "self": "http://localhost:5000/api/v1/people/1/todoItems"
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
          "self": "http://localhost:5000/api/v1/todoItems/2/relationships/owner",
          "related": "http://localhost:5000/api/v1/todoItems/2/owner"
        }
      },
      "links": {
        "self": "http://localhost:5000/api/v1/todoItems/2"
      }
    }
  ]
}
```

### POST People

Request:

```
curl 
  -X POST 
  -H "Content-Type: application/vnd.api+json" 
  -d '{
  "data": 
    {
      "type": "people",
      "attributes": {
        "name": "Commander Obvious"
      }
    }
  }' 
  "http://localhost:5000/api/v1/people"
```

201 Response:

```
{
  "links": {
    "self": "http://localhost:5000/api/v1/people"
  },
  "data": {
    "type": "people",
    "id": "4",
    "attributes": {
      "name": "Commander Obvious"
    },
    "relationships": {
      "todoItems": {
        "self": "http://localhost:5000/api/v1/people/4/relationships/todoItems",
        "related": "http://localhost:5000/api/v1/people/4/todoItems"
      }
    },
    "links": {
      "self": "http://localhost:5000/api/v1/people/4"
    }
  }
}
```


### POST TodoItems
(with relationships)

Request:

```
curl 
  -X POST 
  -H "Content-Type: application/vnd.api+json" 
  -d '{
  "data": 
    {
      "type": "todoItem",
      "attributes": {
        "name": "My First Todo Item"
      },
      "relationships": {
          "owner": {
               "data": { "type": "person", "id": "2" }
            }
        }
    }
  }' 
  "http://localhost:5000/api/v1/todoItems"
```

201 Response:

```
{
  "links": {
    "self": "http://localhost:5000/api/v1/todoItems"
  },
  "data": {
    "type": "todoItems",
    "id": "6",
    "attributes": {
      "name": "My First Todo Item"
    },
    "relationships": {
      "owner": {
        "self": "http://localhost:5000/api/v1/todoItems/6/relationships/owner",
        "related": "http://localhost:5000/api/v1/todoItems/6/owner"
      }
    },
    "links": {
      "self": "http://localhost:5000/api/v1/todoItems/6"
    }
  }
}
```

### DELETE TodoItems/{id}

Request:

```
curl 
  -X DELETE 
  -H "Content-Type: application/vnd.api+json"
  "http://localhost:5000/api/v1/todoItems/2"
```

200 Response