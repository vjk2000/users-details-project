FROM python:3.10-slim

WORKDIR /app

# Upgrade pip
RUN pip install --upgrade pip

# Install dependencies with DNS fix
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
    --trusted-host pypi.org \
    --trusted-host pypi.python.org \
    --trusted-host files.pythonhosted.org \
    --index-url https://pypi.org/simple

# Copy project files
COPY . .

EXPOSE 5000
CMD ["python", "app.py"]