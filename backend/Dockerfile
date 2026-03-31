# Stage 1: builder
FROM python:3.10-slim AS builder

WORKDIR /install

COPY requirements.txt .
RUN pip install -r requirements.txt

# Stage 2: final image
FROM python:3.10-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Copy only installed packages (not build tools)
COPY --from=builder /install /usr/local

COPY ./app ./app

RUN useradd -m appuser
USER appuser

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]