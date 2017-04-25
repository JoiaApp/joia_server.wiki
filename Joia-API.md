# API

For these examples, use `curl`, instead of setting `_srv_session` w/ every request, you can write to a cookie file w/ `-c [file]` and read from it on subsequent requests w/ `-b [file]` if it is an authenticated endpoint.  Note, there is no concept of "authorization" ... yet. In other words, a user could in theory, modify another user’s attributes if they knew how to craft the call to the API.

## Users:
### Login (Unauthenticated):
Request:

```curl -v -X POST -H "Content-Type: application/json" -d '{"email":"alexandrine.boyer@example.net", "password":"secret"}' localhost:3000/users/login.json```

Response:

```Set-Cookie: _srv_session=BAh7BzoMdXNlcl9pZGkhSSIPc2Vzc2lvbl9pZAY6BkVUSSIlMjEwZjA5MzVjYTQxZDMwYzA0NjE4YTBjMGQyNDllZDMGOwZU--3b40767d81b3b49b8829c5d32cabd5499efc0616; path=/; HttpOnly
{"birthday":null,"created_at":"2016-12-22T04:47:57Z","email":"alexandrine.boyer@example.net","id":28,"image":"[Base 64 PNG]"}```

⚠️ Note that the Base64 encoded PNG avatar image may or may not have line breaks in it.  As such, take care when decoding to either strip invalid Base64 chars or set decode option to ignore invalid chars.

###Create (Unauthenticated):

Request:

```curl -c cookies.txt -X POST -H "Content-Type: application/json" -d '{"user":{"email":"jonny.bench@yahoo.com", "name":"Johny Bench", "password":"secret"}}' localhost:3000/users.json```

###Get:

Request:

```curl -b cookies.txt -H "Content-Type: application/json" localhost:3000/users/28.json```

###Update:

Request:

```curl -b cookies.txt -X PUT -H "Content-Type: application/json" -d '{"email":"alexandrine.boyer@gmail.com"}' localhost:3000/users```

OR

```curl -b cookies.txt -X PUT -H "Content-Type: application/json" -d '{"user":{"email":"alexandrine.boyer@gmail.com"}}' localhost:3000/users```

Response:

Same as others, but updated attributes will be reflected in the returned response.

###User Group Membership:

Request:

```curl -b cookies.txt --H "Content-Type: application/json" localhost:3000/users/28/groups.json```

Response:

```[{"business_id":null,"created_at":"2016-12-22T04:47:57Z","guid":"c4364efd","id":20,"name":"Effertz Family \uf46a (demo)","owner_id":null,"password":"965","personal":null,"updated_at":"2016-12-22T04:47:57Z"}]```

##Groups:

###Create (Unauthorized):

Request:

```curl -b cookies.txt -X POST -H "Content-Type: application/json" -d '{"group":{"name":"New Group !!"}}' localhost:3000/groups.json```

Response:

```{"business_id":null,"created_at":"2016-12-22T04:55:00Z","guid":"15cde0f0","id":21,"name":"New Group !!","owner_id":null,"password":"583","personal":null,"updated_at":"2016-12-22T04:55:00Z"}```

###Update:

Request:

```curl -b cookies.txt -X PUT -H "Content-Type: application/json” -d '{"group":{"name":"Renaming Group"}}' localhost:3000/groups/15cde0f0.json```

Response:

```{"business_id":null,"created_at":"2016-12-22T04:55:00Z","guid":"15cde0f0","id":21,"name":"Renaming Group","owner_id":null,"password":"583","personal":null,"updated_at":"2016-12-22T05:06:25Z"}```

###Join:

Request:

```curl -X POST -b cookies.txt -H "Content-Type: application/json" -d '{"user_id":3}' localhost:3000/groups/c4364efd/join.json```

Response:

```{"business_id":null,"created_at":"2016-12-22T04:47:57Z","guid":"c4364efd","id":20,"name":"Effertz Family \uf46a (demo)","owner_id":null,"password":"965","personal":null,"updated_at":"2016-12-22T04:47:57Z"}```

###Invite:

Request:

```curl -X POST -b cookies.txt -H "Content-Type: application/json" -d '{"email":"josh@joiaapp.com"}' localhost:3000/groups/c4364efd/invite.json```

Response:
204 No Content

###Get (Unauthorized):

Request:

```curl -H "Content-Type: application/json" localhost:3000/groups/c4364efd.json?password=965```

Response:

```{"business_id":null,"created_at":"2016-12-22T04:47:57Z","guid":"c4364efd","id":20,"name":"Effertz Family \uf46a (demo)","owner_id":null,"password":"965","personal":null,"updated_at":"2016-12-22T04:47:57Z"}```

###Group Members:

Request:

```curl -b cookies.txt -H "Content-Type: application/json" localhost:3000/groups/c4364efd/members.json```

Response:

```[{user object}, etc.]```

###Prompts:

Get All (Unauthorized):

Request:

```curl -H "Content-Type: application/json" localhost:3000/prompts.json```

Response:

```[{"business":null,"created_at":"2016-12-11T07:36:55Z","id":1,"personal":null,"phrase":"I laughed today when...","updated_at":"2016-12-11T07:36:55Z"}, etc.]```

##Responses:

###Publish:

Request:

```curl -X POST -b cookies.txt -H "Content-Type: application/json" -d '{"response":{"text":"Response text", "prompt":"I felt happy when..."}}' localhost:3000/groups/c4364efd/responses.json```

Response:

```{"created_at":"2016-12-23T08:21:11Z","group_id":20,"id":252,"prompt":"I felt happy when...","prompt_id":null,"text":"Response text","updated_at":"2016-12-23T08:21:11Z","user_id":34}```

##Mentions:

###Publish:

Request:

```curl -X POST  -b cookies.txt -H "Content-Type: application/json" -d '{"mention":{"response_id":252, "user_id":4}}' localhost:3000/groups/c4364efd/mentions.json```
⚠️ Note: The user_id in the request is the user that the mention is being made of, NOT the user that is writing.

Response:

```{"created_at":"2016-12-23T08:26:01Z","id":10,"response_id":252,"updated_at":"2016-12-23T08:26:01Z","user_id":4}```