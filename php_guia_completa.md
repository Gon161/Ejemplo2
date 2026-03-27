# 🐘 Guía Completa de PHP

> PHP (Hypertext Preprocessor) es un lenguaje de scripting del lado del servidor ampliamente utilizado para desarrollo web. Esta guía cubre los fundamentos esenciales del lenguaje.

---

## Índice

1. [Introducción y Sintaxis Básica](#1-introducción-y-sintaxis-básica)
2. [Variables](#2-variables)
3. [Tipos de Datos](#3-tipos-de-datos)
4. [Operadores](#4-operadores)
5. [Estructuras de Control - `if / else`](#5-estructuras-de-control---if--else)
6. [Bucle `for`](#6-bucle-for)
7. [Bucle `while`](#7-bucle-while)
8. [Bucle `do...while`](#8-bucle-dowhile)
9. [Arrays](#9-arrays)
10. [JSON: `json_encode` y `json_decode`](#10-json-json_encode-y-json_decode)

---

## 1. Introducción y Sintaxis Básica

Todo script PHP comienza con `<?php` y opcionalmente termina con `?>`.

```php
<?php
// Esto es un comentario de una línea

/*
  Esto es un comentario
  de múltiples líneas
*/

echo "¡Hola, mundo!";       // Imprime sin salto de línea implícito
print("¡Hola de nuevo!");   // Similar a echo, retorna 1
?>
```

> **Nota:** En archivos PHP puros (sin HTML), se recomienda omitir el tag de cierre `?>` para evitar espacios en blanco no deseados.

---

## 2. Variables

En PHP las variables comienzan con el signo `$` seguido del nombre. Son **case-sensitive** y de tipado dinámico (no necesitas declarar el tipo).

### Reglas de nomenclatura

- Deben empezar con `$` seguido de una letra o guión bajo `_`
- No pueden comenzar con un número
- Solo pueden contener letras, números y guiones bajos

```php
<?php
// Declaración y asignación de variables
$nombre    = "Carlos";
$edad      = 28;
$altura    = 1.75;
$activo    = true;
$sinValor  = null;

// Mostrar variables
echo $nombre;               // Carlos
echo "Edad: " . $edad;      // Edad: 28
echo "Altura: $altura m";   // Altura: 1.75 m

// Verificar el tipo de una variable
var_dump($activo);          // bool(true)
gettype($edad);             // "integer"
?>
```

### Variables variables

```php
<?php
$varNombre = "ciudad";
$$varNombre = "México";

echo $ciudad;    // México
echo $$varNombre; // México
?>
```

### Ámbito de variables

```php
<?php
$global = "Soy global";

function miFuncion() {
    // $global NO está disponible aquí directamente
    global $global;        // Se debe declarar con global
    echo $global;          // Ahora sí funciona
}

miFuncion();
?>
```

---

## 3. Tipos de Datos

| Tipo       | Ejemplo                  | Descripción                     |
|------------|--------------------------|---------------------------------|
| `integer`  | `$n = 42;`               | Número entero                   |
| `float`    | `$f = 3.14;`             | Número decimal                  |
| `string`   | `$s = "texto";`          | Cadena de texto                 |
| `boolean`  | `$b = true;`             | Verdadero o falso               |
| `array`    | `$a = [1, 2, 3];`        | Colección de valores            |
| `object`   | `$o = new Clase();`      | Instancia de una clase          |
| `null`     | `$x = null;`             | Sin valor asignado              |

```php
<?php
$entero  = 100;
$decimal = 9.99;
$texto   = "PHP es poderoso";
$booleano = false;
$nulo    = null;

// Conversión de tipos (casting)
$numero  = (int)"42px";    // 42
$cadena  = (string)3.14;   // "3.14"
$booleano = (bool)0;       // false
?>
```

---

## 4. Operadores

### Aritméticos

```php
<?php
$a = 10;
$b = 3;

echo $a + $b;   // 13 - Suma
echo $a - $b;   // 7  - Resta
echo $a * $b;   // 30 - Multiplicación
echo $a / $b;   // 3.333... - División
echo $a % $b;   // 1  - Módulo
echo $a ** $b;  // 1000 - Potencia
?>
```

### Comparación

```php
<?php
$x = 5;

var_dump($x == "5");   // true  - igual en valor
var_dump($x === "5");  // false - igual en valor Y tipo
var_dump($x != 3);     // true  - diferente
var_dump($x !== "5");  // true  - diferente en valor O tipo
var_dump($x > 3);      // true
var_dump($x <= 5);     // true
?>
```

---

## 5. Estructuras de Control - `if / else`

```php
<?php
$nota = 85;

if ($nota >= 90) {
    echo "Excelente";
} elseif ($nota >= 70) {
    echo "Aprobado";
} elseif ($nota >= 50) {
    echo "Regular";
} else {
    echo "Reprobado";
}
// Output: Aprobado

// Operador ternario
$estado = ($nota >= 70) ? "Pasa" : "No pasa";
echo $estado;  // Pasa

// Operador null coalescing
$usuario = null;
$nombre = $usuario ?? "Invitado";
echo $nombre;  // Invitado
?>
```

---

## 6. Bucle `for`

El bucle `for` se utiliza cuando conoces de antemano cuántas veces necesitas iterar.

### Sintaxis

```php
for (inicialización; condición; incremento) {
    // código a ejecutar
}
```

### Ejemplos

```php
<?php
// Contar del 1 al 5
for ($i = 1; $i <= 5; $i++) {
    echo "Número: $i \n";
}
// Output:
// Número: 1
// Número: 2
// Número: 3
// Número: 4
// Número: 5

// Contar de forma descendente
for ($i = 10; $i >= 1; $i--) {
    echo $i . " ";
}
// Output: 10 9 8 7 6 5 4 3 2 1

// Incremento de 2 en 2
for ($i = 0; $i <= 20; $i += 2) {
    echo $i . " ";
}
// Output: 0 2 4 6 8 10 12 14 16 18 20

// Tabla de multiplicar del 5
for ($i = 1; $i <= 10; $i++) {
    echo "5 x $i = " . (5 * $i) . "\n";
}
?>
```

### `break` y `continue` en `for`

```php
<?php
// break: detiene el bucle completamente
for ($i = 0; $i < 10; $i++) {
    if ($i == 5) break;
    echo $i . " ";
}
// Output: 0 1 2 3 4

// continue: salta a la siguiente iteración
for ($i = 0; $i < 10; $i++) {
    if ($i % 2 == 0) continue;   // salta los pares
    echo $i . " ";
}
// Output: 1 3 5 7 9
?>
```

---

## 7. Bucle `while`

El bucle `while` ejecuta un bloque **mientras** la condición sea verdadera. Se evalúa **antes** de cada iteración.

### Sintaxis

```php
while (condición) {
    // código a ejecutar
}
```

### Ejemplos

```php
<?php
// Ejemplo básico
$contador = 1;

while ($contador <= 5) {
    echo "Iteración: $contador \n";
    $contador++;
}
// Output:
// Iteración: 1
// Iteración: 2
// Iteración: 3
// Iteración: 4
// Iteración: 5

// Suma acumulada
$suma = 0;
$n    = 1;

while ($n <= 100) {
    $suma += $n;
    $n++;
}
echo "Suma de 1 a 100: $suma";  // Suma de 1 a 100: 5050

// Uso con condición compleja
$intentos = 0;
$limite   = 3;

while ($intentos < $limite) {
    echo "Intento número: " . ($intentos + 1) . "\n";
    $intentos++;
}
?>
```

---

## 8. Bucle `do...while`

A diferencia del `while`, el bucle `do...while` **siempre ejecuta el bloque al menos una vez**, ya que la condición se evalúa **después** de cada iteración.

### Sintaxis

```php
do {
    // código a ejecutar
} while (condición);
```

### Diferencia clave con `while`

```php
<?php
// ---- while: NO ejecuta si la condición es falsa desde el inicio ----
$x = 10;
while ($x < 5) {
    echo "while ejecutado";   // Nunca se imprime
    $x++;
}

// ---- do...while: ejecuta AL MENOS UNA VEZ ----
$x = 10;
do {
    echo "do...while ejecutado";  // Se imprime UNA vez
    $x++;
} while ($x < 5);
// Output: do...while ejecutado
?>
```

### Ejemplos prácticos

```php
<?php
// Menú simulado con do...while
$opcion = 0;
$intentosSimulados = [1, 2, 3, 0];  // simulamos entradas del usuario
$i = 0;

do {
    $opcion = $intentosSimulados[$i++];
    echo "Opción elegida: $opcion \n";
} while ($opcion != 0);
// Output:
// Opción elegida: 1
// Opción elegida: 2
// Opción elegida: 3
// Opción elegida: 0

// Validación de número positivo
$numero = -5;
do {
    echo "El número es: $numero \n";
    $numero++;
} while ($numero < 0);
// Output:
// El número es: -5
// El número es: -4
// El número es: -3
// El número es: -2
// El número es: -1
?>
```

### Tabla comparativa de bucles

| Característica           | `for`          | `while`        | `do...while`   |
|--------------------------|----------------|----------------|----------------|
| Cuándo usar              | Iteraciones conocidas | Condición previa | Al menos una ejecución |
| Evaluación de condición  | Antes           | Antes           | Después        |
| Ejecuciones mínimas      | 0               | 0               | **1**          |

---

## 9. Arrays

Los arrays en PHP son estructuras de datos que pueden almacenar múltiples valores bajo una sola variable.

### Arrays Indexados

```php
<?php
// Creación
$frutas = ["Manzana", "Naranja", "Mango", "Fresa"];
$numeros = array(1, 2, 3, 4, 5);   // forma alternativa

// Acceso por índice (comienza en 0)
echo $frutas[0];    // Manzana
echo $frutas[2];    // Mango

// Modificar un elemento
$frutas[1] = "Kiwi";

// Agregar elementos
$frutas[] = "Durazno";           // Al final
array_push($frutas, "Guayaba");  // Equivalente

// Eliminar elementos
unset($frutas[0]);               // Elimina "Manzana"

// Longitud del array
echo count($frutas);             // Cantidad de elementos

// Recorrer con for
for ($i = 0; $i < count($numeros); $i++) {
    echo $numeros[$i] . " ";
}

// Recorrer con foreach (recomendado)
foreach ($frutas as $fruta) {
    echo $fruta . "\n";
}
?>
```

### Arrays Asociativos

Los arrays asociativos usan **claves** de tipo string en lugar de índices numéricos.

```php
<?php
$persona = [
    "nombre"   => "Ana",
    "edad"     => 30,
    "ciudad"   => "México",
    "activo"   => true
];

// Acceso
echo $persona["nombre"];   // Ana
echo $persona["ciudad"];   // México

// Modificar
$persona["edad"] = 31;

// Agregar nueva clave
$persona["profesion"] = "Ingeniera";

// Eliminar clave
unset($persona["activo"]);

// Recorrer con foreach
foreach ($persona as $clave => $valor) {
    echo "$clave: $valor \n";
}
// Output:
// nombre: Ana
// edad: 31
// ciudad: México
// profesion: Ingeniera
?>
```

### Arrays Multidimensionales

```php
<?php
$empleados = [
    ["nombre" => "Luis",  "puesto" => "Dev",      "salario" => 15000],
    ["nombre" => "María", "puesto" => "Diseñadora","salario" => 13000],
    ["nombre" => "Pedro", "puesto" => "Manager",   "salario" => 20000],
];

// Acceso
echo $empleados[0]["nombre"];   // Luis
echo $empleados[2]["salario"];  // 20000

// Recorrer
foreach ($empleados as $empleado) {
    echo $empleado["nombre"] . " - " . $empleado["puesto"] . "\n";
}
?>
```

### Funciones útiles de Arrays

```php
<?php
$numeros = [3, 1, 4, 1, 5, 9, 2, 6];

// Ordenar
sort($numeros);              // Ascendente: [1, 1, 2, 3, 4, 5, 6, 9]
rsort($numeros);             // Descendente

// Buscar
$pos = array_search(5, $numeros);   // Retorna el índice o false
$existe = in_array(4, $numeros);    // true o false

// Filtrar
$mayores = array_filter($numeros, fn($n) => $n > 4);  // [5, 9, 6]

// Transformar (map)
$dobles = array_map(fn($n) => $n * 2, $numeros);

// Reducir
$suma = array_reduce($numeros, fn($carry, $n) => $carry + $n, 0);

// Combinar arrays
$a = [1, 2, 3];
$b = [4, 5, 6];
$combinado = array_merge($a, $b);   // [1, 2, 3, 4, 5, 6]

// Extraer porción
$trozo = array_slice($numeros, 1, 3);  // 3 elementos desde índice 1

// Eliminar duplicados
$sinDuplicados = array_unique([1, 2, 2, 3, 3, 4]);  // [1, 2, 3, 4]

// Claves y valores
$persona = ["nombre" => "Sofía", "edad" => 25];
$claves  = array_keys($persona);    // ["nombre", "edad"]
$valores = array_values($persona);  // ["Sofía", 25]
?>
```

---

## 10. JSON: `json_encode` y `json_decode`

JSON (JavaScript Object Notation) es el formato estándar para intercambio de datos. PHP ofrece funciones nativas para convertir entre arrays/objetos PHP y cadenas JSON.

### `json_encode()` — PHP → JSON

Convierte un array u objeto PHP en una cadena JSON.

```php
<?php
// Array asociativo → JSON
$producto = [
    "id"       => 101,
    "nombre"   => "Laptop",
    "precio"   => 15999.99,
    "disponible" => true,
    "etiquetas"  => ["tecnología", "computación", "portátil"]
];

$json = json_encode($producto);
echo $json;
// Output:
// {"id":101,"nombre":"Laptop","precio":15999.99,"disponible":true,"etiquetas":["tecnolog\u00eda","computaci\u00f3n","port\u00e1til"]}
?>
```

### Opciones de `json_encode()`

```php
<?php
$datos = [
    "mensaje" => "¡Hola México!",
    "valor"   => 42,
    "lista"   => [1, 2, 3]
];

// JSON_PRETTY_PRINT — formato legible con indentación
echo json_encode($datos, JSON_PRETTY_PRINT);
/*
{
    "mensaje": "\u00a1Hola M\u00e9xico!",
    "valor": 42,
    "lista": [
        1,
        2,
        3
    ]
}
*/

// JSON_UNESCAPED_UNICODE — preserva caracteres especiales (acentos, ñ, etc.)
echo json_encode($datos, JSON_UNESCAPED_UNICODE);
// {"mensaje":"¡Hola México!","valor":42,"lista":[1,2,3]}

// Combinar opciones con |
echo json_encode($datos, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE);
/*
{
    "mensaje": "¡Hola México!",
    "valor": 42,
    "lista": [
        1,
        2,
        3
    ]
}
*/

// JSON_UNESCAPED_SLASHES — evita escapar las barras /
$url = ["link" => "https://ejemplo.com/ruta/pagina"];
echo json_encode($url, JSON_UNESCAPED_SLASHES);
// {"link":"https://ejemplo.com/ruta/pagina"}
?>
```

---

### `json_decode()` — JSON → PHP

Convierte una cadena JSON en un array u objeto PHP.

```php
<?php
$jsonString = '{"nombre":"Carlos","edad":28,"ciudad":"Guadalajara","activo":true}';

// Por defecto devuelve un OBJETO
$objeto = json_decode($jsonString);
echo $objeto->nombre;   // Carlos
echo $objeto->edad;     // 28

// Con segundo parámetro true devuelve un ARRAY ASOCIATIVO
$array = json_decode($jsonString, true);
echo $array["nombre"];  // Carlos
echo $array["ciudad"];  // Guadalajara
?>
```

### JSON con arrays anidados

```php
<?php
$jsonComplejo = '{
    "empresa": "TechMX",
    "empleados": [
        {"nombre": "Ana",  "rol": "CEO"},
        {"nombre": "Luis", "rol": "CTO"},
        {"nombre": "Rosa", "rol": "Dev"}
    ],
    "activa": true,
    "fundacion": 2015
}';

$data = json_decode($jsonComplejo, true);

echo $data["empresa"];                      // TechMX
echo $data["fundacion"];                    // 2015
echo $data["empleados"][0]["nombre"];       // Ana
echo $data["empleados"][2]["rol"];          // Dev

// Recorrer empleados
foreach ($data["empleados"] as $empleado) {
    echo $empleado["nombre"] . " — " . $empleado["rol"] . "\n";
}
// Ana — CEO
// Luis — CTO
// Rosa — Dev
?>
```

### Manejo de errores en JSON

```php
<?php
// Verificar si json_encode/decode tuvo errores
$jsonInvalido = '{"nombre": "Luis", "edad":}';  // JSON malformado

$resultado = json_decode($jsonInvalido, true);

if (json_last_error() !== JSON_ERROR_NONE) {
    echo "Error: " . json_last_error_msg();
    // Error: Syntax error
} else {
    echo "JSON válido";
}

// Tabla de errores comunes
// JSON_ERROR_NONE          = Sin error
// JSON_ERROR_SYNTAX        = Error de sintaxis
// JSON_ERROR_UTF8          = Caracteres UTF-8 mal formados
// JSON_ERROR_DEPTH         = Profundidad máxima de pila excedida
?>
```

### Flujo completo: Array ↔ JSON

```php
<?php
// --- ENCODE: PHP Array → JSON String ---
$carrito = [
    "usuario"   => "maria@ejemplo.com",
    "productos" => [
        ["id" => 1, "nombre" => "Mouse",    "qty" => 2, "precio" => 350.00],
        ["id" => 2, "nombre" => "Teclado",  "qty" => 1, "precio" => 750.00],
        ["id" => 3, "nombre" => "Monitor",  "qty" => 1, "precio" => 4500.00],
    ],
    "total"     => 5950.00
];

$jsonCarrito = json_encode($carrito, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE);
echo $jsonCarrito;

// --- DECODE: JSON String → PHP Array ---
$recuperado = json_decode($jsonCarrito, true);

echo "\nUsuario: " . $recuperado["usuario"] . "\n";
echo "Total: $" . $recuperado["total"] . "\n";
echo "Productos:\n";

foreach ($recuperado["productos"] as $p) {
    echo "  - {$p['nombre']} x{$p['qty']} = $" . ($p['precio'] * $p['qty']) . "\n";
}
?>
```

---

## Resumen General

| Concepto         | Descripción breve                                      |
|------------------|--------------------------------------------------------|
| **Variables**    | Comienzan con `$`, tipado dinámico, case-sensitive     |
| **`for`**        | Iteraciones con contador conocido                      |
| **`while`**      | Itera mientras condición sea verdadera (evalúa antes)  |
| **`do...while`** | Igual que while pero ejecuta al menos una vez          |
| **Arrays**       | Indexados, asociativos y multidimensionales            |
| **`json_encode`**| Convierte PHP array/objeto → cadena JSON               |
| **`json_decode`**| Convierte cadena JSON → PHP array/objeto               |

---

*Documentación generada con ❤️ — PHP 8.x*
