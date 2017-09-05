# GingerCode especificación

### Versión actual

- **Current version: 0.0.1-draft**
- **[Wiki](https://github.com/GingerCode/gingercode.org/wiki/Especificación)**
- **[Open Discussions](https://github.com/GingerCode/gingercode.org/issues?q=label%3Aespecificacion)**

## El pseudolenguaje en detalle

### Comentarios

Los comentarios solo pueden ser en una línea y se traducen literalmente

```gingercode
// Esto es un comentario
// Esto es otro comentario distinto
```

### Sentencias

#### Definición

**Variables**

La definición es así:
```gingercode
definir @numero1 = 1
```
En js se traduce como:
```javascript
var numero1 = 1;
```



**Tipos de variables**

- Numéricas:
```gingercode
definir @numero = 1
```
- Texto:
```gingercode
definir @texto = "Hola mundo"
definir @otro_texto = 'Hola de nuevo'
```
- Listas/array/tuplas:
```gingercode
definir @lista = 1 y 2 y 3
definir @otra_lista = 1,2,3
```

- Diccionario/objetos/estructuras:
```gingercode
@lista_de_tags = "azul","verde","rojo"
@trabajador
	@nombre = "Yo mismo"
	@id = 123456
	@tags = @lista_de_tags
```

En js se traduce como:
```javascript
var numero = 1;
var texto = "Hola mundo";
var otro_texto = 'Hola de nuevo';
var lista = [1,2,3];
var otra_lista = [1,2,3];
lista_de_tags = ["azul","verde","rojo"];
trabajador = {
	nombre : "Yo mismo",
	id : 123456,
	tags : lista_de_tags
};
```

#### Condicionales

**If (si...)**

La definición es así `si {expresion}\n`:
```gingercode
si 1 > 0
	mostrar "A"
```
En js se traduce como:
```javascript
if(1 > 0){
	console.log("A");
}
```

**else (si no...)**

La definición es así `si no\n` y lógicamente debe ser precedida por una sentencia tipo `if`:
```gingercode
si 1 < 0
	mostrar "A"
si no
	mostrar "C"
```
En js se traduce como:
```javascript
if(1 < 0){
	console.log("A");
} else {
	console.log("C");
}
```

**else if (pero si...)**

La definición es así `pero si {expresion}\n` y lógicamente debe ser precedida por una sentencia tipo `if` y no necesariamente seguida de una expresión de tipo `else`:
```gingercode
si 1 > 0
	mostrar "A"
pero si 1<0
	mostrar "B"
si no
	mostrar "C"

```
En js se traduce como:
```javascript
if(1 > 0){
	console.log("A");
} else if(1<0){
	console.log("B");
} else {
	console.log("C");
}
```

#### Bucles

**for (repetir (contador))**

La definición es así `repetir {expresion:int} [veces]\n `:
```gingercode
@contador = 0
repetir 5
	@contador = @contador + 1
	mostrar @contador
```
En js se traduce como:
```javascript
contador = 0;
for(var $=0;$<5;$++){
	contador = contador + 1;
	console.log(contador);
}
```

**while (repetir si...)**

La definición es así `repetir si {expresion}\n `:
```gingercode
@contador = 5
repetir si @contador>0
	@contador = @contador - 1
	mostrar @contador
```
En js se traduce como:
```javascript
contador = 5;
while(contador>0){
	contador = contador - 1;
	console.log(contador);
}
```

**foreach (por cada)**

La definición es así `por cada @value en @values\n`:
```gingercode
@lista = 1, 2 y 3
por cada @cosa en @lista
	mostrar @cosa
```
En js se traduce como:
```javascript
lista = [1, 2,3];
for(cosa in lista){
	console.log(cosa);
}
```
	
#### Funciones


***

### Asiganciones

**Asignar valor a variable**

La definición es así:
```gingercode
@numero1 = 5
```
En js se traduce como:
```javascript
numero1 = 5;
```

***

### Operadores

#### Lógicos

#### Matemáticos


***

### Rutina de expresiones

- **Operandos:** Una variable, una propiedad, un numero o un string (`@aZ|@aZ@aZ|-?0-9|""|''`) 
- **Operadores:** Todos los lógicos y matemáticos

Una expresión consiste en la sucesión de operandos y operadores o un solo operando, o una llamada a procedimiento/función


***

### Utilidades

**Mostrar al usuario**

Actual igual que un [console.log()](https://developer.mozilla.org/es/docs/Web/API/Console/log)

```gingercode
mostrar "hola mundo"
```
En js se traduce como:
```javascript
console.log("hola mundo");
```

**Pedir información al usuario**

Actual igual que un [prompt()](https://www.w3schools.com/jsref/met_win_prompt.asp)

```gingercode
pedir @nombre
```
En js se traduce como:
```javascript
var nombre = window.prompt('nombre');
```

**Aleatorio, y otras extensiones...**

GingerCode puede extenderse fácilmente con funciones precargadas que facilitan la comprensión tecnica y reducen la barrera de entrada a ejercicios más avanzados. Veamos el siguiente ejemplo...
La definición es así:

```gingercode
definir @random_number = #aleatorio 100 y 10
```
En js se traduce como:
```javascript
var random_number = aleatorio(100,10);

// Funciones precargadas
function aleatorio(min,max){
	min = Math.ceil(min);
	max = Math.floor(max);
	return Math.floor(Math.random() * (max - min + 1)) + min;
}
```


***

### Limitaciones

**Sentencia precedida de tabulacion `\t+{sentencia}\n`:

El nivel de tabulación solo puede ser 0 o un nivel mayor o igual a la linea anterior

Si es un nivel mayor debe estar abierto algun tipo de bloque

Solo en el caso del objeto literal se limitan las sentencias posibles dentro del bloque a declaraciones de variables


**Otras**
1. No puede definirse variables vacías `definir @algo` o equivalentes `null` (`definir @algo = null`), `undefined` (`definir @algo = undefined`), etc...
2. Solo pueden usarse comillas dobles y simples para trabajar con cadenas de texto, [Template Strings](https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/template_strings) no esta soportado.
3. Solo se soportan los comentarios de este tipo (`//`), no se soporta ningún otro tipo (`#`) o multilinea (`/* */`)


```gingercode
Las sentencias pueden ser:
	[definir] @numero = {expresion}\n                                        // define una variable con su valor, se trataran todas como globales
	[definir] @persona\n                                                     // define un objeto literal, inicia un bloque
	[definir] @lista = {expresion} (y|,) {expresion} [(y|,) {expresion}]\n   // define una lista
	si {expresion}\n                                                         // if, inicia un bloque
	pero si {expresion}\n                                                    // elseif, requiere if, inicia un bloque
	si no\n                                                                  // else, requiere if, inicia un bloque, implica !elseif
	repetir {expresion:int} [veces]\n                                        // for(contador), inicia un bloque
	repetir si {expresion}\n                                                 // while, inicia un bloque
	por cada @value en @values\n                                             // foreach, mientras que @values sea una lista, @value toma secuancialmente cada valor de la misma
	[procedimiento] #multiplicar [@uno [(y|,) @dos]]\n                       // definición de funcion, inicia un bloque
	#multiplicar [{expresion} [(y|,) {expresion}]]                           // llamada a funcion (es valida como expresion pero no combinable)

Sentencia precedida de tabulacion:
  \t+{sentencia}\n
  El nivel de tabulación solo puede ser 0 o un nivel mayor o igual a la linea anterior
  Si es un nivel mayor debe estar abierto algun tipo de bloque
  Solo en el caso del objeto literal se limitan las sentencias posibles dentro del bloque a declaraciones de variables

Operadores:
	Logicos: Todos los operadores logicos pueden ir en su forma simbolica como en lenguaje natural, todos siguen la misma regla:
		>=
		es mayor o igual que
		mayor o igual que
		mayor o igual
	Matematicos: los operadores matematicos se usaran preferentemente en su forma simbolica, pero podran ser:
		-   | menos
		+   | mas
		*   | por       | multiplicado por
		/   | dividido  | dividido entre
		%   | resto     | resto entre

```