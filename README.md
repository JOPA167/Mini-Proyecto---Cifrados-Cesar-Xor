# PROGRAMACIÓN FUNCIONAL Y REACTIVA
## Mini Proyecto: Higher Order Functions en criptografía

1. [Cifrado César](#1-cifrado-césar)
2. [Cifrado XOR](#2-cifrado-xor)

---

## 1. Cifrado César

### ¿Qué es?

El cifrado César es uno de los métodos de cifrado más antiguos. Consiste en **desplazar cada letra del alfabeto un número fijo de posiciones**, llamado clave (`k`). Con `k = 3`: A→D, B→E, C→F... y al llegar al final del alfabeto se vuelve al inicio (X→A, Y→B, Z→C).

- Los espacios se dejan **sin cifrar**.
- Para **descifrar** se usa la misma función con la clave negativa (`-k`).

### Código (Ejercicio 1)

```scala
def cCesarE(texto: String, k: Int): Either[String, String] = {
  val cifrado = ((k % 26) + 26) % 26

  def esValido(c: Char): Boolean =
    c == ' ' || (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z')

  texto.find(c => !esValido(c)) match {
    case Some(c) => Left("Carácter no permitido: " + c)
    case None => Right(texto.map {
      case letra if letra.isLower => (((letra - 'a' + cifrado) % 26) + 'a').toChar
      case letra if letra.isUpper => (((letra - 'A' + cifrado) % 26) + 'A').toChar
      case letra => letra
    })
  }
}

cCesarE("FUNCIONAL", 3).merge
cCesarE("IXQFLRQDO", -3).merge
cCesarE("Hola 5", 2).merge
```

### Funciones utilizadas

| Función | ¿Qué hace? | ¿Qué devuelve? | Ejemplo |
|---|---|---|---|
| `texto.find(condición)` | Recorre el texto de izquierda a derecha y se detiene en el **primer** carácter que cumple la condición | `Option[Char]`: `Some(c)` si lo encontró, `None` si ninguno cumplió | `"Hola 5".find(c => !esValido(c))` → `Some('5')` |
| `texto.map(función)` | Aplica una función a **cada** carácter y arma un nuevo texto | `String` (si la función devuelve `Char`) | `"abc".map(c => (c + 1).toChar)` → `"bcd"` |
| `letra.isLower` | Pregunta si el carácter es minúscula | `Boolean` | `'h'.isLower` → `true` |
| `letra.isUpper` | Pregunta si el carácter es mayúscula | `Boolean` | `'H'.isUpper` → `true` |
| `.merge` | Saca el valor de un `Either` cuando ambos lados son del mismo tipo | `String` (aquí, el texto cifrado o el mensaje de error) | `Right("abc").merge` → `"abc"` |

`find`, `map` y `forall` son **funciones de orden superior** (*higher order functions*): reciben otra función como parámetro. En este caso, `c => !esValido(c)` es una función anónima.

### ¿Por qué `Some` y `None`?

`find` puede no encontrar ningún carácter que cumpla la condición. Como no puede devolver "nada" como si fuera un `Char` (y se evita `null`), envuelve el resultado en un `Option`:

- `Some(c)`: **sí hay** un valor, y es `c`. En este caso, el primer carácter inválido.
- `None`: **no hay** valor. Todos los caracteres son válidos.

El tipo obliga a considerar los dos casos, y el `match` los resuelve:

```scala
texto.find(c => !esValido(c)) match {
  case Some(c) => Left("Carácter no permitido: " + c)   // hay un inválido
  case None    => Right(...)                             // todo está bien
}
```

### Control de efectos colaterales: `Either`

Un efecto colateral típico es lanzar una excepción, que interrumpe el programa. Para evitarlo, el posible error se representa como un **valor** en el tipo de retorno: `Either[String, String]`.

- `Left(mensaje)`: el camino del **error**. Lleva el mensaje.
- `Right(resultado)`: el camino **correcto**. Lleva el texto cifrado.

**Lógica usada para validar:**

1. `esValido` acepta solo el espacio y las letras de la `a` a la `z` (mayúsculas o minúsculas). Se usan rangos y no `isLetter`, porque `isLetter` aceptaría `ñ` y tildes.
2. `find(c => !esValido(c))` busca el primer carácter **no permitido** (números, signos, tildes, `ñ`, emojis).
3. Si existe, se devuelve `Left` con el carácter. Si no, se cifra y se devuelve `Right`.
4. `cifrado = ((k % 26) + 26) % 26` normaliza la clave a un valor entre 0 y 25. Es necesario porque el `%` de Scala conserva el signo, y con una `k` negativa daría un resultado negativo.
5. Las mayúsculas usan la base `'A'` y las minúsculas la base `'a'`, así se conserva la capitalización.

### Salidas

**Resultado correcto**

```scala
cCesarE("FUNCIONAL", 3).merge
// res0: String = IXQFLRQDO
```

**Comprobación (descifrado)**

```scala
cCesarE("IXQFLRQDO", -3).merge
// res1: String = FUNCIONAL
```

**Error: carácter no permitido**

```scala
cCesarE("Hola 5", 2).merge
// res2: String = Carácter no permitido: 5
```

---

## 2. Cifrado XOR

### ¿Qué es?

El cifrado XOR combina cada carácter del texto con una clave usando la operación **XOR** (OR exclusivo), **bit por bit**. XOR da `1` solo cuando los dos bits son distintos:

| A | B | A XOR B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Ejemplo con la letra `s` y `k = 3`:

```
's' = 115 = 0111 0011
 3          0000 0011
XOR         0111 0000 = 112 = 'p'
```

Propiedad clave: es **reversible**. `(A XOR K) XOR K = A`, por eso **cifrar y descifrar usan la misma función con la misma clave**.

### Código (Ejercicio 2)

```scala
import scala.util.Try

def cXor(texto: String, k: Int): Try[String] = Try {
  if (texto == null || texto.isEmpty)
    throw new Exception("El texto no puede ser nulo ni vacío")
  if (k < 1 || k > 255)
    throw new Exception("La clave debe estar entre 1 y 255")
  if (!texto.forall(c => c <= 127))
    throw new Exception("Hay caracteres no soportados")
  texto.map(c => (c ^ k).toChar)
}

cXor("scala", 3)
cXor("p`bob", 3)
cXor("", 23)
cXor("scala", 267)
cXor("José", 2)
```

### Funciones utilizadas

| Función | ¿Qué hace? | ¿Qué devuelve? | Ejemplo |
|---|---|---|---|
| `texto.map(función)` | Aplica la función a cada carácter | `String` | `"scala".map(c => (c ^ 3).toChar)` → `` "p`bob" `` |
| `texto.forall(condición)` | Comprueba si **todos** los caracteres cumplen la condición | `Boolean` | `"José".forall(c => c <= 127)` → `false` |
| `texto.isEmpty` | Comprueba si el texto no tiene caracteres | `Boolean` | `"".isEmpty` → `true` |
| `c ^ k` | Operador XOR bit a bit | `Int` | `'s' ^ 3` → `112` |
| `.toChar` | Convierte un número en el carácter con ese código | `Char` | `112.toChar` → `'p'` |

Nota: `c ^ k` da un `Int`, por eso se usa `(c ^ k).toChar` para que el `map` produzca caracteres y el resultado sea un `String`.

### Control de efectos colaterales: `Try`, `throw new` y `Success`/`Failure`

**`throw new Exception("mensaje")`**
Lanza una excepción: **interrumpe la función en ese punto** y lleva un mensaje explicando el error. Por eso no hace falta `else`: si se lanza, las líneas siguientes no se ejecutan.

**`Try { ... }`**
Ejecuta el bloque y **atrapa** cualquier excepción que se lance dentro, convirtiéndola en un valor. El programa no se cae. El resultado es de tipo `Try[String]` y puede ser:

- `Success(valor)`: el bloque terminó sin errores y `valor` es el texto cifrado.
- `Failure(excepción)`: se lanzó una excepción, y se guarda dentro. Su mensaje se obtiene con `e.getMessage`.

**Controles que se implementan**

| Control | Condición | Mensaje |
|---|---|---|
| Cadena nula o vacía | `texto == null \|\| texto.isEmpty` | El texto no puede ser nulo ni vacío |
| Clave inválida | `k < 1 \|\| k > 255` | La clave debe estar entre 1 y 255 |
| Caracteres no soportados | `!texto.forall(c => c <= 127)` | Hay caracteres no soportados |

El orden importa: se revisa `null` primero para que `texto.isEmpty` no falle. Se consideran **no soportados** los caracteres con código mayor que 127 (fuera de ASCII): tildes, `ñ`, `ü`, `¿`, `¡`, emojis y otros alfabetos.

### Salidas

**Resultado correcto**

```scala
cXor("scala", 3)
// res0: scala.util.Try[String] = Success(p`bob)
```

**Comprobación (descifrado)**

```scala
cXor("p`bob", 3)
// res1: scala.util.Try[String] = Success(scala)
```

**Error 1: texto vacío o nulo**

```scala
cXor("", 23)
// res2: scala.util.Try[String] = Failure(java.lang.Exception: El texto no puede ser nulo ni vacío)
```

**Error 2: clave inválida**

```scala
cXor("scala", 267)
// res3: scala.util.Try[String] = Failure(java.lang.Exception: La clave debe estar entre 1 y 255)
```

**Error 3: caracteres no soportados**

```scala
cXor("José", 2)
// res4: scala.util.Try[String] = Failure(java.lang.Exception: Hay caracteres no soportados)
```
**¿Por que el m ´ etodo XOR es su propia funci ´ on inversa utilizando el mismo operador ^, mientras que el Cesar requiere invertir el signo de la clave?**
XOR cumple que ```k ^ k = 0 y a ^ 0 = a```, así que ```(a ^ k) ^ k = a```. Aplicar la misma función con la misma clave deshace el cifrado.

El César usa suma (letra + k), y la suma no se deshace sumando lo mismo, sino restando. Por eso se descifra con -k.

**• ¿Que ventajas ofrece el uso de ´ map sobre un bucle for tradicional en este contexto?**

```map``` es mejor que un for porque no usa estado mutable: en lugar de modificar un var en cada vuelta, crea un texto nuevo sin alterar el original, evitando efectos colaterales. Además es más corto, ya que ```texto.map(c => (c ^ k).toChar)``` reemplaza un bucle de varias líneas con índices y variables. Por ser una función de orden superior, también se combina con otras funciones como filter, find o forall sin necesidad de variables intermedias.

**¿Como ayuda el tipado estatico a prevenir errores al pasar funciones como argumentos?**
El tipado estático ayuda a prevenir errores porque el compilador revisa los tipos de las funciones que se pasan como argumento antes de ejecutar el programa.

