---
titulo: "El teorema de la descomposición prima y los operadores nilpotentes"
curso: "Álgebra lineal avanzada"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El teorema de la descomposición prima y los operadores nilpotentes

*Una empresa con áreas que no se hablan entre sí se estudia por separado: cada área, con sus reglas. Un operador también puede partir el espacio en piezas que no se mezclan, una por cada factor de su polinomio minimal. En cada pieza el operador es más simple: un escalar por la identidad más un nilpotente (*nilpotent*), algo que se apaga después de unos pasos. Este capítulo parte el espacio, separa lo diagonalizable de lo nilpotente y ordena lo nilpotente en cadenas; el siguiente termina el trabajo con la forma de Jordan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Sumas directas de subespacios invariantes y matrices por bloques

Una empresa grande tiene áreas que casi no se hablan: lo que pasa en ventas se queda en ventas, y lo de finanzas se queda en finanzas. Para entenderla no hace falta mirarla entera, basta estudiar cada área con sus propias reglas. Un operador lineal puede comportarse así: si el espacio se parte en subespacios $W_1,\dots,W_k$ y el operador manda cada $W_i$ dentro de sí mismo, entonces se estudia pieza por pieza. Recuerda del [capítulo 4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html) que un subespacio $W$ es **invariante** (*invariant subspace*) por $T$ si $T(W)\subseteq W$ ([Definición 4.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-invariante)).

**Teorema 5.1** (suma directa invariante y matriz por bloques). Sea $T\colon V\to V$ un operador en un espacio de dimensión finita y $V=W_1\oplus\cdots\oplus W_k$ con cada $W_i$ invariante por $T$. Si $\mathcal B_i$ es una base de $W_i$ y $\mathcal B$ es la unión ordenada de las $\mathcal B_i$, entonces $\mathcal B$ es base de $V$ y

$$
[T]_{\mathcal B}=\begin{pmatrix}B_1&&\\&\ddots&\\&&B_k\end{pmatrix},\qquad B_i=[T|_{W_i}]_{\mathcal B_i},
$$

una matriz **diagonal por bloques** (*block diagonal*). Además $p_T=p_{T|_{W_1}}\cdots p_{T|_{W_k}}$ y $m_T$ es el mínimo común múltiplo de los minimales $m_{T|_{W_i}}$. Recíprocamente, si en una base la matriz de $T$ es diagonal por bloques, los vectores de cada bloque generan subespacios invariantes cuya suma es directa y es todo $V$.

La idea: la columna de un vector de $W_i$ es la imagen de ese vector, que sigue en $W_i$, y por eso solo usa las coordenadas de $\mathcal B_i$; el resto de la columna es cero.

**Demostración · [Teorema 5.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-bloques).** La unión de bases de una suma directa es base de la suma ([capítulo 5 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html)). Si $\mathbf v\in\mathcal B_i$, entonces $T\mathbf v\in W_i$ es combinación de $\mathcal B_i$, y la columna de $\mathbf v$ en $[T]_{\mathcal B}$ tiene ceros fuera de las filas de $\mathcal B_i$: eso es la forma por bloques. El determinante de una matriz diagonal por bloques es el producto de los de sus bloques (en la fórmula de Leibniz, [Teorema 2.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-leibniz), cualquier permutación que mezcle bloques toma una entrada nula), y lo mismo vale para $\det(A-\lambda I)$: de ahí $p_T$. Para el minimal, $q(T)=O$ si y solo si $q(T|_{W_i})=O$ para todo $i$, es decir, si y solo si cada $m_{T|_{W_i}}$ divide a $q$ ([Definición 4.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-minimal)); y un polinomio que todos dividen es múltiplo del mínimo común múltiplo. El recíproco es la misma lectura de las columnas. $\blacksquare$

∎

**Ejemplo 5.2** (A₂ ya viene por bloques). Con $A_2=\begin{pmatrix}2&1&0\\0&2&0\\0&0&3\end{pmatrix}$, el espacio es $\mathbb R^3=\operatorname{gen}\{\mathbf e_1,\mathbf e_2\}\oplus\operatorname{gen}\{\mathbf e_3\}$ y los bloques son $\begin{pmatrix}2&1\\0&2\end{pmatrix}$ y $(3)$. El primero tiene minimal $(x-2)^2$ (no es $2I$) y el segundo $x-3$: el mínimo común múltiplo es $(x-2)^2(x-3)$, el minimal de $A_2$ del capítulo anterior.

Otras matrices esconden sus bloques. En la base canónica, $A_J=\begin{pmatrix}2&1&-1&1\\0&2&0&0\\0&0&2&1\\0&0&0&3\end{pmatrix}$ no parece por bloques: la última columna mezcla las dos partes. Pero $W_1=\operatorname{gen}\{\mathbf e_1,\mathbf e_2,\mathbf e_3\}$ y $W_2=\operatorname{gen}\{(0,0,1,1)\}$ son invariantes y suman $\mathbb R^4$; en la base $\mathbf e_1,\mathbf e_2,\mathbf e_3,(0,0,1,1)$ la matriz queda con un bloque de $3\times3$ y otro de $1\times1$. En cambio $\operatorname{gen}\{\mathbf e_4\}$ no es invariante: $A_J\mathbf e_4=(1,0,1,3)$ no es múltiplo de $\mathbf e_4$.

La forma por bloques sirve para calcular. Como el producto de matrices diagonales por bloques se hace bloque a bloque, $[T]_{\mathcal B}^k$ es la diagonal por bloques de las potencias $B_i^k$, y lo mismo pasa con cualquier polinomio en $T$: un problema de tamaño $n$ se parte en varios más chicos, cada uno con su propio autovalor.

*Diagrama: **Una matriz por bloques.** A la izquierda, $A_J$ en la base canónica, con dos entradas que mezclan las piezas; a la derecha, la misma transformación en una base adaptada: los ceros fuera de los bloques dicen que $A$ manda cada pieza en sí misma.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-1))

> **Laboratorio interactivo: Bloques: elige una matriz y mira cómo, en la base adecuada, se parte en bloques que no se mezclan**
>
> Elige una de las tres matrices y cambia las columnas de $P$ (o usa las bases propuestas). Se muestra $B=P^{-1}AP$ con los bloques pintados y, debajo, los subespacios que se separan. Prueba la base de núcleos de $A_J$ y la base torcida.
>
> Cambia las entradas de P, o prueba las bases propuestas. Los bloques de la diagonal se pintan de dos colores; una entrada distinta de cero fuera de los bloques se pinta de rojo: ahí los subespacios todavía se mezclan.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-lab-1

Queda una pregunta: ¿dónde están los $W_i$? La respuesta la da el polinomio minimal.

## El teorema de la descomposición prima, con demostración

Los números enteros se parten en factores primos: $12=2^2\cdot3$. Los polinomios también, en factores **irreducibles** (los que no se descomponen en polinomios de menor grado), y por eso el teorema se llama **de la descomposición prima** (*primary decomposition theorem*). Sobre $\mathbb C$ los irreducibles son los $x-\lambda$. Por [Teorema 4.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-minimal-raices), el minimal $m_T$ tiene las mismas raíces que el característico, así que sus factores dicen cuáles son los autovalores y con qué exponente. El teorema parte el espacio con esos factores.

**Teorema 5.3** (descomposición prima). Sea $T\colon V\to V$ un operador en un espacio de dimensión finita sobre $\mathbb K$, con minimal $m_T=p_1^{e_1}\cdots p_k^{e_k}$, donde los $p_i$ son polinomios mónicos irreducibles distintos. Sea $W_i=\ker p_i(T)^{e_i}$. Entonces:

(a) $V=W_1\oplus\cdots\oplus W_k$;

(b) cada $W_i$ es invariante por $T$;

(c) el minimal de $T|_{W_i}$ es $p_i^{e_i}$.

La idea: el cociente $f_i=m_T/p_i^{e_i}$ anula a todos los $W_j$ con $j\ne i$, y como los $f_i$ no tienen factor común se pueden combinar para dar la identidad; así cada vector se reparte entre las piezas.

**Demostración · [Teorema 5.3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-prima).** Sea $f_i=m_T/p_i^{e_i}$. Cada $p_i$ divide a todos los $f_j$ con $j\neq i$ pero no a $f_i$, luego los $f_i$ no tienen factor irreducible común y su máximo común divisor es $1$. Por la identidad de Bézout para polinomios (se demuestra en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/temario.html)), existen polinomios $g_i$ con $g_1f_1+\cdots+g_kf_k=1$. Sea $E_i=g_i(T)f_i(T)$. Como $p\mapsto p(T)$ conserva sumas y productos ([Proposición 4.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-evaluar)), se tiene $E_1+\cdots+E_k=I$. Si $i\ne j$, $m_T$ divide a $f_if_j$ (cada $p_l^{e_l}$ divide a $f_i$ o a $f_j$), así que $E_iE_j=O$; luego $E_i=E_i\sum_jE_j=E_i^2$.

Primero, $\operatorname{Im}E_i\subseteq W_i$, porque $p_i(T)^{e_i}E_i=g_i(T)\,m_T(T)=O$. Segundo, si $\mathbf v\in W_i$ y $j\ne i$, entonces $p_i^{e_i}$ divide a $f_j$ y $E_j\mathbf v=\mathbf 0$; así $\mathbf v=\sum_jE_j\mathbf v=E_i\mathbf v$. Por eso $W_i=\operatorname{Im}E_i$.

(a) Todo $\mathbf v=\sum_iE_i\mathbf v$ con $E_i\mathbf v\in W_i$. Si $\sum_i\mathbf w_i=\mathbf 0$ con $\mathbf w_i\in W_i$, se aplica $E_j$: como $\mathbf w_i=E_i\mathbf w_i$ y $E_jE_i=O$ para $i\neq j$, queda $\mathbf w_j=\mathbf 0$. La suma es directa.

(b) $T$ conmuta con todo polinomio en $T$, así que $p_i(T)^{e_i}(T\mathbf v)=T\,p_i(T)^{e_i}\mathbf v=\mathbf 0$ si $\mathbf v\in W_i$.

(c) $p_i^{e_i}$ anula a $W_i$, luego el minimal de $T|_{W_i}$ es $p_i^{d}$ con $d\le e_i$. Si fuera $d<e_i$, el polinomio $p_i^{d}\prod_{j\ne i}p_j^{e_j}$ anularía a $V$ (en cada $W_j$ actúa un factor que lo anula), y tendría grado menor que $m_T$: absurdo. $\blacksquare$

∎

**Ejemplo 5.4** (la descomposición de A_J). El minimal de $A_J$ es $(x-2)^2(x-3)$, así que $W_1=\ker(A_J-2I)^2$ y $W_2=\ker(A_J-3I)$. Con $f_1=x-3$, $f_2=(x-2)^2$, $g_1=-(x-1)$ y $g_2=1$ se verifica $-(x-1)(x-3)+(x-2)^2=1$. Las proyecciones son $E_2=(A_J-2I)^2=\begin{pmatrix}0&0&0&0\\0&0&0&0\\0&0&0&1\\0&0&0&1\end{pmatrix}$ y $E_1=I-E_2$: la imagen de $E_2$ es $\operatorname{gen}\{(0,0,1,1)\}$ y su núcleo es $\{x_4=0\}=\operatorname{gen}\{\mathbf e_1,\mathbf e_2,\mathbf e_3\}$. Las dimensiones son $3$ y $1$, y suman $4$.

*Diagrama: **Un factor, una pieza.** Cada factor del minimal de $A_J$ da un subespacio; sus dimensiones (3 y 1) son las multiplicidades en el polinomio característico.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-2))

*Diagrama: **La demostración en cuatro pasos.** Factorizar, combinar los cocientes con Bézout, construir las proyecciones $E_i$ y leer la suma directa. Abajo, los números del ejemplo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-3))

Un caso extremo muestra qué no hace el teorema: si el minimal tiene un solo factor, la descomposición no parte nada. Con $A_3=\begin{pmatrix}1&1&0\\-1&3&0\\0&0&2\end{pmatrix}$, el característico es $(2-\lambda)^3$ y el minimal $(x-2)^2$ (porque $N=A_3-2I$ cumple $N\ne O$ y $N^2=O$): hay una sola pieza, $W=\ker(A_3-2I)^2=\mathbb R^3$. Todo el trabajo queda en entender el nilpotente $N$, y eso es lo que hacen las dos últimas secciones.

Los $W_i$ llevan un nombre propio cuando el factor es lineal. Un vector de $\ker(A-\lambda I)^k$ que no es autovector es «casi» un autovector: $A_J\mathbf e_2$ no es múltiplo de $\mathbf e_2$, pero $(A_J-2I)\mathbf e_2=\mathbf e_1$ y $(A_J-2I)\mathbf e_1=\mathbf 0$.

**Corolario 5.5** (dimensión de las piezas). Si $m_T=\prod(x-\lambda_i)^{e_i}$, el subespacio $W_i=\ker(T-\lambda_iI)^{e_i}$, llamado **subespacio propio generalizado** (*generalized eigenspace*), tiene dimensión $m_a(\lambda_i)$ y contiene al subespacio propio $E_{\lambda_i}$. Además $\ker(T-\lambda_iI)^k=W_i$ para todo $k\ge e_i$.

**Demostración · [Corolario 5.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-dim-prima).** En $W_i$ el minimal de $T|_{W_i}$ es $(x-\lambda_i)^{e_i}$ y solo tiene la raíz $\lambda_i$; por [Teorema 4.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-minimal-raices), también el característico: $p_{T|_{W_i}}=(\lambda_i-\lambda)^{\dim W_i}$. Por [Teorema 5.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-bloques), el exponente de $(\lambda_i-\lambda)$ en $p_T$ es $\dim W_i$, es decir, $m_a(\lambda_i)$. Si $T\mathbf v=\lambda_i\mathbf v$, entonces $(T-\lambda_i)^{e_i}\mathbf v=\mathbf 0$: $E_{\lambda_i}\subseteq W_i$. Y para $k\ge e_i$, $(T-\lambda_i)^k$ anula a $W_i$ y es inyectivo en los demás $W_j$ (allí $T-\lambda_i$ es invertible), así que su núcleo es $W_i$. $\blacksquare$

∎

Sobre $\mathbb R$ puede haber factores irreducibles de grado $2$: la rotación $R_{\pi/2}$ tiene minimal $x^2+1$, y su única pieza es todo $\mathbb R^2$. Por eso la forma de Jordan del siguiente capítulo se enuncia sobre $\mathbb C$.

> **Laboratorio interactivo: Núcleos de los factores: factoriza el polinomio minimal y mira el núcleo de cada factor como un subespacio que A respeta**
>
> Elige una matriz (o escribe la tuya) y sube $k$. La gráfica muestra $\dim\ker(A-\lambda I)^k$ para cada autovalor: sube y se aplana en la multiplicidad algebraica. La barra de abajo suma las piezas, y la lectura da una base de cada $W$ y comprueba que $A$ no la saca de $W$.
>
> La gráfica muestra dim ker(A − λI)ᵏ contra k, una línea por autovalor: sube mientras el núcleo crece y se aplana cuando llega a la pieza completa. La barra de abajo suma esas piezas finales: llenan todo el espacio.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-lab-2

## Parte diagonalizable más parte nilpotente

Cada pieza es un escalar más algo que se apaga. En $W_i$, el operador $T-\lambda_i I$ elevado a $e_i$ da cero: una matriz con esa propiedad se llama **nilpotente** (*nilpotent*), y la sección siguiente la estudia con calma. Juntas, las piezas escriben $A$ como una suma de dos partes que no se estorban.

**Teorema 5.6** (A = D + N). Sea $A\in M_n(\mathbb K)$ con polinomio característico producto de factores lineales (siempre ocurre sobre $\mathbb C$). Existen matrices $D$ y $N$ con $A=D+N$, $D$ diagonalizable, $N$ nilpotente y $DN=ND$. Son únicas, y las dos son polinomios en $A$.

La idea: $D$ multiplica cada pieza $W_i$ por su autovalor $\lambda_i$, y $N=A-D$ es lo que sobra.

**Demostración · [Teorema 5.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-d-mas-n).** Con las $E_i$ de la demostración anterior, sea $D=\sum_i\lambda_iE_i$. En $W_i$ se tiene $E_i=I$ y $E_j=O$ ($j\ne i$), así que $D$ multiplica por $\lambda_i$ en $W_i$: una base adaptada a la suma directa la diagonaliza. Sea $N=A-D$; en $W_i$ actúa como $A-\lambda_iI$, y $(A-\lambda_iI)^{e_i}=O$ allí. Con $e=\max e_i$ y $\mathbf v=\sum E_i\mathbf v$, $N^e\mathbf v=\sum N^eE_i\mathbf v=\mathbf 0$. Como $D$ y $N$ son polinomios en $A$ (las $E_i$ lo son), conmutan.

Unicidad. Si $A=D'+N'$ es otra descomposición, $D'$ y $N'$ conmutan con $A$ (por ejemplo, $D'A=D'D'+D'N'=AD'$), luego con todo polinomio en $A$, en particular con $D$ y $N$. Entonces $D-D'=N'-N$. El lado derecho es nilpotente: si $N^e=N'^{e}=O$, en el binomio de $(N'-N)^{2e}$ cada término tiene $N'$ o $N$ elevado a un exponente $\ge e$. El lado izquierdo es diagonalizable: los autoespacios de $D$ son invariantes por $D'$ (conmutan), y $D'$ restringida a cada uno es diagonalizable, porque su minimal divide al de $D'$, de raíces simples ([Teorema 4.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-diag-minimal)); eligiendo bases propias de $D'$ en cada autoespacio de $D$ se obtiene una base que diagonaliza a las dos. Una matriz diagonalizable y nilpotente es $O$ (sus autovalores son $0$), de modo que $D=D'$ y $N=N'$. $\blacksquare$

∎

**Ejemplo 5.7** (la descomposición de A₂ y de A_J). Para $A_2$: $D=\operatorname{diag}(2,2,3)$ y $N$ con un solo $1$ en la posición $(1,2)$; $DN=ND=2N$. Para $A_J$, con $D=2E_1+3E_2=2I+(A_J-2I)^2$:

$$
D=\begin{pmatrix}2&0&0&0\\0&2&0&0\\0&0&2&1\\0&0&0&3\end{pmatrix},\qquad N=A_J-D=\begin{pmatrix}0&1&-1&1\\0&0&0&0\\0&0&0&0\\0&0&0&0\end{pmatrix},
$$

con $N^2=O$ y $DN=ND=2N$.

*Diagrama: **Dos partes.** $A_J$ es la suma de una parte que se diagonaliza y una parte que se apaga; las dos conmutan.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-4))

Como conmutan, vale el binomio: $A^k=\sum_{j}\binom kjD^{k-j}N^j$, y solo sobreviven los términos con $j<q$, donde $q$ es el índice de $N$. Con $A_2$: $A_2^k$ tiene $2^k$ en la diagonal, $k\,2^{k-1}$ en la posición $(1,2)$ y $3^k$ abajo; para $k=10$, $\begin{pmatrix}1024&5120&0\\0&1024&0\\0&0&59049\end{pmatrix}$. Esto adelanta lo que el [capítulo 6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html) hace en general ([Proposición 6.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-exponencial)).

> **Laboratorio interactivo: Diagonal más nilpotente: separa A = D + N y mira que D y N conmutan y que las potencias de N se apagan**
>
> Elige una matriz (o escribe una de autovalores enteros). El laboratorio calcula $D$ y $N$ con la descomposición prima y comprueba $A=D+N$ y $DN=ND$. Sube $k$ y mira $N^k$: las barras dan su rango, que baja hasta $0$.
>
> A = D + N se calcula con la descomposición prima: D multiplica por λ en cada pieza y N = A − D es lo que sobra. Sube k y mira cómo se va vaciando Nᵏ; las barras dan su rango.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-lab-3

### Práctica (en la terminal): Descomposición prima con SymPy

Vas a calcular con SymPy los núcleos $\ker(A_J-2I)^2$ y $\ker(A_J-3I)$, las proyecciones $E_1$ y $E_2$, y la separación $A_J=D+N$. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `prima.py` dentro de `algebra-lineal-avanzada`.

```
"""Descomposición prima de A_J con SymPy: núcleos, proyecciones, D y N.

Uso: python prima.py
"""
import sympy as sp

A = sp.Matrix([[2, 1, -1, 1], [0, 2, 0, 0], [0, 0, 2, 1], [0, 0, 0, 3]])
I = sp.eye(4)
x = sp.symbols("x")

print("característico:", sp.factor(A.charpoly(x).as_expr()))
W1 = ((A - 2 * I) ** 2).nullspace()
W2 = (A - 3 * I).nullspace()
print("dim ker (A-2I)^2 =", len(W1), "   dim ker (A-3I) =", len(W2))

E2 = (A - 2 * I) ** 2  # proyección sobre ker (A-3I)
E1 = I - E2            # proyección sobre ker (A-2I)^2
Z = sp.zeros(4, 4)
print("E1 + E2 = I:", E1 + E2 == I, "  E1*E2 = 0:", E1 * E2 == Z, "  E2*E2 = E2:", E2 * E2 == E2)

D = 2 * E1 + 3 * E2    # multiplica por 2 en W1 y por 3 en W2
N = A - D
print("D =", D.tolist())
print("N =", N.tolist())
print("D*N == N*D:", D * N == N * D, "   N**2 == 0:", N ** 2 == Z, "   N == 0:", N == Z)
print("D es diagonalizable:", D.is_diagonalizable())
```

2. Córrelo:

```
# Windows
python prima.py

# macOS y Linux
python3 prima.py
```

En esta máquina, la salida fue:

```
característico: (x - 3)*(x - 2)**3
dim ker (A-2I)^2 = 3    dim ker (A-3I) = 1
E1 + E2 = I: True   E1*E2 = 0: True   E2*E2 = E2: True
D = [[2, 0, 0, 0], [0, 2, 0, 0], [0, 0, 2, 1], [0, 0, 0, 3]]
N = [[0, 1, -1, 1], [0, 0, 0, 0], [0, 0, 0, 0], [0, 0, 0, 0]]
D*N == N*D: True    N**2 == 0: True    N == 0: False
D es diagonalizable: True
```

**Qué observar:** las dimensiones $3$ y $1$ suman $4$ y coinciden con las multiplicidades de $2$ y de $3$ en el característico. Las $E_i$ son proyecciones que suman $I$ y se anulan entre sí. $D$ es diagonalizable aunque no sea diagonal, $N\neq O$ pero $N^2=O$, y $DN=ND$. Cambia `A` por `sp.diag(2, 2, 3)` y los tamaños de `I` y `Z` a $3$: $N$ sale $O$, porque una matriz diagonalizable no tiene parte nilpotente.

## Operadores nilpotentes y su índice

**Definición 5.8** (nilpotente e índice). Un operador $N\colon V\to V$ (o una matriz cuadrada) es **nilpotente** (*nilpotent*) si $N^q=O$ para algún $q\ge1$. El menor $q$ con $N^q=O$ es su **índice** (*index of nilpotency*): $N^q=O$ y $N^{q-1}\ne O$.

**Ejemplo 5.9** (tres nilpotentes). La derivada $D$ en $\mathcal P_3$ lo es: derivar cuatro veces un polinomio de grado $\le3$ da $0$, pero $D^3(x^3)=6\ne0$; el índice es $4$. La matriz $N=\begin{pmatrix}0&1&0&0\\0&0&1&-1\\0&0&0&0\\0&0&0&0\end{pmatrix}$ tiene rangos $4,2,1,0$ para $N^0,N,N^2,N^3$: su índice es $3$. Y toda matriz triangular superior con ceros en la diagonal lo es. Contraejemplos: $I$ y cualquier matriz con un autovalor distinto de $0$.

Los ejemplos más a mano son las matrices triangulares con ceros en la diagonal, y se pueden reconocer sin calcular potencias.

**Proposición 5.10** (triangular estricta implica nilpotente). Si $N\in M_n(\mathbb K)$ es triangular superior con ceros en la diagonal, entonces $N^n=O$.

**Demostración · [Proposición 5.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-triangular-estricta).** Sea $V_j=\operatorname{gen}\{\mathbf e_1,\dots,\mathbf e_j\}$, con $V_0=\{\mathbf 0\}$. La columna $j$ de $N$ solo tiene entradas en las filas $1,\dots,j-1$, así que $N\mathbf e_j\in V_{j-1}$ y $N(V_j)\subseteq V_{j-1}$. Aplicando $N$ $n$ veces, $N^n(V_n)\subseteq V_0=\{\mathbf 0\}$. $\blacksquare$

∎

El índice no puede ser enorme: las potencias de $N$ vacían el espacio capa por capa.

**Proposición 5.11** (las capas de núcleos). Si $N$ es nilpotente de índice $q$ en un espacio $V$ de dimensión $n$, entonces

$$
\{\mathbf 0\}=\ker N^0\subsetneq\ker N\subsetneq\ker N^2\subsetneq\cdots\subsetneq\ker N^q=V.
$$

En particular $q\le n$ y $N^n=O$.

**Demostración · [Proposición 5.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-capas).** Siempre $\ker N^k\subseteq\ker N^{k+1}$. Si $\ker N^k=\ker N^{k+1}$ y $\mathbf v\in\ker N^{k+2}$, entonces $N\mathbf v\in\ker N^{k+1}=\ker N^k$, luego $\mathbf v\in\ker N^{k+1}$: la cadena de núcleos, una vez que se repite, se queda quieta. Como termina en $\ker N^q=V$ y no antes (porque $N^{q-1}\ne O$), todas las inclusiones hasta $q$ son estrictas, y cada una sube la dimensión al menos $1$. Así $q\le n$. $\blacksquare$

∎

*Diagrama: **Las capas.** Para la $N$ del curso: $\ker N$ (dimensión 2) dentro de $\ker N^2$ (3) dentro de $\ker N^3=\mathbb R^4$. A la derecha, los rangos de las potencias y el índice.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-5))

**Teorema 5.12** (cuándo una matriz es nilpotente). Para $N\in M_n(\mathbb C)$ son equivalentes: (a) $N$ es nilpotente; (b) $0$ es su único autovalor; (c) $p_N(\lambda)=(-\lambda)^n$; (d) $N^n=O$.

**Demostración · [Teorema 5.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-nilp-equiv).** (a)$\Rightarrow$(b): si $N\mathbf v=\lambda\mathbf v$ con $\mathbf v\ne\mathbf 0$, entonces $\mathbf 0=N^q\mathbf v=\lambda^q\mathbf v$ y $\lambda=0$. (b)$\Rightarrow$(c): sobre $\mathbb C$ el característico es producto de factores $\lambda-\lambda_i$ con $\lambda_i$ autovalores. (c)$\Rightarrow$(d): Cayley–Hamilton ([Teorema 4.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-cayley-hamilton)) da $(-N)^n=O$. (d)$\Rightarrow$(a): es la definición. $\blacksquare$

∎

*Diagrama: **Cuatro caras de lo mismo.** El ciclo de implicaciones del teorema, con la razón de cada flecha.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-6))

> **Laboratorio interactivo: Índice de nilpotencia: aplica N una y otra vez a vectores de R⁴ y mira cuántos pasos tarda cada uno en llegar a cero**
>
> Elige una matriz y un vector $\mathbf v$ (o uno al azar). Las barras cuentan los pasos hasta $\mathbf 0$ de $\mathbf e_1,\dots,\mathbf e_4$ y de $\mathbf v$; la más alta de la base canónica es el índice. Prueba la matriz que no es nilpotente.
>
> Cada barra cuenta cuántas veces hay que aplicar N a ese vector hasta llegar a 0. La barra más alta de e₁, …, e₄ es el índice de N: aplicar N tantas veces apaga todo el espacio.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-lab-4

> **En la práctica.** **Grafos acíclicos y matrices nilpotentes.** Un orquestador de tareas (Make, los flujos de datos de Airflow o de dbt) guarda las dependencias como un grafo dirigido sin ciclos. Su matriz de adyacencia $M$, con $M_{ij}=1$ si la tarea $j$ depende de la $i$, es nilpotente: $(M^k)_{ij}$ cuenta los caminos de $k$ pasos de $i$ a $j$, y sin ciclos no hay caminos arbitrariamente largos. Si se ordenan las tareas de modo que cada una venga después de sus dependencias (un orden topológico, *topological order*), $M$ es triangular superior estricta. El índice de $M$ es el número de tareas del camino más largo: con las cinco tareas de la figura, $M^3\ne O$ y $M^4=O$. Tiene una consecuencia práctica: $I+M+\cdots+M^{q-1}=(I-M)^{-1}$ cuenta todos los caminos, y un ciclo en el grafo haría que $M$ dejara de ser nilpotente.

*Diagrama: **Un grafo sin ciclos.** Cinco tareas, su matriz de adyacencia y las potencias que la apagan: el índice es el número de tareas del camino más largo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-7))

## Cadenas de vectores bajo un nilpotente

Para ordenar un nilpotente basta seguir el destino de un vector: se le aplica $N$ una y otra vez hasta que desaparece.

**Definición 5.13** (cadena). Sea $N$ nilpotente y $\mathbf v\ne\mathbf 0$. Si $N^k\mathbf v=\mathbf 0$ y $N^{k-1}\mathbf v\neq\mathbf 0$, la lista $\mathbf v,\,N\mathbf v,\dots,N^{k-1}\mathbf v$ es una **cadena** (*Jordan chain*) de longitud $k$, con **cabeza** $\mathbf v$ y **cola** $N^{k-1}\mathbf v$. La cola está en $\ker N$.

**Ejemplo 5.14** (dos cadenas para la N del curso). Con la $N$ de $4\times4$ de antes: $N\mathbf e_3=\mathbf e_2$, $N\mathbf e_2=\mathbf e_1$ y $N\mathbf e_1=\mathbf 0$: la cadena $\mathbf e_3,\mathbf e_2,\mathbf e_1$ tiene longitud $3$. Además $N(\mathbf e_3+\mathbf e_4)=\mathbf e_2-\mathbf e_2=\mathbf 0$: el vector $\mathbf e_3+\mathbf e_4$ es una cadena de longitud $1$. Los cuatro vectores $\mathbf e_1,\mathbf e_2,\mathbf e_3,\mathbf e_3+\mathbf e_4$ son una base.

**Proposición 5.15** (las cadenas no se estorban). Una cadena es linealmente independiente. Más en general, si varias cadenas, de longitudes $k_1,\dots,k_r$ y cabezas $\mathbf v_1,\dots,\mathbf v_r$, tienen colas $N^{k_i-1}\mathbf v_i$ linealmente independientes, todos los vectores de todas las cadenas, juntos, son linealmente independientes.

La idea: se aplica $N$ las veces justas para que solo sobrevivan las colas.

**Demostración · [Proposición 5.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-cadenas-independientes).** Supón una relación $\sum_{i,j}c_{ij}N^j\mathbf v_i=\mathbf 0$ ($0\le j<k_i$) con algún coeficiente no nulo, y sea $t$ el máximo de $k_i-1-j$ sobre los $c_{ij}\ne0$. Se aplica $N^t$: el término $N^{t+j}\mathbf v_i$ es $\mathbf 0$ cuando $t+j\ge k_i$, es decir, cuando $k_i-1-j<t$. Quedan solo los términos con $k_i-1-j=t$, que valen $c_{ij}N^{k_i-1}\mathbf v_i$, uno por cada cadena como máximo. Como las colas son independientes, esos $c_{ij}$ son $0$: contradicción. Una sola cadena es el caso $r=1$, con cola $\ne\mathbf 0$. $\blacksquare$

∎

Una cadena tiene una matriz muy simple. Con la base ordenada de la cola a la cabeza, $\mathbf w_1=N^{k-1}\mathbf v,\dots,\mathbf w_k=\mathbf v$, se cumple $N\mathbf w_1=\mathbf 0$ y $N\mathbf w_j=\mathbf w_{j-1}$: la matriz de $N$ en $\operatorname{gen}\{\mathbf w_1,\dots,\mathbf w_k\}$ (un subespacio invariante) tiene unos justo encima de la diagonal y ceros en el resto. En el ejemplo, la base $\mathbf e_1,\mathbf e_2,\mathbf e_3,\mathbf e_3+\mathbf e_4$ da el bloque de $3\times3$ y un bloque $(0)$ de $1\times1$. Son los bloques de Jordan de autovalor $0$ que el [capítulo 6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html) bautiza.

Un ejemplo completo con el $N=A_3-2I=\begin{pmatrix}-1&1&0\\-1&1&0\\0&0&0\end{pmatrix}$ de antes: $\ker N=\operatorname{gen}\{(1,1,0),(0,0,1)\}$ y $N^2=O$. Se elige una cabeza fuera del núcleo, $\mathbf v=\mathbf e_1$; entonces $N\mathbf v=(-1,-1,0)\neq\mathbf 0$ y $N^2\mathbf v=\mathbf 0$: cadena de longitud $2$, cuya cola está en $\ker N$. Se completa con un vector de $\ker N$ que no esté en la recta de la cola, $\mathbf e_3$, como cadena de longitud $1$. En la base $(-1,-1,0),\ \mathbf e_1,\ \mathbf e_3$ la matriz de $N$ es $\begin{pmatrix}0&1&0\\0&0&0\\0&0&0\end{pmatrix}$ y la de $A_3=2I+N$ tiene $2$ en la diagonal y un $1$ encima del primer par: dos bloques, de tamaños $2$ y $1$. Queda una pregunta: ¿todo nilpotente tiene una base formada por cadenas? Sí, y se demuestra allí ([Teorema 6.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-jordan-nilpotente)).

*Diagrama: **Cadenas bajo $N$.** Una escalera de longitud 3 y otra de longitud 1; en la base de cadenas, $N$ es una matriz de unos justo encima de la diagonal.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-8))

> **Laboratorio interactivo: Cadenas como escaleras: elige un vector y mira la cadena v, Nv, N²v… hasta 0, dibujada peldaño a peldaño**
>
> Elige una matriz nilpotente y un vector $\mathbf v$. Cada barra es un vector de la cadena, tan alta como los pasos que le faltan para llegar a $\mathbf 0$. Debajo, la matriz de $N$ en la base de la cadena y cuántas dimensiones quedan por cubrir.
>
> Cada peldaño es un vector de la cadena v, Nv, N²v, …: la altura es cuántos pasos le faltan para llegar a 0. Cambia v o elige uno de los botones.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-lab-5

*Diagrama: **El capítulo en un mapa.** Del minimal a las piezas, de las piezas a $D+N$, y de los nilpotentes a las cadenas que el capítulo 6 convierte en bloques.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-9))

## Ejercicios

**Ejercicio 5.1** ★☆☆. Sea $A=\begin{pmatrix}1&2&0&0\\0&1&0&0\\0&0&4&1\\0&0&0&4\end{pmatrix}$. Halla $p_A$, $m_A$ y los subespacios $W_i$ de la descomposición prima.

**Pista.** $A$ ya es diagonal por bloques de $2\times2$. El minimal de cada bloque es $(x-\lambda)^2$ si el bloque no es $\lambda I$.

**Solución.** $p_A=(1-\lambda)^2(4-\lambda)^2$. El minimal es el mínimo común múltiplo de $(x-1)^2$ y $(x-4)^2$: $m_A=(x-1)^2(x-4)^2$. Las piezas son $W_1=\ker(A-I)^2=\operatorname{gen}\{\mathbf e_1,\mathbf e_2\}$ y $W_2=\ker(A-4I)^2=\operatorname{gen}\{\mathbf e_3,\mathbf e_4\}$, de dimensión $2$ cada una, como $m_a(1)$ y $m_a(4)$.

**Ejercicio 5.2** ★☆☆. Demuestra que $N=\begin{pmatrix}0&2&5\\0&0&3\\0&0&0\end{pmatrix}$ es nilpotente y halla su índice y los rangos de sus potencias.

**Pista.** Calcula $N^2$ y $N^3$.

**Solución.** $N^2=\begin{pmatrix}0&0&6\\0&0&0\\0&0&0\end{pmatrix}\neq O$ y $N^3=O$: índice $3$. Los rangos de $N^0,N,N^2,N^3$ son $3,2,1,0$, cada uno una unidad menos, como dice [Proposición 5.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-capas) para el índice máximo $q=n$.

**Ejercicio 5.3** ★★☆. Para $A=\begin{pmatrix}1&1&1\\0&1&0\\0&0&2\end{pmatrix}$ halla el minimal, la descomposición prima y la separación $A=D+N$.

**Pista.** El minimal es $(x-1)^2(x-2)$. Usa $f_2=(x-1)^2$, $g_2=1$: $E_2=(A-I)^2$ proyecta sobre $\ker(A-2I)$.

**Solución.** $(A-I)^2=\begin{pmatrix}0&0&1\\0&0&0\\0&0&1\end{pmatrix}=E_2$, $\ker(A-I)^2=\{z=0\}=\operatorname{gen}\{\mathbf e_1,\mathbf e_2\}$ y $\ker(A-2I)=\operatorname{gen}\{(1,0,1)\}$. Luego $D=I+E_2=\begin{pmatrix}1&0&1\\0&1&0\\0&0&2\end{pmatrix}$ y $N=A-D=\begin{pmatrix}0&1&0\\0&0&0\\0&0&0\end{pmatrix}$, con $N^2=O$ y $DN=ND=N$.

**Ejercicio 5.4** ★★☆. Si $N$ es nilpotente de índice $q$, demuestra que $I+N$ es invertible y da su inversa.

**Pista.** Piensa en la serie geométrica $1/(1+x)=1-x+x^2-\cdots$, que aquí termina.

**Solución.** Sea $S=I-N+N^2-\cdots+(-1)^{q-1}N^{q-1}$. Los productos se telescopan: $(I+N)S=I+(-1)^{q-1}N^q=I$, y $S(I+N)=I$ igual. Así $(I+N)^{-1}=S$. Con la $N$ de $4\times4$ del capítulo ($q=3$) es $I-N+N^2$.

**Ejercicio 5.5** ★★☆. La derivada $D$ en $\mathcal P_3$ es nilpotente. Halla la cadena de cabeza $x^3$ y la matriz de $D$ en la base ordenada de la cola a la cabeza.

**Pista.** La cadena es $x^3,\ D(x^3),\ D^2(x^3),\dots$ hasta $0$.

**Solución.** $x^3\mapsto3x^2\mapsto6x\mapsto6\mapsto0$: cadena de longitud $4$, que llena todo $\mathcal P_3$ (independiente por [Proposición 5.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-cadenas-independientes)). En la base $(6,\,6x,\,3x^2,\,x^3)$ se tiene $D(6)=0$, $D(6x)=6$, $D(3x^2)=6x$, $D(x^3)=3x^2$: la matriz tiene un $1$ en las posiciones $(1,2)$, $(2,3)$ y $(3,4)$ y ceros en el resto, el bloque de tamaño $4$ de autovalor $0$.

**Ejercicio 5.6** ★★☆. Un nilpotente $N$ de $4\times4$ cumple $\operatorname{rg}N=2$, $\operatorname{rg}N^2=1$, $N^3=O$. ¿Cuántas cadenas tiene una base de cadenas y de qué longitudes?

**Pista.** Cada cadena termina en un vector de $\ker N$; cuenta $\dim\ker N$. La longitud mayor es el índice.

**Solución.** $\dim\ker N=4-2=2$, así que son dos cadenas. El índice es $3$, luego una mide $3$, y las longitudes suman $4$: la otra mide $1$. Es la situación del ejemplo $\mathbf e_3\to\mathbf e_2\to\mathbf e_1$ y $\mathbf e_3+\mathbf e_4$.

**Ejercicio 5.7** ★★☆. Demuestra que $A$ es diagonalizable si y solo si, en la descomposición $A=D+N$, se tiene $N=O$.

**Pista.** Usa la unicidad de [Teorema 5.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-d-mas-n).

**Solución.** Si $N=O$, $A=D$ es diagonalizable. Si $A$ lo es, $A=A+O$ es una descomposición con parte diagonalizable $A$ y parte nilpotente $O$ que conmutan; por la unicidad es la única, y $N=O$.

**Ejercicio 5.8** ★★★. Si $D$ es diagonalizable, $N$ es nilpotente y $DN=ND$, demuestra que $D+N$ tiene el mismo polinomio característico que $D$.

**Pista.** Parte $\mathbb C^n$ en los autoespacios de $D$. Cada uno es invariante por $N$; usa [Teorema 5.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-nilp-equiv) en cada uno.

**Solución.** Como $DN=ND$, cada autoespacio $E_\mu$ de $D$ es $N$-invariante. Allí $D+N$ actúa como $\mu I+N|_{E_\mu}$, con $N|_{E_\mu}$ nilpotente, cuyo característico es $(-\lambda)^d$ por [Teorema 5.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-nilp-equiv) ($d=\dim E_\mu$); así el de $\mu I+N|_{E_\mu}$ es $(\mu-\lambda)^d$. Los $E_\mu$ suman $\mathbb C^n$ ([Teorema 5.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-bloques)) y el característico es el producto: $\prod_\mu(\mu-\lambda)^{\dim E_\mu}=p_D$.

## Con la IA

### Prompt para la IA: Repartir un vector entre las piezas

```
Te paso una matriz de $3\times3$ o $4\times4$ con autovalores enteros. Pídeme que halle su minimal y los núcleos $\ker(A-\lambda_iI)^{e_i}$; después dame un vector $\mathbf v$ y pídeme que lo escriba como suma de un vector de cada pieza, usando las proyecciones $E_i=g_i(A)f_i(A)$. Comprueba cada paso con SymPy y dime dónde me equivoqué sin darme la respuesta antes.
```

### Prompt para la IA: Revisar mi demostración

```
Voy a escribir la demostración de que, si $N$ es nilpotente de índice $q$ y $N^{q-1}\mathbf v\neq\mathbf 0$, entonces $\mathbf v,N\mathbf v,\dots,N^{q-1}\mathbf v$ son linealmente independientes. Léela como un profesor estricto: dime si algún paso no está justificado, sin reescribirla, y dame un ejemplo en $\mathbb R^3$ donde falle la conclusión si quito la hipótesis $N^{q-1}\mathbf v\ne\mathbf 0$.
```

## La idea clave

El polinomio minimal parte el espacio en piezas invariantes, y en cada pieza el operador es un escalar más un nilpotente.

## Pruébate

### Pruébate

- **¿Qué es la descomposición prima de $T$?**
  Respuesta: $V=\ker p_1(T)^{e_1}\oplus\cdots\oplus\ker p_k(T)^{e_k}$, un subespacio invariante por cada factor $p_i^{e_i}$ del minimal.
- **¿Qué dimensión tiene $\ker(T-\lambda I)^{e}$, con $e$ el exponente de $(x-\lambda)$ en el minimal?**
  Respuesta: La multiplicidad algebraica de $\lambda$.
- **¿Qué dos propiedades tienen $D$ y $N$ en $A=D+N$?**
  Respuesta: $D$ es diagonalizable, $N$ es nilpotente, y conmutan.
- **¿Cuántos pasos puede tardar un nilpotente de $\mathbb R^n$ en apagar un vector?**
  Respuesta: A lo más $n$: el índice nunca pasa de la dimensión.
- **¿Qué es una cadena de longitud $k$?**
  Respuesta: $\mathbf v,N\mathbf v,\dots,N^{k-1}\mathbf v$ con $N^k\mathbf v=\mathbf 0$ y $N^{k-1}\mathbf v\ne\mathbf 0$; es independiente y su matriz tiene unos encima de la diagonal.
- **¿Cuándo es $N=O$ en $A=D+N$?**
  Respuesta: Exactamente cuando $A$ es diagonalizable.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuál es la descomposición de Jordan–Chevalley y por qué en cuerpos no perfectos la parte «semisimple» necesita más cuidado?
   Pista: busca «Jordan–Chevalley decomposition perfect field».
2. ¿Qué es un módulo sobre $\mathbb K[x]$ y cómo se lee la descomposición prima como un teorema de estructura?
   Pista: busca «primary decomposition module over principal ideal domain».
3. ¿Qué es un operador localmente nilpotente y por qué, en dimensión infinita, ya no basta con una sola potencia?
   Pista: busca «locally nilpotent operator».
4. ¿Cómo se calcula una función de matriz $f(A)$ (por ejemplo $e^A$) a partir de $A=D+N$, y por qué basta un polinomio de Taylor corto en $N$?
   Pista: busca «matrix function Jordan–Chevalley Taylor nilpotent part».

## Para saber más

### Para saber más

- [Nilpotent matrix](https://en.wikipedia.org/wiki/Nilpotent_matrix) · definición, ejemplos y caracterizaciones, en inglés
- [Generalized eigenvector](https://en.wikipedia.org/wiki/Generalized_eigenvector) · los vectores de \ker(A-\lambda I)^k y las cadenas, en inglés
- [Jordan–Chevalley decomposition](https://en.wikipedia.org/wiki/Jordan%E2%80%93Chevalley_decomposition) · la descomposición A=D+N en general, en inglés
- [Directed acyclic graph](https://en.wikipedia.org/wiki/Directed_acyclic_graph) · los grafos acíclicos de la sección sobre tecnología, en inglés
- [Linear Algebra Done Right, de Sheldon Axler](https://linear.axler.net/) · el libro de texto, de acceso abierto, con la descomposición en subespacios propios generalizados, en inglés
