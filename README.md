# tmpl-python-fastapi

KubeRocketCI template for a Python web service built with FastAPI and Uvicorn.

It has two routes, `GET /` and `GET /items/{item_id}`, pytest tests, flake8 and pylint.

## Stack

| Component     | Version                                      |
| ------------- | -------------------------------------------- |
| Python        | 3.13 (`requires-python` in `pyproject.toml`) |
| FastAPI       | 0.136                                        |
| Uvicorn       | 0.48                                         |
| Tests         | pytest with httpx                            |
| Lint          | flake8 and pylint, line length 120           |
| Runtime image | `python:3.13-slim`, runs as a non-root user  |

Dependencies are pinned in `pyproject.toml`. `requirements.txt` repeats them for the Docker build, so change both together.

## Develop

```bash
pip install -r requirements.txt
uvicorn app:app --reload --port 8080   # http://localhost:8080/docs
python -m flake8 --max-line-length 120 .
python -m pylint app.py tests
python -m pytest
```

## Docker

```bash
docker build -t tmpl-python-fastapi .
docker run --rm -p 8080:8080 tmpl-python-fastapi
```

## License

Apache License 2.0, see [LICENSE](LICENSE).
