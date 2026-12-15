# Module 2 Graded Assignment

11 single-choice questions, all Beginner level (Beginner 11, Intermediate 0, Advanced 0).

Source: photos of the assessment review screen. The answer marked "Correct Answer" on screen is the one shown below.

---

## Q1
Python is dynamically typed. A type hint is an annotation such as `name: str` that states the intended type of a variable. Consider this code:

```python
from dataclasses import dataclass

@dataclass
class Employee:
    name: str
    emp_id: int
    age: int
    salary: int

emp1 = Employee("Rambo", 25, 44, 70000)
emp2 = Employee(24, "Tambo", 74, 80000)   # values in the wrong order
print(emp2)
```

This runs and prints `emp2` without any error. Which statement correctly explains this and the role of Pydantic's `BaseModel`?

- A. Dataclasses silently convert 24 to "24" and "Tambo" to an integer, so nothing is actually wrong.
- B. Python does not enforce type hints at runtime, so they only act as documentation. A Pydantic `BaseModel` is designed to validate incoming values against the annotations.
- C. Dataclasses enforce type hints only for fields that have default values, and Pydantic removes that restriction.
- D. (not visible in the photo)

**Answer: B**. Type hints are not checked at runtime. Pydantic adds the validation.

## Q2
In FastAPI, `Depends()` lets an endpoint declare that it needs the result of another function (a "dependency"). FastAPI then calls that function and passes in the result. Consider this code:

```python
def get_current_user(token: str):
    # validates the token against a database / auth service
    return {"username": "rambo"}

@app.get("/profile")
def read_profile(user: dict = Depends(get_current_user)):
    return user
```

The body of `read_profile` never calls `get_current_user()` itself. What is the main benefit of this design when writing tests?

- A. `Depends()` is only documentation, so `read_profile` must still call `get_current_user()` itself for the code to work.
- B. `get_current_user` runs once at application startup, and its result is reused for every request.
- C. FastAPI turns every endpoint that uses `Depends()` into an asynchronous function so it never blocks.
- D. Because the endpoint only declares what it needs, a test can replace `get_current_user` with a fake one (for example via `app.dependency_overrides`) without changing any endpoint code.

**Answer: D**. The endpoint declares the need, so a test can swap the dependency.

## Q3
In FastAPI, an `APIRouter` is a "mini application" that groups related endpoints. Its prefix goes in front of every path on it, and `app.include_router()` plugs it into the main app. A team has live clients that read the `name` field of `/users/{user_id}`, and now wants to rename it `full_name` and also return an `email`. They write:

```python
v1 = APIRouter(prefix="/v1")
v2 = APIRouter(prefix="/v2")

@v1.get("/users/{user_id}")
def get_user_v1(user_id: int):
    return {"id": user_id, "name": "Alice"}

@v2.get("/users/{user_id}")
def get_user_v2(user_id: int):
    return {"id": user_id, "full_name": "Alice Smith",
            "email": "alice@example.com"}

app.include_router(v1)
app.include_router(v2)
```

Which statement best explains what this design achieves?

- A. Renaming `name` in place would be safe, because FastAPI automatically translates the old field name for existing clients.
- B. The same path now exists at two independent URLs (`/v1/users/123` and `/v2/users/123`), so existing clients keep getting the old shape while new clients adopt the new one. Changing the live endpoint in place would have broken every client relying on the old shape.
- C. The two routers must be defined in the same file, otherwise FastAPI cannot tell the two versions apart.
- D. FastAPI automatically chooses the version for each request based on the client's `Accept` header.

**Answer: B**. URL-prefix versioning keeps old clients working.

## Q4
An LLM-backed endpoint `POST /v1/analyze` takes about 8 seconds to finish. The model generates its answer one token at a time and produces the first word after roughly 300 ms. At present, the server waits for the full answer and returns it as a single JSON response, so the user sees only a spinner for 8 seconds.

The developer changes the endpoint to stream, so the server forwards each token to the client as soon as it is produced. What improves?

- A. The time until the user first sees output drops sharply, while the total time to generate the full answer stays about the same.
- B. The total generation time drops, because the model produces tokens faster once the connection stays open.
- C. Both drop, because sending the response in chunks makes the model's generation shorter.
- D. Neither changes. Streaming only affects how the tokens are billed.

**Answer: A**. Streaming improves time to first token (perceived latency), not total generation time.

## Q5
An app asks an LLM to return a report as JSON and defines a Pydantic class `FitReport` with these fields:

- `verdict`: one of "strong_match", "possible_match", "weak_match"
- `match_score`: an integer from 0 to 100
- `headline`: a string
- `skills`: a list of 3 to 6 items

`FitReport` also has a custom `@field_validator` that rejects any headline starting with "Based on the provided information".

The app sends the schema derived from this class to the provider in strict schema mode, where the schema is enforced while the model generates tokens. By contrast, JSON mode only guarantees that the output parses as valid JSON, with no guarantee about which keys it contains.

A teammate says: "We use strict schema mode, so calling `FitReport.model_validate(raw)` on the response is redundant." Which response is best?

- A. Correct. Strict schema mode guarantees both the shape and the correctness of the content, so validation adds nothing.
- B. Incorrect, because strict schema mode only guarantees the output is parseable JSON and says nothing about your keys.
- C. Incorrect. Strict schema mode guarantees only the shape of the output. It does not run your custom validation rules, it cannot guarantee the content is correct, and not every provider supports strict mode, so validating in your own code is still worthwhile.
- D. Correct, because the provider's SDK already runs your `@field_validator` rules on the response.

**Answer: C**. Strict mode enforces shape only. Custom validators and provider portability still need `model_validate`.

## Q6
In a Celery-based architecture using Redis, what is the primary role of Redis when configured as the broker?

- A. Execute the Python task
- B. Store the FastAPI application code
- C. Hold task messages and make them available to Celery workers
- D. Convert the task result into an HTTP response

**Answer: C**. The broker is the message queue. Workers execute the tasks.

## Q7
Consider a payment application. A user initiates a payment, and the payment gateway takes some time to complete the transaction. Which approach is more suitable if the application wants to avoid repeatedly checking the payment status?

- A. The application should continuously refresh the payment status.
- B. The payment gateway should send a notification to the application's callback URL when payment is completed.
- C. The application should keep the original HTTP request open until payment is completed.
- D. The application should restart the payment request periodically.

**Answer: B**. This is a webhook: the gateway pushes the result instead of the app polling.

## Q8
A client submits a long-running task to a server. The client repeatedly sends HTTP requests to check whether the task has finished. What is this mechanism called?

- A. Callback
- B. Webhook
- C. Polling
- D. Task queuing

**Answer: C**. Polling is the client repeatedly asking. Q7 is the opposite, where the server pushes.

## Q9
What happens when you save a new version of a prompt in Langfuse Prompt Management?

- A. The previous version is permanently overwritten and deleted.
- B. Every save creates a new version, and the `latest` label automatically moves to the newest save.
- C. The `production` label automatically updates to every new version by default.
- D. You must delete the old version before creating a new one.

**Answer: B**. Versions are immutable. `latest` moves automatically, while `production` must be set by hand.

## Q10
Which Python library provides a single uniform function, `completion()`, to call multiple AI model providers (like OpenAI, Anthropic etc)?

- A. Langfuse
- B. Tiktoken
- C. LiteLLM
- D. Presidio

**Answer: C**. LiteLLM is the unified provider interface. Langfuse is observability, Tiktoken is tokenising, Presidio is PII handling.

## Q11
What is the function of the `@observe()` decorator when working with Langfuse?

- A. It calculates the exact monetary cost of a token based on OpenAI pricing tables.
- B. It wraps a function so that every call is automatically recorded as a trace in Langfuse without manual start/end code.
- C. It validates API keys against Colab Secrets.
- D. It enforces a budget cap to stop code execution if costs exceed limits.

**Answer: B**. `@observe()` gives automatic tracing.
