# <h1>ESTUDIO CLASES Y FUNCIONES PHP</h1>
- [ESTUDIO CLASES Y FUNCIONES PHP](#estudio-clases-y-funciones-php)
  - [1.- VARIABLES SUPERGLOBALES](#1--variables-superglobales)
    - [1.1 Características de las variables superglobales](#11-características-de-las-variables-superglobales)
    - [1.2 Variables superglobales](#12-variables-superglobales)
  - [FUNCIONES](#funciones)
    - [¿Que es una función?](#que-es-una-función)
    - [ Funciones de manejo de variables](#-funciones-de-manejo-de-variables)
      - [is\_null()](#is_null)
      - [empty()](#empty)
      - [isset()](#isset)
      - [Tabla comparativa de funciones: ](#tabla-comparativa-de-funciones-)
    - [Funciones de red](#funciones-de-red)
      - [header()](#header)
    - [Funciones de JSON](#funciones-de-json)
      - [json\_decode()](#json_decode)
      - [json\_encode()](#json_encode)
  - [CLASES](#clases)
    - [¿Que es una clase?](#que-es-una-clase)
      - [Clase DateTime](#clase-datetime)
      - [Clase PDO](#clase-pdo)
      - [Clase PDOStatement](#clase-pdostatement)
      - [Clase PDOException](#clase-pdoexception)
      - [Clase DOMDocument](#clase-domdocument)
## <h2>1.- VARIABLES SUPERGLOBALES</h2>

Las variable superglobales en php son arrays predefinidos y accesibles desde cualquier parte de un script, sin necesidad
de declararlas explícitamente con la palabra clave "global".

**Documentación oficial:**  [https://www.php.net/manual/es/language.variables.superglobals.php ](https://www.php.net/manual/es/language.variables.superglobals.php)

### <h3>1.1 Características de las variables superglobales</h3>

- **Ámbito global:** Son accesibles en todos los ámbitos de un script PHP, incluyendo funciones, métodos y clases.
- **Predefinidas:** No es necesario declararlas antes de usarlas; ya están disponibles en el entorno de ejecución.
- **Arrays asociativos:** La mayoría son arrays asociativos, lo que permite acceder a sus valores mediante un índice (clave).

### <h3>1.2 Variables superglobales</h3>

| Variable | Contenído | Uso Típico |
| :--- | :--- | :--- |
| **`$GLOBALS`** | Contiene **todas las variables** definidas en el ámbito global. | para acceder y manipular variables globales desde cualquier parte de un script PHP, incluso dentro de funciones o métodos. |
| **`$_SERVER`** | Contiene información creada por el **servidor web** sobre el entorno de ejecución (cabeceras, rutas, host). | Obtener la IP del usuario (`$_SERVER['REMOTE_ADDR']`) o el método de la petición (`$_SERVER['REQUEST_METHOD']`). |
| **`$_GET`** | Contiene variables pasadas al script a través de la **URL** (método **HTTP GET**), en la cadena de consulta. | Recibir datos de la URL: `index.php?id=10`. |
| **`$_POST`** | Contiene variables pasadas al script a través del método de entrada **HTTP POST**. | Recibir datos de formularios (contraseñas, textos largos, etc.). |
| **`$_REQUEST`** | Contiene una combinación de `$_GET`, `$_POST` y `$_COOKIE`. **(Uso desaconsejado)**. | Acceder a datos sin importar su origen. |
| **`$_SESSION`** | Contiene variables de **sesión** disponibles para el usuario en múltiples páginas. Requiere `session_start()`. | Mantener el estado de login o un carrito de compras. |
| **`$_COOKIE`** | Contiene variables pasadas al script a través de las **cookies HTTP**. | Leer un identificador de usuario o token de seguimiento. |
| **`$_FILES`** | Contiene información sobre los archivos **subidos** al script. | Manejar el nombre, tamaño y ubicación temporal de archivos subidos. |
| **`$_ENV`** | Contiene variables de **entorno** pasadas por el sistema operativo o el servidor web. | Acceder a claves de configuración específicas del entorno. |


## <h2>FUNCIONES</h2>

### <h3>¿Que es una función?</h3>

Una función en PHP es un bloque de código reutilizable que agrupa instrucciones bajo un nombre para ejecutar una tarea específica. Las funciones simplifican el código, facilitan su mantenimiento y evitan la repetición, ya que puedes llamarlas múltiples veces con un simple nombre en lugar de escribir el mismo código una y otra vez.


**Ejemplo de función en PHP:**

```php
// Definición de una función
function saludar($nombre) {
  return "Hola, " . $nombre . "!";
}

// Llamada a la función
echo saludar("Mundo"); // Esto imprimirá "Hola, Mundo!"
```

### <h3> Funciones de manejo de variables</h3>

Las funciones de manejo de variables son aquellas funciones que nos indican si una variable esta en un determinado estado u otro.

#### <h4>is_null()</h4>

Esta función nos indica si una variable es null o no es null , devuelve true si lo es y false si no lo es.

**Sintaxis:**
```php
 is_null(mixed $value): bool
```

**Ejemplo de código:**
```php
$foo = NULL;
var_dump(is_null($inexistent), is_null($foo));

// Salida
Warning: Undefined variable $inexistent in script on line 6
bool(true)
bool(true)

```

**Documentación oficial:**  [https://www.php.net/manual/es/function.is-null.php ](https://www.php.net/manual/es/function.is-null.php)


#### <h4>empty()</h4>

- Esta función nos indica si una variable esta vacia o no, devuelve true si la variable esta vacía y false en caso contrario.
- Una variable es considerada vacía si no existe, o si su valor equivale a false.
- La función empty no genera alertas si la variable no existe.

**Sintaxis:**
```php
 empty(mixed $var): bool
```

**Ejemplo de código:**
```php
$var = 0;

 // Evaluada como verdadera ya que $var está vacía
if (empty($var)) {
  echo '$var vale 0, está vacía, o no está definida en absoluto';
}

```

**Documentación oficial:**  [(https://www.php.net/manual/es/function.empty.php)](https://www.php.net/manual/es/function.empty.php)


#### <h4>isset()</h4>

- Esta función nos indica si una variable esta declarada y es diferente de null, es decir nos indica si una variable esta definida.
- Si una variable ha sido destruida con la función unset(), ya no se considera como definida.
- isset() devolverá false al verificar una variable con valor null. Asimismo, cabe señalar que el carácter nulo ("\0") no es       equivalente a la constante PHP null. 
- Si se proporcionan varios argumentos, entonces isset() devolverá true solo si todos los argumentos están definidos.
- Devuelve true si la variable existe y tiene un valor distinto de null. false en caso contrario. 

**Sintaxis:**
```php
 isset(mixed $var, mixed ...$vars): bool
```

**Ejemplo de código:**
```php
 $var = '';

// Esto es verdadero, por lo que el texto se muestra
if (isset($var)) {
    echo 'Esta variable existe, por lo que puede ser mostrada.', PHP_EOL;
}
```

```php
// En los siguientes ejemplos, utilizamos var_dump() para mostrar
// el retorno de la función isset().

$a = 'test';
$b = 'anothertest';

var_dump(isset($a));      // TRUE
var_dump(isset($a, $b)); // TRUE
```

**Documentación oficial:**  [(https://www.php.net/manual/es/function.isset.php)](https://www.php.net/manual/es/function.isset.php)

#### <h4>Tabla comparativa de funciones: </h4>

```php
// Source - https://stackoverflow.com/a
// Posted by rjhdby, modified by community. See post 'Timeline' for change history
// Retrieved 2025-11-25, License - CC BY-SA 4.0

$a - variable with not null value (e.g. TRUE)
$b - variable with null value. `$b = null;`
$c - not declared variable
$d - variable with value that cast to FALSE (e.g. empty string, FALSE or empty array)
$e - variable declared, but without any value assigned
$a->a - declared, but not assigned object property. (`public $a;`)
A::$a - declared, but not assigned static class property.

         |   $a  |   $b  |   $c  |   $d  |   $e  | $a->a | A::$a |
---------+-------+-------+-------+-------+-------+-------+-------+
is_null()| FALSE | TRUE  |TRUE*W | FALSE | TRUE*W| TRUE  | TRUE  |
---------+-------+-------+-------+-------+-------+-------+-------+
isset()  | TRUE  | FALSE | FALSE | TRUE  | FALSE | FALSE | FALSE |
---------+-------+-------+-------+-------+-------+-------+-------+
empty()  | FALSE | TRUE  | TRUE  | TRUE  | TRUE  | TRUE  | TRUE  |
---------+-------+-------+-------+-------+-------+-------+-------+
null === | FALSE | TRUE  |TRUE*W | FALSE | TRUE*W| TRUE  | TRUE  |
---------+-------+-------+-------+-------+-------+-------+-------+
null ==  | FALSE | TRUE  |TRUE*W | TRUE  | TRUE*W| TRUE  | TRUE  |
---------+-------+-------+-------+-------+-------+-------+-------+

TRUE*W - function return TRUE, but same time emits WARNING.

```

### <h3>Funciones de red</h3>

Una función de red en PHP es un bloque de código predefinido que permite a un script interactuar con redes, como obtener información de DNS, conectarse a otros servidores, o enviar encabezados HTTP.

#### <h4>header()</h4>

- La función header envia un ancabezado HTTP bruto.
- permite especificar el encabezado HTTP string al enviar los ficheros HTML.
- Nunca se olvide que header() debe ser llamada antes de que se envíe cualquier contenido, ya sea por líneas HTML habituales en el fichero, o por salidas PHP.

**Sintaxis:**
```php
header('Location: http://www.example.com/');
exit;
```

**Documentación oficial:**  [(https://www.php.net/manual/es/function.header.php)](https://www.php.net/manual/es/function.header.php)

**HTTP**

Existen dos encabezados especiales. El primero comienza con la cadena "HTTP/" (insensible a mayúsculas/minúsculas), que se utiliza para indicar el estado HTTP a enviar.

```php
// Este ejemplo ilustra el caso especial "HTTP/"
// Alternativas mejores en casos típicos de uso incluyen:
// 1. header($_SERVER["SERVER_PROTOCOL"] . " 404 Not Found");
//    (para sobrescribir mensajes de estado HTTP para clientes que aún usan HTTP/1.0)
// 2. http_response_code(404); (para usar el mensaje por defecto)
header("HTTP/1.1 404 Not Found");
```

**Location:**

Una Location header es una cabecera HTTP que se utiliza para indicar la URL a la que debe redirigirse un navegador o cliente

Se emplea en lenguajes de programación como PHP para dirigir a los usuarios automáticamente a otra página web, por ejemplo, después de iniciar sesión o completar un formulario

```php
header("Location: http://www.example.com/"); /* Redirección del navegador */

/* Asegúrese de que el código siguiente no se ejecute una vez realizada la redirección. */
exit;
```

**Autentication**

es una forma de autenticación que envía credenciales (como un token o nombre de usuario y contraseña) en un encabezado HTTP llamado
Authorization para verificar la identidad de un usuario o cliente.

Este encabezado viaja con cada solicitud a un servidor y permite que el servidor valide quién puede acceder a recursos protegidos.

```php
$username = "miusuario";
$password = "micontrasena";
$header = "Authorization: Basic " . base64_encode($username . ':' . $password);
```

### <h3>Funciones de JSON</h3>

Las funciones JSON en PHP son un conjunto de herramientas integradas para manejar datos en formato JSON (JavaScript Object Notation).

Dentro de las funciones de json hay dos que son las mas utilizadas las cuales vamos a ver a continuación.

#### <h4>json_decode()</h4>

- Convierte una cadena en formato JSON de vuelta a una variable de PHP, como un array asociativo o un objeto.
- Esta función solo funciona con cadenas codificadas en UTF-8.

**Sintaxis:**
```php
 json_decode(
    string $json,
    ?bool $associative = null,
    int $depth = 512,
    int $flags = 0
): mixed
```

**Documentación oficial:**  [(https://www.php.net/manual/es/function.json-decode.php)](https://www.php.net/manual/es/function.json-decode.php)

**Ejemplo de código:**
```php
// Cadena de texto en formato JSON
$jsonString = '{"a":1,"b":2,"c":3,"d":4,"e":5}';

// 1. Decodificar como un objeto (comportamiento por defecto)
$objeto = json_decode($jsonString);
var_dump($objeto);
// Resultado: object(stdClass)#1 (5) { ["a"]=> int(1) ["b"]=> int(2) ["c"]=> int(3) ["d"]=> int(4) ["e"]=> int(5) }
// Para acceder a un valor: $objeto->a;
```

#### <h4>json_encode()</h4>

- Convierte una variable de PHP (como un array o un objeto) en una cadena con formato JSON
- Se usa típicamente para preparar datos para ser enviados a un cliente web o para almacenarlos en un formato estándar.
- Retorna una cadena de caracteres que contiene la representación JSON del valor value. Si el parámetro es un array o un object, será serializado de manera recursiva. 
- Retorna un JSON codificado como string en caso de éxito o false si ocurre un error. 

**Sintaxis:**
```php
  json_encode(mixed $value, int $flags = 0, int $depth = 512): string|falsed
```

**Documentación oficial:**  [(https://www.php.net/manual/es/function.json-encode.php)](https://www.php.net/manual/es/function.json-encode.php)

**Ejemplo de código:**
```php
// Ejemplo #1: Codificar un array asociativo
$mi_array_asociativo = array("nombre" => "Juan", "edad" => 30, "ciudad" => "Madrid");
$json_string_asociativo = json_encode($mi_array_asociativo);
echo $json_string_asociativo;
// Salida: {"nombre":"Juan","edad":30,"ciudad":"Madrid"}
```

## <h2>CLASES</h2>

### <h3>¿Que es una clase?</h3>

Una clase en PHP es una plantilla o plano para crear objetos. Define un conjunto de propiedades (variables) y métodos (funciones) que los objetos de esa clase tendrán. Las clases son un pilar de la programación orientada a objetos, ya que permiten crear estructuras estandarizadas que aseguran un comportamiento consistente y evitan errores de incompatibilidad en un proyecto

**Ejemplo de función en PHP:**

```php
// Definición de la clase Persona
class Persona {
    // Propiedades de la clase
    public $nombre;
    public $edad;

    // Constructor para inicializar las propiedades al crear un objeto
    public function __construct($nombre, $edad) {
        $this->nombre = $nombre;
        $this->edad = $edad;
    }

    // Método para que la persona se presente
    public function presentarse() {
        echo "Hola, soy {$this->nombre} y tengo {$this->edad} años.<br>";
    }
}

// Crear un objeto a partir de la clase Persona
$persona1 = new Persona("Ana", 30);
```

#### <h4>Clase DateTime</h4>

- Clase que representa la fecha y la hora.
- Nos permite manejar fechas y horas de una manera orientada a objetos.
- Es una mejor alternativa a la clase date().
- Permite crear objetos de fecha/hora, formatearlos, realizar cálculos como sumas o restas, y manipularlos.

**Documentación oficial:**  [(https://www.php.net/manual/es/class.datetime.php)](https://www.php.net/manual/es/class.datetime.php)

**Instanciar un objeto DateTime:**

```php
// Para la fecha y hora actuales
$ahora = new DateTime();

//Para una fecha especifica
$fecha_especifica = new DateTime('2024-01-01');
```

**Métodos mas utilizados:**

**DateTime::__construct**

Devuelve un nuevo objeto DateTime.

```php
public DateTime::__construct(string $datetime = "now", ?DateTimeZone $timezone = null)
```
**Documentación oficial:**  [(https://www.php.net/manual/en/datetime.construct.php)](https://www.php.net/manual/en/datetime.construct.php)

**DateTime::format**

Retorna una fecha formateada según el formato proporcionado.

```php
public DateTime::format(string $format): string
```

**Documentación oficial:**  [(https://www.php.net/manual/en/datetime.format.php)](https://www.php.net/manual/en/datetime.format.php)

**DateTime::add**

 Modifica un objeto DateTime, añadiendo una cantidad de días, meses, años, horas, minutos y segundos 

```php
 public DateTime::add(DateInterval $interval): DateTime
```

**Documentación oficial:**  [(https://www.php.net/manual/es/datetime.add.php)](https://www.php.net/manual/es/datetime.add.php)

**DateTime::sub**

 Sustrae una cantidad de días, meses, años, horas, minutos y segundos de un objeto DateTime 

```php
 public DateTime::sub(DateInterval $interval): DateTime
```

**Documentación oficial:**  [(https://www.php.net/manual/es/datetime.sub.php)](https://www.php.net/manual/es/datetime.sub.php)

#### <h4>Clase PDO</h4>

- Representa una conexión entre PHP y un servidor de base de datos. 

**Documentación oficial:**  [(https://www.php.net/manual/es/class.pdo.php)](https://www.php.net/manual/es/class.pdo.php)

**Instanciar un objeto PDO:**

```php
$dsn = 'mysql:host=localhost;dbname=mi_base_de_datos';
$usuario = 'mi_usuario';
$contraseña = 'mi_contraseña';

try {
    $pdo = new PDO($dsn, $usuario, $contraseña);
    // Si la conexión es exitosa, se pueden realizar operaciones con la base de datos
    echo "Conexión exitosa!";
} catch (PDOException $e) {
    // Captura y maneja el error de conexión
    echo "Error de conexión: " . $e->getMessage();
}
```

**Métodos mas utilizados:**

**PDO::beginTransaction**

- Inicia una transacción.
- Desactiva el modo autocommit.
- Cuando el autocommit está desactivado, las modificaciones realizadas en la base de datos mediante las instancias de los objetos PDO no se aplican hasta que se finaliza la transacción.
- Esta función retorna true en caso de éxito o false si ocurre un error. 

```php
  public PDO::beginTransaction(): bool
```

```php
/* Inicia una transacción, desactivando el auto-commit */
$dbh->beginTransaction();

/* Modificación del esquema de la base de datos y de los datos */
$sth = $dbh->exec("DROP TABLE fruit");
$sth = $dbh->exec("UPDATE dessert
SET name = 'hamburger'");

/* Se detecta un error y se anulan las modificaciones */
$dbh->rollBack();

/* La conexión a la base de datos está ahora de vuelta en modo auto-commit */
```

**Documentación oficial:**  [(https://www.php.net/manual/es/pdo.begintransaction.php)](https://www.php.net/manual/es/pdo.begintransaction.php)

**PDO::commit**

- Valida una transacción.
- Restablece la conexión en modo autocommit hasta que se llame a la función PDO::beginTransaction() para iniciar una nueva transacción.
- Esta función retorna true en caso de éxito o false si ocurre un error. 

```php
  public PDO::commit(): bool
```

```php
/* Inicia una transacción, desactivando el autocommit */
$dbh->beginTransaction();

/* Insertar múltiples registros en una base de todo-o-nada */
$sql = 'INSERT INTO fruit
    (name, colour, calories)
    VALUES (?, ?, ?)';

$sth = $dbh->prepare($sql);

foreach ($fruits as $fruit) {
    $sth->execute(array(
        $fruit->name,
        $fruit->colour,
        $fruit->calories,
    ));
}

/* Validar los cambios */
$dbh->commit();

/* La conexión a la base de datos está ahora de vuelta en modo autocommit */
```

**Documentación oficial:**  [(https://www.php.net/manual/es/pdo.commit.php)](https://www.php.net/manual/es/pdo.commit.php)

**PDO::connect**

- Conecta a una base de datos y devuelve una subclase PDO para los controladores que lo soportan
- Crea una instancia de una subclase de PDO para la base de datos conectada si existe, de lo contrario devuelve una instancia genérica de PDO. 

**Parámetros:**

- dsn: Contiene las informaciones requeridas para conectarse a la base de datos.
- username: El nombre de usuario para la cadena DSN.
- password: La contraseña de la cadena DSN.

```php
public static PDO::connect(
    string $dsn,
    ?string $username = null,
    #[\SensitiveParameter] ?string $password = null,
    ?array $options = null
): static
```

**Documentación oficial:**  [(https://www.php.net/manual/es/pdo.connect.php)](https://www.php.net/manual/es/pdo.connect.php)

**PDO::query**

- Prepara y ejecuta una consulta SQL sin marcadores de sustitución 
- Prepara y ejecuta una consulta SQL en una sola llamada de función, retornando la consulta como objeto PDOStatement.
- Para una consulta que debe ejecutarse varias veces, se obtendrán mejores resultados si se prepara el objeto PDOStatement utilizando la función PDO::prepare().

**Parámetros:**

- query: La consulta SQL a preparar y ejecutar. 
- fetchMode: El modo de recuperación por omisión para el PDOStatement retornado.
- Retorna un objeto PDOStatement o false si ocurre un error. 

```php
 public PDO::query(string $query, ?int $fetchMode = null): PDOStatement|false
```

```php
$sql =  'SELECT name, color, calories FROM fruit ORDER BY name';

foreach  ($conn->query($sql) as $row) {
    print $row['name'] . "\t";
    print  $row['color'] . "\t";
    print $row['calories'] . "\n";
}
```

**Documentación oficial:**  [(https://www.php.net/manual/es/pdo.query.php)](https://www.php.net/manual/es/pdo.query.php)

**PDO::prepare**

- Prepara una consulta para su ejecución y devuelve un objeto
- Prepara una consulta SQL para ser ejecutada por el método PDOStatement::execute().
- Debe incluirse un marcador con un nombre único para cada valor que se desee pasar en la consulta al llamar a PDOStatement::execute().

**Parámetros:**

- query: Debe ser un modelo de consulta SQL válido para el servidor de base de datos objetivo. 
- options EEste array contiene una o más parejas clave=>valor para definir los valores de los atributos para el objeto PDOStatement que esta método devuelve.


```php
  public PDO::prepare(string $query, array $options = []): PDOStatement|false
```

```php
/* Ejecuta una consulta preparada pasando un array de valores */
$sql = 'SELECT nombre, color, calorias
    FROM fruta
    WHERE calorias < :calorias AND color = :color';

$sth = $dbh->prepare($sql, [PDO::ATTR_CURSOR => PDO::CURSOR_FWDONLY]);
$sth->execute(['calorias' => 150, 'color' => 'red']);
$red = $sth->fetchAll();

/* Las claves del array pueden ser prefijadas con dos puntos ":" también (opcional) */
$sth->execute([':calorias' => 175, ':color' => 'yellow']);
$yellow = $sth->fetchAll();
```

**Documentación oficial:**  [(https://www.php.net/manual/es/pdo.prepare.php)](https://www.php.net/manual/es/pdo.prepare.php)

**PDO::exec**

- Ejecuta una consulta SQL y devuelve el número de filas afectadas 
- No devuelve resultados para una consulta SELECT.


**Parámetros:**

- statement: La consulta a preparar y ejecutar. 


```php
   public PDO::exec(string $statement): int|false
```

```php
/* Eliminación de todas las filas de la tabla FRUIT */
$count = $dbh->exec("DELETE FROM fruit");
```

**Documentación oficial:**  [(https://www.php.net/manual/es/pdo.exec.php)](https://www.php.net/manual/es/pdo.exec.php)

#### <h4>Clase PDOStatement</h4>

- Representa una consulta preparada y, una vez ejecutada, el conjunto de resultados asociado.  

**Documentación oficial:**  [(https://www.php.net/manual/es/class.pdostatement.php)](https://www.php.net/manual/es/class.pdostatement.php)

**Métodos mas utilizados:**

**PDOStatement::execute**

- Ejecuta una consulta preparada 
- Si la consulta preparada incluye marcadores de posición, se puede: PDOStatement::bindParam() y/o PDOStatement::bindValue() 


```php
 public PDOStatement::execute(?array $params = null): bool
```

```php
/* Ejecuta una consulta preparada vinculando variables y valores */
$calories = 150;
$couleur = 'ver';

$sth = $dbh->prepare('SELECT nom, couleur, calories
    FROM fruit
    WHERE calories < :calories AND couleur LIKE :couleur');
$sth->bindParam('calories', $calories, PDO::PARAM_INT);
/* Los nombres también pueden ser prefijados con dos puntos ":" (opcional) */
$sth->bindValue(':colour', "%$colour%");
$sth->execute();
```

**Documentación oficial:**  [(https://www.php.net/manual/es/pdostatement.execute.php)](https://www.php.net/manual/es/pdostatement.execute.php)

**PDOStatement::bindParam**

- Vincula un parámetro a una variable específica 
- Vincula una variable PHP a un marcador nombrado o interrogativo correspondiente en una consulta SQL utilizada para preparar la consulta. 


```php
public PDOStatement::bindParam(
    string|int $param,
    mixed &$var,
    int $type = PDO::PARAM_STR,
    int $maxLength = 0,
    mixed $driverOptions = null
): bool
```

```php
/* Ejecución de una consulta preparada vinculando variables PHP */
$calories = 150;
$couleur = 'rouge';

$sth = $dbh->prepare('SELECT nom, couleur, calories
    FROM fruit
    WHERE calories < :calories AND couleur = :couleur');
$sth->bindParam('calories', $calories, PDO::PARAM_INT);

/* Los nombres también pueden ser prefijados con dos puntos ":" (opcional) */
$sth->bindParam(':couleur', $couleur, PDO::PARAM_STR);
$sth->execute();
```

**Documentación oficial:**  [(https://www.php.net/manual/es/pdostatement.bindparam.php)](https://www.php.net/manual/es/pdostatement.bindparam.php)

**PDOStatement::bindValue**

- Asocia un valor a un nombre correspondiente o a un punto de interrogación (como parámetro ficticio) en la consulta SQL que se ha utilizado para preparar la consulta.
- Esta función retorna true en caso de éxito o false si ocurre un error. 


```php
 public PDOStatement::bindValue(string|int $param, mixed $value, int $type = PDO::PARAM_STR): bool
```

```php
/* Ejecutar una consulta preparada asociando variables PHP */
$calorias = 150;
$color = 'rojo';
$sth = $dbh->prepare('SELECT nombre, color, calorias
    FROM fruta
    WHERE calorias < :calorias AND color = :color');

/* Definir el valor de un parámetro utilizando su nombre */
$sth->bindValue('calorias', $calorias, PDO::PARAM_INT);
/* Opcionalmente, los nombres de los parámetros pueden ser prefijados con dos puntos ": " */
$sth->bindValue(':color', $color, PDO::PARAM_STR);
$sth->execute();
```

**Documentación oficial:**  [(https://www.php.net/manual/es/pdostatement.bindvalue.php)](https://www.php.net/manual/es/pdostatement.bindvalue.php)


**PDOStatement::fetchObject**

- Recupera la siguiente línea y la devuelve como objeto
- Cuando se recupera un objeto, sus propiedades son asignadas a partir de los valores de columna respectivos, y luego se llama a su constructor. 


```php
 public PDOStatement::fetchObject(?string $class = "stdClass", array $constructorArgs = []): object|false
```


**Documentación oficial:**  [(https://www.php.net/manual/es/pdostatement.fetchobject.php)](https://www.php.net/manual/es/pdostatement.fetchobject.php)


**PDOStatement::fetch**

-  Recupera la siguiente línea de un conjunto de resultados PDO. 
- Recupera una línea desde un conjunto de resultados asociado al objeto PDOStatement.

```php
public PDOStatement::fetch(int $mode = PDO::FETCH_DEFAULT, int $cursorOrientation = PDO::FETCH_ORI_NEXT, int $cursorOffset = 0): mixed
```

```php
$sth = $dbh->prepare("SELECT nom, couleur FROM fruit");
$sth->execute();

/* estilos PDOStatement::fetch */
print "PDO::FETCH_ASSOC: ";
print "Devuelve la siguiente línea como un array indexado por el nombre de las columnas\n";

$result = $sth->fetch(PDO::FETCH_ASSOC);
print_r($result);
print "\n";
```

**Documentación oficial:**  [(https://www.php.net/manual/es/pdostatement.fetch.php)](https://www.php.net/manual/es/pdostatement.fetch.php)


#### <h4>Clase PDOException</h4>

- Representa un error emitido por PDO. No debe lanzarse una excepción PDOException desde el propio código.  

**Documentación oficial:**  [(https://www.php.net/manual/es/class.pdoexception.php)](https://www.php.net/manual/es/class.pdoexception.php)

**Métodos mas utilizados:**

**Exception::__construct**

- Constructor de la excepción 
- Construye el objeto Exception. 

```php
public Exception::__construct(string $message = "", int $code = 0, ?Throwable $previous = null)
```

```php
function theDatabaseObj(){
     if( database_object ){
         return database_object; 
     }
     else{
         throw new DatabaseException("Could not connect to the database");
     }
}
```

**Documentación oficial:**  [(https://www.php.net/manual/es/exception.construct.php)](https://www.php.net/manual/es/exception.construct.php)

**Exception::getMessage**

- Obtiene el mensaje de Excepción
- Devuelve el mensaje de Excepción. 

```php
 final public Exception::getMessage(): string
```

```php
try {
    throw new Exception("Algún mensaje de error");
} catch(Exception $e) {
    echo $e->getMessage();
}
```

**Documentación oficial:**  [(https://www.php.net/manual/es/exception.getmessage.php)](https://www.php.net/manual/es/exception.getmessage.php)

#### <h4>Clase DOMDocument</h4>

- Representa un documento HTML o XML completo; será la raíz del árbol del documento.   

**Documentación oficial:**  [(https://www.php.net/manual/es/class.domdocument.php)](https://www.php.net/manual/es/class.domdocument.php)

**Métodos mas utilizados:**

**DOMDocument::append**

- Añade nodos después del último nodo hijo.
- Añade uno o varios nodes a la lista de hijos después del último nodo hijo.  

```php
 public DOMDocument::append(DOMNode|string ...$nodes): void
```

```php
$doc = new DOMDocument;
$doc->loadXML("<hello/>");

$doc->append("beautiful", $doc->createElement("world"));

echo $doc->saveXML();
```

**Documentación oficial:**  [(https://www.php.net/manual/es/domdocument.append.php)](https://www.php.net/manual/es/domdocument.append.php)

**DOMDocument::createElement**

- Crea un nuevo nodo elemento
- AEsta función crea una nueva instancia de la clase DOMElement. Este nodo no será mostrado en el documento, a menos que sea insertado con DOMNode::appendChild().   

```php
 public DOMDocument::createElement(string $localName, string $value = ""): DOMElement|false
```

```php
$dom = new DOMDocument('1.0', 'utf-8');

$element = $dom->createElement('test', 'This is the root element!');

// Insertamos el nuevo elemento como raíz (hijo del documento)
$dom->appendChild($element);

echo $dom->saveXML();
```

**Documentación oficial:**  [(https://www.php.net/manual/es/domdocument.createelement.php)](https://www.php.net/manual/es/domdocument.createelement.php)


**DOMDocument::validate**

- Valida un documento basado en su DTD. 
- AEsta función crea una nueva instancia de la clase DOMElement. Este nodo no será mostrado en el documento, a menos que sea insertado con DOMNode::appendChild().   

```php
 public DOMDocument::validate(): bool
```

```php
$dom = new DOMDocument;
$dom->load('examples/book.xml');

if ($dom->validate()) {
    echo "¡Este documento es válido!\n";
}
```

**Documentación oficial:**  [(https://www.php.net/manual/es/domdocument.validate.php)](https://www.php.net/manual/es/domdocument.validate.php)