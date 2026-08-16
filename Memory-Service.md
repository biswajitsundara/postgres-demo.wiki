## 1. What is memory service


## 2. Architecture
![alt](https://github.com/biswajitsundara/postgres-demo/blob/master/assets/agent_memory_service_flow.svg)

## 3. How to Test
* First run the auth_service.py `uvicorn src.production.auth_service:app --reload --port 8001`
* Go to the login service and enter
```python
username: alice@acme.com
password: password123
```
* Copy the token from the response
* Then run the memory_service.py `uvicorn src.production.memory_service:app --reload --port 8002`
* First click on authorize
* Provide the bearer token
* Then make the POST memory call `/v1/memories`
```python
{
  "memory_text": "The user prefers dark mode and wants code snippets written in Python rather than JavaScript.",
  "category": "user_preferences"
}
```
* Then make the POST search call `/v1/memories/search`
```python
{
  "query": "What are the preferred UI themes and coding languages?",
  "limit": 3
}
```
* We can see the response
```python
[
  {
    "memory_text": "The user prefers dark mode and wants code snippets written in Python rather than JavaScript.",
    "category": "user_preferences",
    "similarity": 0.499
  },
  {
    "memory_text": "I have purchased a mac book pro",
    "category": "general",
    "similarity": 0.1619
  }
]
```
