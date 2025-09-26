# Use the official Python 3.10 slim image as a base
FROM python:3.10-slim

# Set the working directory inside the container
WORKDIR /app

# Copy the requirements file and install the dependency
COPY requirements.txt .
RUN pip install -r requirements.txt

# Copy the worker script into the container
COPY worker.py .

# Command to run the worker script
CMD ["python", "worker.py"]