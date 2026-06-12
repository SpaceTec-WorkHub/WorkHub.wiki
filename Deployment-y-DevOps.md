
## Arquitectura de la solución

El sistema WorkHub está compuesto por dos partes principales: un frontend desarrollado con Vite y React, y un backend construido con NestJS. El despliegue consiste en construir ambos proyectos, configurar la comunicación entre ellos y desplegarlos en un entorno de producción junto con una base de datos.

| Componente | Descripción |
|---|---|
| Frontend | Interfaz de usuario de WorkHub. Permite navegar por las pantallas principales del sistema. |
| Backend | API encargada de procesar la lógica del sistema y responder a las solicitudes del frontend. |
| Base de datos | Almacena la información de usuarios, roles, reservaciones, espacios y eventos. |
| Servicio Correo | API Resend para el envío de notificaciones por correo electrónico. |
| Servicio IA | API de Gemini para implementación de chatbot agente y recomendaciones |
| MCP Server | Le da contexto de nuestra aplicación con la BD al modelo de IA de Gemini para reocmendaciones y agente |
| Comunicación | El frontend se comunica con el backend mediante solicitudes HTTP/API. |

<img width="951" height="532" alt="image" src="https://github.com/user-attachments/assets/22a25322-0a5b-4ba6-b7cf-f991f4329f13" />


## Repositorios utilizados

| Repositorio | Descripción |
|---|---|
| WorkHub | Contiene el frontend de la aplicación. |
| backend | Contiene el backend de la aplicación y la lógica del servidor. |

## Estado actual del deployment

| Elemento | Estado | Descripción |
|---|---|---|
| Ambiente local | Implementado | La solución puede ejecutarse localmente para realizar pruebas y validar funcionalidades. |
| Frontend | Implementado totalmente| Ya cuenta con todas las pantallas para el uso del sistema completamente funcional. |
| Backend | Implementado totalmente | Tiene módulos principales para usuarios, autenticación y reservaciones, carpool, IA, check-in/check-out. Abarcando la lógica completa de negocio |
| Base de datos | Integrada | Se utiliza para almacenar la información principal del sistema. |
| Deployment público | Implementado 100% funcional| La aplicación ya se encuentra publicada en un servidor externo. |

## CI/CD con github Actions:

<img width="783" height="276" alt="image" src="https://github.com/user-attachments/assets/4b6586bc-08ff-49ba-bae8-c2c3a9f8fbdc" />

<img width="796" height="335" alt="image" src="https://github.com/user-attachments/assets/ff17986c-e706-4f36-bea3-1ddcf64be7e8" />

