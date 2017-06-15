# API Documentation

### Get all comments
- /comments
> get all comments

<br />

### Get a comment
- /comments/:commentId

|  keys |  values |
|---|---|
| _id  | 888-asdk-lasd-kjsda-asdjk  |
|  title |  my new comment |
|  done |  false |
|  createdAt | Thu Jun 15 2017 12:48:08 GMT+0545 (+0545) |

<br />

### Post a comment
- /comments
> request structure
```
{
    title: 'some title'
}
```
> "method": "POST"

> "Content-Type": "application/json"

<br />

### Update a comment
- /comments/:commentId
```
{
    title: 'some updated title'
}
```
> "method": "UPDATE"

<br />

### Delete a comment
- /comments/:commentId
> "method: "DELETE"