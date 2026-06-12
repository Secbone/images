FROM python:3.11-slim
RUN pip install mlflow pymysql -q --no-cache-dir
EXPOSE 5000
ENTRYPOINT ["mlflow", "server", "--host", "0.0.0.0", "--port", "5000"]
