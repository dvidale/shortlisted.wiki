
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

# Shortlists

### Search Connections

- Purpose: This fetch requests a list of all the user's peers according to the search parameters
- Method: `POST`
- URL: `/connections/:id`

- Request Body:

```python
{
        'industry_area': STRING,
        'job_title': STRING,
        'genre': STRING,
        'location': STRING,
        'start_date': STRING,
        'end_date': STRING
}
```

- Successful Response: HTTP Status 200

```python
    [
    user: {
        'id': INT,
        'first_name': STRING,
        'last_name': STRING,
        'profile_img_url':STRING
    }
    ]
```

- Error Response: HTTP Status 400

```python
    {
        'errors': [ARRAY OF STRINGS]
    }
```


### Create a Shortlist

- Purpose: This request saves the results of the search as a new shortlist
- Method: `POST`
- URL:  `/shortlists/new`

- Request Body:

```python
{
        'title': STRING,
        'description': STRING,
        'job_title':STRING,
        'industry_area': STRING,
        'genre': STRING,
        'location': STRING,
        'start_date': STRING,
        'end_date': STRING,
        'created_by': INT,
        'referrals': [...]
}
```

- Successful Response: HTTP Status 201

```python
    
{
	'id': INT,
	'title': STRING,
	'description': STRING,
	'industry_area': STRING,
	'job_title':STRING,
	'genre': STRING,
	'location': STRING,
	'start_date': STRING,
	'end_date': STRING,
	'referral_name':[...],
	'referral_idxs':[...]
}
    
```

- Error Response: HTTP Status 400

```python
    {
        'errors': [ARRAY OF STRINGS]
    }
```

### Manage Shortlist Collections

- Purpose: This request fetches the user's shortlist collection.
- Method: `GET`
- URL:  `/shortlists/my-shortlists`

- Successful Response: HTTP Status 200

```python
[
	{
		'id': INT,
		'title': STRING,
		'description': STRING,
		'industry_area': STRING,
		'job_title':STRING,
		'genre': STRING,
		'location': STRING,
		'start_date': STRING,
		'end_date': STRING,
		'referral_name':[...],
		'referral_idxs':[...]
	}
]
```

### Update A Shortlist

- Purpose: This request updates a specific shortlist.
- Method: `PUT`
- URL:  `/shortlists/:id`

- Request Body: 
```python   
{
	'id': INT,
	'title': STRING,
	'description': STRING
}
```

- Successful Response: HTTP Status 200

```python
{
	'id': INT,
	'title': STRING,
	'description': STRING,
	'industry_area': STRING,
	'job_title':STRING,
	'genre': STRING,
	'location': STRING,
	'start_date': STRING,
	'end_date': STRING,
	'referral_name':[...],
	'referral_idxs':[...]
}  
```

Error Response: HTTP Status 400

```python
    {
        'errors': [ARRAY OF STRINGS]
    }
```

### Delete a Shortlist

- Purpose: This request deletes a specific shortlist.
- Method: `DELETE`
- URL:  `/shortlists/:id`

- Successful Response: HTTP Status 200
``` python
[
	 [
		 {
		 'id': INT,
		 'shortlist_id': INT,
		 'referred_id': INT,
		 'date_referred': DATE
		 }
	 ],
	 {
	 'message': 'Shortlist deleted successfully'
	 }
]
```

- Error Response: HTTP Status 500

```python
    {
        'error': 'There was an error deleting the shortlist'}
    }
```


### Delete a Referral from a Shortlist

- Purpose: This request deletes a referral from a specific shortlist.
- Method: `GET`
- URL:  `/shortlists/:id/comments`

- Successful Response: HTTP Status 200
``` python
{
 "message": "Shortlist member deleted successfully"
}
```

- Error Response: HTTP Status 500

```python
    {
        'error': 'There was an error deleting the referral'}
    }
```

# Comments

### Get all comment threads by user id

- Purpose: This request fetches all comment threads associated with the current user.
- Method: `GET`
- URL:  `/comments/:id`

- Successful Response: HTTP Status 200

``` python
[
	[
		 {
		 'id': INT,
		 'shortlist_id': INT,
		 'commenter_id': INT,
		 'referral_id': INT,
		 'commenter_name': STRING,
		 'text': STRING,
		 'createdAt': STRING,
		 'updatedAt': STRING
		 }
	 ]
]
```

### Create comment

- Purpose: This request creates a new comment.
- Method: `POST`
- URL:  `/comments/new`

- Request Body:

``` python
{
	 'shortlist_id': INT,
	 'commenter_id': INT,
	 'referral_id': INT,
	 'text': STRING
 }
```

- Successful Response: HTTP Status 200

``` python
{
	 'id': INT,
	 'shortlist_id': INT,
	 'commenter_id': INT,
	 'referral_id': INT,
	 'commenter_name': STRING,
	 'text': STRING,
	 'createdAt': STRING,
	 'updatedAt': STRING
 }
```

Error Response: HTTP Status 400

```python
    {
        'errors': [ARRAY OF STRINGS]
    }
```


### Edit a comment

- Purpose: This request updates a specific comment.
- Method: `PUT`
- URL:  `/comments/:id

- Request Body:

``` python
{
	 'commenter_id': INT,
	 'text': STRING
 }
```

 - Successful Response: HTTP Status 200
 
``` python
{
	 'id': INT,
	 'shortlist_id': INT,
	 'commenter_id': INT,
	 'referral_id': INT,
	 'commenter_name': STRING,
	 'text': STRING,
	 'createdAt': STRING,
	 'updatedAt': STRING
 }
``` 

Error Response: HTTP Status 400

```python
    {
        'errors': [ARRAY OF STRINGS]
    }
```


### Delete a comment

- Purpose: This request deletes a specific comment.
- Method: `DELETE`
- URL:  `/comments/:id`

- Successful Response: HTTP Status 200

``` python
{
 'target_thread': INT
}
```

- Error Response: HTTP Status 500

```python
    {
        'error': 'There was an error deleting the comment'}
    }
```