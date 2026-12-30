# TechCorner

Tienda online de tecnología (móviles, portátiles, componentes...) desarrollada en PHP puro con arquitectura MVC, MySQL y un **asistente de compra con IA** (RAG + visión) ejecutado en local con Ollama.

Proyecto final del Grado Superior de Desarrollo de Aplicaciones Web (DAW).

## Funcionalidades

- **Catálogo y tienda**: listado de productos con búsqueda, filtros por categoría/marca y ordenación por precio.
- **Carrito y pedidos**: añadir/eliminar productos, finalizar compra con comprobación de stock y creación de pedidos.
- **Usuarios**: registro, login, perfil con cambio de contraseña (contraseñas cifradas con `password_hash`).
- **Panel de administración**: gestión de pedidos (cambio de estado), usuarios (roles), productos y categorías, con control de stock.
- **Chatbot de atención al cliente** (`assets/py/chatbot.py`):
  - RAG sobre el catálogo real de productos (LangChain + Ollama).
  - Patrón vendedor/supervisor: una segunda llamada al modelo valida que la respuesta sea correcta y esté dentro del inventario antes de mostrarla.
  - Reconocimiento de producto a partir de una imagen subida por el usuario.

## Tecnologías

- **Backend**: PHP (MVC sin framework), MySQL
- **Frontend**: HTML, CSS, JavaScript
- **IA / Chatbot**: Python, [Ollama](https://ollama.com/) (modelo `gemma3:4b` + `nomic-embed-text-v2-moe`), LangChain

## Estructura del proyecto

```
techcorner/
├── config/         # Configuración (conexión a BD)
├── controllers/    # Lógica de cada acción (login, tienda, carrito, panel admin...)
├── models/         # Acceso a datos (usuarios, productos, pedidos)
├── views/          # Vistas PHP
├── assets/
│   ├── css/ js/    # Estilos y lógica de cliente
│   ├── images/     # Imágenes estáticas
│   └── py/         # Script del chatbot (RAG + visión)
├── content/        # Imágenes de producto
├── sql/            # Script de creación de la base de datos
├── anexos/         # Documentación del proyecto (ver más abajo)
└── index.php       # Punto de entrada / enrutador
```

## Instalación y puesta en marcha

### Requisitos

- PHP 8+ con extensión `mysqli`
- MySQL / MariaDB
- Python 3.10+ (solo para el chatbot)
- [Ollama](https://ollama.com/) corriendo con los modelos `gemma3:4b` y `nomic-embed-text-v2-moe`

### Pasos

1. Clona el repositorio y sirve la carpeta con un servidor PHP (XAMPP, Laragon, `php -S localhost:8000`, etc.).
2. Importa `sql/bd_techcorner.sql` en tu MySQL local.
3. Configura las credenciales de conexión en `config/db.php` (ver sección de seguridad más abajo).
4. Instala las dependencias de Python del chatbot:
   ```
   pip install mysql-connector-python ollama langchain-ollama langchain-core langchain-community langchain-text-splitters
   ```
5. Ajusta en `controllers/chatbot_controller.php` la ruta al ejecutable de Python de tu sistema (`$ruta_python`).

## ⚠️ Seguridad: credenciales de ejemplo

Actualmente las credenciales de la base de datos están escritas directamente en el código, en dos sitios:

- `config/db.php`
- `assets/py/chatbot.py`

Son credenciales de un **entorno de pruebas local** y ya no son válidas, pero dejarlas así no es buena práctica. Lo correcto sería moverlas a **variables de entorno** (por ejemplo con un `.env` + `vlucas/phpenv` o similar en PHP, y `python-dotenv` en el script Python), excluyendo ese archivo del repositorio con `.gitignore` y dejando solo un `config/db.example.php` con placeholders como referencia.

No se corrigió por tratarse de un proyecto académico centrado en el aprendizaje, no en el despliegue real. Aplicar estas prácticas sería el paso natural antes de llevarlo a producción.

## Documentación adicional

En la carpeta [`anexos/`](./anexos) se incluye documentación del proceso de desarrollo:

- Diagramas de caso de uso y entidad-relación
- Wireframes
- Manual de usuario del panel de administración (en inglés, requisito del proyecto)
- Memoria del proyecto, estudio de viabilidad y planificación (Gantt, tareas)
