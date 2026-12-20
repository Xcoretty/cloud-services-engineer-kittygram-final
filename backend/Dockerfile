FROM python:3.9-slim


WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt
RUN pip install gunicorn==20.1.0 --no-cache-dir

COPY . .

CMD ["gunicorn", "--bind", "0.0.0.0:8000","kittygram_backend.wsgi:application" ]