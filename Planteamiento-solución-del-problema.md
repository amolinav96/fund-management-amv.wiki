Se plantea crear un microservicio reactivo debido a que Fund Management AMV es un sistema que tendrá altos niveles de concurrencia y escalabilidad, para esto decidimos utilizar Spring boot como framework principal y utilizar webflux como la librería que nos permite crear flujos asíncronos, de esta manera tendremos nuestra aplicación reactiva, luego utilizaremos una base de datos de Mongodb ya que es una base de datos no relacional basada en documentos flexible y con adherencia a los flujos reactivos (ReactiveMongoRepository) al extender de esta clase garantizamos el flujo completo de nuestras transacciones asíncronas permitiendo así que desde las consultas a bases de datos recibamos flujos reactivos.

También se plantea utilizar MVC como arquitectura base para crear (Controllers, models, resposity, services), implementar swagger para la documentación de las apis y realizar pruebas unitarias utilizando JUnit 5  garantizando un 90% de la cobertura de las pruebas, a nivel de servicios, objetos y servicios.

A nivel de seguridad se plantea utilizar JWT Spring security.

A nivel de despliegue se plantea utilizar CloudFormation para que a través de un archivo .yml de forma automática se construya un bucket de s3 para subir los archivos de Front y una Maquina EC2 para subir un contenedor con la imagen del Back.

Modelo de datos

<img width="445" alt="image" src="https://github.com/user-attachments/assets/82507671-c828-4451-bcbd-867b485e087d">
