ARG PIXI_VERSION=0.86.0
FROM ghcr.io/prefix-dev/pixi:${PIXI_VERSION}-jammy

# Install curl (needed for HEALTHCHECK)
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /app

# Copy project files
COPY LICENSE /app/LICENSE
COPY README.md /app/README.md
COPY pixi.toml /app/pixi.toml
COPY pixi.lock /app/pixi.lock
COPY src/ /app/src/
COPY env/ /app/env/
RUN mkdir -p /app/data

COPY data/ /app/data/
COPY scripts/ /app/scripts/

# Create empty dirs if they don't exist
RUN mkdir -p /app/logs

# Install dependencies
RUN pixi install

# Expose the port your FastAPI app uses
EXPOSE 8000

# Health check for FastAPI
HEALTHCHECK CMD curl --fail http://localhost:8000/docs

# Start the FastAPI app directly with uvicorn
ENTRYPOINT ["pixi", "run", "start"]
