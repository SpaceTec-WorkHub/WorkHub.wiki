## Esta es nuestra página de documentación, cada página en la sección de pages en la derecha corresponde a un punto de la entrega.

Actualmente, el sistema cuenta con una arquitectura completa que incluye front-end, back-end y base de datos conectados entre sí. El front-end fue desarrollado en React, donde se implementaron las principales vistas como el dashboard, reservas y check-in/check-out. Por otro lado, el back-end fue desarrollado con NestJS, donde se gestionan las rutas, la lógica del sistema y la conexión con la base de datos.

La base de datos se encuentra en PostgreSQL y está conectada mediante TypeORM, lo que permite manejar entidades como usuarios, espacios y reservaciones. A través de esta conexión, el sistema ya es capaz de realizar operaciones básicas como consultar, crear y actualizar información en tiempo real.

Además, se logró la integración entre front-end y back-end mediante endpoints funcionales, permitiendo que las acciones del usuario en la interfaz se reflejen correctamente en la base de datos. Todo el código se encuentra organizado en un repositorio, lo que facilita su mantenimiento y futuras mejoras.

Actualmente, el sistema ya cuenta con funcionalidades clave operativas, como el login donde esta dividido por usuarios y adminsitradores, asi como el login obligatorio para el uso del sistema, el módulo de reservaciones, donde los usuarios pueden crear y consultar sus reservas, así como el proceso de check-in y check-out, permitiendo registrar el uso real de los espacios. Además, se han implementado algunas funcionalidades del administrador, como la visualización y gestión básica de información dentro del sistema. Estas partes ya se encuentran conectadas correctamente entre el front-end, back-end y la base de datos, lo que permite su uso de manera funcional. Por otro lado, aún hay secciones del sistema que se encuentran en desarrollo, las cuales se están trabajando de forma progresiva para integrarse completamente en futuras iteraciones.

Liga: https://work-hub-theta.vercel.app/  
Credenciales de usuario de administrador: demo@workhub.local password: WorkHub123!

Nota: Como servicio de back-end está alojado en una plataforma gratuita, por lo que puede entrar en estado de reposo cuando no se utiliza; esto provoca que el primer acceso tarde más de lo normal (aproximadamente mas 50 segundos) y, en algunos casos, sea necesario intentar iniciar sesión una segunda vez.