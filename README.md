# Mi Biblioteca — versión multiusuario

Aplicación web estática responsive. Cada persona inicia sesión con su propia cuenta Google y guarda sus datos en su propio Google Drive. No hay una base de datos central ni una cuenta compartida.

## Qué hace
- Una sola URL y una sola aplicación para todos los usuarios.
- Cada usuario elige su cuenta Google.
- Crea `Mi Biblioteca Personal/biblioteca.json` en el Drive de esa persona.
- Los libros, notas y citas permanecen separados por cuenta.
- Búsqueda en Google Books y Open Library.
- Diseño adaptable a móvil y ordenador.

## A. Configuración única del propietario

### 1. Crear proyecto y activar API
1. Abre https://console.cloud.google.com/
2. Crea un proyecto, por ejemplo `Mi Biblioteca`.
3. En **APIs y servicios → Biblioteca**, habilita **Google Drive API**.

### 2. Configurar consentimiento OAuth
1. Abre **Google Auth Platform → Branding** (o Pantalla de consentimiento OAuth, según la interfaz).
2. Configura el nombre `Mi Biblioteca`, el correo de soporte y los datos requeridos.
3. En **Audience**, selecciona tipo **External** si tus amigos usarán cuentas Google personales.
4. Mientras esté en estado **Testing**, añade las direcciones Google de tus amigos en **Test users**. Solo esas cuentas podrán autorizar la app durante las pruebas.
5. Para que pueda usarla cualquier persona sin añadirla como tester, habrá que pasar a producción y completar los requisitos de verificación que Google aplique a los permisos solicitados. No prometemos que la publicación sea inmediata: Google decide los requisitos.

### 3. Crear el ID OAuth
1. En **Google Auth Platform → Clients** o **APIs y servicios → Credenciales**, crea un cliente OAuth.
2. Tipo: **Web application**.
3. En **Authorized JavaScript origins**, añade:
   - `http://localhost:8000` para probar localmente.
   - `https://TUUSUARIO.github.io` cuando publiques en GitHub Pages (usa el origen exacto de tu sitio).
4. No necesitas una URI de redirección para este flujo de ventana emergente.
5. Copia el ID de cliente que termina en `.apps.googleusercontent.com`.

### 4. Pegar el ID una sola vez
Abre `index.html` con un editor de texto y busca esta línea:

```js
const GOOGLE_CLIENT_ID = 'PEGA_AQUI_TU_ID_DE_CLIENTE.apps.googleusercontent.com';
```

Sustituye el texto entre comillas por tu ID OAuth. No pongas aquí un secreto de cliente. El ID de cliente web es público y está diseñado para aparecer en el código de la web.

Después publica esta misma versión. Tus amigos no tienen que editar archivos ni configurar Google Cloud.

## B. Probar localmente
Desde esta carpeta ejecuta:

```bash
python -m http.server 8000
```

Abre `http://localhost:8000`. La autenticación requiere un origen web; no abras el HTML con doble clic (`file://`).

## C. Publicar para PC y móvil
1. Crea un repositorio en https://github.com/ llamado `mi-biblioteca`.
2. Sube `index.html` (y opcionalmente este README).
3. En **Settings → Pages**, selecciona publicación desde la rama `main`, carpeta `/ (root)`.
4. Añade el origen `https://TUUSUARIO.github.io` a los orígenes autorizados del cliente OAuth.
5. Comparte la URL de GitHub Pages con tus amigos.
6. Si la app sigue en modo Testing, añade cada dirección Google a **Test users**.

## Privacidad y permisos
- Se solicita `drive.file` para que la aplicación pueda crear y gestionar los archivos que crea o utiliza, no acceso general a todo el Drive.
- También se solicitan `openid email profile` para identificar y mostrar qué cuenta ha iniciado sesión.
- Cada sesión obtiene un token de la cuenta que la persona elige. La app no recibe ni almacena su contraseña.
- La carpeta y el JSON se crean dentro del Drive de la cuenta autenticada.
- El código estático es público en GitHub Pages. No incluyas secretos ni credenciales privadas en él.

## Limitaciones de esta primera versión
- Hace falta conexión a internet para Google, Drive y los catálogos.
- La sincronización se hace al guardar y con el botón **Sincronizar**. Si dos dispositivos modifican el mismo JSON al mismo tiempo, el último guardado puede sobrescribir cambios recientes del otro. Para uso compartido entre dispositivos, sincroniza antes de editar en un segundo dispositivo. Una futura versión puede añadir detección de conflictos y copias versionadas.
- La versión actual es responsive, pero todavía no es una PWA instalable completa.
