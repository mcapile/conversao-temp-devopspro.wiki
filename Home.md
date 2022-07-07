Welcome to the conversao-temp-devopspro wiki!

Projeto de conversao de temperatura em node.js

Kubedev - Devops PRO

![conversao](https://user-images.githubusercontent.com/41804695/177860863-fd3b3384-84f8-4972-ade7-293b8e62d15a.jpg)

Projeto Origem:
https://github.com/KubeDev/conversao-temperatura/tree/main/src


Dockerfile
FROM node
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 8080
CMD ["node", "server.js"]