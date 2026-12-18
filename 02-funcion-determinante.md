---
titulo: "La función determinante"
curso: "Álgebra lineal avanzada"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La función determinante

*Para medir el volumen de una caja no hace falta una fórmula: basta saber tres cosas. Si se alarga una arista al doble, el volumen se duplica; si una arista es suma de dos, el volumen se reparte; y si dos aristas coinciden, la caja se aplasta y no tiene volumen. Este capítulo toma esas tres propiedades como definición del determinante y demuestra que solo una función las cumple. De ahí salen la fórmula de Leibniz, el determinante del producto y el determinante de un operador lineal (*linear operator*), que no depende de la base.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Formas multilineales y alternadas

En [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html) el determinante se calculó con cofactores y se usó. Aquí se pregunta qué es: qué propiedades lo caracterizan, de modo que no haga falta ninguna fórmula para definirlo. La guía es el volumen de una caja de aristas $\mathbf a_1,\mathbf a_2,\mathbf a_3$. Si una arista se alarga al doble, el volumen se duplica; si una arista es una suma $\mathbf u+\mathbf u'$, la caja se parte en dos cuyos volúmenes suman; si dos aristas coinciden, la caja es plana y su volumen es cero.

Una matriz $A\in M_n(\mathbb K)$ se lee como la lista de sus $n$ columnas $\mathbf a_1,\dots,\mathbf a_n\in\mathbb K^n$, y se escribe $D(\mathbf a_1,\dots,\mathbf a_n)$ para una función $D\colon M_n(\mathbb K)\to\mathbb K$.

**Definición 2.1** (forma multilineal). Una función $D\colon M_n(\mathbb K)\to\mathbb K$ es una **forma multilineal** (*multilinear form*, aquí $n$-lineal en las columnas) si es lineal en cada columna cuando las demás se mantienen fijas:

$$
D(\dots,\mathbf u+c\mathbf v,\dots)=D(\dots,\mathbf u,\dots)+c\,D(\dots,\mathbf v,\dots).
$$

Dos ejemplos en $2\times2$: $D(A)=a_{11}a_{22}$ es multilineal (lineal en cada columna), y la traza no lo es, porque $\operatorname{tr}$ no cambia como $c\cdot\operatorname{tr}$ al escalar una sola columna. «Multilineal» no es «lineal»: una forma multilineal cumple $D(cA)=c^nD(A)$, no $cD(A)$.

**Definición 2.2** (forma alternada). Una forma multilineal $D$ es **alternada** (*alternating*) si vale $0$ siempre que dos columnas son iguales: $D(\dots,\mathbf u,\dots,\mathbf u,\dots)=0$.

La forma $a_{11}a_{22}$ no es alternada (en $\begin{pmatrix}1&1\\1&1\end{pmatrix}$ vale $1$), pero $D(A)=a_{11}a_{22}-a_{12}a_{21}$ sí: es lineal en cada columna y, con columnas iguales, $a_{11}=a_{12}$ y $a_{21}=a_{22}$ la hacen cero. Es el área con signo del paralelogramo de las columnas.

**Proposición 2.3** (consecuencias de ser alternada). Sea $D$ multilineal alternada. (a) Intercambiar dos columnas cambia el signo de $D$. (b) Sumar a una columna un múltiplo de otra no cambia $D$. (c) Si las columnas son linealmente dependientes, $D=0$.

La idea: con columnas iguales se anula, y de ahí, por linealidad, salen las tres reglas de eliminación.

**Demostración · [Proposición 2.3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-propiedades).** (a) Con las demás columnas fijas, $0=D(\mathbf u+\mathbf v,\mathbf u+\mathbf v)=D(\mathbf u,\mathbf u)+D(\mathbf u,\mathbf v)+D(\mathbf v,\mathbf u)+D(\mathbf v,\mathbf v)=D(\mathbf u,\mathbf v)+D(\mathbf v,\mathbf u)$. (b) $D(\dots,\mathbf a_j+c\mathbf a_k,\dots,\mathbf a_k,\dots)=D(\dots,\mathbf a_j,\dots,\mathbf a_k,\dots)+c\,D(\dots,\mathbf a_k,\dots,\mathbf a_k,\dots)$, y el último término es cero. (c) Si $\mathbf a_k=\sum_{j\ne k}c_j\mathbf a_j$, la linealidad en la columna $k$ da $D=\sum_{j\ne k}c_j\,D(\dots,\mathbf a_j,\dots,\mathbf a_j,\dots)=0$. $\blacksquare$

∎

*Diagrama: **Las tres propiedades en un paralelogramo.** Con columnas $\mathbf u$ y $\mathbf v$: alargar $\mathbf u$ al doble duplica el área; deslizar $\mathbf u$ en la dirección de $\mathbf v$ (sumarle un múltiplo de $\mathbf v$) no la cambia; y con $\mathbf u=\mathbf v$ el paralelogramo se aplasta en un segmento de área cero.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-1))

*Diagrama: **Tres operaciones con columnas, tres efectos.** Intercambiar dos columnas multiplica $D$ por $-1$; multiplicar una columna por $c$ multiplica $D$ por $c$; sumarle a una columna un múltiplo de otra no cambia $D$. Con ellas se calculará el determinante de cualquier matriz.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-2))

> **Laboratorio interactivo: Multilineal y alternada: mueve una columna y mira el volumen cambiar en forma lineal; iguala dos columnas y mira el volumen caer a cero**
>
> Dos columnas $\mathbf u$ (arrastrable) y $\mathbf v$ de $2\times2$ y un segundo vector $\mathbf u'$. El laboratorio (la ventana se ensancha si los vectores son grandes) dibuja los paralelogramos de $(\mathbf u,\mathbf v)$, $(\mathbf u',\mathbf v)$ y $(\mathbf u+\mathbf u',\mathbf v)$ y sus áreas con signo: la tercera es la suma de las otras dos. El deslizador $c$ escala $\mathbf u$ y el área escala igual; «igualar» pone $\mathbf u=\mathbf v$ y el área cae a cero.
>
> Arrastra u, u′ y v (coordenadas enteras) o escribe sus coordenadas; la ventana se ensancha si el dibujo no cabe. El área con signo es D(a, b) = a₁b₂ − a₂b₁: positiva si b queda a la izquierda de a. «Igualar u a v» aplasta el paralelogramo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-lab-2

## Permutaciones y su signo

Si $D$ es multilineal, calcular $D(A)$ obliga a mirar las columnas una por una, y en cada una a elegir una fila: aparecen funciones de $\{1,\dots,n\}$ en sí mismo. Las que importan son las que no repiten filas.

**Definición 2.4** (permutación y signo). Una **permutación** (*permutation*) de $\{1,\dots,n\}$ es una biyección $\sigma$ de ese conjunto en sí mismo; el conjunto de las $n!$ permutaciones es $S_n$. Una **inversión** (*inversion*) de $\sigma$ es un par $i<j$ con $\sigma(i)>\sigma(j)$. El **signo** (*sign*) de $\sigma$ es $\operatorname{sgn}\sigma=(-1)^{\text{número de inversiones}}\in\{1,-1\}$; es **par** si vale $1$ e **impar** si vale $-1$.

**Convención del capítulo.** Una permutación se escribe «en una línea», como la lista de sus imágenes: $\sigma=(\sigma(1)\ \sigma(2)\ \cdots\ \sigma(n))$. Así se rotulan también las figuras y los laboratorios; no se usa la notación de ciclos, y la transposición que intercambia solo $k$ y $\ell$ se escribe $\tau_{k\ell}$. Se dibuja con flechas: una fila superior $1,\dots,n$, una inferior con las mismas posiciones y una flecha de $i$ a $\sigma(i)$. Cada inversión es un cruce de flechas. La permutación $\sigma=(2\ 3\ 1)$ (es decir, $\sigma(1)=2$, $\sigma(2)=3$, $\sigma(3)=1$) tiene las inversiones $(1,3)$ y $(2,3)$: signo $+1$.

**Teorema 2.5** (el signo es multiplicativo). Para $\sigma,\tau\in S_n$, $\operatorname{sgn}(\sigma\tau)=\operatorname{sgn}\sigma\,\operatorname{sgn}\tau$. En particular, una **transposición** (*transposition*), $\tau_{k\ell}$, que intercambia $k$ y $\ell$ y deja fijos los demás, tiene signo $-1$ y $\operatorname{sgn}\sigma^{-1}=\operatorname{sgn}\sigma$.

La idea: el signo se puede calcular como un producto sobre todos los pares, que se reordena al componer.

**Demostración · [Teorema 2.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-signo-producto).** Sea $s(\sigma)=\prod_{i<j}\dfrac{\sigma(j)-\sigma(i)}{j-i}$. Cada par $\{a,b\}$ aparece una vez en el numerador, con signo según su orden, y en el denominador está el producto de todas las diferencias positivas, así que $s(\sigma)=\pm1$, y el signo es $-1$ elevado al número de pares invertidos: $s(\sigma)=\operatorname{sgn}\sigma$. Ahora, $s(\sigma\tau)=\prod_{i<j}\dfrac{\sigma(\tau j)-\sigma(\tau i)}{\tau j-\tau i}\cdot\prod_{i<j}\dfrac{\tau j-\tau i}{j-i}$. El segundo factor es $s(\tau)$. El primero recorre cada par $\{\tau i,\tau j\}$ una vez, y el cociente no cambia si se intercambian los dos elementos del par, de modo que vale $s(\sigma)$. Una transposición $\tau_{k\ell}$ con $k<\ell$ tiene $2(\ell-k)-1$ inversiones, que son impares. Y $\operatorname{sgn}\sigma\operatorname{sgn}\sigma^{-1}=\operatorname{sgn}(\mathrm{id})=1$. $\blacksquare$

∎

*Diagrama: **Las seis permutaciones de tres elementos.** Cada una con sus flechas, sus cruces y su signo: la identidad y los dos giros de tres elementos son pares, y las tres transposiciones son impares. Tres y tres: la mitad de las $n!$ permutaciones son pares.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-3))

> **Laboratorio interactivo: El signo por cruces: dibuja una permutación como flechas entre dos filas, cuenta los cruces y mira que la paridad no depende de cómo la desenredes**
>
> Elige una permutación de $5$ elementos (al azar con semilla; se rotula en una línea, $\sigma=(\sigma(1)\ \dots\ \sigma(5))$). Cada clic intercambia dos elementos vecinos de la fila inferior y cambia el número de cruces en $\pm1$, de modo que el signo se invierte en cada paso. El botón «desenredar» la devuelve a la identidad de dos maneras distintas (con intercambios de vecinos y con intercambios cualesquiera): el número de pasos difiere, la paridad no.
>
> Cada intercambio de dos vecinos cambia el número de cruces en 1, así que cambia el signo. La permutación se rotula en una línea: σ = (σ(1) … σ(5)). Pulsa los botones ⇄ de debajo de la fila inferior para desenredar a tu manera, o deja que lo hagan los botones automáticos.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-lab-3

## Existencia y unicidad de la función determinante, con demostración

Ahora el resultado central. Las tres propiedades (multilineal, alternada y $D(I)=1$) parecen pocas, y sin embargo lo deciden todo: hay una función que las cumple y no hay más.

**Teorema 2.6** (existencia y unicidad del determinante). (a) Existe una función $\det\colon M_n(\mathbb K)\to\mathbb K$ multilineal en las columnas, alternada y con $\det I=1$. (b) Toda forma $D$ multilineal alternada cumple $D(A)=D(I)\cdot\det A$. En particular $\det$ es la única con las tres propiedades, y vale

$$
\det A=\sum_{\sigma\in S_n}\operatorname{sgn}\sigma\;a_{\sigma(1)1}\,a_{\sigma(2)2}\cdots a_{\sigma(n)n}.
$$

La idea: al escribir cada columna en la base canónica, $D$ se vuelve una suma de términos $D(\mathbf e_{f(1)},\dots,\mathbf e_{f(n)})$; la alternancia mata los que repiten un vector, y los que quedan son permutaciones de $I$, que valen $\pm D(I)$.

**Demostración · [Teorema 2.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-unicidad).** (b) Sea $D$ multilineal alternada. La columna $j$ es $\mathbf a_j=\sum_{i}a_{ij}\mathbf e_i$. Desarrollando con la multilinealidad, columna por columna,

$$
D(A)=\sum_{f}a_{f(1)1}\cdots a_{f(n)n}\,D(\mathbf e_{f(1)},\dots,\mathbf e_{f(n)}),
$$

donde $f$ recorre todas las funciones de $\{1,\dots,n\}$ en sí mismo. Si $f$ repite un valor, dos columnas son iguales y $D(\dots)=0$. Quedan las $f=\sigma$ biyectivas. Toda permutación $\sigma$ es un producto de $k$ transposiciones (basta ordenar la lista $\sigma(1),\dots,\sigma(n)$ intercambiando dos entradas a la vez, como al ordenar una baraja: esos intercambios, en orden inverso, arman a $\sigma$ desde la identidad), y $\operatorname{sgn}\sigma=(-1)^k$ por el [Teorema 2.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-signo-producto); para pasar de $I$ a la matriz de columnas $\mathbf e_{\sigma(1)},\dots,\mathbf e_{\sigma(n)}$ se intercambian $k$ veces dos columnas, y cada intercambio cambia el signo ([Proposición 2.3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-propiedades)): $D(\mathbf e_{\sigma(1)},\dots,\mathbf e_{\sigma(n)})=\operatorname{sgn}\sigma\,D(I)$. Esto es la fórmula con $D(I)$ como factor, y prueba (b) y la unicidad cuando $D(I)=1$.

(a) Se toma esa fórmula como definición. Es multilineal: cada término es lineal en cada columna, porque la columna $j$ aparece una sola vez, como $a_{\sigma(j)j}$. Es alternada: si las columnas $k$ y $\ell$ son iguales, sea $\tau=\tau_{k\ell}$. La función $\sigma\mapsto\sigma\tau$ intercambia las permutaciones pares con las impares. En el término de $\sigma\tau$ las columnas $k$ y $\ell$ aportan $a_{\sigma(\ell)k}\,a_{\sigma(k)\ell}$, que por ser iguales esas columnas es $a_{\sigma(\ell)\ell}\,a_{\sigma(k)k}$, lo mismo que aportan en el de $\sigma$. Los dos términos tienen los mismos factores y signos opuestos: se cancelan por pares. Y en $I$ solo sobrevive $\sigma=\mathrm{id}$, con valor $1$. $\blacksquare$

∎

*Diagrama: **Cómo se construye la prueba de unicidad.** De las tres propiedades a la fórmula, en cuatro pasos: desarrollar por multilinealidad, descartar las funciones que repiten un vector (alternada), reconocer las permutaciones, e intercambiar columnas hasta llegar a $I$ (el signo). Lo que queda no deja libertad: solo el valor $D(I)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-4))

La unicidad tiene una consecuencia práctica: el valor está forzado, y se puede calcular reduciendo la matriz con las tres operaciones de columna, cuyo efecto se conoce, hasta llegar a la identidad o a una columna nula. Para $A=\begin{pmatrix}0&2\\3&1\end{pmatrix}$: intercambiar las columnas cambia el signo y da $\begin{pmatrix}2&0\\1&3\end{pmatrix}$; sacar el factor $2$ de la primera columna y $3$ de la segunda multiplica por $2\cdot3$ y deja $\begin{pmatrix}1&0\\\tfrac12&1\end{pmatrix}$; y restar a la primera columna $\tfrac12$ de la segunda deja $I$. Luego $\det A=-(2\cdot3)\cdot1=-6$, que coincide con $0\cdot1-2\cdot3$.

> **Laboratorio interactivo: Unicidad por construcción: a partir de las tres propiedades, reduce cualquier matriz a la identidad y mira el valor que queda obligado**
>
> Elige una matriz $3\times3$ de enteros (por defecto, la matriz de referencia, de determinante $7$). Cada paso aplica una operación de columna (intercambiar, dividir por un escalar o restar un múltiplo) y la lectura anota el factor que $\det$ queda obligado a llevar; el paralelepípedo de las columnas se va convirtiendo en el cubo unidad. Si aparece una columna nula, $\det=0$.
>
> Cada paso aplica una operación de columna. Las tres propiedades dicen qué le pasa al determinante: intercambiar cambia el signo, escalar una columna escala el determinante y sumar un múltiplo de otra columna no lo cambia. Arrastra en vacío para girar la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-lab-4

## La fórmula de Leibniz

La fórmula de la demostración es la de Leibniz, y suele escribirse por filas.

**Teorema 2.7** (fórmula de Leibniz)

$$
\det A=\sum_{\sigma\in S_n}\operatorname{sgn}\sigma\;a_{1\sigma(1)}\,a_{2\sigma(2)}\cdots a_{n\sigma(n)}.
$$

Además $\det A^{\mathsf T}=\det A$, y el determinante de una matriz triangular es el producto de su diagonal.

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-leibniz).** En la fórmula del [Teorema 2.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-unicidad) se cambia $\sigma$ por $\sigma^{-1}$: los factores $a_{\sigma(j)j}$ son los $a_{i\sigma^{-1}(i)}$ reordenados, y $\operatorname{sgn}\sigma^{-1}=\operatorname{sgn}\sigma$ ([Teorema 2.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-signo-producto)). Esa es la forma por filas, y es la fórmula de $A^{\mathsf T}$ por columnas, así que $\det A^{\mathsf T}=\det A$. En una triangular superior, un término no nulo exige $\sigma(i)\ge i$ para todo $i$, y como $\sigma$ es biyectiva (la suma de los $\sigma(i)$ es la de los $i$) eso obliga a $\sigma=\mathrm{id}$; la inferior es igual con $\le$. $\blacksquare$

∎

Como $\det A^{\mathsf T}=\det A$, el determinante también es multilineal y alternado en las **filas**, y las operaciones de fila tienen los mismos efectos que las de columna. Con $n=2$ son dos términos, $a_{11}a_{22}-a_{12}a_{21}$; con $n=3$, seis, que es la regla de Sarrus.

**Ejemplo 2.8** (la matriz de referencia). Con $A_0=\begin{pmatrix}1&1&1\\2&-1&1\\1&2&-1\end{pmatrix}$, los seis términos, con cada $\sigma$ en una línea, son: la identidad $(1\,2\,3)$, $+(1)(-1)(-1)=+1$; $(2\,1\,3)$, $-(1)(2)(-1)=+2$; $(1\,3\,2)$, $-(1)(1)(2)=-2$; $(2\,3\,1)$, $+(1)(1)(1)=+1$; $(3\,1\,2)$, $+(1)(2)(2)=+4$; y $(3\,2\,1)$, $-(1)(-1)(1)=+1$. Suman $1+2-2+1+4+1=7=\det A_0$. Cada término toma una casilla por fila y por columna, como torres de ajedrez que no se atacan.

*Diagrama: **Los seis términos de $A_0$.** Cada recuadro marca con un círculo las tres casillas que elige una permutación, con su signo y el valor del producto. Se suman: el determinante es $7$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-5))

> **Laboratorio interactivo: Los n! términos: para una matriz 3×3, enciende cada permutación y mira su término y su signo en la suma**
>
> Escribe una matriz $3\times3$ o elige una. Enciende cada una de las seis permutaciones (o todas) y mira qué casillas elige, el signo y el valor del término, y cómo la suma acumulada va hacia el determinante. Con una matriz triangular solo un término es distinto de cero.
>
> Cada permutación elige una casilla por fila y por columna (como torres que no se atacan), con el signo de la permutación. Enciende o apaga cada una y mira cómo la suma se acerca al determinante.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-lab-1

La fórmula tiene un precio. El número de términos es $n!$: $6$ para $n=3$, $3\,628\,800$ para $n=10$ y unos $2{,}4\cdot10^{18}$ para $n=20$. La eliminación con las operaciones de columna o de fila usa del orden de $n^3$ operaciones. Leibniz sirve para demostrar, no para calcular.

*Diagrama: **Factorial contra cubo.** Los logaritmos decimales de $n!$ y de $n^3$ para $n=2,\dots,12$: el número de términos de Leibniz crece mucho más rápido que el trabajo de la eliminación.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-6))

### Práctica (en la terminal): Leibniz frente a la eliminación

Vas a programar la fórmula de Leibniz con `itertools.permutations`, a compararla con `np.linalg.det` y a medir cuánto tarda cada una al crecer $n$. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `leibniz.py` dentro de `algebra-lineal-avanzada`.

```
"""La formula de Leibniz con itertools.permutations, frente a np.linalg.det.

Uso: python leibniz.py
"""
import time
from itertools import permutations
from math import factorial

import numpy as np

def signo(p):
    """Signo de la permutacion p (tupla de 0..n-1): (-1)^(numero de inversiones)."""
    inv = sum(1 for i in range(len(p)) for j in range(i + 1, len(p)) if p[i] > p[j])
    return -1 if inv % 2 else 1

def leibniz(A):
    n = len(A)
    total = 0.0
    for p in permutations(range(n)):
        termino = signo(p)
        for i in range(n):
            termino *= A[i][p[i]]
        total += termino
    return total

A0 = [[1, 1, 1], [2, -1, 1], [1, 2, -1]]  # la matriz de referencia: det = 7
print("A0: Leibniz =", leibniz(A0), "  np.linalg.det =", round(np.linalg.det(np.array(A0, dtype=float)), 6))

rng = np.random.default_rng(2026)
print("\n n   n!        Leibniz (s)   np.linalg.det (s)   diferencia")
for n in range(2, 10):
    M = rng.integers(-3, 4, size=(n, n)).astype(float)
    t0 = time.perf_counter()
    d1 = leibniz(M.tolist())
    t1 = time.perf_counter()
    d2 = np.linalg.det(M)
    t2 = time.perf_counter()
    print(f"{n:2d} {factorial(n):8d} {t1 - t0:12.5f} {t2 - t1:16.7f} {abs(d1 - d2):12.2e}")
```

2. Córrelo:

```
# Windows
python leibniz.py

# macOS y Linux
python3 leibniz.py
```

En esta máquina, la salida fue (los tiempos cambian de una máquina a otra):

```
A0: Leibniz = 7.0   np.linalg.det = 7.0

 n   n!        Leibniz (s)   np.linalg.det (s)   diferencia
 2        2      0.00002        0.0000309     8.88e-16
 3        6      0.00002        0.0000120     1.78e-15
 4       24      0.00005        0.0000108     0.00e+00
 5      120      0.00027        0.0000109     0.00e+00
 6      720      0.00200        0.0000113     5.68e-14
 7     5040      0.01677        0.0000320     7.39e-13
 8    40320      0.16622        0.0000743     7.28e-12
 9   362880      1.76608        0.0000471     4.66e-10
```

**Qué observar:** los dos métodos coinciden (la diferencia es de redondeo) y dan $7$ para la matriz de referencia. El tiempo de Leibniz se multiplica por un número parecido a $n$ al pasar de $n-1$ a $n$, como $n!$: de $n=8$ a $n=9$ pasa de $0{,}17$ a $1{,}8$ segundos. La eliminación de `np.linalg.det` sigue en microsegundos. Por eso el determinante se calcula con eliminación y la fórmula de Leibniz se reserva para demostrar.

## det(AB) = det(A)·det(B) desde la unicidad

El producto de matrices parece no tener nada que ver con la definición del determinante. Y sin embargo la unicidad lo resuelve en cuatro líneas, sin cofactores ni matrices elementales.

**Teorema 2.9** (el determinante del producto). Para $A,B\in M_n(\mathbb K)$, $\det(AB)=\det A\cdot\det B$.

La idea: con $A$ fija, $B\mapsto\det(AB)$ cumple las tres propiedades de un determinante, salvo la normalización; la unicidad dice que es $\det(A)\cdot\det B$.

**Demostración · [Teorema 2.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-producto).** Fija $A$ y define $D(B)=\det(AB)$. Las columnas de $AB$ son $A\mathbf b_1,\dots,A\mathbf b_n$. $D$ es multilineal en las columnas de $B$, porque $\mathbf b_j\mapsto A\mathbf b_j$ es lineal y $\det$ es multilineal. Es alternada: si $\mathbf b_k=\mathbf b_\ell$, entonces $A\mathbf b_k=A\mathbf b_\ell$ y $\det(AB)=0$. Por la parte (b) del [Teorema 2.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-unicidad), $D(B)=D(I)\det B=\det(AI)\det B=\det A\,\det B$. $\blacksquare$

∎

**Corolario 2.10** (determinante e invertibilidad). $A$ es invertible si y solo si $\det A\ne0$, y entonces $\det A^{-1}=1/\det A$. Además $\det(A^k)=(\det A)^k$ y $\det(cA)=c^n\det A$.

**Demostración · [Corolario 2.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-invertible).** Si $A$ es invertible, $\det A\det A^{-1}=\det I=1$, luego $\det A\ne0$. Si no lo es, sus columnas son dependientes y $\det A=0$ por la [Proposición 2.3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-propiedades). Las otras son consecuencias del producto y de la multilinealidad en $n$ columnas. $\blacksquare$

∎

**Ejemplo 2.11** (las matrices de referencia). Con $A_1=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ ($\det3$) y la cizalla $S_h=\begin{pmatrix}1&1\\0&1\end{pmatrix}$ ($\det1$), el producto es $A_1S_h=\begin{pmatrix}2&3\\1&3\end{pmatrix}$ con $\det=6-3=3=3\cdot1$. La casita, de área $5$, pasa por $A_1$ a un área de $15=5\cdot3$, y la cizalla (que preserva áreas) la deja en $15$.

*Diagrama: **Componer multiplica los factores de área.** La casita, de área $5$, bajo $A_1$ (factor $3$) y luego $S_h$ (factor $1$): el área final es $5\cdot3\cdot1=15$, que es $5\cdot\det(S_hA_1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-7))

Hay una trampa clásica: $\det(A+B)\ne\det A+\det B$ en general. Con $B=-A$ y $A=I_2$ se tiene $\det(A+B)=0$ y $\det A+\det B=2$. El determinante respeta productos y no sumas.

## El determinante de un operador lineal no depende de la base

Sea $T\colon V\to V$ un operador lineal (*linear operator*: una transformación lineal de un espacio en sí mismo) sobre un espacio de dimensión finita. Un determinante «de $T$» debería ser un número de $T$ y no de la tabla de números que lo representa en una base.

**Definición 2.12** (determinante de un operador). El **determinante** de $T\colon V\to V$ es $\det T=\det[T]_{\mathcal B}$ para cualquier base $\mathcal B$ de $V$.

**Proposición 2.13** (no depende de la base). Si $\mathcal B$ y $\mathcal B'$ son bases de $V$, $\det[T]_{\mathcal B}=\det[T]_{\mathcal B'}$. Además $\det(S\circ T)=\det S\det T$, $\det T\ne0$ si y solo si $T$ es un isomorfismo, y $\det(cT)=c^n\det T$.

**Demostración · [Proposición 2.13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-bien-definido).** Por el [cambio de base](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html), $[T]_{\mathcal B'}=P^{-1}[T]_{\mathcal B}P$, y por el [Teorema 2.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-producto), $\det(P^{-1}AP)=\det P^{-1}\det A\det P=\det A$. Las otras salen de que $[S\circ T]=[S][T]$ y del [Corolario 2.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-invertible). $\blacksquare$

∎

Geométricamente, $\det T$ es el factor por el que $T$ multiplica los volúmenes (con signo: el negativo indica que invierte la orientación), y ese factor no puede depender de qué base se use para medirlos.

**Ejemplo 2.14** (operadores de espacios de matrices y de polinomios). (a) En $M_2(\mathbb R)$ con la base $E_{11},E_{21},E_{12},E_{22}$, el operador $X\mapsto A_1X$ actúa sobre cada columna de $X$ con $A_1$: su matriz es $\begin{pmatrix}A_1&O\\O&A_1\end{pmatrix}$ y su determinante es $3\cdot3=9$. (b) $X\mapsto X^{\mathsf T}$ deja fijos $E_{11}$ y $E_{22}$ e intercambia $E_{12}$ con $E_{21}$: es una transposición, de determinante $-1$. (c) La derivada $D$ en $\mathcal P_3$ tiene una columna nula: $\det D=0$ y no es isomorfismo, y el desplazamiento $p(x)\mapsto p(x+1)$ en $\mathcal P_2$ tiene matriz triangular con unos en la diagonal: $\det=1$.

*Diagrama: **Un número, tres matrices.** El mismo operador $A_1$ en tres bases: la canónica, $\{(2,1),(1,1)\}$ y la de autovectores $\{(1,1),(1,-1)\}$. Las matrices son distintas y el determinante es $3$ en las tres.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-8))

> **Laboratorio interactivo: Independiente de la base: elige un operador y dos bases y mira que las matrices difieren y el determinante es el mismo**
>
> Elige un operador de $\mathbb R^2$ (su matriz en la base canónica) y dos bases (la segunda, también con sus cuatro entradas). El laboratorio calcula las dos matrices con fracciones exactas, compara los dos determinantes y dibuja el paralelogramo de cada base y su imagen: la razón entre sus áreas es la misma, $\lvert\det T\rvert$, con cualquier base.
>
> Cada base define una unidad de área (su paralelogramo). El operador multiplica esas áreas por el mismo número, |det T|, pero escribe distinto su matriz. Arrastra los dos puntos naranja, o escribe las entradas de la base 2: son sus vectores (coordenadas enteras).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-lab-5

## Adjunta y regla de Cramer como consecuencias

Dos de los resultados clásicos de los determinantes salen de las propiedades de este capítulo sin más cuentas. Su cálculo práctico, con cofactores y menores, está en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html).

**Teorema 2.15** (regla de Cramer). Si $\det A\ne0$, la solución de $A\mathbf x=\mathbf b$ es $x_j=\dfrac{\det A_j}{\det A}$, donde $A_j$ es $A$ con la columna $j$ sustituida por $\mathbf b$.

**Demostración · [Teorema 2.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-cramer).** Como $\mathbf b=\sum_kx_k\mathbf a_k$, la linealidad en la columna $j$ da $\det A_j=\sum_kx_k\det(\mathbf a_1,\dots,\mathbf a_k,\dots,\mathbf a_n)$, con $\mathbf a_k$ en la posición $j$. Para $k\ne j$ ese determinante tiene dos columnas iguales y vale $0$; para $k=j$ vale $\det A$. Luego $\det A_j=x_j\det A$. $\blacksquare$

∎

Con $A_0$ y $\mathbf b=(3,2,2)$, los tres determinantes $\det A_j$ valen $7$ y la solución es $(1,1,1)$. El mismo argumento, con $\mathbf b=\mathbf e_k$, calcula la inversa: la columna $k$ de $A^{-1}$ tiene como entrada $i$ al número $\det A_i(\mathbf e_k)/\det A$, donde $A_i(\mathbf e_k)$ es $A$ con la columna $i$ sustituida por $\mathbf e_k$. Ese determinante es el cofactor $C_{ki}$ de $A$, y se obtiene el siguiente resultado.

**Corolario 2.16** (la adjunta). Si $\det A\ne0$, $A^{-1}=\dfrac1{\det A}\operatorname{adj}A$, donde $\operatorname{adj}A$ (la **adjunta**, *adjugate*) tiene como entrada $(i,k)$ el cofactor $C_{ki}$. La igualdad $A\operatorname{adj}A=\det A\cdot I$ vale también si $\det A=0$.

La demostración del último caso (con $\det A=0$) se hace por cofactores y está en Álgebra lineal; para $A_0$, $\operatorname{adj}A_0=\begin{pmatrix}-1&3&2\\3&-2&1\\5&-1&-3\end{pmatrix}$ y $A_0^{-1}=\tfrac17\operatorname{adj}A_0$.

*Diagrama: **Una línea de tiempo.** El determinante nació antes que las matrices: Seki en Japón (1683) y Leibniz (1693) lo hallaron resolviendo sistemas; Cramer publicó su regla en 1750; Vandermonde (1771) lo estudió como función; Gauss (1801) puso el nombre; y en 1812 Binet y Cauchy probaron que el determinante del producto es el producto.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-9))

> **En la práctica.** **El log-determinante en estadística.** La densidad de una normal multivariante con covarianza $\Sigma$ contiene $\det\Sigma$ en el denominador, y su logaritmo es $-\tfrac12\bigl(k\log2\pi+\log\det\Sigma+(\mathbf x-\boldsymbol\mu)^{\mathsf T}\Sigma^{-1}(\mathbf x-\boldsymbol\mu)\bigr)$. Calcular $\det\Sigma$ y luego su logaritmo falla en la práctica: el determinante es un producto de muchos factores y sale del rango de los números de coma flotante. Con $0{,}1\,I_{400}$, `np.linalg.det` devuelve `0.0` (el valor real es $10^{-400}$) y con $10\,I_{400}$ devuelve `inf`. `numpy.linalg.slogdet` devuelve el signo y el logaritmo del valor absoluto, calculados a partir de una factorización (la eliminación del [capítulo 3 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html)) sin salir del rango: en el ejemplo, $-921{,}03$ y $921{,}03$, que son $\pm400\ln10$. Por eso las bibliotecas de estadística trabajan siempre con el logaritmo del determinante (con `slogdet`, una factorización de Cholesky o los autovalores) y, por la misma razón, nadie calcula un determinante con la fórmula de Leibniz.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Decide si $D(A)=a_{11}a_{22}$ y $D(A)=a_{11}a_{22}-a_{12}a_{21}$ son multilineales y alternadas en las columnas de una matriz $2\times2$.

**Pista.** Para la alternancia, prueba con dos columnas iguales, como $\begin{pmatrix}1&1\\1&1\end{pmatrix}$.

**Solución.** Las dos son multilineales (cada término tiene un factor de cada columna). La primera no es alternada: vale $1$ en $\begin{pmatrix}1&1\\1&1\end{pmatrix}$. La segunda sí: con $\mathbf a_1=\mathbf a_2$ resulta $a_{11}a_{21}-a_{11}a_{21}=0$.

**Ejercicio 2.2** ★☆☆. Calcula el signo de la permutación $\sigma=(3\ 1\ 4\ 2)$ (en una línea; es decir, $\sigma(1)=3$, $\sigma(2)=1$, $\sigma(3)=4$, $\sigma(4)=2$) contando inversiones.

**Pista.** Cuenta los pares $i<j$ con $\sigma(i)>\sigma(j)$.

**Solución.** Las inversiones son $(1,2)$ (3>1), $(1,4)$ (3>2) y $(3,4)$ (4>2): son $3$, impar, y $\operatorname{sgn}\sigma=-1$.

**Ejercicio 2.3** ★★☆. Con la fórmula de Leibniz, calcula $\det\begin{pmatrix}2&0&1\\1&3&2\\0&1&1\end{pmatrix}$ y di cuáles de los seis términos son cero.

**Pista.** Un término es cero si elige una casilla nula; las casillas nulas son $(1,2)$ y $(3,1)$.

**Solución.** Con cada $\sigma$ en una línea: la identidad $(1\,2\,3)$ da $+2\cdot3\cdot1=6$; $(1\,3\,2)$, la transposición de $2$ y $3$, da $-2\cdot2\cdot1=-4$; $(3\,1\,2)$ (que elige $a_{13},a_{21},a_{32}$) da $+1\cdot1\cdot1=1$. Suma: $6-4+1=3$. Los otros tres, $(2\,1\,3)$, $(2\,3\,1)$ y $(3\,2\,1)$, eligen $a_{12}=0$ o $a_{31}=0$ y valen cero.

**Ejercicio 2.4** ★★☆. Calcula $\det\begin{pmatrix}0&2\\3&1\end{pmatrix}$ usando solo las tres operaciones con columnas, anotando el efecto de cada una.

**Pista.** Intercambia las columnas, saca factores y resta para llegar a la identidad.

**Solución.** Intercambiar: factor $-1$ y matriz $\begin{pmatrix}2&0\\1&3\end{pmatrix}$. Dividir la columna 1 entre $2$ y la 2 entre $3$: $\det=-1\cdot2\cdot3\cdot\det\begin{pmatrix}1&0\\\tfrac12&1\end{pmatrix}$. Restar $\tfrac12$ de la segunda columna a la primera: $I$, de determinante $1$. Resultado: $-6$.

**Ejercicio 2.5** ★★☆. Sea $D$ una forma $3$-lineal alternada sobre $\mathbb R^3$ con $D(I)=5$. Calcula $D(A_0)$ y $D(2A_0)$.

**Pista.** Usa la parte (b) del [Teorema 2.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-unicidad) y $\det A_0=7$.

**Solución.** $D(A_0)=D(I)\det A_0=5\cdot7=35$ y $D(2A_0)=5\det(2A_0)=5\cdot2^3\cdot7=280$.

**Ejercicio 2.6** ★★☆. Si $A$ es $3\times3$ con $\det A=7$, calcula $\det(2A)$, $\det(A^{-1})$, $\det(A^3)$ y $\det(A^{\mathsf T}A)$.

**Pista.** Usa el [Corolario 2.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-invertible), $\det A^{\mathsf T}=\det A$ y el producto.

**Solución.** $\det(2A)=8\cdot7=56$, $\det A^{-1}=\tfrac17$, $\det A^3=343$ y $\det(A^{\mathsf T}A)=49$.

**Ejercicio 2.7** ★★★. Demuestra que $\det(P^{-1}AP)=\det A$ y que si $A$ es una matriz ortogonal ($A^{\mathsf T}A=I$), entonces $\det A=\pm1$.

**Pista.** En la segunda parte, $\det A^{\mathsf T}=\det A$ y el determinante del producto.

**Solución.** $\det(P^{-1}AP)=\det P^{-1}\det A\det P=\det A$. Y $1=\det I=\det(A^{\mathsf T}A)=(\det A)^2$, luego $\det A=\pm1$.

**Ejercicio 2.8** ★★★. Halla el determinante de los operadores $X\mapsto A_1X$ y $X\mapsto X^{\mathsf T}$ de $M_2(\mathbb R)$ y explica por qué el primero es $(\det A_1)^2$.

**Pista.** En la base $E_{11},E_{21},E_{12},E_{22}$, $A_1X$ actúa por separado sobre cada columna de $X$.

**Solución.** Para $X\mapsto A_1X$, la matriz es diagonal por bloques $\operatorname{diag}(A_1,A_1)$ y $\det=3\cdot3=9$. Para $X\mapsto X^{\mathsf T}$, la matriz es la identidad con las filas $2$ y $3$ intercambiadas: $\det=-1$.

## Con la IA

### Prompt para la IA: Revisar mi uso de las propiedades

```
Te paso una matriz $3\times3$ y mi cálculo de su determinante con operaciones de columna, anotando en cada paso qué propiedad usé (intercambiar, escalar, sumar un múltiplo). No me des el resultado: dime en cuál paso el factor está mal, y si algún paso cambia el determinante sin que yo lo haya anotado.
```

### Prompt para la IA: Permutaciones y signos

```
Dame diez permutaciones de $\{1,\dots,6\}$ y yo calculo su signo de dos maneras: contando inversiones y factorizando en ciclos. Corrígeme y, cuando las dos no coincidan, ayúdame a encontrar el error. Después pídeme que explique por qué la fórmula de Leibniz tiene $n!$ términos.
```

## La idea clave

Tres propiedades bastan para definir el determinante: ser lineal en cada columna, anularse cuando dos columnas coinciden y valer $1$ en la identidad. Existe una sola función así, y sale la fórmula de Leibniz con sus $n!$ términos. Como toda forma multilineal alternada es un múltiplo del determinante, el determinante del producto es el producto de los determinantes, y el determinante de un operador no depende de la base.

## Pruébate

### Pruébate

- **¿Qué tres propiedades definen el determinante?**
  Respuesta: Multilineal en las columnas, alternada (se anula con dos columnas iguales) y $\det I=1$.
- **¿Qué pasa con $D$ al intercambiar dos columnas?**
  Respuesta: Cambia de signo.
- **¿Cuántos términos tiene la fórmula de Leibniz y qué tienen en común?**
  Respuesta: $n!$; cada uno toma una casilla por fila y por columna, con el signo de la permutación.
- **¿Cuál es la clave para demostrar $\det(AB)=\det A\det B$?**
  Respuesta: Que $B\mapsto\det(AB)$ es multilineal alternada, y esas formas son múltiplos de $\det$.
- **¿Por qué $\det T$ está bien definido?**
  Respuesta: Porque las matrices de $T$ en dos bases son semejantes y $\det(P^{-1}AP)=\det A$.
- **¿Por qué no se calcula el determinante con la fórmula de Leibniz?**
  Respuesta: Porque cuesta $n!$ términos y la eliminación solo del orden de $n^3$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el álgebra exterior y por qué el determinante es la forma de volumen de $\Lambda^n V$?
   Pista: busca «exterior algebra determinant top exterior power».
2. ¿Qué es el determinante de Vandermonde y por qué su valor distinto de cero garantiza la interpolación polinomial?
   Pista: busca «Vandermonde determinant polynomial interpolation».
3. ¿Qué es el permanente de una matriz y por qué es tan difícil de calcular, si solo difiere del determinante en los signos?
   Pista: busca «permanent of a matrix computational complexity».
4. ¿Qué dice la fórmula de Cauchy-Binet para el determinante de un producto de matrices que no son cuadradas, y qué la hace una generalización de $\det(AB)=\det A\det B$?
   Pista: busca «Cauchy-Binet formula minors».
5. ¿Qué es el jacobiano de un cambio de variables y cómo aparece el determinante al integrar?
   Pista: busca «Jacobian determinant change of variables integral».

## Para saber más

### Para saber más

- [Determinant](https://en.wikipedia.org/wiki/Determinant) · definición axiomática, propiedades e historia, en inglés
- [Leibniz formula for determinants](https://en.wikipedia.org/wiki/Leibniz_formula_for_determinants) · la fórmula y su costo, en inglés
- [Parity of a permutation](https://en.wikipedia.org/wiki/Parity_of_a_permutation) · signo, inversiones y ciclos, en inglés
- [Alternating multilinear map](https://en.wikipedia.org/wiki/Alternating_multilinear_map) · formas alternadas y su relación con el determinante, en inglés
- [The determinant, de 3Blue1Brown](https://www.3blue1brown.com/lessons/determinant) · el determinante como factor de volumen, con animaciones, en inglés
- [numpy.linalg.slogdet](https://numpy.org/doc/stable/reference/generated/numpy.linalg.slogdet.html) · signo y logaritmo del determinante, en inglés
