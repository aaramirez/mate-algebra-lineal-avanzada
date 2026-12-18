---
titulo: "Espacios con producto interno"
curso: "Álgebra lineal avanzada"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Espacios con producto interno

*Un espacio vectorial, por sí solo, no sabe medir: no dice cuánto mide un vector ni qué ángulo forman dos. Es un mapa sin escala ni transportador. El producto interno añade las dos cosas, y con ellas aparecen la longitud, la distancia, el ángulo y la perpendicularidad. Este capítulo fija sus axiomas, los comprueba en ejemplos que no son flechas (matrices y funciones), demuestra la desigualdad de Cauchy-Schwarz, que hace posible hablar de ángulos, y termina con una sorpresa: el coeficiente de correlación de la estadística es el coseno de un ángulo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html.

El material de Matemática está en proceso de curado: puede tener errores.

## El producto interno en Rⁿ y sus axiomas

En [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html) el producto $\mathbf x^{\mathsf T}\mathbf y$ de dos columnas era solo una cuenta: la suma de los productos entrada por entrada. Aquí esa cuenta se vuelve una herramienta: con ella se mide. Piensa en una ciudad dibujada sin escala. Sabes qué calles se cruzan, pero no cuántos metros hay entre dos esquinas ni si una esquina es recta. El producto interno es la escala y el transportador. Se define por lo que debe cumplir, no por una fórmula, y por eso sirve en espacios muy distintos.

**Definición 7.1** (producto interno real). Sea $V$ un espacio vectorial sobre $\mathbb R$. Un **producto interno** (*inner product*) es una función $\langle\cdot,\cdot\rangle\colon V\times V\to\mathbb R$ que cumple, para todo $\mathbf u,\mathbf v,\mathbf w\in V$ y $a,b\in\mathbb R$:

(i) **simetría**: $\langle\mathbf u,\mathbf v\rangle=\langle\mathbf v,\mathbf u\rangle$;

(ii) **linealidad en el primer argumento**: $\langle a\mathbf u+b\mathbf w,\mathbf v\rangle=a\langle\mathbf u,\mathbf v\rangle+b\langle\mathbf w,\mathbf v\rangle$;

(iii) **positividad**: $\langle\mathbf v,\mathbf v\rangle>0$ si $\mathbf v\neq\mathbf 0$.

Un espacio con producto interno se llama *inner product space* (si tiene dimensión finita y es real, también espacio euclídeo).

De (i) y (ii) sale que también es lineal en el segundo argumento, y de la linealidad, que $\langle\mathbf 0,\mathbf v\rangle=0$; por tanto $\langle\mathbf v,\mathbf v\rangle=0$ solo para $\mathbf v=\mathbf 0$. El ejemplo de siempre es $V=\mathbb R^n$ con $\langle\mathbf x,\mathbf y\rangle=\sum_k x_ky_k=\mathbf x^{\mathsf T}\mathbf y$: simétrico y lineal porque la suma lo es, y positivo porque $\langle\mathbf x,\mathbf x\rangle=\sum_k x_k^2$ solo se anula si todas las entradas son cero.

Dos contraejemplos muestran que cada axioma pesa. La función $\langle\mathbf u,\mathbf v\rangle=u_1v_1-u_2v_2$ es simétrica y bilineal, pero $\langle(0,1),(0,1)\rangle=-1$: no cumple (iii). Es la métrica de la relatividad especial, que se estudia en el [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html). Y $\langle\mathbf u,\mathbf v\rangle=u_1v_1$ en $\mathbb R^2$ cumple (i) y (ii), pero $\langle(0,1),(0,1)\rangle=0$ con $(0,1)\neq\mathbf 0$: no distingue el vector nulo.

*Diagrama: **Qué da un producto interno.** De una sola función $\langle\mathbf u,\mathbf v\rangle$ salen la norma, la distancia, el ángulo y la perpendicularidad. Los números son los de $\mathbf u=(3,1)$ y $\mathbf v=(1,2)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-1))

*Diagrama: **Los axiomas, real frente a hermítico.** Lo único que cambia al pasar a los complejos (sección 6) es la simetría y el segundo argumento, que se conjugan.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-2))

## Ejemplos: ponderado, de matrices y de funciones continuas

El producto usual no es el único sobre $\mathbb R^n$. Si $G$ es una matriz simétrica, $\langle\mathbf u,\mathbf v\rangle_G=\mathbf u^{\mathsf T}G\mathbf v$ cumple (i) y (ii) siempre. Falta (iii), y ahí manda $G$. Con $G=\operatorname{diag}(w_1,\dots,w_n)$ queda el producto **ponderado** $\sum_k w_ku_kv_k$, que es producto interno exactamente cuando todos los pesos son positivos. En general (todo producto interno de $\mathbb R^n$ es de esta forma, con $G=(\langle\mathbf e_i,\mathbf e_j\rangle)$) la condición es que $G$ sea definida positiva (*positive definite*), tema del [capítulo 11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html). Para $2\times2$ se puede probar a mano.

**Proposición 7.2** (producto interno de una matriz 2×2). Sea $G=\begin{pmatrix}a&b\\b&c\end{pmatrix}$ simétrica. Entonces $\mathbf u^{\mathsf T}G\mathbf v$ es un producto interno si y solo si $a>0$ y $ac-b^2>0$.

**Demostración · [Proposición 7.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-matriz-g).** Completar el cuadrado da, para $a\neq0$, $\;\mathbf x^{\mathsf T}G\mathbf x=ax^2+2bxy+cy^2=a\bigl(x+\tfrac bay\bigr)^2+\tfrac{ac-b^2}{a}y^2$. Si $a>0$ y $ac-b^2>0$, es una suma de dos términos no negativos que solo se anula con $y=0$ y luego $x=0$: vale (iii). Recíprocamente, (iii) con $\mathbf x=(1,0)$ da $a>0$, y con $\mathbf x=(-b,a)$ da $a(ac-b^2)>0$, o sea $ac-b^2>0$. $\blacksquare$

∎

**Ejemplo 7.3** (la matriz simétrica del curso). Con $G=A_1=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ se tiene $a=2>0$ y $ac-b^2=3>0$: es un producto interno, $\langle\mathbf u,\mathbf v\rangle=2u_1v_1+u_1v_2+u_2v_1+2u_2v_2$. Aquí $\langle\mathbf e_1,\mathbf e_1\rangle=2$ y $\langle\mathbf e_1,\mathbf e_2\rangle=1$: los vectores canónicos ya no miden 1 ni son perpendiculares. En cambio $(1,1)$ y $(1,-1)$ sí lo son: $\langle(1,1),(1,-1)\rangle=(1,1)\cdot A_1(1,-1)=(1,1)\cdot(1,-1)=0$. La silla $\begin{pmatrix}1&2\\2&1\end{pmatrix}$ tiene $ac-b^2=-3$: no es producto interno.

*Diagrama: **La forma del «círculo» depende del producto.** Los vectores de norma 1 forman un círculo con el producto usual y una elipse con $G=A_1$; los ejes de la elipse son las direcciones perpendiculares para ese producto.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-3))

> **Laboratorio interactivo: Cambia el producto interno: con una matriz de pesos, mira cómo el círculo unidad se vuelve elipse y cambian los ángulos rectos**
>
> Elige la matriz simétrica $G$ y arrastra $\mathbf u$ y $\mathbf v$. El conjunto de vectores de norma 1 para $\langle\cdot,\cdot\rangle_G$ aparece en azul, el círculo usual en guiones, y la lectura compara el ángulo usual con el ángulo para $G$. Con una $G$ que no cumple $a>0$ y $ac-b^2>0$ el laboratorio avisa que no es un producto interno.
>
> Arrastra los puntos naranjas (u y v, con coordenadas enteras) o cambia a, b, c. La recta verde es la de los vectores perpendiculares a u para el producto de G; la de guiones, la de los perpendiculares usuales.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-lab-1

Hay una manera de ver todos los productos internos de un espacio de dimensión finita con una sola tabla. Si $\mathcal B=\{\mathbf b_1,\dots,\mathbf b_n\}$ es una base y $G=(\langle\mathbf b_i,\mathbf b_j\rangle)$ es la **matriz de Gram** (*Gram matrix*) de esa base, entonces, por la bilinealidad, $\langle\mathbf u,\mathbf v\rangle=[\mathbf u]_{\mathcal B}^{\mathsf T}\,G\,[\mathbf v]_{\mathcal B}$: basta conocer los $n^2$ productos entre los vectores de la base. Para $\mathbb R^n$ con el producto usual y la base canónica, $G=I_n$; para el producto $\langle\cdot,\cdot\rangle_G$ de arriba y la canónica, es la propia $G$. Cambiar de base cambia la matriz de Gram, y cómo cambia (por congruencia $P^{\mathsf T}GP$) es el asunto del [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html).

El segundo ejemplo ya no usa flechas. En el espacio $M_{m\times n}(\mathbb R)$ se define $\langle A,B\rangle=\operatorname{tr}(A^{\mathsf T}B)=\sum_{i,j}a_{ij}b_{ij}$ (la [traza](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html) de $A^{\mathsf T}B$ suma justo los productos de entradas del mismo lugar). Es el producto usual de $\mathbb R^{mn}$ con las entradas escritas en tabla, así que cumple los axiomas. Por ejemplo, $\|I_2\|^2=1+1=2$ y $\bigl\langle\begin{pmatrix}1&2\\3&4\end{pmatrix},I_2\bigr\rangle=1+4=5$. Su norma, $\sqrt{\sum a_{ij}^2}$, es la de Frobenius, que reaparece en el [capítulo 12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html).

El tercero cambia la suma por una integral. En $C[a,b]$, las funciones continuas, se define $\langle f,g\rangle=\int_a^b f(x)g(x)\,dx$. Es simétrico y lineal porque la integral lo es. La positividad usa la continuidad: si $f$ no es la función cero, hay un intervalo donde $|f|>\delta>0$, y entonces $\int f^2>0$. Sin continuidad falla (una función que vale 0 salvo en un punto tiene integral cero); arreglarlo da los espacios $L^2$ del [capítulo 14](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html). Con $[a,b]=[-1,1]$, $\langle1,x\rangle=0$ y $\langle1,x^2\rangle=\tfrac23$; con $[-\pi,\pi]$, $\langle\operatorname{sen},\cos\rangle=0$ y $\|\operatorname{sen}\|^2=\pi$.

*Diagrama: **Cuatro espacios, cuatro productos.** En todos vale lo mismo que en $\mathbb R^n$: lo que sigue (normas, ángulos, desigualdades) solo usa los axiomas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-4))

## Norma, distancia y ángulo

Con los axiomas ya se puede medir. La longitud de un vector es la raíz de su producto consigo mismo, que existe porque $\langle\mathbf v,\mathbf v\rangle\ge0$.

**Definición 7.4** (norma, distancia y ángulo). En un espacio con producto interno real, la **norma** (*norm*) de $\mathbf v$ es $\lVert\mathbf v\rVert=\sqrt{\langle\mathbf v,\mathbf v\rangle}$; la **distancia** entre $\mathbf u$ y $\mathbf v$ es $d(\mathbf u,\mathbf v)=\lVert\mathbf u-\mathbf v\rVert$; y el **ángulo** entre $\mathbf u,\mathbf v\neq\mathbf 0$ es el único $\theta\in[0,\pi]$ con

$$
\cos\theta=\frac{\langle\mathbf u,\mathbf v\rangle}{\lVert\mathbf u\rVert\,\lVert\mathbf v\rVert}.
$$

La fórmula del ángulo solo tiene sentido si el cociente cae en $[-1,1]$: eso lo garantiza la siguiente sección. De la definición salen $\lVert c\mathbf v\rVert=|c|\lVert\mathbf v\rVert$ y que $\mathbf v/\lVert\mathbf v\rVert$ tiene norma 1 (es **unitario**). Un ejemplo: para $\mathbf u=(1,1,0)$ y $\mathbf v=(1,0,1)$, $\langle\mathbf u,\mathbf v\rangle=1$ y $\lVert\mathbf u\rVert=\lVert\mathbf v\rVert=\sqrt2$, así que $\cos\theta=\tfrac12$ y $\theta=60^\circ$.

*Diagrama: **El ángulo.** Para $\mathbf u=(3,1)$ y $\mathbf v=(1,2)$: $\cos\theta=5/(\sqrt{10}\sqrt5)=\sqrt2/2$, así que $\theta=45^\circ$. A la derecha, la lectura del coseno.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-5))

También se mide con funciones. En $C[-\pi,\pi]$, $\lVert\operatorname{sen}\rVert=\sqrt\pi$, y la distancia entre $\operatorname{sen}$ y $\cos$ es $\lVert\operatorname{sen}-\cos\rVert=\sqrt{\pi+\pi-0}=\sqrt{2\pi}\approx2{,}507$. Esa distancia no mide cuánto se separan las gráficas en un punto: mide el **error cuadrático medio** acumulado en todo el intervalo, que es la distancia que usa la aproximación por mínimos cuadrados.

Dos identidades muestran que la norma y el producto interno se determinan uno al otro. Desarrollando $\lVert\mathbf u\pm\mathbf v\rVert^2=\lVert\mathbf u\rVert^2\pm2\langle\mathbf u,\mathbf v\rangle+\lVert\mathbf v\rVert^2$ se obtienen la ley del paralelogramo y la polarización (*polarization identity*):

$$
\lVert\mathbf u+\mathbf v\rVert^2+\lVert\mathbf u-\mathbf v\rVert^2=2\lVert\mathbf u\rVert^2+2\lVert\mathbf v\rVert^2,\qquad\langle\mathbf u,\mathbf v\rangle=\tfrac14\bigl(\lVert\mathbf u+\mathbf v\rVert^2-\lVert\mathbf u-\mathbf v\rVert^2\bigr).
$$

La primera dice que en un paralelogramo la suma de los cuadrados de las diagonales es la de los cuadrados de los cuatro lados. Sirve para descartar normas: $\lVert\mathbf x\rVert_1=\sum|x_k|$ no viene de ningún producto interno, porque con $\mathbf e_1,\mathbf e_2$ da $4+4\neq2+2$.

## La desigualdad de Cauchy-Schwarz, con demostración, y la triangular

Hay que probar que el coseno no se sale de $[-1,1]$. La idea es descomponer $\mathbf u$ en una parte sobre la recta de $\mathbf v$ y un resto perpendicular, y usar que una longitud al cuadrado no es negativa.

**Teorema 7.5** (desigualdad de Cauchy-Schwarz). Para todo $\mathbf u,\mathbf v$ de un espacio con producto interno real, $\;|\langle\mathbf u,\mathbf v\rangle|\le\lVert\mathbf u\rVert\,\lVert\mathbf v\rVert$, y la igualdad ocurre si y solo si $\mathbf u,\mathbf v$ son linealmente dependientes.

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-cauchy-schwarz).** Si $\mathbf v=\mathbf 0$ ambos lados valen 0 y los vectores son dependientes. Sea $\mathbf v\neq\mathbf 0$, $c=\langle\mathbf u,\mathbf v\rangle/\langle\mathbf v,\mathbf v\rangle$ y $\mathbf w=\mathbf u-c\mathbf v$. Entonces $\langle\mathbf w,\mathbf v\rangle=\langle\mathbf u,\mathbf v\rangle-c\langle\mathbf v,\mathbf v\rangle=0$, y por tanto

$$
0\le\langle\mathbf w,\mathbf w\rangle=\langle\mathbf w,\mathbf u\rangle-c\langle\mathbf w,\mathbf v\rangle=\langle\mathbf u,\mathbf u\rangle-c\langle\mathbf v,\mathbf u\rangle=\lVert\mathbf u\rVert^2-\frac{\langle\mathbf u,\mathbf v\rangle^2}{\lVert\mathbf v\rVert^2}.
$$

Multiplicando por $\lVert\mathbf v\rVert^2$ queda $\langle\mathbf u,\mathbf v\rangle^2\le\lVert\mathbf u\rVert^2\lVert\mathbf v\rVert^2$. La igualdad vale exactamente cuando $\langle\mathbf w,\mathbf w\rangle=0$, es decir $\mathbf w=\mathbf 0$, es decir $\mathbf u=c\mathbf v$; y si $\mathbf u=a\mathbf v$ para algún $a$, entonces $c=a$ y $\mathbf w=\mathbf 0$. $\blacksquare$

∎

*Diagrama: **La demostración en una figura.** $\mathbf u=c\mathbf v+\mathbf w$ con $\mathbf w\perp\mathbf v$ forma un triángulo rectángulo; la hipotenusa $\lVert\mathbf u\rVert$ no es menor que el cateto $|c|\lVert\mathbf v\rVert$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-6))

Un caso numérico: para $\mathbf u=(1,2,3)$ y $\mathbf v=(4,5,6)$, $\langle\mathbf u,\mathbf v\rangle^2=32^2=1024\le14\cdot77=1078$, y no hay igualdad porque no son paralelos. Con el teorema, el ángulo de la sección anterior queda bien definido. La desigualdad apareció para sumas con Cauchy en 1821, para integrales con Bunyakovski en 1859 y para productos internos generales con Schwarz a fines del siglo XIX, y hoy es la misma frase en cuatro lenguajes.

*Diagrama: **Un enunciado, cuatro lenguajes.** Sumas, integrales, estadística y geometría son el mismo teorema aplicado a cuatro productos internos.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-7))

> **Laboratorio interactivo: Cauchy-Schwarz: arrastra u y v y compara |⟨u, v⟩| con ‖u‖·‖v‖; mira que solo se igualan cuando están alineados**
>
> Arrastra $\mathbf u$ y $\mathbf v$ en el plano (con coordenadas enteras) y elige el producto interno. Dos barras comparan $|\langle\mathbf u,\mathbf v\rangle|$ con $\lVert\mathbf u\rVert\lVert\mathbf v\rVert$, y la lectura muestra, con fracciones exactas, que la diferencia de cuadrados vale $\det(G)\cdot\det[\mathbf u\ \mathbf v]^2$: cero solo si están alineados.
>
> Arrastra los puntos naranjas (u y v, coordenadas enteras). La barra de arriba es |⟨u, v⟩|; la de abajo, ‖u‖‖v‖. Solo miden lo mismo cuando u y v están sobre una misma recta por el origen.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-lab-3

Una lectura útil: entre todos los vectores unitarios $\mathbf x$, el valor $\langle\mathbf a,\mathbf x\rangle$ nunca pasa de $\lVert\mathbf a\rVert$, y lo alcanza $\mathbf x=\mathbf a/\lVert\mathbf a\rVert$. Es decir, el funcional $\mathbf x\mapsto\langle\mathbf a,\mathbf x\rangle$ del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html) crece más rápido en la dirección de $\mathbf a$, y su tasa de crecimiento máxima es la norma. Esa es la razón de que el gradiente apunte hacia donde una función sube más.

La segunda desigualdad es la que justifica que $d$ sea una distancia.

**Proposición 7.6** (desigualdad triangular). $\lVert\mathbf u+\mathbf v\rVert\le\lVert\mathbf u\rVert+\lVert\mathbf v\rVert$, con igualdad si y solo si uno de los vectores es un múltiplo no negativo del otro.

**Demostración · [Proposición 7.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-triangular).** Por la expansión de la sección anterior y Cauchy-Schwarz, $\lVert\mathbf u+\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+2\langle\mathbf u,\mathbf v\rangle+\lVert\mathbf v\rVert^2\le\lVert\mathbf u\rVert^2+2\lVert\mathbf u\rVert\lVert\mathbf v\rVert+\lVert\mathbf v\rVert^2=(\lVert\mathbf u\rVert+\lVert\mathbf v\rVert)^2$; se toma raíz cuadrada. Hay igualdad exactamente si $\langle\mathbf u,\mathbf v\rangle=\lVert\mathbf u\rVert\lVert\mathbf v\rVert$, que por la igualdad de Cauchy-Schwarz significa $\mathbf u=c\mathbf v$ (o $\mathbf v=\mathbf 0$) con $c\ge0$. $\blacksquare$

∎

Aplicada a $\mathbf u-\mathbf v$ y $\mathbf v-\mathbf w$ da $d(\mathbf u,\mathbf w)\le d(\mathbf u,\mathbf v)+d(\mathbf v,\mathbf w)$: ir directo nunca es más largo que dar un rodeo.

## Ortogonalidad y el teorema de Pitágoras

Cuando el coseno vale 0, el ángulo es recto. Esa es la definición, y no necesita dibujos: sirve también para matrices y funciones.

**Definición 7.7** (ortogonalidad). Dos vectores son **ortogonales** (*orthogonal*), $\mathbf u\perp\mathbf v$, si $\langle\mathbf u,\mathbf v\rangle=0$. Un conjunto es ortogonal si lo son sus elementos de dos en dos.

El vector $\mathbf 0$ es ortogonal a todo, y es el único ortogonal a sí mismo. Con una pequeña cuenta se obtiene que la ortogonalidad implica independencia.

**Proposición 7.8** (ortogonales implica independientes). Un conjunto ortogonal de vectores no nulos es linealmente independiente.

**Demostración · [Proposición 7.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-independientes).** Si $\sum_ic_i\mathbf v_i=\mathbf 0$, se toma el producto interno con $\mathbf v_j$: todos los términos con $i\neq j$ se anulan y queda $c_j\lVert\mathbf v_j\rVert^2=0$; como $\mathbf v_j\neq\mathbf 0$, $c_j=0$. $\blacksquare$

∎

**Teorema 7.9** (Pitágoras). Si $\mathbf u\perp\mathbf v$, entonces $\lVert\mathbf u+\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+\lVert\mathbf v\rVert^2$. En un espacio real vale también el recíproco.

**Demostración · [Teorema 7.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-pitagoras).** Por la expansión, $\lVert\mathbf u+\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+2\langle\mathbf u,\mathbf v\rangle+\lVert\mathbf v\rVert^2$. El término del medio es $0$ exactamente cuando $\mathbf u\perp\mathbf v$. $\blacksquare$

∎

Por inducción, $\lVert\mathbf v_1+\cdots+\mathbf v_k\rVert^2=\sum\lVert\mathbf v_i\rVert^2$ para un conjunto ortogonal. La expansión es también la ley de los cosenos: el signo de $\langle\mathbf u,\mathbf v\rangle$ dice si la diagonal es más larga (ángulo agudo), igual (recto) o más corta (obtuso) que la hipotenusa «pitagórica».

*Diagrama: **Tres ángulos, tres resultados.** Con $\mathbf u=(3,0)$ y tres elecciones de $\mathbf v$, la norma de la suma queda por encima, igual o por debajo de la de Pitágoras según el signo de $\langle\mathbf u,\mathbf v\rangle$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-8))

> **Laboratorio interactivo: Pitágoras con normas: arrastra u y v y mira cuándo ‖u + v‖² = ‖u‖² + ‖v‖²**
>
> Arrastra $\mathbf u$ y $\mathbf v$ (coordenadas enteras); $\mathbf v$ se dibuja en la punta de $\mathbf u$ y la diagonal es $\mathbf u+\mathbf v$. La lectura compara los dos lados con enteros exactos y muestra que la diferencia es $2\langle\mathbf u,\mathbf v\rangle$. El botón «Hacer v perpendicular» gira $\mathbf v$ a $(-u_2,u_1)$.
>
> Arrastra los puntos naranjas: el de u (la punta de u) y el de v (la punta de la suma u + v). Coordenadas enteras.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-lab-4

Pitágoras es lo que hace que muchas sumas de cuadrados se separen en partes. Si un vector se escribe como suma de piezas ortogonales, su norma al cuadrado es la suma de las normas de las piezas, sin términos cruzados: se pierde el $2\langle\mathbf u,\mathbf v\rangle$ y todo se simplifica. Esta propiedad, con las piezas elegidas con cuidado, será la descomposición de la variabilidad de los datos en una parte explicada y un residuo ([capítulo 13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html)).

En $C[-\pi,\pi]$, $\operatorname{sen}$ y $\cos$ son perpendiculares, así que $\lVert\operatorname{sen}+\cos\rVert^2=\pi+\pi=2\pi$: se puede aplicar Pitágoras a funciones. También hay ángulos entre funciones: en $C[-1,1]$, $\cos\theta=\langle1,x^2\rangle/(\lVert1\rVert\lVert x^2\rVert)=\tfrac23\big/\sqrt{2\cdot\tfrac25}=\tfrac{\sqrt5}3$, unos $41{,}8^\circ$.

> **Laboratorio interactivo: Funciones perpendiculares: elige dos funciones en [−π, π] y mira el área bajo su producto; sen x y cos x dan cero**
>
> Elige $f$ y $g$ entre ocho funciones. Se dibujan las dos y su producto, con el área positiva y la negativa en colores distintos. La lectura da $\langle f,g\rangle$ exacto (de una tabla calculada con álgebra simbólica), las normas, el coseno del ángulo y una comprobación numérica con la regla de Simpson.
>
> El producto interno ⟨f, g⟩ es el área con signo bajo f·g entre −π y π: lo que queda por encima del eje suma, lo que queda por debajo resta. Si se compensan, f y g son perpendiculares.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-lab-5

## Producto interno hermítico en Cⁿ

En $\mathbb C$ la definición real falla: para $z=i$, $z\cdot z=-1<0$, y no habría longitudes. La salida es conjugar. Se pide que $\langle\mathbf v,\mathbf v\rangle$ sea un número real positivo, y eso se logra con $\sum v_k\bar v_k=\sum|v_k|^2$.

**Definición 7.10** (producto interno hermítico). Sea $V$ un espacio vectorial sobre $\mathbb C$. Un **producto interno hermítico** (*Hermitian inner product*) es una función $\langle\cdot,\cdot\rangle\colon V\times V\to\mathbb C$ con: (i) $\langle\mathbf u,\mathbf v\rangle=\overline{\langle\mathbf v,\mathbf u\rangle}$; (ii) lineal en el primer argumento; (iii) $\langle\mathbf v,\mathbf v\rangle>0$ si $\mathbf v\neq\mathbf 0$ (es real por (i)). De (i) y (ii) sale que es **conjugado-lineal** en el segundo: $\langle\mathbf u,a\mathbf v\rangle=\bar a\langle\mathbf u,\mathbf v\rangle$.

La convención de este curso es la de los matemáticos: lineal en el primer argumento. La física (la notación $\langle\psi|\varphi\rangle$ de la mecánica cuántica) usa la opuesta, conjugado-lineal en el primero; los resultados son los mismos con el orden cambiado. En $\mathbb C^n$ el estándar es $\langle\mathbf x,\mathbf y\rangle=\sum_kx_k\bar y_k=\mathbf y^*\mathbf x$, con $A^*=\overline A^{\mathsf T}$ la conjugada transpuesta; en $\mathbb R^n$ la conjugación no hace nada y se recupera el real. Ejemplo: con $\mathbf u=(1,i)$ y $\mathbf v=(i,1)$, $\langle\mathbf u,\mathbf v\rangle=1\cdot\bar i+i\cdot\bar1=-i+i=0$ y $\lVert\mathbf u\rVert^2=|1|^2+|i|^2=2$. Las matrices complejas también forman un espacio con producto: $\langle A,B\rangle=\operatorname{tr}(B^*A)$.

Se puede ver $\mathbb C^n$ como $\mathbb R^{2n}$ (cada $z_k=a_k+ib_k$ aporta dos coordenadas) y entonces $\lVert\mathbf z\rVert^2=\sum(a_k^2+b_k^2)$ es la norma usual de $\mathbb R^{2n}$: la norma hermítica no inventa longitudes nuevas. Lo que añade es el producto con parte imaginaria, que registra a la vez el ángulo y el giro relativo.

La norma y la distancia se definen igual. Lo que cambia es el ángulo: $\langle\mathbf u,\mathbf v\rangle$ es un número complejo y no hay un $\theta$ natural; se conserva la ortogonalidad. Las dos desigualdades siguen valiendo, con el módulo.

**Teorema 7.11** (Cauchy-Schwarz y triangular en ℂⁿ). En un espacio con producto interno hermítico, $|\langle\mathbf u,\mathbf v\rangle|\le\lVert\mathbf u\rVert\lVert\mathbf v\rVert$ y $\lVert\mathbf u+\mathbf v\rVert\le\lVert\mathbf u\rVert+\lVert\mathbf v\rVert$.

**Demostración · [Teorema 7.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-cs-hermitico).** Se repite la prueba del [Teorema 7.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-cauchy-schwarz) con $\mathbf v\neq\mathbf 0$, $c=\langle\mathbf u,\mathbf v\rangle/\langle\mathbf v,\mathbf v\rangle$ y $\mathbf w=\mathbf u-c\mathbf v$, que sigue cumpliendo $\langle\mathbf w,\mathbf v\rangle=0$. Como $\langle\mathbf w,c\mathbf v\rangle=\bar c\langle\mathbf w,\mathbf v\rangle=0$, $0\le\langle\mathbf w,\mathbf w\rangle=\langle\mathbf w,\mathbf u\rangle=\lVert\mathbf u\rVert^2-c\langle\mathbf v,\mathbf u\rangle$, y $c\langle\mathbf v,\mathbf u\rangle=|\langle\mathbf u,\mathbf v\rangle|^2/\lVert\mathbf v\rVert^2$. Eso da la primera. Para la segunda, $\lVert\mathbf u+\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+2\operatorname{Re}\langle\mathbf u,\mathbf v\rangle+\lVert\mathbf v\rVert^2$ y $\operatorname{Re}z\le|z|\le\lVert\mathbf u\rVert\lVert\mathbf v\rVert$. $\blacksquare$

∎

Un cuidado con Pitágoras: en $\mathbb C$ la suma es $\lVert\mathbf u+\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+2\operatorname{Re}\langle\mathbf u,\mathbf v\rangle+\lVert\mathbf v\rVert^2$. Ortogonal implica la igualdad pitagórica, pero el recíproco falla: en $\mathbb C$ con $\langle z,w\rangle=z\bar w$, $\mathbf u=1$ y $\mathbf v=i$ cumplen $\lVert1+i\rVert^2=2=1+1$ y no son ortogonales ($\langle1,i\rangle=-i$).

## La correlación como coseno de un ángulo

Esta es la primera vez que la nube de datos del curso, las cinco personas de Álgebra lineal, se mira como geometría. Cada columna (horas de estudio, de sueño, nota) es un vector de $\mathbb R^5$. Al restar a cada una su media se obtienen las **columnas centradas**, $\mathbf x_c=\mathbf x-\bar x\mathbf 1$, que miden cuánto se aparta cada persona del promedio. Y el coeficiente de correlación de Pearson, que se enseña como una fórmula con sumas y raíces, resulta ser un coseno.

**Definición 7.12** (correlación). Sean $\mathbf x,\mathbf y\in\mathbb R^n$ no constantes. Su **correlación** (*correlation coefficient*) es

$$
r=\frac{\langle\mathbf x_c,\mathbf y_c\rangle}{\lVert\mathbf x_c\rVert\,\lVert\mathbf y_c\rVert}=\frac{\sum_i(x_i-\bar x)(y_i-\bar y)}{\sqrt{\sum_i(x_i-\bar x)^2}\sqrt{\sum_i(y_i-\bar y)^2}}=\cos\theta,
$$

el coseno del ángulo $\theta$ entre las dos columnas centradas.

Por Cauchy-Schwarz $|r|\le1$, y $r=\pm1$ exactamente cuando $\mathbf y_c=a\mathbf x_c$, es decir, cuando los puntos $(x_i,y_i)$ están sobre una recta (de pendiente positiva si $r=1$ y negativa si $r=-1$). Si $r=0$, las columnas centradas son ortogonales. Además $r$ no cambia al pasar de $x$ a $ax+b$ con $a>0$: el vector centrado se multiplica por $a$, y el coseno no ve la escala.

**Ejemplo 7.13** (estudio, sueño y nota). Con Ana, Bruno, Carla, Darío y Eva, $\mathbf x_c=(4,-2,2,-4,0)$ y $\mathbf y_c=(4,-1,2,-3,-2)$ (estudio y nota). Entonces $\langle\mathbf x_c,\mathbf y_c\rangle=34$, $\lVert\mathbf x_c\rVert^2=40$ y $\lVert\mathbf y_c\rVert^2=34$, así que $r=34/\sqrt{40\cdot34}=\sqrt{85}/10\approx0{,}922$ y $\theta\approx22{,}8^\circ$: dos vectores casi paralelos. Dividir $\langle\mathbf x_c,\mathbf y_c\rangle$ por $n-1=4$ da la covarianza $\tfrac{17}2$. Con el sueño centrado, $\mathbf s_c=(0,1,-1,2,-2)$, estudio y sueño dan $r=-12/\sqrt{40\cdot10}=-\tfrac35$ (quien más estudia duerme menos en esta nube), y sueño y nota, $r=-5/\sqrt{340}\approx-0{,}271$.

*Diagrama: **De la nube al ángulo.** Las dos columnas se centran, se miran como vectores de $\mathbb R^5$ y su coseno es la correlación.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-9))

Y el cero engaña. Con $\mathbf x=(-2,-1,0,1,2)$ y $\mathbf y=\mathbf x^2=(4,1,0,1,4)$, la media de $\mathbf y$ es 2 y $\mathbf y_c=(2,-1,-2,-1,2)$, así que $\langle\mathbf x_c,\mathbf y_c\rangle=-4+1+0-1+4=0$: la correlación es nula aunque $\mathbf y$ sea función exacta de $\mathbf x$. La correlación mide solo la dependencia **lineal**: el ángulo es recto, pero la relación existe, solo que es una parábola y no una recta.

Una correlación alta dice que las dos columnas apuntan en la misma dirección, no que una cause la otra. Y centrar importa: sin restar la media, el coseno de las columnas originales de estudio y nota sería $0{,}967$, no $0{,}922$. Restar la media será una proyección ortogonal en el [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html), y las covarianzas de todas las columnas juntas formarán la matriz que el [capítulo 9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html) diagonaliza.

> **Laboratorio interactivo: Correlación y ángulo: arrastra puntos de la nube y mira el coseno entre las dos columnas centradas**
>
> A la izquierda, los cinco puntos (estudio, nota); arrástralos (coordenadas enteras). A la derecha, las dos columnas centradas como flechas de longitud 1 con el ángulo $\theta$ que forman. La lectura da $\mathbf x_c$, $\mathbf y_c$, $\langle\mathbf x_c,\mathbf y_c\rangle$ y $r^2$ con fracciones exactas, y $r=\cos\theta$. También puedes cambiar a una nube más grande del mismo tipo.
>
> Arrastra un punto naranja (horas de estudio en el eje horizontal, nota en el vertical; coordenadas enteras). A la derecha, las columnas centradas como flechas de longitud 1: el coseno del ángulo entre ellas es la correlación.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-lab-2

### Práctica (en la terminal): El coeficiente de correlación es un coseno

Vas a centrar las columnas de la nube, calcular el coseno entre ellas con `@` y `np.linalg.norm`, y compararlo con `np.corrcoef`. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `correlacion_coseno.py` dentro de `algebra-lineal-avanzada`.

```
"""El coeficiente de correlación es el coseno del ángulo entre las columnas centradas.

Uso: python correlacion_coseno.py
"""
import numpy as np

estudio = np.array([10, 4, 8, 2, 6], dtype=float)
nota = np.array([16, 11, 14, 9, 10], dtype=float)
sueno = np.array([7, 8, 6, 9, 5], dtype=float)

def centrar(x):
    return x - x.mean()

def coseno(a, b):
    return (a @ b) / (np.linalg.norm(a) * np.linalg.norm(b))

xc, yc = centrar(estudio), centrar(nota)
c = coseno(xc, yc)
print("columnas centradas:", xc, yc)
print("producto interno:", xc @ yc, " normas al cuadrado:", xc @ xc, yc @ yc)
print("coseno:", round(c, 6), " ángulo en grados:", round(np.degrees(np.arccos(c)), 2))
print("np.corrcoef:", round(np.corrcoef(estudio, nota)[0, 1], 6))
print("diferencia:", abs(c - np.corrcoef(estudio, nota)[0, 1]))
print("sin centrar:", round(coseno(estudio, nota), 6))
print("estudio y sueño:", round(coseno(centrar(estudio), centrar(sueno)), 6), round(np.corrcoef(estudio, sueno)[0, 1], 6))
```

2. Córrelo:

```
# Windows
python correlacion_coseno.py

# macOS y Linux
python3 correlacion_coseno.py
```

En esta máquina, la salida fue:

```
columnas centradas: [ 4. -2.  2. -4.  0.] [ 4. -1.  2. -3. -2.]
producto interno: 34.0  normas al cuadrado: 40.0 34.0
coseno: 0.921954  ángulo en grados: 22.79
np.corrcoef: 0.921954
diferencia: 0.0
sin centrar: 0.967385
estudio y sueño: -0.6 -0.6
```

**Qué observar:** el coseno entre las columnas centradas y `np.corrcoef` dan el mismo número, 0,921954, con una diferencia de cero o de un redondeo del orden de $10^{-16}$: la correlación es exactamente ese coseno. Sin centrar sale 0,967, otro número, porque ya no mide el apartamiento del promedio. Y el producto 34 y las normas al cuadrado 40 y 34 son los del ejemplo.

> **En la práctica.** **Similitud coseno en buscadores y bases de datos vectoriales.** Para buscar documentos, canciones o imágenes parecidos, los sistemas convierten cada objeto en un vector (un conteo ponderado de palabras, o un vector que produce una red neuronal) y miden el parecido con el coseno del ángulo entre vectores, no con la distancia: dos textos sobre el mismo tema, uno largo y otro corto, apuntan en la misma dirección aunque sus longitudes difieran, y el coseno no ve la longitud. Si los vectores se normalizan a norma 1, el coseno es simplemente el producto interno, y por eso muchos índices vectoriales solo implementan productos internos (FAISS, por ejemplo, tiene índices de producto interno que equivalen a la similitud coseno con vectores normalizados). Hay bases de datos con el coseno como operación propia: la extensión pgvector de PostgreSQL tiene el operador `<=>` para la distancia coseno, que es $1-\cos\theta$, y Elasticsearch ofrece la similitud `cosine` en sus campos `dense_vector`. Detrás de cada «resultados parecidos» hay una desigualdad de Cauchy-Schwarz que asegura que el puntaje cae siempre entre $-1$ y $1$.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Comprueba que $\langle\mathbf u,\mathbf v\rangle=2u_1v_1+3u_2v_2$ es un producto interno en $\mathbb R^2$. Calcula $\langle(1,2),(3,-1)\rangle$ y $\lVert(1,2)\rVert$ con este producto.

**Pista.** Es $\mathbf u^{\mathsf T}G\mathbf v$ con $G=\operatorname{diag}(2,3)$: usa la [Proposición 7.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-matriz-g).

**Solución.** $a=2>0$ y $ac-b^2=6>0$, así que lo es. $\langle(1,2),(3,-1)\rangle=2\cdot3+3\cdot2\cdot(-1)=0$ (son ortogonales para este producto) y $\lVert(1,2)\rVert=\sqrt{2+12}=\sqrt{14}$.

**Ejercicio 7.2** ★☆☆. Halla el coseno del ángulo entre $(1,2,2)$ y $(3,0,4)$ con el producto usual.

**Pista.** Calcula $\langle\mathbf u,\mathbf v\rangle$ y las dos normas.

**Solución.** $\langle\mathbf u,\mathbf v\rangle=3+0+8=11$, $\lVert\mathbf u\rVert=3$, $\lVert\mathbf v\rVert=5$, y $\cos\theta=\tfrac{11}{15}$, unos $42{,}8^\circ$.

**Ejercicio 7.3** ★★☆. ¿Para qué valores de $k$ es $G=\begin{pmatrix}1&k\\k&4\end{pmatrix}$ la matriz de un producto interno?

**Pista.** Usa la [Proposición 7.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-matriz-g): $a>0$ y $ac-b^2>0$.

**Solución.** $a=1>0$ siempre, y $ac-b^2=4-k^2>0$ si y solo si $|k|<2$.

**Ejercicio 7.4** ★★☆. En $M_2(\mathbb R)$ con $\langle A,B\rangle=\operatorname{tr}(A^{\mathsf T}B)$, calcula el ángulo entre $I_2$ y $J=\begin{pmatrix}1&1\\1&1\end{pmatrix}$.

**Pista.** $\langle A,B\rangle$ es la suma de los productos entrada por entrada.

**Solución.** $\langle I,J\rangle=1+1=2$, $\lVert I\rVert=\sqrt2$, $\lVert J\rVert=2$, así que $\cos\theta=\tfrac2{2\sqrt2}=\tfrac{\sqrt2}2$ y $\theta=45^\circ$.

**Ejercicio 7.5** ★★☆. En $C[0,1]$ con $\langle f,g\rangle=\int_0^1fg$, halla el ángulo entre $1$ y $x$, y la constante $a$ para la que $x-a$ es ortogonal a $1$.

**Pista.** $\int_0^1x\,dx=\tfrac12$ y $\int_0^1x^2dx=\tfrac13$. Para $a$, plantea $\langle x-a,1\rangle=0$.

**Solución.** $\cos\theta=\tfrac12\big/(1\cdot\tfrac1{\sqrt3})=\tfrac{\sqrt3}2$, es decir $30^\circ$. Y $\langle x-a,1\rangle=\tfrac12-a=0$ da $a=\tfrac12$ (restar la media).

**Ejercicio 7.6** ★★☆. Usa Cauchy-Schwarz para probar que $(a+b+c)^2\le3(a^2+b^2+c^2)$ para todo real, y di cuándo hay igualdad.

**Pista.** Toma $\mathbf u=(a,b,c)$ y $\mathbf v=(1,1,1)$.

**Solución.** $\langle\mathbf u,\mathbf v\rangle=a+b+c$, $\lVert\mathbf v\rVert^2=3$, y el [Teorema 7.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-cauchy-schwarz) da la desigualdad. Hay igualdad si y solo si $\mathbf u$ es múltiplo de $(1,1,1)$, es decir, $a=b=c$.

**Ejercicio 7.7** ★★★. Demuestra la ley del paralelogramo en un espacio con producto interno real y úsala para probar que $\lVert\mathbf x\rVert_\infty=\max_k|x_k|$ no viene de ningún producto interno en $\mathbb R^2$.

**Pista.** Suma las expansiones de $\lVert\mathbf u+\mathbf v\rVert^2$ y $\lVert\mathbf u-\mathbf v\rVert^2$. Para la norma del máximo, prueba con $\mathbf e_1$ y $\mathbf e_2$.

**Solución.** Sumando, el término $2\langle\mathbf u,\mathbf v\rangle$ se cancela y queda $2\lVert\mathbf u\rVert^2+2\lVert\mathbf v\rVert^2$. Con $\mathbf e_1,\mathbf e_2$: $\lVert\mathbf e_1+\mathbf e_2\rVert_\infty=\lVert\mathbf e_1-\mathbf e_2\rVert_\infty=1$, de modo que el lado izquierdo vale $2$, y el derecho $2+2=4$. Como $2\neq4$, la norma del máximo no cumple la ley del paralelogramo.

**Ejercicio 7.8** ★★★. En $\mathbb C^2$ con el producto hermítico estándar, sean $\mathbf u=(1+i,2)$ y $\mathbf v=(i,1-i)$. Calcula $\langle\mathbf u,\mathbf v\rangle$, las normas, y verifica Cauchy-Schwarz.

**Pista.** $\langle\mathbf u,\mathbf v\rangle=u_1\bar v_1+u_2\bar v_2$; recuerda $\bar i=-i$ y $\overline{1-i}=1+i$.

**Solución.** $\langle\mathbf u,\mathbf v\rangle=(1+i)(-i)+2(1+i)=(1-i)+(2+2i)=3+i$. $\lVert\mathbf u\rVert^2=2+4=6$ y $\lVert\mathbf v\rVert^2=1+2=3$. Entonces $|3+i|^2=10\le6\cdot3=18$. No hay igualdad: no son dependientes.

## Con la IA

### Prompt para la IA: Verificar un producto interno

```
Quiero decidir si una función $\langle\mathbf u,\mathbf v\rangle$ que invento es un producto interno (por ejemplo $u_1v_1+2u_1v_2+2u_2v_1+3u_2v_2$ en $\mathbb R^2$). No me des la respuesta: pídeme que compruebe uno a uno los tres axiomas, y si falla alguno, ayúdame a encontrar un vector concreto que lo rompa. Después pídeme que explique cómo se ve el círculo unidad de ese producto.
```

### Prompt para la IA: Correlación como ángulo

```
Te paso dos listas de cinco números. Guíame para calcular su correlación como el coseno entre las columnas centradas, a mano, paso a paso: media, centrado, producto interno, normas. Luego dime qué ángulo es y qué diría la desigualdad de Cauchy-Schwarz si me saliera una correlación de 1,2.
```

## La idea clave

Un producto interno (simétrico, lineal y definido positivo; hermítico en $\mathbb C$) da longitudes, distancias, ángulos y perpendicularidad en cualquier espacio, de flechas, matrices o funciones. La desigualdad de Cauchy-Schwarz, $|\langle\mathbf u,\mathbf v\rangle|\le\lVert\mathbf u\rVert\lVert\mathbf v\rVert$, dice que el coseno no pasa de 1, y de ella salen la desigualdad triangular y el sentido de la correlación: el coseno entre dos columnas centradas.

## Pruébate

### Pruébate

- **¿Qué tres axiomas definen un producto interno real?**
  Respuesta: Simetría, linealidad en el primer argumento y positividad ($\langle\mathbf v,\mathbf v\rangle>0$ si $\mathbf v\neq\mathbf 0$).
- **¿Qué cambia en el caso complejo?**
  Respuesta: La simetría se conjuga, $\langle\mathbf u,\mathbf v\rangle=\overline{\langle\mathbf v,\mathbf u\rangle}$, y el producto es conjugado-lineal en el segundo argumento.
- **¿Cuándo se da la igualdad en Cauchy-Schwarz?**
  Respuesta: Cuando $\mathbf u$ y $\mathbf v$ son linealmente dependientes.
- **¿Qué dice $\lVert\mathbf u+\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+\lVert\mathbf v\rVert^2$?**
  Respuesta: Que $\mathbf u\perp\mathbf v$ (en un espacio real).
- **¿Cuánto vale $r$ para dos columnas centradas ortogonales?**
  Respuesta: Cero, porque su coseno es cero.
- **¿Por qué se centra antes de calcular la correlación?**
  Respuesta: Porque la correlación mide cómo se mueven las columnas respecto de su promedio; sin centrar es otro número.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la distancia de Mahalanobis y cómo usa una matriz $G=\Sigma^{-1}$ para medir distancias entre datos correlacionados?
   Pista: busca «Mahalanobis distance inverse covariance matrix».
2. ¿Qué es la desigualdad de Hölder y cómo generaliza Cauchy-Schwarz a las normas $\ell^p$?
   Pista: busca «Hölder inequality p q conjugate exponents».
3. ¿Por qué una matriz de Gram es semidefinida positiva?
   Pista: busca «Gram matrix positive semidefinite inner products».
4. ¿Cuándo una norma viene de un producto interno?
   Pista: busca «Jordan von Neumann theorem parallelogram law».
5. ¿Qué es un espacio de Hilbert y qué se le exige a un espacio con producto interno para que lo sea?
   Pista: busca «Hilbert space complete inner product space».

## Para saber más

### Para saber más

- [Dot products and duality, de 3Blue1Brown](https://www.3blue1brown.com/lessons/dot-products) · el producto punto como proyección y como transformación, con animaciones, en inglés
- [Inner product space](https://en.wikipedia.org/wiki/Inner_product_space) · axiomas, ejemplos y propiedades, en inglés
- [Cauchy–Schwarz inequality](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Schwarz_inequality) · demostraciones, historia y casos particulares, en inglés
- [numpy.corrcoef](https://numpy.org/doc/stable/reference/generated/numpy.corrcoef.html) · la función de la práctica, en inglés
- [pgvector](https://github.com/pgvector/pgvector) · búsqueda por similitud coseno dentro de PostgreSQL, en inglés
