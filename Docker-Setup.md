Docker desktop runs containers locally for **vector databases, MCP/tool servers, and agent sandboxes**.

### 1. Installation

1. Download **Docker Desktop** for your operating system and CPU architecture (Apple Silicon or Intel).
2. On **Windows**, enable **WSL 2** when prompted during installation.
3. Launch Docker Desktop and wait for it to finish starting.
4. Verify the installation:

```bash
docker run hello-world
```

### 2. Tips

* Allocate around **4 GB of free RAM** for Docker.
* Keep **Docker Desktop running** while working with local containers.

**Download:** https://www.docker.com/products/docker-desktop/


### 3. Start Docker
**Windows / macOS**
* Open Docker Desktop from your applications menu and wait until Docker finishes starting.
* You can verify it from the terminal
```bash
docker info
```
If Docker is running, this command will display information about the Docker engine.


### 4. Check if Docker is Running
Run the below commands
```bash
docker info
or
docker version
```
You can also check the Docker Desktop UI — it should show Running.
For a quick test:
```bash
docker run hello-world
```
If the command completes successfully, Docker is working.

### 5. Stop Docker
- Quit Docker Desktop from the system tray/menu bar.
- or Docker Desktop → Quit Docker Desktop
- Stopping Docker Desktop stops the Docker engine and all running containers.


### 6. Useful Docker Commands
```bash
# Check Docker status
docker info

# List running containers
docker ps

# List all containers
docker ps -a

# Stop a specific container
docker stop <container_name_or_id>
```
