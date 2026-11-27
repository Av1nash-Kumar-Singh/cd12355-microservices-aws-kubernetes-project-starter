FROM python:3.10-slim-bookworm

WORKDIR /app

# Install the compiler and PostgreSQL headers needed by the database driver.
RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5153
CMD ["python", "-u", "app.py"]
