FROM python:3.11-alpine

WORKDIR /app

COPY requirements.txt .

# install dependencies
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# buat user non-root
RUN adduser -D appuser
USER appuser

CMD ["python", "app.py"]
