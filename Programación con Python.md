# 1. Fundamentos de la Programación y Python

• **Definición:** La programación consiste en ejecutar un **algoritmo**, el cual es una secuencia de pasos para obtener un resultado.
• **Funcionamiento:** Como las computadoras solo entienden lenguaje binario (0 y 1), un programa actúa como traductor de *órdenes humanas a dicho lenguaje.*
• **Python en Data Science:** Es el lenguaje más solicitado en el área y uno de los más populares a nivel general. Es de **código abierto (Open Source)**, creado por Guido Van Rossum en 1991.
• **Naturaleza:** Python es un *lenguaje interpretado*, lo que significa que un programa traduce las órdenes línea por línea en tiempo casi real

![[Pasted image 20260225221544.png]]

| **Característica**  | **Lenguaje Compilado**                                    | **Lenguaje Interpretado**       |
| ------------------- | --------------------------------------------------------- | ------------------------------- |
| ¿Cuándo se traduce? | Antes de ejecutar el programa                             | Mientras se ejecuta             |
| Velocidad           | 🚀 Más rápido                                             | 🐢 Un poco más lento            |
| Errores             | Muestra errores antes de empezar                          | Muestra errores mientras corre  |
| Archivo final       | Se genera un programa listo para usar (.exe, por ejemplo) | No siempre genera archivo final |
| Ejemplos            | C, C++                                                    | Python, JavaScript              |
# 2. Herramientas y Entornos de Desarrollo (IDEs)

• **Componentes básicos:** Para programar en Python se requiere un *intérprete* (traductor), un **IDE** (entorno para escribir el código) y **paquetes** (conjuntos de funciones pre-armadas).

• **Jupyter Notebook:** Es una aplicación cliente-servidor que permite crear documentos JSON con **celdas** de código, texto (Markdown), fórmulas matemáticas y multimedia. Sus archivos tienen extensión **.ipynb**.

• **Google Colab:** Es un servicio de Google Research basado en Jupyter que no requiere instalación local. Se ejecuta en máquinas virtuales en la nube con recursos como **12 GB de RAM y 50 GB de disco**.

• **Otras IDEs:** Existen opciones como Anaconda (y su versión ligera Miniconda), Spyder, Visual Studio Code y PyCharm.

# 3. Variables

nombre que se usa para guardar un valor y poder usarlo después. Una variable es como una caja con etiqueta:  

* la etiqueta es el nombre
* lo que hay dentro es el valor

```python
edad = 25

# edad → nombre de la variable
# = → asignación
# 25 → valor guardado
# Ahora Python recuerda que edad vale 25.
```

Ahora Python recuerda que edad vale 25.
## Tipos de variables

```python
nombre = "Ana"      # texto (str)
altura = 1.65       # decimal (float)
activo = True       # booleano (bool)
edad = 25                   # entero (int)

numero_complejo = 2 + 3j    # número complejo (complex)
hobbies = ["leer", "correr"]        # lista (list)
coordenadas = (10.5, 20.3)          # tupla (tuple)
numeros_unicos = {1, 2, 3}          # conjunto (set)
persona = {                          # diccionario (dict)
    "nombre": "Ana",
    "edad": 25
}
rango = range(5)             # rango (range)
dato_vacio = None            # nulo / vacío (NoneType)
```

## Reglas Simples para Variables

✔ Empiezan con *letra* o *_*  
✔ No usan espacios  
✔ No pueden ser palabras reservadas (if, for, while)

```python
total_ventas = 100 # ✔ bien

2edad = 20      ❌ # mal
total ventas = 5 ❌ # mal

# EJEMPLO
producto1 = 56
producto2 = 52
total = producto1 + producto2
print(total)
```

## Operadores en Python

```python
a = 10
b = 5

# OPERADORES DE COMPARACION
print(a = = b)   # False     Igual a  
print(a ! = b)   # True      Diferente de
print(a > b)    # True      Mayor que
print(a < b)    # False     Menor que
print(a >= 10)  # True      Mayor o igual
print(b <= 5)   # True      Menor o igual

# Comparación con textos (strings)
print("ana" = = "ana")   # True
print("ana" ! = "Ana")   # True (mayúsculas importan)

# Comparación con variables
edad = 18
if edad >= 18:
    print("Eres mayor de edad")
    
# OPERADORES DE ASIGNACIÓN EN PYTHON

x = 10      # Asigna el valor 10 a la variable x
x += 5      # Suma 5 al valor actual de x (x = x + 5)
x -= 3      # Resta 3 al valor actual de x (x = x - 3)
x *= 2      # Multiplica x por 2 (x = x * 2)
x /= 4      # Divide x entre 4 (x = x / 4)
x //= 2     # Divide x entre 2 y toma solo la parte entera (x = x // 2)
x %= 3      # Guarda el residuo de dividir x entre 3 (x = x % 3)
x **= 2     # Eleva x al cuadrado (x = x ** 2)

# OPERADORES DE IDENTIDAD

# Sirven para saber si dos variables apuntan al mismo objeto en memoria.
a = [1, 2, 3]
b = a
c = [1, 2, 3]

a is b        # Es el mismo objeto          True → mismo objeto
a is c        # Es el mismo objeto          False → distinto objeto
a is not c    # No es el mismo objeto       True  

# OPERADORES DE PERTENENCIA

# Sirven para saber si un elemento está dentro de una colección (lista, tupla, string, set, diccionario).

lista = [10, 20, 30]
texto = "python"

10 in lista        # Está dentro                True → pertenece
40 not in lista    # No está dentro             True → no pertenece
"py" in texto     #  Está dentro                True → substring
```

## 🌀 Importante

En Python, una variable puede representar un **objeto**, y ese objeto tiene:  

* **Atributos** → información que tiene
* **Métodos** → acciones o operaciones que puede hacer
* Se accede a ambos usando el punto `.`

 ![[Pasted image 20260302123835.png]]

| Elemento                      | Tipo     | Cómo se usa                    | Qué hace                 |
| ----------------------------- | -------- | ------------------------------ | ------------------------ |
| `modelo.n_estimators`         | Atributo | `modelo.n_estimators`          | Número de árboles        |
| `modelo.feature_importances_` | Atributo | `modelo.feature_importances_`  | Importancia de variables |
| `modelo.fit()`                | Método   | `modelo.fit(X_train, y_train)` | Entrena el modelo        |
| `modelo.predict()`            | Método   | `modelo.predict(X_test)`       | Predice clases           |
| `modelo.score()`              | Método   | `modelo.score(X_test, y_test)` | Calcula accuracy         |
Memoriza primero los strings, listas y diccionarios, porque los usarás siempre. Cuando trabajes en Machine Learning, los métodos más importantes son:
* mini resumen de los más importantes para uso diario:
 * str `upper(), lower(), strip(), split(), replace(), join()`
  * list  `append(), extend(), insert(), remove(), pop(), sort(), reverse(), copy()`
  * dict  `get(), update(), pop(), clear(), copy()`
  * set `add(), remove(), discard(), union(), intersection(), difference()`
* Muchos atributos en Python empiezan y terminan con `__` (atributos internos). En la práctica, la mayoría de tu trabajo diario usa métodos, y los atributos se usan más cuando trabajas con clases propias.
# 4. Tipos de Datos y Mutabilidad

• **Datos Simples:** Incluyen **enteros (int)**, **decimales (float)**, **booleanos (bool)** y **texto (str)**.

• **Datos Estructurados:** Los más usados son las **listas (list)**, **tuplas (tuple)** y **diccionarios (dict)**.

• **Mutabilidad:** Las listas son **mutables** (pueden cambiar tras su creación), mientras que las tuplas son **inmutables** (no permiten reasignación de elementos). Los diccionarios tienen valores mutables pero claves inmutables.

# 5. Operadores y Estructuras de Control

• **Operadores:** Permiten realizar operaciones matemáticas (**aritméticos**), lógicas (**de comparación**) o de asignación.

• **Estructuras de Ciclos:** El ciclo **FOR** repite tareas una cantidad fija de veces, mientras que el ciclo **WHILE** repite una secuencia mientras se cumpla una condición.

• **Estructuras de Selección:** La sentencia **IF** (junto con `elif` y `else`) permite ejecutar diferentes bloques de código según se cumplan o no ciertas condiciones.

# 6. Funciones 

• **Propósito:** Sirven para organizar el código repetitivo de forma profesional.

• **Sintaxis:** Se definen con la palabra clave **def**, tienen un nombre, pueden recibir **argumentos** (variables de entrada) y devuelven un **valor de retorno** (salida) mediante `return`.

--------------------------------------------------------------------------------

# Objetos

Una clase **es como un molde o plano** que define cómo son los objetos: qué atributos (propiedades) tienen y qué métodos (acciones) pueden hacer.

Una **instancia** de una clase es un objeto concreto creado a partir de ese molde. 🌀 La clase es el plano, la instancia es la casa construida.

## Estructura de un Objeto

Resumen paso a paso:
* Definir la clase → `class Nombre:`
* Agregar atributos → dentro de `__init__` con `self.atributo = valor`
* Agregar métodos → funciones dentro de la clase
* Crear objeto → objeto = Clase(valores)
* Usar atributos y métodos → `objeto.atributo y objeto.metodo()`
___
* `__init__` constructor, Se ejecuta al crear un objeto y sirve para inicializar atributos. **sirve para darle al objeto su información inicial.**
  * Permite que cada objeto tenga información diferente desde el principio.
  * Evita tener que asignar atributos después de crear el objeto
* `Parametros` es una variable que le pasas a una función para que pueda usarla dentro de su código.
    * `def sumar(a, b)`:  # a y b son parámetros
* `self.` hace referencia al objeto que estás creando
  * `self.atributo1`el dato que pertenece al objeto
  * Es el propio objeto, dentro de la clase.
  * 💡 Piensa en self como “este objeto” dentro de la clase
  * Permite que cada objeto tenga sus propios datos y use sus propios métodos
  * Siempre debe ser el primer parámetro en los métodos de la clase

```python
class Persona:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad
    def saludar(self):
        print(f'mi nombre es {self.nombre} y mi edad {self.edad}')

# crear objetos
persona1 = Persona('ana',25)
persona1.saludar()# ejecutar metodos
print(persona1.nombre) # acceder a los atributos
print(persona1.edad)
```
# Glosario de Términos Importantes

• **Algoritmo:** Secuencia de pasos que lleva a un resultado determinado.
• **Asignación:** Proceso de vincular un valor a una variable usando el símbolo `=`.
• **Atributo:** Propiedad que caracteriza a un objeto o dato.
• **Argumentos:** Variables de entrada que recibe una función para procesar.
• **Celdas:** Bloques que componen un Notebook; pueden ser de **Código** (ejecutable) o de **Markdown** (texto con formato).
• **Expresión:** Combinación de operadores y operandos que producen un valor nuevo.
• **IDE (Integrated Development Environment):** Aplicación de software donde los programadores desarrollan código.
• **Interpretado:** Lenguaje que ejecuta instrucciones línea por línea a través de un programa intérprete.
• **Kernel:** Programa que se ejecuta en segundo plano en los Notebooks, procesa el código de las celdas y devuelve los resultados.
• **Markdown:** Lenguaje de marcado que permite dar formato de texto (encabezados, listas, tablas) dentro de Jupyter.
• **Método:** Función asociada a un objeto que representa una acción que este puede realizar.
• **Mutable:** Objeto que permite modificar sus valores después de haber sido creado.
• **Open Source (Código Abierto):** Software cuyo código es accesible para que cualquiera pueda verlo, modificarlo y distribuirlo.
• **Puntero:** Herramienta que conecta una variable con su valor respectivo en memoria.