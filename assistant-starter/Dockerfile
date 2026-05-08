# Use official OpenClaw base image (replace with actual image name if different)
FROM openclaw/openclaw:latest

# Copy configuration and skill files
COPY . /app

WORKDIR /app

# Install any additional Python dependencies (if needed)
RUN pip install --no-cache-dir -r requirements.txt || true

EXPOSE 8080

# Start OpenClaw service
CMD ["openclaw", "gateway", "start", "--config", "config.yaml"]