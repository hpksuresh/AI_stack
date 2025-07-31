FROM python:3.11-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir sentence-transformers fastapi uvicorn
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "80"]