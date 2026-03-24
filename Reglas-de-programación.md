## Reglas de Programación
### Modelos (models.py)
* Todo modelo debe tener definido el método __str__ que retorne una representación legible
* Los campos con opciones fijas deben definirse como listas de tuplas dentro del mismo modelo, no como variables globales sueltas
* Todo campo de fecha que se setea automáticamente usa auto_now_add=True; si se setea manualmente, usa null=True, blank=True y se asigna en la lógica de negocio
* Las relaciones ForeignKey deben definir siempre on_delete explícitamente, nunca omitirlo
* Los modelos que tienen flujos de estado (como Vehiculo) encapsulan las transiciones en métodos propios del modelo (comprar_por_admin, vender), nunca en las vistas
* El ordenamiento por defecto se define en la clase Meta del modelo

### Vistas (views.py)
* Toda vista debe retornar siempre un render, redirect o get_object_or_404, nunca una respuesta vacía o un string crudo
* Las vistas que requieren autenticación llevan el decorador @login_required sin excepción
* Las vistas que solo debe acceder el staff usan @login_required más una validación if not request.user.is_staff con redirección
* La lógica de consultas reutilizable se extrae a funciones auxiliares con prefijo _ (como _vehiculos_qs) para no repetir código entre vistas
* No se hace lógica de negocio compleja dentro de las vistas; esa lógica va en los métodos del modelo o en funciones auxiliares
* El contexto que se pasa al template debe tener claves descriptivas en español

### URLs (urls.py)
* Toda URL debe estar asociada a una vista, nunca se deja una ruta sin view asignado
* Todas las rutas deben tener un name definido para poder usar {% url %} en los templates
* Las URLs de cada app se definen en el urls.py de esa app y se incluyen en el urls.py principal con include()
* Los nombres de las rutas siguen el formato accion_modelo: lista_vehiculos, detalle_vehiculo, crear_vehiculo

### Templates (.html)
* Todo template debe extender de base.html o de auth_base.html según corresponda, nunca ser un HTML independiente
* Todos los templates son archivos .html, sin excepción
* Los templates se organizan en carpetas por app: templates/inventario/, templates/usuarios/, etc.
* Los estilos propios de cada sección van en un archivo CSS separado dentro de static/css/ y se cargan con {% static %}
* Nunca se escriben estilos inline en los templates (style="...")
* Los fragmentos reutilizables se extraen a templates/partials/ y se incluyen con {% include %}
* Todo {% url %} se usa por nombre, nunca se escribe la ruta hardcodeada

### CSS
* Cada sección de la app tiene su propio archivo CSS en static/css/ con el nombre de la app: home.css, inventario.css, auth.css
* Todas las clases CSS propias del proyecto usan un prefijo que identifica la sección: .home-, .inv-, .nav- para evitar colisiones con Bootstrap
* No se sobreescribe Bootstrap con !important salvo casos justificados y comentados
* Los valores de color no se escriben hardcodeados repetidos; si un color se usa en más de dos lugares, se define como variable CSS

### Archivos de configuración (settings.py)
* Las credenciales sensibles (claves, contraseñas, tokens) nunca se escriben directamente en settings.py; se leen desde variables de entorno con os.environ.get()
* La configuración de base de datos detecta automáticamente el entorno (Docker vs local) mediante la presencia de la variable POSTGRES_DB, como ya está implementado en el proyecto
* DEBUG = True solo en desarrollo; en producción se gestiona por variable de entorno

### Comandos de gestión (management/commands/)
* Todo comando de seed o utilidad debe heredar de BaseCommand e imprimir su progreso con self.stdout.write
* Los comandos de seed deben ser idempotentes: si los datos ya existen, no deben fallar ni duplicar registros
* El nombre del comando describe la acción: seed_inventario, actualizar_precios_cop