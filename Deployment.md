## Solución implantada al momento

Actualmente, WorkHub se encuentra implantado parcialmente en un ambiente local de desarrollo. La solución todavía no está desplegada en un ambiente productivo público, pero ya cuenta con una estructura funcional dividida en frontend y backend.

El frontend corresponde a la interfaz visual del sistema, mientras que el backend se encarga de manejar la lógica principal, la autenticación, los usuarios, las reservaciones y la comunicación con la base de datos.

El avance de las historias de usuario se encuentra documentado en la sección **Documentación Diseño (M2)**, por lo que en este apartado solo se describe el estado actual de implantación de la solución.

## Arquitectura de la solución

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
| Frontend | Implementado parcialmente | Ya cuenta con pantallas principales para el uso del sistema. |
| Backend | Implementado parcialmente | Ya cuenta con módulos principales para usuarios, autenticación y reservaciones. |
| Base de datos | Integrada | Se utiliza para almacenar la información principal del sistema. |
| Deployment público | Pendiente | La aplicación aún no se encuentra publicada en un servidor externo. |

## Ejecución local del proyecto

Para validar la solución, se ejecutan por separado el frontend y el backend.

### Backend

```bash
cd backend
npm install
npm run start:dev