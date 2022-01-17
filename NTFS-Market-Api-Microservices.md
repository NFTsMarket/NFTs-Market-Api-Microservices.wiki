# NFTS Market

## Miembros del equipo:
* [David Bujosa](https://github.com/bujosa)
* [Jose Sandoval](https://github.com/goritm)

## Microservicios desarrollados: 
* User Service
* Notification Service
* API Gateway

## Frontend 
* [NTFs Market](https://github.com/NFTsMarket/NFTsMarket-Frontend) Repository

## Cloud as a Function
* [Profile Picture](https://github.com/NFTsMarket/ProfilePicture-Serveless) Repository

## Tecnologias utilizadas
* Firebase [Pagina Oficial de Firebase](https://firebase.google.com/docs?authuser=0)
* Cloud Logging [Pagina Oficial](https://cloud.google.com/logging)
* Google Cloud Storage [Documentacion de Cloud Storage](https://cloud.google.com/storage?hl=es)
* Pub/Sub [Pagina Oficial](https://cloud.google.com/pubsub)
* Google Cloud Plataform [Pagina Oficial de Google Cloud](https://cloud.google.com/?hl=es)
* Apollo Studio for Graphql [Pagina Oficial](https://studio.apollographql.com/)
* Apollo Graphql for Schemas [Pagina Oficial](https://www.apollographql.com/)
* MongoDB Atlas for Database persistence [Pagina Oficial de Mongo DB Atlas](https://www.mongodb.com/atlas/database)

## Nivel de Acabado
El nivel acabado del proyecto es un 10

### Detalle del Acabado
El servicio de usuario, cuenta con una series de implementaciones las cuales son:
* Utilizacion de graphql, para la comunicacion con los clientes web
* La documentacion de los mutations y queries fue hecha utilizando la herramienta de Apollo-Graphql.
* Uso de apollo federation para exponer los schemas federados de los micro servicios en este caso user-service, hacia el api-gateway
* Utilizacion de rest para la implementacion del upload picture 
* Para las pruebas usamos a [Jest Documentation](https://jestjs.io/). 
* Para la implementacion del social login, seteamos el proyecto de firebase y utilizamos el sdk de ellos para configurar todo lo necesario en el proyecto para permitir el social login.
* Mecanismo de autenticacion usando JWT, el paquete jsonwebtokens. Ademas de la creacion del middleware para el authorized roles para los demas servicios con el objetivo de tener rutas: publica, para clientes y admins.
* Para la comunicacion con todos los microservicios, cree el proyecto de GCP, "archis-market" con el cual cree todos los topicos y subscriciones para los microservicios y asi puedan emitir y escuchar mensajes de otros microservicios. 

El API-gateway utiliza el Servicio de apollo studio para mantener al gateway actualizado con una tasa de refresco de 5 segundos. Para servir de enlace para los otros servicios se utilizo la herramienta de create-proxy-middlewares, para asi dirigir los request a dichos servicios desarrollado por los demas miembros del equipo. 

El servicio de notification, para el uso de envio de los correos, utiliza los paquetes de sengrid el cual con un api-key ya configurado enviamos los correos a los usuarios, cuando el servicio de usuario envia los messages al pubsub, este hace handlers de esto para procesar dichos request internos.

### Analisis De Esfuerzo
Para el desarrollo del backend aproximadamente mas de 124 horas a lo largo de los dos meses.
Soporte a otros equipos con la implementacion del JWT, PubSub entre otros 13 horas.

## Evidencias
![Apollo Studio](https://storage.googleapis.com/ntfs-files-storages/Screenshot%202022-01-17%20063009.png)
![Firebase - Ntfs-Market](https://storage.googleapis.com/ntfs-files-storages/Screenshot%202022-01-17%20063901.png)
![Archis Market Project](https://storage.googleapis.com/ntfs-files-storages/Screenshot%202022-01-17%20070627.png)


