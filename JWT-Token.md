## 1. Generate JWT_SECRET
* Run the code in terminal  `python -c "import secrets; print(secrets.token_hex(32))"`
* Copy the hex code from terminal something like `546456456bbdf53453453`
* In the .env file add this code `JWT_SECRET=546456456bbdf5345345`
* This is the super key that would ensure our API accepts only from authenticated sources


## 2. The Architecture
```text
       ┌─────────────────────────────────────────┐
       │   Client / Frontend                     │
       └──────────────────┬──────────────────────┘
                          │
                          │ 1. Sends User Credentials (e.g., username/password)
                          ▼
┌────────────────────────────────────────────────────────┐
│   Auth / Token Issuing Server                          │
│                                                        │
│   • Has JWT_SECRET stored internally in environment    │
│   • Generates Payload: {"user_id": 123, "role": "admin"}│
│   • Signs Payload + JWT_SECRET ──► Creates Signature    │
└──────────────────┬─────────────────────────────────────┘
                   │
                   │ 2. Returns Token to Client:
                   │    [ Header ] . [ Payload ] . [ Signature ]
                   ▼
       ┌─────────────────────────────────────────┐
       │   Client / Frontend                     │
       └──────────────────┬──────────────────────┘
                          │
                          │ 3. Client includes Token in Header for future requests:
                          │    Authorization: Bearer <Token>
                          ▼
┌────────────────────────────────────────────────────────┐
│   Application Service (service.py)                     │
│                                                        │
│   • Has the SAME JWT_SECRET stored in environment      │
│   • Calls: jwt.decode(token, JWT_SECRET, ...)          │
│   • Uses JWT_SECRET locally to re-calculate signature  │
│   • If signatures match ──► Request is genuine!        │
└────────────────────────────────────────────────────────┘
```


## 3. Generate Password Hash
* Store this password in the table
```python
"""
Run the script to generate the hash for password string
Insert this hash into the database users table

UPDATE users 
SET hashed_password = '$2b$12$ijrvdZ3TjgXPPGPYI./QouibUoIIkR/2N6FhuAAqQO9ofb39.wLKu' 
WHERE email = 'alice@acme.com';
"""

import bcrypt

# Replace 'password123' with the exact password you want to log in with
plain_password = "password123"

# Generate hash
salt = bcrypt.gensalt()
hashed = bcrypt.hashpw(plain_password.encode('utf-8'), salt).decode('utf-8')

print("\n--- COPY THIS HASH ---")
print(hashed)
print("----------------------\n")
```
## 4. Create Postgres users table

```sql
-- Create the users table
CREATE TABLE users (
    email VARCHAR(255) PRIMARY KEY,
    user_id VARCHAR(64) UNIQUE NOT NULL,
    tenant_id VARCHAR(64) NOT NULL,
    hashed_password VARCHAR(255) NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Insert demo users with pre-hashed passwords
-- Passwords below are: 'SecurePassword123!' and 'JarvisPassword456!'
INSERT INTO users (email, user_id, tenant_id, hashed_password) VALUES
('alice@acme.com', 'usr_alice_123', 'tenant_acme_corp', '$2b$12$ijrvdZ3TjgXPPGPYI./QouibUoIIkR/2N6FhuAAqQO9ofb39.wLKu'),
('bob@stark.com', 'usr_bob_999', 'tenant_stark_ind', '$2b$12$K1rA86i7yOIXQ25mF.09y.LpC3bV58b8lTylB5Fm.K6z3v75i3c1G')
ON CONFLICT (email) DO NOTHING;
```

## 5. Test the auth service
* Run the command `uvicorn src.production.auth_service:app --reload --port 8001`
* Then go to `http://localhost:8001/docs`
* Enter the user name : `alice@acme.com`
* password: `password123`
* This will return `200-OK`

## 6. Test the auth service through code
```python
import jwt
import requests

AUTH_SERVICE_URL = "http://localhost:8001/v1/auth"

def test_auth_flow():
    print("--- 1. Testing Valid Login ---")
    response = requests.post(
        f"{AUTH_SERVICE_URL}/login",
        data={"username": "alice@acme.com", "password": "password123"}
    )
    assert response.status_code == 200, f"Login failed: {response.text}"
    tokens = response.json()
    access_token = tokens["access_token"]
    refresh_token = tokens["refresh_token"]
    print("SUCCESS: Received Access & Refresh Tokens")

    print("\n--- 2. Inspecting Access Token Claims ---")
    # Decode token payload without verifying signature just to inspect claims
    decoded_payload = jwt.decode(access_token, options={"verify_signature": False})
    print(f"Decoded User ID: {decoded_payload.get('user_id')}")
    print(f"Decoded Tenant ID: {decoded_payload.get('tenant_id')}")

    print("\n--- 3. Testing Token Refresh ---")
    refresh_response = requests.post(
        f"{AUTH_SERVICE_URL}/refresh",
        json={"refresh_token": refresh_token}
    )
    assert refresh_response.status_code == 200, f"Refresh failed: {refresh_response.text}"
    print("SUCCESS: New Access Token generated using Refresh Token")

    print("\n--- 4. Testing Invalid Password ---")
    bad_login = requests.post(
        f"{AUTH_SERVICE_URL}/login",
        data={"username": "alice@acme.com", "password": "WrongPassword!"}
    )
    assert bad_login.status_code == 401, "Should have failed with 401 Unauthorized"
    print("SUCCESS: Bad credentials correctly rejected (401 Unauthorized)")

    print("\n ALL TESTS PASSED SUCCESSFULLY!")

if __name__ == "__main__":
    test_auth_flow()
```
