# Stage 1: Build Vite app
FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
# Bake relative API path so requests route through Nginx
ENV VITE_API_URL=/api
RUN npm run build

# Stage 2: Serve static files & proxy API
FROM nginx:alpine

# Remove default Nginx config and copy custom config
RUN rm /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]