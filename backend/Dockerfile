FROM python:3.12-slim

WORKDIR /app

# Сначала обновляем pip и ставим gunicorn (этот слой закэшируется)
RUN pip install --upgrade pip && \
    pip install gunicorn==23.0.0 --no-cache-dir

# Затем копируем и ставим зависимости проекта
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir

# В самом конце копируем весь код проекта
COPY . .

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "backend.wsgi"] 
