
## Arquitectura de la solución

El sistema WorkHub está compuesto por dos partes principales: un frontend desarrollado con Vite y React, y un backend construido con NestJS. El despliegue consiste en construir ambos proyectos, configurar la comunicación entre ellos y desplegarlos en un entorno de producción junto con una base de datos.

| Componente | Descripción |
|---|---|
| Frontend | Interfaz de usuario de WorkHub. Permite navegar por las pantallas principales del sistema. |
| Backend | API encargada de procesar la lógica del sistema y responder a las solicitudes del frontend. |
| Base de datos | Almacena la información de usuarios, roles, reservaciones, espacios y eventos. |
| Comunicación | El frontend se comunica con el backend mediante solicitudes HTTP/API. |

## Repositorios utilizados

| Repositorio | Descripción |
|---|---|
| WorkHub | Contiene el frontend de la aplicación. |
| backend | Contiene el backend de la aplicación y la lógica del servidor. |

## Estado actual del deployment

| Elemento | Estado | Descripción |
|---|---|---|
| Ambiente local | Implementado | La solución puede ejecutarse localmente para realizar pruebas y validar funcionalidades. |
| Frontend | Implementado totalmente| Ya cuenta con pantallas principales para el uso del sistema. |
| Backend | Implementado totalmente | Ya cuenta con módulos principales para usuarios, autenticación y reservaciones. |
| Base de datos | Integrada | Se utiliza para almacenar la información principal del sistema. |
| Deployment público | Implementado 100% funcional| La aplicación ya se encuentra publicada en un servidor externo. |


