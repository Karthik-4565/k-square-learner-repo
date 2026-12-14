# Day 1 – Making a Python Dockerfile Production-Ready

## 1. Objective

Understand how to improve a basic Python Dockerfile by applying production-ready Docker practices such as:

- Using lightweight base images.
- Implementing multi-stage builds.
- Isolating Python dependencies using virtual environments.
- Running containers as non-root users.
- Configuring Python runtime environment variables.
- Implementing Docker health checks.

## 2. Original Dockerfile

```dockerfile
FROM python:3.12

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Problems with the original Dockerfile

1. **Large base image:** Uses the full Python image instead of a lightweight image.
2. **Unnecessary files:** `COPY . .` copies the entire project, including files that may not be required.
3. **Dependency isolation:** Installs dependencies directly into the default Python environment.
4. **Root access:** Runs the application as root by default.
5. **No health monitoring:** Does not check whether the application is responding.
6. **Runtime configuration:** Does not explicitly configure Python logging and bytecode behavior.

## 3. Improved Production-Ready Dockerfile

```dockerfile
# Stage 1: Build dependencies
FROM python:3.12-slim AS builder

WORKDIR /app

ENV PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

RUN python -m venv /opt/venv

ENV PATH="/opt/venv/bin:$PATH"

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt


# Stage 2: Runtime image
FROM python:3.12-slim AS runtime

WORKDIR /app

ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

COPY --from=builder /opt/venv /opt/venv

RUN groupadd --gid 10001 appuser && \
    useradd --uid 10001 --gid 10001 \
    --create-home --shell /usr/sbin/nologin appuser

COPY --chown=appuser:appuser app ./app
COPY --chown=appuser:appuser scripts ./scripts

USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s \
    --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## 4. Understanding the Improvements

| Docker instruction | Purpose |
|---|---|
| `python:3.12-slim` | Uses a smaller Python base image. |
| `AS builder` | Names the dependency preparation stage. |
| `python -m venv` | Creates an isolated Python environment. |
| `PATH` | Makes virtual environment executables available. |
| `COPY --from=builder` | Copies dependencies from the builder stage. |
| `COPY --chown` | Assigns file ownership to the application user. |
| `USER appuser` | Runs the application without root privileges. |
| `EXPOSE 8000` | Documents the application's listening port. |
| `PYTHONDONTWRITEBYTECODE=1` | Prevents Python from generating `.pyc` files. |
| `PYTHONUNBUFFERED=1` | Makes logs appear immediately. |
| `HEALTHCHECK` | Periodically checks application health. |

## 5. Understanding Multi-Stage Builds

Multi-stage builds allow us to use multiple `FROM` instructions in a single Dockerfile.

### Stage 1: Builder

- Starts with `python:3.12-slim`.
- Creates a virtual environment at `/opt/venv`.
- Installs dependencies from `requirements.txt`.

### Stage 2: Runtime

- Starts with a fresh Python image.
- Copies the virtual environment from the builder.
- Copies only the required application files.
- Creates and switches to a non-root user.
- Starts the FastAPI application using Uvicorn.

### Important Concept

The final Docker image contains the runtime stage, not the complete builder stage.

This avoids carrying unnecessary build-stage files into the final image.

## 6. Docker Build and Run Commands

### Build the Docker image

```bash
docker build -t my-python-app .
```

### Run the container

```bash
docker run -d -p 8000:8000 --name my-api my-python-app
```

### List running containers

```bash
docker ps
```

### View application logs

```bash
docker logs my-api
```

### Check container health

```bash
docker inspect --format='{{.State.Health.Status}}' my-api
```

### Test the application

```bash
curl http://localhost:8000/health
```

**Note:** The application must implement a `/health` endpoint. Any required native runtime libraries must also be installed in the runtime stage.

## 7. Important Docker Concepts Learned

| Concept | Meaning |
|---|---|
| Base Image | Starting image used to create a Docker image. |
| Slim Image | Lightweight image containing fewer unnecessary packages. |
| Multi-Stage Build | Uses multiple build stages to optimize the final image. |
| Virtual Environment | Isolated Python dependency environment. |
| Non-Root User | Runs applications with limited privileges. |
| Environment Variables | Configure application and runtime behavior. |
| Health Check | Determines whether a container's application is healthy. |
| Image Layer | A filesystem change created by Dockerfile instructions. |

## 8. Key Takeaways

- Prefer lightweight base images when appropriate.
- Use multi-stage builds to separate preparation from runtime.
- Keep dependencies isolated.
- Avoid running applications as root.
- Copy only the files required by the application.
- Configure Python for production-friendly logging.
- Use health checks to monitor application availability.

**Final takeaway:** A basic Dockerfile makes an application runnable. A production-ready Dockerfile makes it more efficient, secure, maintainable and observable.

---

**Learning Progress**

- Day: 1
- Topic: Python Dockerfile Optimization
- Status: Completed
- Key Skills: Multi-stage builds, virtual environments, non-root execution, health checks and image optimization.