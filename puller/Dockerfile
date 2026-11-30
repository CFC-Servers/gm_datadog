FROM node:20.5

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY tsconfig.json tsconfig.json

COPY *.ts ./

RUN npx tsc

CMD [ "node", "dist/index.js" ]
