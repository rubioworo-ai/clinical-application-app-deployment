
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM node:22-alpine AS runtime

WORKDIR /app

COPY package*.json ./
RUN npm ci

RUN npm cache clean --force
    

ENV NODE_ENV=production \
    PORT=3000

COPY --from=build --chown=node:node /app/server.ts ./server.ts
COPY --from=build --chown=node:node /app/dist ./dist


RUN mkdir -p /app/data 

RUN  chown node:node /app/data

USER node

EXPOSE 3000

CMD ["npm", "start"]
