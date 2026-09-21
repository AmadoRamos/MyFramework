# MyFramework

Micro-framework MVC en PHP, sin dependencias externas. Desarrollado por [@dev_otaku](https://github.com/AmadoRamos) en 2014.

> **Estado:** proyecto de aprendizaje, congelado en 2014. Requiere **PHP 5.x** (usa `mysql_*`, `ereg()` y `create_function()`, eliminados en PHP 7/8). No apto para producción.

## Instalación

1. Clona el repo en la raíz de tu servidor web (Apache/PHP 5).
2. Configura la base de datos en `mvc/conf/database.php`:

```php
$database = array(
    "host"          => "localhost",
    "username"      => "root",
    "password"      => "",
    "database_name" => "mvc_database"
);
```

3. Abre `http://localhost/MyFramework/index.php/` en el navegador.

## Estructura

```
index.php                 # punto de entrada
mvc/
  conf/database.php       # credenciales de BD
  conf/route.php          # definición de rutas
  controller/             # controladores (una clase por archivo, mismo nombre)
  models/                 # modelos (extienden Model)
  views/                  # plantillas .php
system/vendor/my_framework/
  Classes/                # Route, View, Template, DB, Model, HTML
  server.php              # despacha la petición
```

## Rutas

Se definen en `mvc/conf/route.php` con `Route::new_route(url, "Controlador@metodo")`:

```php
Route::new_route("/", "HolaController@index");
Route::new_route("/hola/{mensaje}", "HolaController@hola");
Route::new_route("/hola/{mensaje}/{mensaje2}", "HolaController@hola2");
```

Los segmentos entre llaves `{}` son parámetros. Si ninguna ruta coincide se llama a `ErrorsController::_404()`.

## Controladores

Van en `mvc/controller/`. El archivo y la clase deben llamarse igual. Los métodos deben ser públicos.

Si la ruta tiene parámetros, el método recibe **un único array asociativo** cuyas claves son los nombres definidos en la ruta:

```php
class HolaController
{
    public function index()
    {
        $v = array("titulo" => "hola mundo", "mensaje" => "...");
        return View::output("index", array("name" => "data", "value" => $v));
    }

    // /hola/{mensaje}  →  $argv["mensaje"]
    public function hola($argv)
    {
        return View::output("hola.index", array("name" => "data", "value" => $argv["mensaje"]));
    }
}
```

## Vistas

`View::output($vista, $datos)` renderiza un archivo de `mvc/views/`. Se usa notación con puntos para las carpetas:

```
"hola.index"   →   mvc/views/hola/index.php
```

El segundo parámetro es opcional: `array("name" => nombre_de_variable, "value" => valor)`. Ese nombre será la variable disponible en la plantilla.

### Plantillas

**Variables** — `{{ var }}`. Si el valor es un array se accede con puntos. La salida se escapa con `htmlspecialchars`:

```html
<h1>{{ data.titulo }}</h1>
<p>{{ data.mensaje }}</p>
```

**Herencia** — una plantilla puede extender otra (una sola vez). El padre define bloques con `yield`, el hijo los rellena con `block`:

```html
<!-- mvc/views/layout/base.php -->
<html>
<body>
    {% yield content %}
    {% yield footer %}
</body>
</html>
```

```html
<!-- mvc/views/index.php -->
{% extends layout.base %}

{% block content %}
    <h1>{{ data.titulo }}</h1>
{% endblock content %}

{% block footer %}
    <p>pie de página</p>
{% endblock footer %}
```

Si el hijo no define un bloque que el padre hace `yield`, se muestra un error.

## Modelos

Van en `mvc/models/` y extienden `Model`. Solo hay que indicar la tabla:

```php
class User extends Model
{
    protected $table = "user";
}
```

API disponible:

```php
$u = new User;

$u->all();                                       // SELECT * FROM user
$u->find(3);                                     // SELECT * FROM user WHERE id = 3
$u->findWhere("id", ">", 0)
  ->orderBy("id", "DESC")
  ->get();                                       // SELECT ... WHERE id > '0' ORDER BY id DESC

$u->username = "ander";
$u->password = "secreto";
$u->save();                                      // INSERT INTO user (username,password) VALUES (...)
$u->id;                                          // id insertado
```

## Helpers

**`Route::action("Controlador@metodo", $argumentos)`** — genera la URL de una ruta a partir de su controlador:

```php
Route::action("HolaController@hola", array("mensaje" => "mundo"));
// → http://localhost:80/MyFramework/index.php/hola/mundo
```

**`HTML::a($url, $titulo, $atributos, $argumentos)`** — genera un `<a>`. Si `$url` tiene la forma `Controlador@metodo` se resuelve con `Route::action`:

```php
HTML::a("HolaController@hola", "Saludar", array("class" => "btn"), array("mensaje" => "mundo"));
// → <a href='http://.../index.php/hola/mundo' class = 'btn'>Saludar</a>
```

## Limitaciones conocidas

- Extensión `mysql_*` (sin prepared statements; las consultas se construyen con `sprintf`).
- `ereg()` en el enrutador y `create_function()` en el motor de plantillas — ambos eliminados en PHP moderno.
- Solo un nivel de herencia de plantillas.
