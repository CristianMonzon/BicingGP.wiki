El proyeto BicingGP es un API de integración de proveedores del sistema de alquiler de bicicletas públicas.

**Descripción**

BicingGP es una API que centraliza datos de sistemas de alquiler de bicicletas públicas en distintas ciudades del mundo.  
Esta API permite consultar e integrar información de disponibilidad y estado de estaciones utilizando HttpClient como cliente de conexión.  

Actualmente soporta los siguientes proveedores:  
- Bicing (Barcelona)  
- CityBik (Barcelona, París, Rosario)  
- OpenData (otros sistemas compatibles)  

El objetivo es ofrecer un punto centralizado para acceder a información de disponibilidad y estado de estaciones en cada sistema de alquiler de bicicletas públicas.

**Características principales**
- Conexión a múltiples proveedores de datos.  
- Normalización de respuestas en formato JSON.  
- Endpoints REST para consulta de estaciones y disponibilidad.  
- Documentación básica para desarrolladores.  

**Roadmap**
- Añadir soporte para más proveedores internacionales.  
- Mejorar la gestión de errores y tiempos de respuesta.  
- Implementar autenticación y control de acceso.  
- Añadir pruebas automatizadas y monitorización de disponibilidad.  

**Implementación**
- <a href="https://www.gestion-personal.com/bicing" target="_blank">Bicing (Barcelona)</a>
- <a href="https://www.gestion-personal.com/velib" target="_blank">Vélib (París)</a>
- <a href="https://www.gestion-personal.com/mibicitubici" target="_blank">Mi Bici Tu Bici (Rosario)</a>

