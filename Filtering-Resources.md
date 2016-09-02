Example Request:

```
curl 
  -X GET 
  -H "Content-Type: application/vnd.api+json"
  "http://localhost:5000/api/v1/people?filter[name]=Captain Obvious"
```

Example Response:

```
{
  "links": {
    "self": "http://localhost:5000/api/v1/people"
  },
  "data": [
    {
      "type": "people",
      "id": "1",
      "attributes": {
        "name": "Captain Obvious"
      },
      "relationships": {
        "todoItems": {
          "links": {
            "self": "http://localhost:5000/api/v1/people/1/relationships/todoItems",
            "related": "http://localhost:5000/api/v1/people/1/todoItems"
          }
        }
      },
      "links": {
        "self": "http://localhost:5000/api/v1/people/1"
      }
    }
  ]
}
```