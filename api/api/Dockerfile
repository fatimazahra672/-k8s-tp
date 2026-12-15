FROM python:3.12-slim
RUN pip install --no-cache-dir flask gunicorn "psycopg[binary]"
WORKDIR /app
COPY app.py .
ENV HOME=/tmp
USER 1000
CMD ["gunicorn", "-b", "0.0.0.0:8000", "--workers", "2", "--threads", "4", "app:app"]