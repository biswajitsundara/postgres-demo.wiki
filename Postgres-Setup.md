## Setup Postgres
* Go to the official downloads page - https://www.postgresql.org/download/windows/
* Install the package as per the operating system
* At the last step it will ask to install applications on stack builder screen, just cancel
* Once done, search for `pgAdmin4`


## Setup pgVector
* Go to https://github.com/pgvector/pgvector
* For windows search for this tool - `x64 Native Tools Command Prompt for VS 2019`
* Right click -> Run it as Administrator
* Follow the instructions mentioned in `Windows` section
* Install the extension 
```sql
CREATE EXTENSION IF NOT EXISTS vector;
```
* Verify the extension exists
```sql
SELECT * FROM pg_extension WHERE extname = 'vector';
```

