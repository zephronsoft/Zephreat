FROM node:16-alpine

WORKDIR /app

# Install system dependencies
RUN apk add --no-cache bash git openssh python3 make g++ \
    && apk add --no-cache --virtual .gyp \
    python3 make g++

# Install React Native CLI and dependencies
RUN npm install -g react-native-cli

# Copy package files
COPY package*.json ./
RUN npm install

# Copy source code
COPY . .

# Expose Metro Bundler port
EXPOSE 8081

# Start Metro Bundler
CMD ["npm", "start"] 