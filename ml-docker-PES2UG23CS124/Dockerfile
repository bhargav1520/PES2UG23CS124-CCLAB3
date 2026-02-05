# Use Python base image
FROM python:3.10-slim

# Set working directory inside container
WORKDIR /app

# Copy all files to container
COPY . /app

# Install required Python libraries
RUN pip install --no-cache-dir flask scikit-learn numpy pandas

# Expose port
EXPOSE 5000

# Run the application
CMD ["python", "app.py"]
