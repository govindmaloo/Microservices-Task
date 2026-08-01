FROM node:18-alpine

ENV USER_SERVICE_URL=http://user-service:3000
ENV PRODUCT_SERVICE_URL=http://product-service:3001
ENV ORDER_SERVICE_URL=http://order-service:3002

WORKDIR /app

COPY package.json ./

RUN npm install

COPY app.js ./

EXPOSE 3003

CMD ["node", "app.js"]
