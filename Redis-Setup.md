## 1. Setup Redis Cloud Account
- Go to https://redis.io/cloud/
- Signup
- Opt for free version gives around 30MB

## 2. Redis cloud endpoint
- Under `Access`
- Click `View Connection Details`
- Copy the CLI command
```text
redis-cli -u redis://default:35873@fsd-fsd-sdfsd.db.redis.io:6427
```

## 3. Setup Redis CLI
- If you don't have `wsl` in your local, install the same
- Powershell -> Run as administrator
- `sudo apt update && sudo apt install -y redis-tools`

## 4. Verify the redis connection
- In the same powershell run the command
```text
redis-cli -u redis://default:35873@fsd-fsd-sdfsd.db.redis.io:6427
```
- type `ping`
- If you get the response `pong`
- then its working.

## 5. Install Redis Insight
- On the same redis cloud -> databases
- Near access card, check the data card
- Check the option explore data, it will prompt to install `Redis insight` for first time
- When we run the code, we can see data in the redis insight.

## Note
There are various ways to setup Redis in local/docker, check the one that you are comfortable with