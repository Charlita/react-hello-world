# React Hello World

A simple React "Hello World" application configured for Docker and SWAG reverse proxy testing on Unraid.

## Features

- Simple React Hello World app
- Dockerized with multi-stage build
- Nginx web server for production
- Ready for SWAG reverse proxy configuration

## Quick Start

### Development

```bash
npm install
npm start
```

The app will be available at `http://localhost:3000`

### Docker

Build and run with Docker Compose:

```bash
docker-compose up -d
```

The app will be available at `http://localhost:8080`

### Building the Image

```bash
docker build -t react-hello-world .
docker run -p 8080:80 react-hello-world
```

## SWAG Configuration

To use with SWAG on Unraid, add a proxy configuration file in your SWAG config directory:

**Example: `/mnt/user/appdata/swag/nginx/proxy-confs/react-hello-world.subdomain.conf`**

```nginx
server {
    listen 443 ssl http2;
    server_name react-hello-world.*;

    include /config/nginx/ssl.conf;

    client_max_body_size 0;

    location / {
        include /config/nginx/proxy.conf;
        proxy_pass http://192.168.1.100:8080;  # Update with your Unraid server IP
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Then restart SWAG container.

## Port Configuration

- Default container port: `80` (internal)
- Default host port: `8080` (can be changed in docker-compose.yml)
- SWAG will proxy to this port on your Unraid server IP

## Project Structure

```
.
├── public/
│   └── index.html
├── src/
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── package.json
└── README.md
```

