# NFTS Market

## Miembros del equipo
* [David Bujosa](https://github.com/bujosa)
* [Jose Sandoval](https://github.com/goritm)

## Microservicios desarrollados
* User Service
* Notification Service
* API Gateway

## Frontend 
* [NTFs Market](https://github.com/NFTsMarket/NFTsMarket-Frontend) Repository

## Cloud as a Function
* [Profile Picture](https://github.com/NFTsMarket/ProfilePicture-Serveless) Repository

## Tecnologías utilizadas en el Backend
* Firebase [Página Oficial de Firebase](https://firebase.google.com/docs?authuser=0)
* Cloud Logging [Página Oficial](https://cloud.google.com/logging)
* Google Cloud Storage [Documentación de Cloud Storage](https://cloud.google.com/storage?hl=es)
* Pub/Sub [Página Oficial](https://cloud.google.com/pubsub)
* Google Cloud Plataform [Página Oficial de Google Cloud](https://cloud.google.com/?hl=es)
* Apollo Studio for Graphql [Página Oficial](https://studio.apollographql.com/)
* Apollo Graphql for Schemas [Página Oficial](https://www.apollographql.com/)
* MongoDB Atlas for Database persistence [Página Oficial de Mongo DB Atlas](https://www.mongodb.com/atlas/database)
* NestJS Framework [Documentación de NestJS](https://docs.nestjs.com/)


## Tecnologías utilizadas en el Frontend
* [Next.js](https://nextjs.org/) - Framework de React que facilita el desarrollo de SPAs, brindando características como SSR (Server Side Rendering), SSG (Static Site Generation), routing, smart bundling y más.
* [Chakra UI](https://chakra-ui.com/) - Librería de componentes con los cuales construir una aplicación en React.
* [Netlify](https://www.netlify.com/) - Plataforma encargada del CI/CD de la aplicación, así como del despliegue.
* [Apollo Client](https://www.apollographql.com/docs/react/) - Librería de State Management para JavaScript, que permite interactuar con el server de GraphQL de manera declarativa.
* [Jest](https://jestjs.io/) - Framework de pruebas de JavaScript.
* [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) - Conjunto de helpers que permiten probar componentes de React de una manera más sencilla.
* [React Hook Form](https://react-hook-form.com/) - Librería para facilitar el manejo del estado de los formularios en la app.
* [Firebase Authentication](https://firebase.google.com/docs/auth) - Plataforma usada para el social login.


## Nivel de Acabado
El nivel acabado del proyecto es un 10.

### Detalle del Acabado
El servicio de usuario cuenta con unas series de implementaciones las cuales son:
* Utilización de graphql, para la comunicación con los clientes web
* La documentación de los mutations y queries fue hecha utilizando la herramienta de Apollo-Graphql.
* Uso de apollo federation para exponer los schemas federados de los microservicios en este caso user-service, hacia el api-gateway
* Utilización de REST para la implementación del upload picture 
* Para las pruebas usamos a Jest [Documentación Oficial](https://jestjs.io/). 
* Para la implementación del social login, configuramos el proyecto de Firebase y utilizamos el sdk de ellos para configurar todo lo necesario en el proyecto para permitir el social Login.
* Mecanismo de autenticación usando JWT, el paquete jsonwebtokens. Además de la creación del middleware para el authorized roles para los demás servicios con el objetivo de tener rutas: publica, para clientes y admins.
* Para la comunicación con todos los microservicios, cree el proyecto de GCP, "archis-market" con el cual cree todos los tópicos y suscripciones para los microservicios y así puedan emitir y escuchar mensajes de otros microservicios. 
* Como se vio en el apartado anterior, se implemento un microservicio utilizando arquitectura Serverless, el cual su objetivo es la subida de archivos al cloud storage de google, recibiendo un trigger del servicio de usuario mediante pubsub para este.
* Utilización de cloud storages(equivalente a S3) para los perfiles de usuario.
* Consumo de api-externas para la actualización de los schemas federados, para la implementación de Sendgrid utilizando su api-key para los envíos de correos.
* Utilización de logging para mantener en una consola centralizada todo lo que pasa en los microservicios que he desarrollado.
* Para el caching por defecto usamos el modulo de nestjs, para hacer un caching de las peticiones, y un interceptor para el tema relacionado con las imágenes. 

El API-gateway utiliza el Servicio de apollo studio para mantener al gateway actualizado con una tasa de refresco de 5 segundos. Para servir de enlace para los otros servicios se utilizó la herramienta de create-proxy-middlewares, para así dirigir los requests a dichos servicios desarrollado por los demás miembros del equipo. 

El servicio de notification, para el uso de envío de los correos, utiliza los paquetes de Sendgrid el cual con un api-key ya configurado enviamos los correos a los usuarios, cuando el servicio de usuario envía los messages al pubsub, este hace handlers de esto para procesar dichos requests internos.

De la parte del frontend, se hacen las siguientes implementaciones:
* Seteo inicial del proyecto y del repositorio
* Creación del layout de la aplicación, principalmente el Navbar
* Creación del auth flow (login y signup)
* Creación de context para Auth y Apollo
* Validación de los forms de Auth
* Creación de funcionalidad "forgot password" y "confirm mail"
* Creación de la página de perfil, con funcionalidad para cambiar foto de perfil y contraseña
* Uso de Apollo Client para consumir API en GraphQL, y fetch para consumo del API REST para el upload de profile picture.
* Implementación de Firebase para el social login
* Seteo de despliegue continuo con Netlify
* Testing de los componentes con Jest y React Testing Library

Se estructura el código de manera que cada componente tiene una finalidad específica y para tratar de reducir la repetición de código al máximo. Asimismo, se crea un contexto global del usuario, para poder acceder a la información del mismo desde cualquier componente.


### Análisis De Esfuerzo
Para el desarrollo del Backend aproximadamente más de 124 horas a lo largo de los dos meses.
Soporte a otros equipos con la implementación del JWT, PubSub, integracion con el frontend, wallet services issues entre otras 22 horas.
Para el desarrollo del Frontend aproximadamente unas ~40 horas a lo largo de los dos meses.
Soporte a otros equipos con reviews de PRs, dudas y demás del frontend una 4 horas.


## Evidencias del backend
![Apollo Studio](https://storage.googleapis.com/ntfs-files-storages/Screenshot%202022-01-17%20063009.png)
![Firebase - Ntfs-Market](https://storage.googleapis.com/ntfs-files-storages/Screenshot%202022-01-17%20063901.png)
![Archis Market Project](https://storage.googleapis.com/ntfs-files-storages/Screenshot%202022-01-17%20070627.png)
![Logging](https://storage.googleapis.com/ntfs-files-storages/Screenshot%202022-01-17%20072352.png)
![Testing](https://storage.googleapis.com/ntfs-files-storages/Screenshot%202022-01-17%20072843.png)
![Cloud Storage](https://storage.googleapis.com/ntfs-files-storages/Screenshot%202022-01-17%20072938.png)

## Evidencias del frontend


