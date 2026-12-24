FROM python:3.12.16-slim

LABEL org.opencontainers.image.authors="Eljazou" \
      org.opencontainers.image.version="1.0" \
      org.opencontainers.image.title="roombook-api"

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Dépendances avant le code : cette couche reste en cache si seul app.py change
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN useradd --create-home --uid 10001 appuser
USER 10001

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
