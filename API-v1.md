* [List challenges](#list-challenges)
* [Get current challenge](#get-current-challenge)
* [Get a single challenge](#get-a-single-challenge)
* [Create a submission](#create-a-submission)
* [~~Edit a submission~~](#edit-a-submission) *TBD*
* [~~Delete a submission~~](#delete-a-submission) *TBD*
* [List of challenge winners](#list-of-challenge-winners)

<a name="list-challenges"></a>
## List challenges

List all challenges.

```
GET /v1/challenges
```

### Parameters

| Name | Type | Description |
| -------- | ------- | --------------- |
| status | string | Indicates the status of the challenges to return. Can be either: `open`, `closed`, or `all`. Default to `open`.

### Response

```
[
	{
		"id": 1,
		"url": "https://example.com/challenges/1",
		"status": "open",
		...
	},
	...
]
```

<a name="get-current-challenge"></a>
## Get current challenge

This returns the latest open challenge.

```
GET /v1/challenges/current
```

### Response
```
{
	"id": 1,
	"url": "https://example.com/challenges/1",
	"status": "open",
	...
}
```

<a name="get-a-single-challenge"></a>
## Get a single challenge

```
GET /v1/challenges/:challenge_id
```

### Response

```
{
	"id": 1,
	"url": "https://example.com/challenges/1",
	"status": "open",
	...
}
```

<a name="create-a-submission"></a>
## Create a submission

```
POST /v1/challenges/:challenge_id/submissions
```

### Input

| Name | Type | Description |
| -------- | ------ | ---------------- |
| files    | object | **Required**. Files for submission. |

The keys in files object are the string filename, and the value is another object with a key of content, and a value of the file contents. For example:

```
{
	"files": {
		"drum.go": {
			"content": "",
		}
	}
}
```

### Response

```
{
	"id": 3,
	"url": "https://example.com/challenges/1/submissions/3/",
	"files": {
		"drum.go": {
			"content": "",
		}
	},
	"user": {
		...
	},
	"created": "2010-04-14T02:15:15Z",
	"modified": "2010-04-14T02:15:15Z"
}
```

<a name="edit-a-submission"></a>
## Edit a submission

```
PATCH /v1/challenges/:challenge_id/submissions/:submission_id
```

<a name="delete-a-submission"></a>
## Delete a submission

```
DELETE /v1/challenges/:challenge_id/submissions/:submission_id
```

### Response

```
Status: 204 No Content
```

<a name="list-of-challenge-winners"></a>
## List of challenge winners

```
GET /v1/challenges/:challenge_id/winners
```

## Response

```
[
	{
		"submission_id": 2,
		"reviewer_comments": [
			{
				"name": "Reviewer Name",
				"comment": "",
				...
			},
			...
		]
	},
	...
]
```