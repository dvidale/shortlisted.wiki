## Auth Routes

### Current User

- Purpose: This fetch ensures the current user is authorized to access the data from the current area of the application.
- Method: `GET`
- URL: `/auth`

- Successful Response: HTTP Status 200

```python
    {
        'id': INT,
        'first_name': STRING,
        'last_name': STRING,
        'username': STRING,
        'email': STRING,
        'city': STRING,
        'state': STRING
    }
```

- Error Response: HTTP Status 401

```python
    {
        'errors': {'message': 'Unauthorized'}
    }
```

### Login

- Purpose: This request attempts to login a user with the provided credentials
- Method: `POST`
- URL: `/login`

- Request Body:

```python
{
    'email': STRING,
    'password':STRING
}
```

- Successful Response: HTTP Status 200

```python
    {
        'id': INT,
        'first_name': STRING,
        'last_name': STRING,
        'username': STRING,
        'email': STRING,
        'city': STRING,
        'state': STRING
    }
```

- Error Response: HTTP Status 401

```python
    {
        'errors': [ARRAY OF STRINGS]
    }
```

### Logout

- Purpose: This fetch replaces the current user session information with null, terminating their access to the application.
- Method: `GET`
- URL: `/logout`

- Successful Response: HTTP Status 200

```python
    {
        'message': 'User logged out'
    }
```

### Sign Up

- Purpose: This request attempts to create a new user with the provided user input
- Method: `POST`
- URL: `/signup`

- Request Body:

```python
{
        'first_name': STRING,
        'last_name': STRING,
        'username': STRING,
        'email': STRING,
        'password': STRING,
        'address': STRING,
        'city': STRING,
        'state': STRING,
        'zip': INT,
        'phone_number':INT
}
```

- Successful Response: HTTP Status 200

```python
    {
        'id': INT,
        'first_name': STRING,
        'last_name': STRING,
        'username': STRING,
        'email': STRING,
        'city': STRING,
        'state': STRING
    }
```

- Error Response: HTTP Status 401

```python
    {
        'errors': [ARRAY OF STRINGS]
    }
```
