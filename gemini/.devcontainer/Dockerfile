FROM node:20-alpine

# Install system dependencies
RUN apk add --no-cache \
    git \
    curl \
    bash

# Install Google Gemini CLI
RUN npm install -g @google/gemini-cli

# Set working directory
WORKDIR /workspace

# Set the default shell to bash
SHELL ["/bin/bash", "-c"]