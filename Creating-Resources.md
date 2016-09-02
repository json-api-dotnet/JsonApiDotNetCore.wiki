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
        "links": {
          "self": "http://localhost:5000/api/v1/people/4/relationships/todoItems",
          "related": "http://localhost:5000/api/v1/people/4/todoItems"
        }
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
        "links": {
          "self": "http://localhost:5000/api/v1/todoItems/6/relationships/owner",
          "related": "http://localhost:5000/api/v1/todoItems/6/owner"
        }
      }
    },
    "links": {
      "self": "http://localhost:5000/api/v1/todoItems/6"
    }
  }
}
```
