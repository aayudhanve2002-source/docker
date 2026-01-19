FROM node:25-alpine3.21
LABEL Maintainers " Devops institute"

#create a directory in the container
#RUN  mkdir /usr/app
#RUN cd /usr/app 

WORKDIR /usr/nodeapp

#copy project into current directory of container 
COPY src/app.js /usr/nodeapp
COPY package.json /usr/nodeapp


#install project packageslike express in package.json and clean npm cache
RUN npm install \
    && npm cache clean --force 

EXPOSE 3000

CMD ["node", "app.js"]

