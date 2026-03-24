## Guía de Estilo de programación

CarNest sigue la guía oficial PEP 8 de Python como estándar base, con convenciones adicionales definidas para el proyecto Django. Todo el equipo debe respetar estas reglas antes de hacer cualquier push al repositorio.

### Nombres y convenciones generales
* Los archivos, variables y funciones se nombran en snake_case: lista_vehiculos, fecha_publicacion, seed_inventario
* Las clases se nombran en PascalCase: Vehiculo, FotoVehiculo, Concesionaria
* Las constantes se nombran en UPPER_SNAKE_CASE: VEHICULOS, ESTADOS, COMBUSTIBLE
* Los nombres deben ser descriptivos y en español, ya que el dominio del negocio es hispanohablante. Se evitan abreviaciones como v, vc, usr; se prefiere vehiculo, concesionaria, usuario
* Se usan comillas simples ' para strings en Python y comillas dobles " en HTML

### Formato de código
* Indentación de 4 espacios en Python, 4 espacios en HTML
* Máximo 100 caracteres por línea
* Se deja una línea en blanco entre métodos dentro de una clase
* Se dejan dos líneas en blanco entre clases o funciones de nivel superior
* Los imports se organizan en este orden: primero librería estándar de Python, luego Django, luego apps propias del proyecto

### Comentarios
* Los comentarios de sección en CSS usan el formato de separador con ═ que ya existe en el proyecto
* En Python, los comentarios explican el por qué, no el qué
* Se evitan comentarios obvios como # crea el vehículo encima de Vehiculo.objects.create(...)