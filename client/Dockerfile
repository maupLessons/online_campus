FROM node:24.23.0-alpine AS build

RUN npm install --global npm@11.21.3

WORKDIR /app

COPY package*.json .npmrc ./

RUN npm ci --no-audit

COPY . .

RUN npm run build

FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
