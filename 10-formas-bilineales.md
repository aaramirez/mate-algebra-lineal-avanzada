---
titulo: "Formas bilineales y la ley de inercia de Sylvester"
curso: "Álgebra lineal avanzada"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Formas bilineales y la ley de inercia de Sylvester

*El producto punto toma dos vectores y devuelve un número, y es lineal en cada uno. Hay muchas más máquinas así: el trabajo de una fuerza, la energía de un sistema, la distancia en el espacio-tiempo. Este capítulo estudia todas, las llamadas formas bilineales, y pregunta qué pasa con su matriz al cambiar de base. La respuesta no es la semejanza sino otra operación, la congruencia, y su invariante es una sorpresa: por mucho que se cambie de base, la cantidad de signos positivos, negativos y nulos no cambia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Formas bilineales y su matriz en una base

Un operador lineal toma un vector y devuelve otro. Una **forma** toma dos vectores y devuelve un número; el ejemplo conocido es el producto punto $\mathbf u\cdot\mathbf v$, y se pide lo mismo que a él: ser lineal si se fija uno de los dos. Aparecen formas por todas partes: el trabajo de una fuerza sobre un desplazamiento, la energía de un resorte con dos coordenadas, la covarianza entre dos variables. Y una pregunta natural las acompaña: si el mismo fenómeno se describe con otra base, ¿qué números cambian y cuáles son propios de la forma y no de la descripción? Lo mismo se preguntó con los operadores en el [capítulo 11 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html), donde la respuesta fue la semejanza; aquí va a ser distinta.

**Definición 10.1** (forma bilineal y su matriz). Sea $V$ un espacio vectorial sobre $\mathbb K$. Una **forma bilineal** (*bilinear form*) es una función $B\colon V\times V\to\mathbb K$ lineal en cada argumento: $B(a\mathbf u+b\mathbf u',\mathbf v)=aB(\mathbf u,\mathbf v)+bB(\mathbf u',\mathbf v)$ y lo mismo en el segundo. Si $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$ es una base, la **matriz de $B$ en $\mathcal B$** es $[B]_{\mathcal B}=(B(\mathbf v_i,\mathbf v_j))_{ij}$.

**Proposición 10.2** (valor de una forma con su matriz). Para todo $\mathbf u,\mathbf v\in V$, $\;B(\mathbf u,\mathbf v)=[\mathbf u]_{\mathcal B}^{\mathsf T}\,[B]_{\mathcal B}\,[\mathbf v]_{\mathcal B}$. Por tanto $B\mapsto[B]_{\mathcal B}$ es una biyección entre las formas bilineales sobre $V$ y $M_n(\mathbb K)$ (en particular, forman un espacio de dimensión $n^2$).

**Demostración · [Proposición 10.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-valor).** Si $\mathbf u=\sum x_i\mathbf v_i$ y $\mathbf v=\sum y_j\mathbf v_j$, la bilinealidad da $B(\mathbf u,\mathbf v)=\sum_{i,j}x_iy_jB(\mathbf v_i,\mathbf v_j)=\mathbf x^{\mathsf T}[B]\mathbf y$. Una matriz $G$ cualquiera define la forma $(\mathbf x,\mathbf y)\mapsto\mathbf x^{\mathsf T}G\mathbf y$, cuya matriz es $G$; y una forma queda fijada por sus valores en los pares de la base. $\blacksquare$

∎

**Ejemplo 10.3** (la matriz de una forma). En $\mathbb R^2$, $B(\mathbf u,\mathbf v)=u_1v_1+2u_1v_2+2u_2v_1+u_2v_2$ tiene en la base canónica la matriz $G=\begin{pmatrix}1&2\\2&1\end{pmatrix}$ (la «silla» del curso). En la base $\mathcal B=\{(2,1),(1,1)\}$ de Álgebra lineal se calcula $B((2,1),(2,1))=4+4+4+1=13$, $B((2,1),(1,1))=2+4+2+1=9$ y $B((1,1),(1,1))=6$: la matriz es $\begin{pmatrix}13&9\\9&6\end{pmatrix}$. Otros ejemplos: el determinante $B(\mathbf u,\mathbf v)=u_1v_2-u_2v_1$, de matriz $\begin{pmatrix}0&1\\-1&0\end{pmatrix}$ (la alternada del [capítulo 2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html), vista con dos vectores); y en $C[a,b]$, $B(f,g)=\int_a^b fg$. Un contraejemplo: $B(\mathbf u,\mathbf v)=u_1v_1+1$ no es bilineal, porque no se anula cuando $\mathbf u=\mathbf 0$.

*Diagrama: **Una máquina de dos entradas.** Una forma bilineal recibe dos vectores y devuelve un escalar; si se fija uno de ellos queda un funcional lineal (un elemento del dual, [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html)) en el otro. Se muestra $B$ con la matriz $G$ del ejemplo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-1))

*Diagrama: **La matriz se llena con los pares de la base.** La entrada $(i,j)$ es $B(\mathbf v_i,\mathbf v_j)$; con la matriz, $B(\mathbf u,\mathbf v)$ es el producto fila por matriz por columna de las coordenadas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-2))

> **Laboratorio interactivo: La matriz de una forma: elige B(u, v) y mira los valores en los pares de la base llenar la matriz**
>
> Escribe la matriz de la forma en la base canónica y elige una base de $\mathbb R^2$. El laboratorio calcula $B(\mathbf v_i,\mathbf v_j)$ un par a la vez y llena la matriz $[B]_{\mathcal B}$; con dos vectores de coordenadas comprueba que $B(\mathbf u,\mathbf v)=[\mathbf u]^{\mathsf T}[B][\mathbf v]$ da lo mismo que evaluar directamente.
>
> Pulsa «Llenar la siguiente celda»: se calcula B(vᵢ, vⱼ) y se escribe en la matriz. Con la matriz completa, la lectura compara B(u, v) calculado de dos maneras.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-lab-2

Una forma es **simétrica** si $B(\mathbf u,\mathbf v)=B(\mathbf v,\mathbf u)$, y **antisimétrica** (*skew-symmetric*) si $B(\mathbf u,\mathbf v)=-B(\mathbf v,\mathbf u)$. Se ve en la matriz: $B$ es simétrica si y solo si $[B]=[B]^{\mathsf T}$, y antisimétrica si $[B]=-[B]^{\mathsf T}$. Toda forma es suma de las dos, $B=\tfrac12(B+B^{\mathsf T})+\tfrac12(B-B^{\mathsf T})$ con $B^{\mathsf T}(\mathbf u,\mathbf v)=B(\mathbf v,\mathbf u)$ (la forma traspuesta), y la parte simétrica es la única que importa para $B(\mathbf v,\mathbf v)$, porque la antisimétrica da $0$ ahí. Por eso de aquí en adelante, casi todo es simétrico.

**Observación 10.4** (de la forma a su cuadrado y de vuelta). Para una forma simétrica $B$, la función $q(\mathbf v)=B(\mathbf v,\mathbf v)$ (su **forma cuadrática**, *quadratic form*, tema del [capítulo 11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html)) conserva toda la información: $B(\mathbf u,\mathbf v)=\tfrac12\bigl(q(\mathbf u+\mathbf v)-q(\mathbf u)-q(\mathbf v)\bigr)$. Con $G=\begin{pmatrix}1&2\\2&1\end{pmatrix}$, $q(x,y)=x^2+4xy+y^2$: el coeficiente $4$ del término cruzado es el doble de la entrada $2$. Esta identidad se usa para la diagonalización de abajo.

## Cambio de base: matrices congruentes $P^{\mathsf T}AP$

¿Qué le pasa a $[B]$ si cambiamos de base? La matriz de un operador cambia por $P^{-1}AP$ ([capítulo 11 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html)). Una forma tiene dos entradas, así que $P$ actúa dos veces.

**Teorema 10.5** (cambio de base de una forma). Sean $\mathcal B$ y $\mathcal B'$ dos bases de $V$ y $P$ la matriz cuyas columnas son las coordenadas de los vectores de $\mathcal B'$ en $\mathcal B$ (de modo que $[\mathbf v]_{\mathcal B}=P[\mathbf v]_{\mathcal B'}$). Entonces

$$
[B]_{\mathcal B'}=P^{\mathsf T}\,[B]_{\mathcal B}\,P.
$$

**Demostración · [Teorema 10.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-congruencia).** Con $A=[B]_{\mathcal B}$: $B(\mathbf u,\mathbf v)=[\mathbf u]_{\mathcal B}^{\mathsf T}A[\mathbf v]_{\mathcal B}=(P[\mathbf u]_{\mathcal B'})^{\mathsf T}A\,P[\mathbf v]_{\mathcal B'}=[\mathbf u]_{\mathcal B'}^{\mathsf T}(P^{\mathsf T}AP)[\mathbf v]_{\mathcal B'}$. Por la unicidad de [Proposición 10.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-valor), $P^{\mathsf T}AP=[B]_{\mathcal B'}$. $\blacksquare$

∎

**Definición 10.6** (matrices congruentes). Dos matrices $A,B\in M_n(\mathbb K)$ son **congruentes** (*congruent*) si $B=P^{\mathsf T}AP$ con $P$ invertible. Es una relación de equivalencia; sus clases son las matrices de una misma forma en distintas bases.

Se ve en el ejemplo anterior: con $P=\begin{pmatrix}2&1\\1&1\end{pmatrix}$, $P^{\mathsf T}GP=\begin{pmatrix}13&9\\9&6\end{pmatrix}$. La congruencia **no** es la semejanza: $P^{\mathsf T}$ en vez de $P^{-1}$. Para una $A$ cualquiera, las dos coinciden (en general, solo) cuando $P^{\mathsf T}P=I$, es decir, cuando $P$ es ortogonal: por eso el teorema espectral ([capítulo 9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html)) diagonaliza una simétrica de las dos maneras a la vez. Qué se conserva:

**Proposición 10.7** (lo que conserva la congruencia). Si $B=P^{\mathsf T}AP$ con $P$ invertible, entonces $\operatorname{rg}B=\operatorname{rg}A$; $B$ es simétrica si y solo si lo es $A$; y $\det B=(\det P)^2\det A$, así que el **signo** del determinante se conserva pero no su valor. No se conservan los autovalores ni la traza.

**Demostración · [Proposición 10.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-invariantes).** Multiplicar por invertibles no cambia el rango ([capítulo 8 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html)). $B^{\mathsf T}=P^{\mathsf T}A^{\mathsf T}P$, que es $B$ exactamente cuando $A^{\mathsf T}=A$. El determinante sale de $\det(P^{\mathsf T})=\det P$ ([capítulo 4 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html)). Para la traza, con $A=I$ y $P=\operatorname{diag}(1,2)$ se tiene $P^{\mathsf T}AP=\operatorname{diag}(1,4)$: la traza pasa de $2$ a $5$. $\blacksquare$

∎

*Diagrama: **Dos descripciones del mismo punto.** Las coordenadas $\mathbf x$ (base canónica) y $\mathbf y$ (base nueva) se relacionan por $\mathbf x=P\mathbf y$; la forma vale lo mismo en las dos, $\mathbf x^{\mathsf T}A\mathbf x=\mathbf y^{\mathsf T}(P^{\mathsf T}AP)\mathbf y$, pero con distinta matriz.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-3))

*Diagrama: **Semejanza frente a congruencia.** Con los mismos $A$ y $P$: $P^{-1}AP$ conserva autovalores, traza y determinante; $P^{\mathsf T}AP$ conserva el rango y los signos (lo que se demuestra en este capítulo) y cambia los autovalores.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-4))

> **Laboratorio interactivo: Congruencia frente a semejanza: aplica el mismo cambio de base de las dos maneras y mira qué se conserva en cada caso**
>
> Elige una simétrica $A$ y una base (las columnas de $P$). El laboratorio calcula $P^{-1}AP$ y $P^{\mathsf T}AP$ con fracciones exactas y compara traza, determinante, autovalores y signos. Con una $P$ ortogonal los dos resultados coinciden.
>
> A la izquierda, la forma en las coordenadas de siempre y la base nueva; a la derecha, la misma forma en las coordenadas nuevas, con matriz PᵀAP. Compara la tabla de abajo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-lab-1

## Formas simétricas y su diagonalización

La mejor base para una forma es la que deja la matriz diagonal, porque entonces $B(\mathbf u,\mathbf v)=\sum d_ix_iy_i$. Que existe lo asegura el teorema siguiente, y su demostración es un algoritmo.

**Teorema 10.8** (diagonalización de formas simétricas). Sea $B$ una forma bilineal simétrica sobre un espacio real o complejo $V$ de dimensión $n$. Existe una base $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$ de $V$ con $B(\mathbf v_i,\mathbf v_j)=0$ si $i\ne j$; es decir, $[B]_{\mathcal B}$ es diagonal. Con matrices: toda simétrica $A$ es congruente a una diagonal, $P^{\mathsf T}AP=D$.

La idea: se busca un vector con $B(\mathbf v,\mathbf v)\ne0$, se separa su recta y se continúa con lo que es $B$-perpendicular a él.

**Demostración · [Teorema 10.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-diagonalizar).** Inducción sobre $n$; con $n=1$ cualquier base sirve. Si $B(\mathbf v,\mathbf v)=0$ para todo $\mathbf v$, la identidad $B(\mathbf u,\mathbf v)=\tfrac12\bigl(B(\mathbf u+\mathbf v,\mathbf u+\mathbf v)-B(\mathbf u,\mathbf u)-B(\mathbf v,\mathbf v)\bigr)$ (que usa la simetría) da $B=0$, y toda base es buena. Si no, hay $\mathbf v_1$ con $B(\mathbf v_1,\mathbf v_1)\ne0$. Sea $W=\{\mathbf w:B(\mathbf v_1,\mathbf w)=0\}$, el núcleo de un funcional no nulo ($\mathbf w\mapsto B(\mathbf v_1,\mathbf w)$), de dimensión $n-1$ ([Definición 1.20](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-hiperplano)). Como $\mathbf v_1\notin W$, $V=\operatorname{gen}\{\mathbf v_1\}\oplus W$. La restricción de $B$ a $W$ es simétrica; por hipótesis de inducción $W$ tiene una base $\mathbf v_2,\dots,\mathbf v_n$ de vectores dos a dos $B$-perpendiculares; y cada uno lo es de $\mathbf v_1$ por estar en $W$. $\blacksquare$

∎

En la práctica se hace con **completar cuadrados** (*completing the square*), el método de Lagrange (*Lagrange's method*): se escoge una variable con coeficiente cuadrático no nulo, se agrupan todos los términos donde aparece en un cuadrado perfecto y se sigue con lo que queda. Es la eliminación gaussiana, aplicada igual a filas y a columnas.

**Ejemplo 10.9** (completar cuadrados con la forma de referencia). Con $q(x,y,z)=x^2+4xy+y^2-z^2$: $x^2+4xy=(x+2y)^2-4y^2$, así que $q=(x+2y)^2-3y^2-z^2$. Con $y_1=x+2y$, $y_2=y$, $y_3=z$ (o sea $x=y_1-2y_2$) la forma es $y_1^2-3y_2^2-y_3^2$, y la base es $P=\begin{pmatrix}1&-2&0\\0&1&0\\0&0&1\end{pmatrix}$: $P^{\mathsf T}AP=\operatorname{diag}(1,-3,-1)$ para $A=\begin{pmatrix}1&2&0\\2&1&0\\0&0&-1\end{pmatrix}$. Si no hay ningún término cuadrático, como en $2xy$, se sustituye $x=u+v$, $y=u-v$ para obtener $2u^2-2v^2$.

**Ejemplo 10.10** (el algoritmo sobre una matriz de 3×3). Con $H=\begin{pmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{pmatrix}$: el pivote es $2$; la fila 2 más $\tfrac12$ de la fila 1 (y lo mismo en las columnas) deja $\begin{pmatrix}2&0&0\\0&\tfrac32&-1\\0&-1&2\end{pmatrix}$. El nuevo pivote es $\tfrac32$; la fila 3 más $\tfrac23$ de la fila 2 deja $\operatorname{diag}\bigl(2,\tfrac32,\tfrac43\bigr)$. Son los pivotes de siempre, y todos positivos.

*Diagrama: **El algoritmo de Lagrange.** Si el pivote es no nulo: se elimina por filas y columnas a la vez. Si es nulo y otro elemento diagonal no: se intercambia. Si toda la diagonal es nula pero hay una entrada $a_{ij}\neq0$: se suma la variable $j$ a la $i$ y aparece un cuadrado. Al terminar, la matriz es diagonal.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-5))

Una observación que anuncia lo que sigue. Los autovalores de la misma $A$ son $3,-1,-1$ (el teorema espectral), mientras que la diagonal de arriba es $1,-3,-1$. Los números son distintos, porque la base no es la misma, pero en los dos casos hay **un positivo y dos negativos**.

> **Laboratorio interactivo: Completar cuadrados: diagonaliza una forma de dos o tres variables paso a paso y mira la matriz quedar diagonal por congruencia**
>
> Elige o escribe una forma simétrica y avanza un paso a la vez. En cada paso se aplica una operación a filas y columnas, se muestra la matriz como un mapa de colores y se acumula la matriz $P$ del cambio de base. Al final comprueba $P^{\mathsf T}AP=D$ y escribe la forma como suma de cuadrados.
>
> Cada paso resta un múltiplo de una fila de otra y hace lo mismo con las columnas (o intercambia variables). Mira cómo se apagan las entradas fuera de la diagonal.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-lab-3

## La ley de inercia de Sylvester, con demostración

Dos bases distintas dan dos diagonales distintas. ¿Hay algo de ellas que no cambie? Sí: la **ley de inercia de Sylvester** (*Sylvester's law of inertia*), lo más importante del capítulo.

**Teorema 10.11** (ley de inercia de Sylvester). Sea $B$ una forma bilineal simétrica real. Si en una base $B$ tiene matriz diagonal con $p$ entradas positivas, $q$ negativas y $z$ nulas, y en otra con $p'$, $q'$, $z'$, entonces $p=p'$, $q=q'$ y $z=z'$.

La idea: si hubiera más positivos en una base que en otra, el subespacio de los positivos de la primera y el de los no positivos de la segunda se cortarían en un vector que sería a la vez estrictamente positivo y no positivo.

**Demostración · [Teorema 10.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-sylvester).** Sean $\mathbf v_1,\dots,\mathbf v_n$ y $\mathbf w_1,\dots,\mathbf w_n$ las dos bases ($B$-perpendiculares), cada una ordenada con los positivos primero, luego los negativos y al final los nulos. Supón $p>p'$ y sea $V_+=\operatorname{gen}\{\mathbf v_1,\dots,\mathbf v_p\}$ (los vectores con $B(\mathbf v_i,\mathbf v_i)>0$) y $W_{\le}=\operatorname{gen}\{\mathbf w_{p'+1},\dots,\mathbf w_n\}$ (los $\mathbf w_j$ con $B(\mathbf w_j,\mathbf w_j)\le0$). Si $\mathbf v=\sum_{i\le p}c_i\mathbf v_i\ne\mathbf 0$ en $V_+$, entonces $B(\mathbf v,\mathbf v)=\sum c_i^2B(\mathbf v_i,\mathbf v_i)>0$. Si $\mathbf w=\sum_{j>p'}d_j\mathbf w_j\in W_\le$, $B(\mathbf w,\mathbf w)=\sum d_j^2B(\mathbf w_j,\mathbf w_j)\le0$. Por la fórmula de Grassmann ([capítulo 7 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html)), $\dim(V_+\cap W_\le)\ge p+(n-p')-n=p-p'>0$: existe $\mathbf u\ne\mathbf 0$ en la intersección, con $B(\mathbf u,\mathbf u)>0$ y $\le0$ a la vez. Contradicción, así que $p\le p'$; por simetría, $p=p'$. Aplicando esto a $-B$ (que intercambia positivos y negativos) se obtiene $q=q'$, y $z=n-p-q=z'$. $\blacksquare$

∎

**Ejemplo 10.12** (la misma forma con dos bases). Con $q=x^2+4xy+y^2-z^2$: la base de completar cuadrados da $\operatorname{diag}(1,-3,-1)$ y la de autovectores ortonormales da $\operatorname{diag}(3,-1,-1)$. Los números cambian ($1$ y $3$, $-3$ y $-1$), pero los signos son $(+,-,-)$ en ambas. Cualquier otra base diagonal tendrá exactamente un positivo y dos negativos.

*Diagrama: **Dos bases, los mismos signos.** A la izquierda, la diagonal por completar cuadrados; a la derecha, la de autovalores. Los valores difieren, y las barras hacia arriba (positivas) y hacia abajo (negativas) se cuentan igual: uno y dos.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-6))

> **Laboratorio interactivo: Sylvester: diagonaliza la misma forma con dos bases distintas y mira que los números cambian pero no la cantidad de positivos, negativos y ceros**
>
> Elige una forma de tres variables. El laboratorio la diagonaliza de tres maneras (completar cuadrados empezando por $x$, empezando por $z$, y con autovalores) y muestra las tres diagonales y el recuento de signos, que coincide.
>
> La misma forma, tres bases distintas: las alturas (los números) cambian; cuántas barras hay hacia arriba, hacia abajo y en cero, no.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-lab-4

## Rango y signatura

**Definición 10.13** (inercia, rango y signatura). La **inercia** (*inertia*) de una forma simétrica real es la terna $(p,q,z)$ de Sylvester: cantidad de entradas positivas, negativas y nulas de cualquier diagonalización. El **rango** es $r=p+q$ y la **signatura** (*signature*) es $s=p-q$. Algunos libros llaman «signatura» al par $(p,q)$; aquí es la diferencia.

**Proposición 10.14** (rango y clasificación). $r=p+q$ es el rango de cualquier matriz de $B$, y $z=n-r$ es la dimensión de su núcleo (los $\mathbf v$ con $B(\mathbf v,\mathbf w)=0$ para todo $\mathbf w$). Dos simétricas reales son congruentes si y solo si tienen el mismo rango y la misma signatura, es decir, la misma inercia. Para formas bilineales simétricas complejas solo importa el rango.

**Demostración · [Proposición 10.14](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-rango).** En una base diagonalizante, la matriz es $\operatorname{diag}(d_1,\dots,d_n)$ con $p+q$ entradas no nulas, y el rango de una congruencia no cambia ([Proposición 10.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-invariantes)). Si dos simétricas tienen la misma inercia, cada una es congruente a $D=\operatorname{diag}(\pm d_i)$ y reescalando la base ($\mathbf v_i\mapsto\mathbf v_i/\sqrt{\lvert d_i\rvert}$) a $\operatorname{diag}(1,\dots,1,-1,\dots,-1,0,\dots,0)$, la misma para las dos; luego son congruentes entre sí. El recíproco es [Teorema 10.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-sylvester). Sobre $\mathbb C$ se reescala con $1/\sqrt{d_i}$ complejo y todos los signos se vuelven $+1$. $\blacksquare$

∎

Hay un atajo para contar: la eliminación gaussiana simétrica, la de la factorización LU (*lower-upper*, triangular inferior por superior) del [capítulo 3 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html). Si no hace falta intercambiar nada, $A=LDL^{\mathsf T}$ con $L$ triangular de unos, que es una congruencia ($P=L^{-\mathsf T}$), y los signos de los pivotes dan la inercia.

**Ejemplo 10.15** (los pivotes cuentan los signos). La silla $\begin{pmatrix}1&2\\2&1\end{pmatrix}$ tiene pivotes $1$ y $1-4=-3$: inercia $(1,1,0)$, rango $2$, signatura $0$ (indefinida, *indefinite*). La matriz $H=\begin{pmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{pmatrix}$ tiene pivotes $2$, $\tfrac32$, $\tfrac43$: inercia $(3,0,0)$, rango $3$, signatura $3$ (definida positiva, *positive definite*). Y la forma $x^2+4xy+y^2-z^2$ da $(1,2,0)$, rango $3$ y signatura $-1$.

*Diagrama: **Signos, rango y signatura.** De la inercia $(p,q,z)$ salen $r=p+q$ y $s=p-q$. Con $z=0$ y $q=0$ la forma es definida positiva; con $z>0$ y $q=0$, semidefinida; con $p>0$ y $q>0$, indefinida. El criterio de los menores y la clasificación completa están en el [capítulo 11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-7))

> **Laboratorio interactivo: Rango y signatura al instante: escribe una matriz simétrica y mira los pivotes de la eliminación simétrica dar su rango y su signatura**
>
> Escribe una simétrica de hasta $4\times4$. El laboratorio aplica la eliminación por congruencia y muestra los pivotes, la inercia $(p,q,z)$, el rango y la signatura, y los compara con los signos de los autovalores calculados aparte.
>
> Escribe una matriz simétrica. Cada pivote de la eliminación simétrica es una ficha: verde si es positivo, anaranjada si es negativo y gris si es cero; el rango es la cantidad de fichas de color.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-lab-5

## Formas hermíticas y su diagonalización

En $\mathbb C^n$ la bilinealidad fracasa para medir longitudes: $B(i\mathbf v,i\mathbf v)=-B(\mathbf v,\mathbf v)$ y la «longitud al cuadrado» saldría negativa. Se arregla conjugando el segundo argumento, como en el producto interno ([Definición 7.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-hermitico)).

**Definición 10.16** (forma hermítica). Una **forma hermítica** (*Hermitian form*) sobre un espacio complejo es una función $H\colon V\times V\to\mathbb C$ lineal en el primer argumento, conjugado-lineal en el segundo (*sesquilineal*) y con $H(\mathbf v,\mathbf u)=\overline{H(\mathbf u,\mathbf v)}$. Su matriz se escribe $A=(H(\mathbf v_j,\mathbf v_i))_{ij}$ (los índices van invertidos a propósito: así $H(\mathbf u,\mathbf v)=[\mathbf v]^*A[\mathbf u]$ coincide con la convención $\langle\mathbf x,\mathbf y\rangle=\mathbf y^*\mathbf x$ del [capítulo 7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html), con el segundo argumento conjugado); cumple $A=A^*$ (es hermítica) y $H(\mathbf v,\mathbf v)=[\mathbf v]^*A[\mathbf v]$ es siempre un número real. Al cambiar de base, $A\mapsto P^*AP$, y las matrices relacionadas así se llaman **congruentes** también en el caso complejo.

El argumento de diagonalización sirve igual: la identidad de polarización, ahora con cuatro términos, muestra que si $H(\mathbf v,\mathbf v)=0$ para todo $\mathbf v$ entonces $H=0$, y el resto de la demostración de [Teorema 10.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-diagonalizar) no cambia. El resultado es que **toda forma hermítica tiene una base en que su matriz es diagonal y real**, y la ley de Sylvester vale con la misma demostración (los coeficientes son $\lvert c_i\rvert^2d_i$). La inercia $(p,q,z)$ de una hermítica se define y se conserva igual.

**Ejemplo 10.17** (una hermítica semidefinida). $A=\begin{pmatrix}1&i\\-i&1\end{pmatrix}$ es hermítica, con $H(\mathbf x,\mathbf x)=\mathbf x^*A\mathbf x=\lvert x_1\rvert^2+\lvert x_2\rvert^2+i\,\overline{x_1}x_2-i\,\overline{x_2}x_1=\lvert x_1+i\,x_2\rvert^2\ge0$. Con $y_1=x_1+ix_2$ y $y_2=x_2$ queda $\lvert y_1\rvert^2+0\cdot\lvert y_2\rvert^2$: inercia $(1,0,1)$, rango $1$. Sus autovalores son $2$ y $0$; con una $P$ no unitaria los números cambiarían, pero no la inercia.

*Diagrama: **Real y compleja lado a lado.** Bilineal simétrica y hermítica: cómo se escribe la forma, cómo es su matriz, cómo cambia con la base y qué se conserva (rango e inercia en ambas).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-8))

*Diagrama: **Quién fue quién.** De Lagrange (1759) a la relatividad: completar cuadrados, la ley de Sylvester (1852), las formas de Hermite (1855) y la métrica de Minkowski (1908).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-9))

> **En la práctica.** **El espacio-tiempo de la relatividad especial.** La distancia que conservan los observadores en la relatividad especial no es la euclidiana sino la forma $\eta(\mathbf x,\mathbf x)=c^2t^2-x^2-y^2-z^2$, la métrica de Minkowski (1908), que en $\mathbb R^4$ tiene inercia $(1,3,0)$ y signatura $-2$. Por la ley de Sylvester ningún cambio de base la convierte en la suma de cuatro cuadrados, y la diferencia entre intervalos de tipo tiempo y de tipo espacio es la que da el signo de $\eta(\mathbf x,\mathbf x)$ para cualquier observador. Las transformaciones de Lorentz son las matrices $\Lambda$ con $\Lambda^{\mathsf T}\eta\Lambda=\eta$, es decir, los cambios de base que conservan $\eta$.

### Práctica (en la terminal): La inercia no cambia con la base

Vas a comprobar con NumPy que, al cambiar de base con matrices $P$ al azar, los autovalores de $P^{\mathsf T}AP$ cambian pero la cantidad de positivos y negativos no, y que con $P^{-1}AP$ pasa lo contrario. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan la carpeta `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `inercia.py` dentro de la carpeta.

```
"""Ley de inercia de Sylvester con NumPy.

Uso: python inercia.py
"""
import numpy as np

np.set_printoptions(precision=3, suppress=True)
rng = np.random.default_rng(2026)

A = np.array([[1, 2, 0], [2, 1, 0], [0, 0, -1]], dtype=float)  # x^2 + 4xy + y^2 - z^2

def inercia(M, tol=1e-9):
    """(positivos, negativos, nulos) según los autovalores de la simétrica M."""
    w = np.linalg.eigvalsh(M)
    return int((w > tol).sum()), int((w < -tol).sum()), int((abs(w) <= tol).sum())

print("A: autovalores", np.linalg.eigvalsh(A), "inercia", inercia(A))
for k in range(4):
    P = rng.integers(-3, 4, size=(3, 3)).astype(float)
    while abs(np.linalg.det(P)) < 0.5:  # que P sea invertible
        P = rng.integers(-3, 4, size=(3, 3)).astype(float)
    C = P.T @ A @ P  # congruencia
    S = np.linalg.inv(P) @ A @ P  # semejanza
    print(f"\nP{k + 1}: det = {np.linalg.det(P):.0f}")
    print("  P^T A P: autovalores", np.linalg.eigvalsh(C), "inercia", inercia(C))
    print("  P^-1 A P: autovalores", np.sort(np.linalg.eigvals(S).real))
```

2. Córrelo:

```
# Windows
python inercia.py

# macOS y Linux
python3 inercia.py
```

En esta máquina, la salida fue (los números de $P$ salen del generador aleatorio con semilla `2026`, así que en otra versión de NumPy pueden cambiar):

```
A: autovalores [-1. -1.  3.] inercia (1, 2, 0)

P1: det = 12
  P^T A P: autovalores [-8.583 -1.478 34.061] inercia (1, 2, 0)
  P^-1 A P: autovalores [-1. -1.  3.]

P2: det = 11
  P^T A P: autovalores [-7.08  -0.967 53.047] inercia (1, 2, 0)
  P^-1 A P: autovalores [-1. -1.  3.]

P3: det = -2
  P^T A P: autovalores [-34.088  -4.      0.088] inercia (1, 2, 0)
  P^-1 A P: autovalores [-1. -1.  3.]

P4: det = -7
  P^T A P: autovalores [-12.306  -0.791  15.097] inercia (1, 2, 0)
  P^-1 A P: autovalores [-1. -1.  3.]
```

**Qué observar:** los autovalores de $P^{\mathsf T}AP$ cambian con cada $P$ (de $-8{,}583$ a $-34{,}088$), pero siempre hay un positivo y dos negativos, la inercia $(1,2,0)$ de $A$: es la ley de Sylvester. En cambio los autovalores de $P^{-1}AP$ son siempre $3,-1,-1$, los de $A$: la semejanza conserva los autovalores y la congruencia, los signos. Con $P_3$ aparece un autovalor casi nulo ($0{,}088$), pero sigue siendo positivo: como $P_3$ es invertible, el rango no baja.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Escribe la matriz en la base canónica de $B(\mathbf u,\mathbf v)=u_1v_1+2u_1v_2-u_2v_1+3u_2v_2$ y su parte simétrica y su parte antisimétrica.

**Pista.** La entrada $(i,j)$ es el coeficiente de $u_iv_j$. La parte simétrica es $\tfrac12(G+G^{\mathsf T})$.

**Solución.** $G=\begin{pmatrix}1&2\\-1&3\end{pmatrix}$. Parte simétrica: $\begin{pmatrix}1&\tfrac12\\\tfrac12&3\end{pmatrix}$; antisimétrica: $\begin{pmatrix}0&\tfrac32\\-\tfrac32&0\end{pmatrix}$. La suma devuelve $G$.

**Ejercicio 10.2** ★☆☆. Halla la matriz del producto punto de $\mathbb R^2$ en la base $\{(1,1),(1,-1)\}$.

**Pista.** Calcula $\mathbf v_i\cdot\mathbf v_j$ para los cuatro pares, o $P^{\mathsf T}IP$.

**Solución.** $(1,1)\cdot(1,1)=2$, $(1,1)\cdot(1,-1)=0$, $(1,-1)\cdot(1,-1)=2$: la matriz es $\begin{pmatrix}2&0\\0&2\end{pmatrix}$. La base es ortogonal, pero no ortonormal.

**Ejercicio 10.3** ★★☆. Completa cuadrados en $q=x^2+2xy+3y^2+2yz+z^2$, da la base $P$ y la inercia.

**Pista.** Agrupa los términos con $x$, luego los que quedan con $y$.

**Solución.** $q=(x+y)^2+2y^2+2yz+z^2=(x+y)^2+2\bigl(y+\tfrac z2\bigr)^2+\tfrac12z^2$. Con $y_1=x+y$, $y_2=y+\tfrac z2$, $y_3=z$ queda $y_1^2+2y_2^2+\tfrac12y_3^2$: inercia $(3,0,0)$, definida positiva, rango $3$.

**Ejercicio 10.4** ★★☆. Diagonaliza $q=xy+yz$ en $\mathbb R^3$ y da su inercia.

**Pista.** Ninguna variable tiene cuadrado. Escribe $q=y(x+z)$ y usa $ab=\tfrac14\bigl((a+b)^2-(a-b)^2\bigr)$.

**Solución.** Con $a=y$ y $b=x+z$: $q=\tfrac14(y+x+z)^2-\tfrac14(y-x-z)^2$. Hay dos cuadrados independientes (uno positivo, uno negativo) y la tercera variable no aparece: inercia $(1,1,1)$, rango $2$, signatura $0$. Los autovalores de su matriz son $\tfrac{\sqrt2}2,\ -\tfrac{\sqrt2}2,\ 0$.

**Ejercicio 10.5** ★★☆. Prueba que $I_2$ y $\operatorname{diag}(1,4)$ son congruentes pero no semejantes.

**Pista.** Busca una $P$ diagonal. Para la semejanza, compara los autovalores.

**Solución.** Con $P=\operatorname{diag}(1,2)$: $P^{\mathsf T}IP=\operatorname{diag}(1,4)$. No son semejantes: los autovalores de $I_2$ son $1,1$ y los de $\operatorname{diag}(1,4)$ son $1,4$ (y $P^{-1}I_2P=I_2$ para todo $P$, así que $I_2$ solo es semejante a sí misma).

**Ejercicio 10.6** ★★☆. ¿Son congruentes $\begin{pmatrix}1&0\\0&-1\end{pmatrix}$ y $\begin{pmatrix}0&1\\1&0\end{pmatrix}$? ¿Y la primera con $I_2$?

**Pista.** Compara la inercia. Para la primera pareja, busca $\mathbf p_1,\mathbf p_2$ con $B(\mathbf p_i,\mathbf p_i)=0$ y $B(\mathbf p_1,\mathbf p_2)=1$.

**Solución.** La segunda tiene autovalores $1$ y $-1$: inercia $(1,1,0)$, igual que la primera; son congruentes. Con $\mathbf p_1=(1,1)$ y $\mathbf p_2=(\tfrac12,-\tfrac12)$: $B(\mathbf p_1,\mathbf p_1)=1-1=0$, $B(\mathbf p_2,\mathbf p_2)=\tfrac14-\tfrac14=0$, $B(\mathbf p_1,\mathbf p_2)=\tfrac12+\tfrac12=1$, es decir, $P=\begin{pmatrix}1&\tfrac12\\1&-\tfrac12\end{pmatrix}$. Con $I_2$ (inercia $(2,0,0)$) no son congruentes, por [Teorema 10.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-sylvester).

**Ejercicio 10.7** ★★★. Sea $B$ simétrica real con $p$ positivos en una diagonalización. Prueba que si $W$ es un subespacio con $B(\mathbf w,\mathbf w)>0$ para todo $\mathbf w\neq\mathbf 0$ de $W$, entonces $\dim W\le p$.

**Pista.** Si $\dim W>p$, corta $W$ con el subespacio generado por los vectores no positivos de una base diagonalizante, de dimensión $n-p$.

**Solución.** Sea $N=\operatorname{gen}\{\mathbf w_{p+1},\dots,\mathbf w_n\}$ con $B(\mathbf w,\mathbf w)\le0$ para todo $\mathbf w\in N$ (como en la demostración de [Teorema 10.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-sylvester)). Si $\dim W>p$, entonces $\dim(W\cap N)\ge\dim W+(n-p)-n>0$ y hay $\mathbf u\ne\mathbf 0$ en $W\cap N$ con $B(\mathbf u,\mathbf u)>0$ y $\le0$: absurdo. Luego $\dim W\le p$.

**Ejercicio 10.8** ★★★. Diagonaliza por congruencia la matriz hermítica $A=\begin{pmatrix}1&i\\-i&0\end{pmatrix}$ y da su inercia.

**Pista.** $H(\mathbf x,\mathbf x)=\mathbf x^*A\mathbf x=\lvert x_1\rvert^2+i\,\overline{x_1}x_2-i\,\overline{x_2}x_1$. Completa el módulo al cuadrado de $x_1+ix_2$.

**Solución.** $\lvert x_1+ix_2\rvert^2=\lvert x_1\rvert^2+\lvert x_2\rvert^2+i\,\overline{x_1}x_2-i\,\overline{x_2}x_1$, así que $H(\mathbf x,\mathbf x)=\lvert x_1+ix_2\rvert^2-\lvert x_2\rvert^2$. Con $y_1=x_1+ix_2$, $y_2=x_2$ (o sea $x_1=y_1-iy_2$, $P=\begin{pmatrix}1&-i\\0&1\end{pmatrix}$) se obtiene $P^*AP=\operatorname{diag}(1,-1)$: inercia $(1,1,0)$. Se confirma con el determinante: $0\cdot1-i\cdot(-i)=-1<0$, un positivo y un negativo.

## Con la IA

### Prompt para la IA: Revisar mi diagonalización

```
Te paso una matriz simétrica de $3\times3$ y la diagonal que obtuve completando cuadrados, junto con la $P$. No me des la respuesta: comprueba que $P^{\mathsf T}AP$ da mi diagonal, dime qué inercia sale y si mi $P$ es invertible, y dime en qué paso del método de Lagrange se rompería si un pivote fuera cero.
```

### Prompt para la IA: Congruente o semejante

```
Dame seis parejas de matrices simétricas $2\times2$. Para cada una te digo si son congruentes, semejantes, las dos cosas o ninguna, y tú me pides que justifique con la inercia y los autovalores antes de corregirme.
```

## La idea clave

Una forma bilineal tiene una matriz en cada base, y al cambiar de base esa matriz cambia por congruencia, $P^{\mathsf T}AP$, no por semejanza. Se puede diagonalizar completando cuadrados, y aunque la diagonal depende de la base, el número de positivos, negativos y ceros no depende: es la inercia de Sylvester, y con ella el rango y la signatura clasifican las formas simétricas reales.

## Pruébate

### Pruébate

- **¿Cómo se calcula $B(\mathbf u,\mathbf v)$ con la matriz de $B$ en una base?**
  Respuesta: Como $[\mathbf u]^{\mathsf T}[B][\mathbf v]$: coordenadas de $\mathbf u$ en fila, matriz y coordenadas de $\mathbf v$ en columna.
- **Si $[B]_{\mathcal B}=A$, ¿cuál es la matriz en una base nueva con matriz de cambio $P$?**
  Respuesta: $P^{\mathsf T}AP$ (congruencia); en cambio, la de un operador es $P^{-1}AP$ (semejanza).
- **¿Cuándo coinciden congruencia y semejanza?**
  Respuesta: Cuando $P$ es ortogonal, porque entonces $P^{\mathsf T}=P^{-1}$.
- **¿Qué afirma la ley de inercia de Sylvester?**
  Respuesta: Que el número de entradas positivas, negativas y nulas de una diagonalización de una forma simétrica real no depende de la base escogida.
- **¿Qué son el rango y la signatura?**
  Respuesta: $r=p+q$ y $s=p-q$, con $p$ y $q$ las cantidades de positivos y negativos; con $z=n-r$ clasifican las formas simétricas reales salvo congruencia.
- **¿Qué cambia en una forma hermítica respecto de una bilineal?**
  Respuesta: Se conjuga el segundo argumento, la matriz es hermítica y su diagonal es real; la ley de Sylvester sigue valiendo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una forma bilineal no degenerada y qué relación tiene con el isomorfismo $V\to V^*$?
   Pista: busca «nondegenerate bilinear form musical isomorphism».
2. ¿Qué es un grupo ortogonal $O(p,q)$ y cómo se relaciona con las transformaciones de Lorentz?
   Pista: busca «indefinite orthogonal group O(p,q) Lorentz group».
3. ¿Por qué la identidad de polarización divide entre $2$ y qué pasa con las formas simétricas en un cuerpo de característica $2$?
   Pista: busca «symmetric bilinear form characteristic 2 polarization».
4. El texto factoriza $A=LDL^{\mathsf T}$ «si no hace falta intercambiar nada»: ¿qué pasa con $\begin{pmatrix}0&1\\1&0\end{pmatrix}$, y qué son los pivotes de bloque $2\times2$ de la factorización de Bunch-Kaufman?
   Pista: busca «Bunch-Kaufman pivoting symmetric indefinite factorization».
5. ¿Qué son las formas simplécticas (antisimétricas no degenerables) y dónde se usan?
   Pista: busca «symplectic form Hamiltonian mechanics».

## Para saber más

### Para saber más

- [Bilinear form](https://en.wikipedia.org/wiki/Bilinear_form) · definición, matriz y cambio de base, en inglés
- [Sylvester's law of inertia](https://en.wikipedia.org/wiki/Sylvester%27s_law_of_inertia) · enunciado y demostración, en inglés
- [Congruence (matrices)](https://en.wikipedia.org/wiki/Matrix_congruence) · la relación de congruencia, en inglés
- [Minkowski space](https://en.wikipedia.org/wiki/Minkowski_space) · la forma de signatura no definida de la relatividad, en inglés
- [scipy.linalg.ldl](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.ldl.html) · la factorización LDL^{\mathsf T} de matrices simétricas, en inglés
