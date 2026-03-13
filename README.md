# docker-teststack

Минимальный тестовый стек в Docker: простой Flask-приложение + Dockerfile.

Инструкция:
1. docker build -t docker-teststack .
2. docker run -p 8000:8000 docker-teststack
3. Открыть http://localhost:8000