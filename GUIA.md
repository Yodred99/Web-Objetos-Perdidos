# [Lost and Post] - Documento de Requerimientos (v1.0)

| *Curso* | TM5100 - Desarrollo de Aplicaciones Interactivas II |
|---|---|
| <br>*Estudiante(s)* | Jose Jimenez Rubi *C34064* <br>Hugo Ugalde Castillo *C07887* <br>Yodred Mendez Salas *B74728*|
| *Fecha de creación* | [16/03/2026] |
| *Fecha de modificación* | [16/03/2026] |

---

## 1. Descripción General



> Nuestro proyecto consiste en una pagina web de objetos perdidos en la que los usuarios puedan publicar anuncios de objetos perdidos o encontrados y poder visualizarlo dentro de un feed.

---

## 2. Historias de usuario (MVP)



*1.* Como *usuario*, quiero poder registrarme e iniciar sesión para tener un perfil y tener mi información de usuario.<br>
*2.* Como *usuario*, quiero tener la posibilidad de crear una publicación con foto, nombre y categoría de algún artículo que haya encontrado.<br>
*3.* Como *usuario*, quiero tener la posibilidad de crear una publicación con descripción, nombre y categoría de algún artículo que haya perdido.<br>
*4.* Como *usuario*, quiero poder editar o eliminar una publicacion que yo haya creado.<br>
*5.* Como *administrador*, quiero tener la capacidad de crear una comunidad para que los usuarios se puedan registrar dentro de ella.<br>
*6.* Como *usuario*, quiero marcar a que comunidad petenezco dentro de la aplicacion para ver solo anuncios de ese entorno.<br>
*7.* Como *usuario*, quiero tener la posibilidad de ver todos los objetos que se han registrado en el feed de la aplicacion dentro de mis comunidades registradas.<br>
*8.* Como *usuario*, quiero ver en las publicaciones el nombre, foto y categoría de los articulos.<br>
*9.* Como *usuario*, quiero tener un botón que abra un panel de notificaciones para ver anuncios de la aplicación, artículos prontos a vencer y si alguien respondió uno de mis anuncios.<br>
*10.* Como *usuario*, quiero un sistema de recompensas centrado en iniciar sesión, realizar publicaciones, encontrar objetos y usar otras funcionalidades dentro de la app.<br>
*11.* Como *usuario*, quiero tener la posibilidad de usar esas recompensas para personalizar mi experiencia dentro de la app.<br>
*12* Como *usuario*, quiero que cuando un articulo se marca como encontrado se elimine del feed.<br>
*13.* Como *administrador*, quiero estipular un tiempo de vencimiento para las publicaciones y que estas se eliminen cuando se acabe dicho tiempo.<br>



---

## 3. Requerimientos del frontend

Lo que se ve y sucede en el navegador o dispositivo del usuario.

- *Tecnologías utilizadas:* (Ej: React con Vite, HTML5/CSS3/JS TypeScript, etc.)
- *Vistas/pantallas principales (Enumerar):*
  - Login / Registro: Formularios para la autenticación.
  - Dashboard / Lista: Pantalla principal donde se ven los elementos (tarjetas o lista).
  - Detalle: Vista ampliada de un solo elemento.
  - Formulario: Pantalla para crear o editar un elemento.
- *Interactividad obligatoria:*
  - La interfaz debe actualizarse sin recargar la página completa al cambiar de vista (SPA) o al enviar formularios (uso de Fetch API/Axios).
  - Validación básica de formularios en el cliente (ej. campos obligatorios, formato de email).

---

## 4. Requerimientos del backend

La lógica de la aplicación, la base de datos y API.

- *Tecnologías utilizadas:* (Ej: Node.js con Express, PHP, etc.)
- *API endpoints mínimos (deben existir):*
  - POST /api/login y POST /api/register (Manejo de usuarios).
  - GET /api/items (Obtener todos los elementos del usuario logueado).
  - POST /api/items (Crear un nuevo elemento).
  - PUT /api/items/:id (Actualizar un elemento existente).
  - DELETE /api/items/:id (Eliminar un elemento).
- *Base de datos:*
  - *Modelo de datos:* Describe las tablas/colecciones principales.
    - Usuarios: id, nombre, email, contraseña (hash).
    - Items: id, titulo, descripción, url_imagen, usuario_id (clave foránea), fecha_creacion.

---

## 5. Integración

Esta es la sección más importante. Explicar cómo se comunican el frontend y el backend.

- *Autenticación:* Describir cómo se maneja la sesión.
  
  > Ejemplo: El frontend envía email y contraseña al backend. El backend responde con un Token (JWT). El frontend guarda este token y lo envía en el header de todas las peticiones posteriores para identificar al usuario.

- *Flujo de datos (Ejemplo con "Crear"):*
  1. El usuario llena un formulario en el frontend y hace clic en "Guardar".
  2. El frontend (JavaScript) captura los datos, los convierte a JSON y los envía mediante una petición POST al endpoint api/items.
  3. El backend recibe la petición, valida los datos y los guarda en la base de datos.
  4. El backend responde con un código 201 Created y los datos del nuevo elemento.
  5. El frontend recibe la respuesta y actualiza la interfaz (ej. agrega la nueva tarjeta a la lista) sin recargar la página.

---

## 6. Consideraciones técnicas y de entorno

- *Control de versiones:* el código debe estar alojado en un repositorio Git (GitHub, GitLab) con commits frecuentes y descriptivos.
- *Variables de entorno:* no se deben hardcodear credenciales. Usar archivos .env para las URL de la base de datos, puertos, etc.
- *Ejecución:* el proyecto debe incluir un archivo README.md con instrucciones claras de cómo instalar dependencias (npm install o similar) y cómo levantar tanto el frontend como el backend localmente.

---

## 7. Uso de herramientas de Inteligencia Artificial

| Nombre | Descripción detallada de uso | 
|---|---|
| GitHub Copilot | XXXX
| Chat GPT | XXXX
| Claude | XXX
