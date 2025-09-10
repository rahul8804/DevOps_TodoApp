FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

# Declare build-time ARG
ARG VITE_API_URL

# Set it as ENV (so Vite sees it at build)
ENV VITE_API_URL=$VITE_API_URL

RUN npm run build

EXPOSE 5173
CMD [ "npm", "run", "preview" ]