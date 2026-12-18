---
titulo: "La forma canónica de Jordan"
curso: "Álgebra lineal avanzada"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La forma canónica de Jordan

*Algunas matrices no se pueden diagonalizar, como la cizalla, pero casi: basta un uno de más justo encima de la diagonal. La forma de Jordan dice que ese «casi» es todo lo que hace falta: sobre los complejos, toda matriz es semejante a una formada por bloques con un autovalor en la diagonal y unos encima. Con ella se leen de un vistazo las multiplicidades, se calculan potencias y exponenciales, y se decide si dos matrices son la misma transformación en bases distintas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Forma de Jordan de un operador nilpotente

El [capítulo 5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html) partió el espacio en piezas donde el operador es $\lambda I+N$, con $N$ nilpotente, y estudió las cadenas $\mathbf v,N\mathbf v,\dots$ que $N$ apaga. Falta lo más importante: que esas cadenas siempre alcanzan para armar una base. Con eso el nilpotente queda completamente ordenado.

**Teorema 6.1** (Jordan de un nilpotente). Sea $N$ un operador nilpotente en un espacio $V$ de dimensión finita. Existen cadenas de $N$ cuya unión es una base de $V$. En esa base, ordenada de la cola a la cabeza en cada cadena, la matriz de $N$ es una suma directa de matrices $J_{k}(0)$, de $k\times k$ con unos justo encima de la diagonal y ceros en el resto, con $k_1\ge k_2\ge\cdots\ge k_r$ las longitudes de las cadenas y $k_1+\cdots+k_r=\dim V$.

La idea: se aplica la hipótesis de inducción a la imagen de $N$, que es más chica; cada cadena de la imagen se alarga un paso hacia atrás, y lo que falta se completa con vectores del núcleo.

**Demostración · [Teorema 6.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-jordan-nilpotente).** Inducción sobre $n=\dim V$. Si $N=O$, cualquier base son $n$ cadenas de longitud $1$ (y $n=0$ es vacío). Si no, $N$ no es invertible (un nilpotente tiene autovalor $0$), así que $U=\operatorname{Im}N$ tiene dimensión menor que $n$, es $N$-invariante y $N|_U$ es nilpotente. Por hipótesis, $U$ tiene una base formada por cadenas $\mathbf u_i,N\mathbf u_i,\dots,N^{k_i-1}\mathbf u_i$ ($i=1,\dots,r$, con $N^{k_i}\mathbf u_i=\mathbf 0$). Como $\mathbf u_i\in\operatorname{Im}N$, se elige $\mathbf v_i$ con $N\mathbf v_i=\mathbf u_i$: la cadena $\mathbf v_i,\mathbf u_i,\dots,N^{k_i-1}\mathbf u_i$ tiene longitud $k_i+1$ y su cola $N^{k_i-1}\mathbf u_i$ está en $\ker N$. Esas $r$ colas son independientes (son parte de una base de $U$): se completan con vectores $\mathbf z_1,\dots,\mathbf z_s$ hasta una base de $\ker N$, cadenas de longitud $1$. Todas las cadenas juntas son independientes por [Proposición 5.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-cadenas-independientes), porque sus colas forman una base de $\ker N$. Y son suficientes: su número es $\sum(k_i+1)+s=\dim U+(r+s)=\dim\operatorname{Im}N+\dim\ker N=n$ (teorema de la dimensión, [capítulo 10 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html)). Para el orden y la matriz, ver la observación de [Definición 5.13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-cadena). $\blacksquare$

∎

**Ejemplo 6.2** (el nilpotente 4×4 del capítulo 5). Con $N=\begin{pmatrix}0&1&0&0\\0&0&1&-1\\0&0&0&0\\0&0&0&0\end{pmatrix}$, la imagen es $U=\operatorname{gen}\{\mathbf e_1,\mathbf e_2\}$ y $N|_U$ tiene la cadena $\mathbf e_2\to\mathbf e_1\to\mathbf 0$. Como $N\mathbf e_3=\mathbf e_2$, la cadena se alarga a $\mathbf e_3,\mathbf e_2,\mathbf e_1$, con cola $\mathbf e_1\in\ker N$. El núcleo es $\operatorname{gen}\{\mathbf e_1,\mathbf e_3+\mathbf e_4\}$, así que se completa con $\mathbf z=\mathbf e_3+\mathbf e_4$. La matriz de $N$ en la base $(\mathbf e_1,\mathbf e_2,\mathbf e_3,\mathbf e_3+\mathbf e_4)$ es $J_3(0)\oplus J_1(0)$: bloques de tamaños $3$ y $1$.

El mismo método sirve para la derivada en $\mathcal P_3$: una sola cadena $x^3\to3x^2\to6x\to6\to0$, un solo bloque $J_4(0)$.

## Bloques de Jordan y la forma canónica general

**Definición 6.3** (bloque y forma de Jordan). El **bloque de Jordan** (*Jordan block*) de tamaño $k$ y autovalor $\lambda$ es la matriz $k\times k$

$$
J_k(\lambda)=\lambda I_k+N_k=\begin{pmatrix}\lambda&1&&\\&\lambda&\ddots&\\&&\ddots&1\\&&&\lambda\end{pmatrix},
$$

con $\lambda$ en la diagonal, $1$ justo encima y $0$ en el resto, donde $N_k=J_k(0)$. Una **matriz de Jordan** o **forma de Jordan** (*Jordan normal form*) es una suma directa de bloques, $J=J_{k_1}(\lambda_1)\oplus\cdots\oplus J_{k_r}(\lambda_r)$, donde los $\lambda_i$ no tienen por qué ser distintos.

Son de Jordan la cizalla $S_h=J_2(1)$, cualquier matriz diagonal (todos los bloques de tamaño $1$) y $J=J_2(2)\oplus J_1(2)\oplus J_1(3)$. No lo es $\begin{pmatrix}2&0\\1&2\end{pmatrix}$, con el $1$ debajo de la diagonal, aunque es semejante a $J_2(2)$ (ejercicio 7).

*Diagrama: **Los bloques.** $J_k(\lambda)$ para $k=1,\dots,4$: $\lambda$ en la diagonal, unos arriba y ceros en el resto.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#06-diagrama-1))

**Teorema 6.4** (existencia de la forma de Jordan). Sea $T\colon V\to V$ un operador en un espacio de dimensión finita cuyo polinomio característico es producto de factores lineales (siempre ocurre si $\mathbb K=\mathbb C$). Existe una base de $V$, llamada **base de Jordan**, en la que $[T]$ es una matriz de Jordan. Matricialmente: toda $A\in M_n(\mathbb C)$ es semejante a una matriz de Jordan, $A=PJP^{-1}$.

**Demostración · [Teorema 6.4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-existencia).** Por [Teorema 5.3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-prima), $V=W_1\oplus\cdots\oplus W_k$ con $W_i=\ker(T-\lambda_iI)^{e_i}$, y en cada $W_i$ el operador es $T|_{W_i}=\lambda_iI+N_i$ con $N_i=(T-\lambda_iI)|_{W_i}$ nilpotente (su potencia $e_i$ es $O$). Por [Teorema 6.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-jordan-nilpotente), $W_i$ tiene una base en la que $N_i$ es una suma directa de bloques $J_k(0)$; en esa base, $\lambda_iI+N_i$ es la suma directa de los bloques $\lambda_iI_k+J_k(0)=J_k(\lambda_i)$. La unión de las bases de los $W_i$ es una base de $V$ ([Teorema 5.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-bloques)) en la que $[T]$ es de Jordan. $\blacksquare$

∎

*Diagrama: **De cadena a bloque.** Una cadena de longitud 3 para $\lambda=2$: $A$ actúa como «$2$ por el vector más el siguiente», y esas columnas arman $J_3(2)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#06-diagrama-2))

Los bloques se leen: dicen todo lo que se aprendió de las multiplicidades.

**Proposición 6.5** (qué dicen los bloques). Sea $A=PJP^{-1}$ con $J$ de Jordan y $\lambda$ un autovalor. Entonces: (i) el número de bloques de autovalor $\lambda$ es $m_g(\lambda)$; (ii) la suma de sus tamaños es $m_a(\lambda)$; (iii) el tamaño del mayor es el exponente de $(x-\lambda)$ en el polinomio minimal. En particular, $A$ es diagonalizable si y solo si todos los bloques miden $1$.

**Demostración · [Proposición 6.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-lectura).** Como $A$ y $J$ son semejantes, tienen el mismo característico, el mismo minimal y la misma $m_g$, y se trabaja con $J$. (ii): el característico de $J_k(\mu)$ es $(\mu-\lambda)^k$, y el de $J$ es el producto ([Teorema 5.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-bloques)). (iii): $J_k(\lambda)-\lambda I=N_k$ tiene índice $k$, luego el minimal de $J_k(\lambda)$ es $(x-\lambda)^k$, y el de $J$ es el mínimo común múltiplo. (i): $\ker(J-\lambda I)$ es la suma de los núcleos por bloque. En un bloque de autovalor $\lambda$ es $\ker N_k=\operatorname{gen}\{\mathbf e_1\}$, de dimensión $1$; en un bloque de autovalor $\mu\ne\lambda$, la matriz $J_k(\mu)-\lambda I$ es triangular con $\mu-\lambda\ne0$ en la diagonal, invertible, de núcleo $\{\mathbf 0\}$. $\blacksquare$

∎

*Diagrama: **Lectura de $J$.** Para $A_J$: el autovalor 2 tiene dos bloques (tamaños 2 y 1), el 3 tiene uno; el minimal repite el factor $(x-2)$ porque hay un bloque mayor que 1.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#06-diagrama-3))

**Ejemplo 6.6** (la forma de Jordan de A_J). Con $P_J=\begin{pmatrix}1&1&0&0\\0&1&1&0\\0&0&1&1\\0&0&0&1\end{pmatrix}$ se verifica $A_JP_J=P_JJ$ con $J=J_2(2)\oplus J_1(2)\oplus J_1(3)$, es decir, $A_J=P_JJP_J^{-1}$: las columnas de $P_J$ son la cadena $(A_J-2I)\mathbf c_2=\mathbf c_1$, el autovector $\mathbf c_3$ de autovalor $2$ y el $\mathbf c_4$ de autovalor $3$. El característico es $(\lambda-2)^3(\lambda-3)$ y el minimal $(x-2)^2(x-3)$, que es lo que dice [Proposición 6.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-lectura).

## Unicidad: los tamaños de los bloques se leen en los rangos de (A − λI)ᵏ

La base de Jordan no es única (se pueden elegir otras cabezas), pero la matriz $J$ sí, salvo el orden de los bloques. La razón: los tamaños se pueden *medir* con rangos.

**Teorema 6.7** (unicidad de la forma de Jordan). Sea $A\in M_n(\mathbb C)$ semejante a una matriz de Jordan $J$, y sean $\lambda$ un autovalor y $r_k=\operatorname{rg}(A-\lambda I)^k$ (con $r_0=n$). Entonces el número de bloques $J_s(\lambda)$ de $J$ con $s\ge k$ es $r_{k-1}-r_k$, y el número de bloques de tamaño exactamente $k$ es $r_{k-1}-2r_k+r_{k+1}$. Por tanto, la forma de Jordan de $A$ es única salvo el orden de los bloques.

La idea: $(J_s(\lambda)-\lambda I)^k=N_s^k$ pierde exactamente una unidad de rango por cada potencia, hasta apagarse, y los bloques de otros autovalores no cambian.

**Demostración · [Teorema 6.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-unicidad).** Como $(B-\lambda I)^k=P^{-1}(A-\lambda I)^kP$ si $B=P^{-1}AP$, los rangos son los mismos para $A$ y para $J$. Para $J$, el rango de $(J-\lambda I)^k$ es la suma de los rangos por bloque. Un bloque $J_s(\mu)$ con $\mu\ne\lambda$ da $J_s(\mu)-\lambda I$ invertible y por tanto rango $s$ para todo $k$. Un bloque $J_s(\lambda)$ da $N_s^k$, que desplaza los unos $k$ lugares hacia arriba y tiene rango $\max(s-k,0)$. En la resta $r_{k-1}-r_k$ los bloques de otros autovalores se cancelan y cada $J_s(\lambda)$ aporta $\max(s-k+1,0)-\max(s-k,0)$, que es $1$ si $s\ge k$ y $0$ si no. Eso prueba la primera fórmula; la segunda sale de restar $r_k-r_{k+1}$ a $r_{k-1}-r_k$. Como los rangos solo dependen de $A$, cualquier forma de Jordan de $A$ tiene los mismos bloques. $\blacksquare$

∎

**Ejemplo 6.8** (los rangos de A_J). Para $\lambda=2$: $r_0,\dots,r_3=4,2,1,1$. Bloques de tamaño $\ge1$: $4-2=2$; de tamaño $\ge2$: $2-1=1$; de tamaño $\ge3$: $1-1=0$. Luego hay dos bloques, uno de tamaño $2$ y uno de tamaño $1$. Para $\lambda=3$: $r_0,r_1,r_2=4,3,3$: un solo bloque, de tamaño $1$.

Los números se ven mejor en un diagrama: una columna de puntos por cada bloque, tan alta como su tamaño. La fila $k$ tiene tantos puntos como bloques de tamaño $\ge k$, es decir, $r_{k-1}-r_k$. Es el **diagrama de puntos** de Jordan.

*Diagrama: **De los rangos al diagrama.** Las diferencias de rangos de $(A_J-2I)^k$ son los puntos de cada fila.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#06-diagrama-4))

> **Laboratorio interactivo: El diagrama de Jordan: mueve los rangos de (A − λI)ᵏ y mira cómo se arman los bloques**
>
> Cambia los rangos $\operatorname{rg}(A-\lambda I)^k$ de una pieza de tamaño $n$ (se corrigen solos para que sean posibles). Se dibuja el diagrama de puntos, la matriz de Jordan y la lectura: número de bloques, tamaños, y la multiplicidad geométrica.
>
> Cambia los rangos con las casillas: se corrigen solos para que sean posibles (cada paso baja al menos 1 hasta llegar a 0, y las bajadas no crecen). Cada columna del diagrama es un bloque de Jordan.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#06-lab-1

## Calcular la forma de Jordan y la base que la produce

Con los rangos se tiene la forma; con las cadenas, la base. El método elige las cabezas de arriba hacia abajo.

**Teorema 6.9** (cálculo de la base de Jordan). Sea $\lambda$ un autovalor de $A$ y $N=A-\lambda I$, con $K_k=\ker N^k$ y $e$ el menor $k$ con $K_k=K_{k+1}$. Se recorre $k=e,e-1,\dots,1$:

1. Se toman las cadenas ya construidas de longitud mayor que $k$ y, de cada una, su vector que está a profundidad $k$ (el que $N^k$ anula pero $N^{k-1}$ no).
2. Se agregan vectores de $K_k$ hasta que, junto con $K_{k-1}$ y los del paso 1, generen $K_k$. Cada vector agregado es la cabeza de una cadena nueva de longitud $k$: $\mathbf v,N\mathbf v,\dots,N^{k-1}\mathbf v$.

Las cadenas de todos los autovalores, ordenadas de la cola a la cabeza, son las columnas de una matriz $P$ con $P^{-1}AP=J$.

**Demostración · [Teorema 6.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-calculo).** Cada $\mathbf v$ agregado en el paso $k$ está en $K_k\setminus K_{k-1}$ y fuera de lo que ya cubren las cadenas más largas, así que su cadena tiene longitud exacta $k$. Sea $S_k$ el conjunto de vectores de profundidad $k$ (uno por cada cadena de longitud al menos $k$). Se afirma que $S_k$ es independiente módulo $K_{k-1}$ y que, junto con $K_{k-1}$, genera $K_k$. Para $k=e$ es la elección del paso 2. Si vale para $k+1$, $N$ lleva $K_{k+1}$ a $K_k$ y $K_k$ a $K_{k-1}$, de modo que los vectores $N\mathbf u$, con $\mathbf u\in S_{k+1}$, siguen independientes módulo $K_{k-1}$ (una combinación de ellos en $K_{k-1}$ da una combinación de $S_{k+1}$ en $K_k$, que es nula); el paso 2 completa hasta generar $K_k$ y conserva la independencia. Por tanto $|S_k|=\dim K_k-\dim K_{k-1}$, y el número de cadenas de longitud exacta $k$ es $|S_k|-|S_{k+1}|=r_{k-1}-2r_k+r_{k+1}$, el de [Teorema 6.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-unicidad). La unión $S_1\cup\cdots\cup S_e$ (todos los vectores de todas las cadenas) es independiente: en una combinación nula, si $j$ es el mayor nivel con coeficientes no nulos, al reducir módulo $K_{j-1}$ queda una combinación no trivial de $S_j$, imposible (esta es la idea de [Proposición 5.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-cadenas-independientes), aplicada nivel por nivel). Además tiene $\sum_k|S_k|=\dim K_e$ vectores. Las cadenas llenan $W=\ker N^e$ y, por [Teorema 5.3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-prima), la unión sobre todos los autovalores es una base de todo el espacio. $\blacksquare$

∎

**Ejemplo 6.10** (una de 2×2, paso a paso). Sea $C=\begin{pmatrix}1&1\\-1&3\end{pmatrix}$: el característico es $(\lambda-2)^2$ y $N=C-2I=\begin{pmatrix}-1&1\\-1&1\end{pmatrix}$ tiene rango $1$ y $N^2=O$. Un solo bloque de tamaño $2$: $J_2(2)$. Se elige $\mathbf v=(1,0)\notin\ker N=\operatorname{gen}\{(1,1)\}$. Entonces $N\mathbf v=(-1,-1)$ y $P=\begin{pmatrix}-1&1\\-1&0\end{pmatrix}$ (columnas $N\mathbf v$ y $\mathbf v$) cumple $P^{-1}CP=\begin{pmatrix}2&1\\0&2\end{pmatrix}$.

**Ejemplo 6.11** (la base de A_J). Con $\lambda=2$ y $N=A_J-2I$: $K_1=\operatorname{gen}\{\mathbf e_1,(0,1,1,0)\}$ y $K_2=\{x_4=0\}=\operatorname{gen}\{\mathbf e_1,\mathbf e_2,\mathbf e_3\}$, de dimensiones $2$ y $3$ (se estabiliza en $e=2$). Para $k=2$ se elige $\mathbf v=(1,1,0,0)\in K_2\setminus K_1$: $N\mathbf v=\mathbf e_1$, cadena de longitud $2$. Para $k=1$ falta un vector de $K_1$ que no esté en la recta de $\mathbf e_1$: $\mathbf z=(0,1,1,0)$. Para $\lambda=3$, el autovector $\mathbf w=(0,0,1,1)$. Las columnas $N\mathbf v,\mathbf v,\mathbf z,\mathbf w$ son justo $P_J$. Elegir $\mathbf v=\mathbf e_2$ en su lugar da otra base de Jordan, con la misma $J$.

*Diagrama: **El cálculo en cinco pasos.** Autovalores, rangos, tamaños, cadenas y la matriz $P$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#06-diagrama-5))

> **Laboratorio interactivo: Jordan en tres pasos: calcula los núcleos de (A − λI)ᵏ, elige las cabezas de cadena y mira armarse la base de Jordan**
>
> Elige una matriz (o escribe una con autovalores enteros) y un autovalor. El paso 1 calcula los rangos y los tamaños; el paso 2 elige las cabezas de arriba hacia abajo; el paso 3 arma $P$ y comprueba que $P^{-1}AP$ es la matriz de Jordan.
>
> Avanza por los pasos: cada uno agrega una capa. Al final, P tiene por columnas las cadenas y P⁻¹AP es la matriz de Jordan. La base de Jordan no es única: otra elección de cabezas da otra P, con la misma J.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#06-lab-3

## Potencias y exponencial de una matriz

Con $A=PJP^{-1}$, las funciones de $A$ se reducen a las de $J$, y las de $J$ a las de cada bloque. En un bloque, $\lambda I$ y $N_k$ conmutan, así que se puede usar el binomio.

**Proposición 6.12** (potencias y exponencial de un bloque). Para $J=J_k(\lambda)=\lambda I+N_k$ y $m\ge0$:

$$
J^m=\sum_{j=0}^{k-1}\binom mj\lambda^{m-j}N_k^{\,j},\qquad e^{tJ}=e^{\lambda t}\sum_{j=0}^{k-1}\frac{t^j}{j!}N_k^{\,j},
$$

es decir, las entradas $j$ lugares a la derecha de la diagonal valen $\binom mj\lambda^{m-j}$ y $e^{\lambda t}t^j/j!$. Para $A=PJP^{-1}$: $A^m=PJ^mP^{-1}$ y $e^{tA}=Pe^{tJ}P^{-1}$, donde $e^{B}=\sum_{m\ge0}B^m/m!$.

**Demostración · [Proposición 6.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-exponencial).** La primera fórmula es el binomio de Newton para $\lambda I$ y $N_k$, que conmutan, con $N_k^j=O$ si $j\ge k$. Para la exponencial: la serie $\sum B^m/m!$ converge para toda matriz (cada entrada de $B^m$ crece a lo sumo como $\lVert B\rVert^m$ y $\sum\lVert B\rVert^m/m!$ converge; el detalle es de Análisis). Si $XY=YX$ vale $e^{X+Y}=e^Xe^Y$, porque el binomio de $(X+Y)^m/m!$ da exactamente el producto de las series; entonces $e^{tJ}=e^{\lambda tI}e^{tN_k}=e^{\lambda t}\sum_{j<k}t^jN_k^j/j!$, una suma finita. Por último, $(PBP^{-1})^m=PB^mP^{-1}$ para todo $m$, y sumando la serie, $e^{PBP^{-1}}=Pe^BP^{-1}$. Para una suma directa, tanto $J^m$ como $e^{tJ}$ se hacen bloque a bloque. $\blacksquare$

∎

**Ejemplo 6.13** (A₂ elevada a m y su exponencial). Con $A_2=J_2(2)\oplus J_1(3)$ (ya está en forma de Jordan): $A_2^m=\begin{pmatrix}2^m&m\,2^{m-1}&0\\0&2^m&0\\0&0&3^m\end{pmatrix}$ y $e^{tA_2}=\begin{pmatrix}e^{2t}&te^{2t}&0\\0&e^{2t}&0\\0&0&e^{3t}\end{pmatrix}$. Con $m=10$ el término de arriba es $10\cdot2^9=5120$. La cizalla $S_h=J_2(1)$ da $S_h^m=\begin{pmatrix}1&m\\0&1\end{pmatrix}$: avanza linealmente, ni crece como una exponencial ni se queda quieta.

El término $\binom mj\lambda^{m-j}$ es un polinomio en $m$ por una potencia de $\lambda$. Si $\lvert\lambda\rvert<1$, la potencia gana: $m^j\lvert\lambda\rvert^{m-j}\to0$. Por eso la regla de «mira el autovalor de mayor valor absoluto» de [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html) sigue valiendo con bloques, con una diferencia que se ve en las gráficas.

**Corolario 6.14** (cuándo las potencias se apagan). Para $A\in M_n(\mathbb C)$, $A^m\to O$ si y solo si todos los autovalores de $A$ tienen valor absoluto menor que $1$.

**Demostración · [Corolario 6.14](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-convergencia).** Si $A\mathbf v=\lambda\mathbf v$ con $\mathbf v\neq\mathbf 0$ y $A^m\mathbf v=\lambda^m\mathbf v\to\mathbf 0$, entonces $\lvert\lambda\rvert<1$. Recíprocamente, con $A=PJP^{-1}$ y $\lvert\lambda\rvert<1$, las entradas de $J^m$ son $\binom mj\lambda^{m-j}$, acotadas por $m^j\lvert\lambda\rvert^{m-j}$, que tiende a $0$ para $j$ fijo. Entonces $J^m\to O$ y $A^m=PJ^mP^{-1}\to O$. $\blacksquare$

∎

*Diagrama: **Tres regímenes.** La entrada de arriba de $J_2(\lambda)^m$ con $\lvert\lambda\rvert<1$, $=1$ y $>1$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#06-diagrama-6))

> **Laboratorio interactivo: Potencias de un bloque de Jordan: sube k y mira crecer el término polinomial junto a λᵏ**
>
> Elige $\lambda$, el tamaño del bloque y sube $k$. La gráfica muestra las entradas de la primera fila de $J^k$ (con escala logarítmica opcional). La lectura da la matriz y comprueba la fórmula contra multiplicar $J$ por sí misma $k$ veces.
>
> La entrada que está j lugares a la derecha de la diagonal vale C(k, j)·λ^(k−j): un polinomio en k por una potencia de λ. Con |λ| < 1 el polinomio sube un rato, pero la potencia de λ termina ganando.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#06-lab-2

El otro uso es resolver ecuaciones: la solución de $\mathbf x'(t)=A\mathbf x(t)$ con $\mathbf x(0)=\mathbf x_0$ es $\mathbf x(t)=e^{tA}\mathbf x_0$. Cómo se llega a esa fórmula y qué hacer con ella es el tema de [Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html); aquí interesa cómo se ve $e^{tJ}$, con el término $t\,e^{\lambda t}$ que retuerce las órbitas.

> **Laboratorio interactivo: La exponencial de un bloque: mueve t y mira la órbita de un punto bajo e^(tJ), torcida por el término t·e^(λt)**
>
> Arrastra el punto inicial, mueve $\lambda$ y $t$. La curva azul es $e^{tJ}\mathbf x_0$ con $J=J_2(\lambda)$, y la gris punteada, $e^{\lambda t}\mathbf x_0$ (sin el término de Jordan). La lectura comprueba la matriz contra la serie de potencias.
>
> Arrastra el punto naranja o usa los deslizadores de x₀ e y₀. La órbita azul se tuerce respecto a la gris porque e^(tJ) = e^(λt)·(1 t ; 0 1): la fila de arriba recibe el término t·y₀.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#06-lab-4

> **En la práctica.** **La exponencial de matrices en simulación.** Las cadenas de Markov en tiempo continuo, los modelos de reacciones químicas y los circuitos lineales se describen con $\mathbf x'=A\mathbf x$, y su solución usa $e^{tA}$; en una cadena de Markov en tiempo continuo, la matriz de transición en el tiempo $t$ es $e^{tQ}$, con $Q$ la matriz de tasas. Pero ninguna biblioteca calcula $e^{tA}$ con la forma de Jordan. `scipy.linalg.expm` usa aproximaciones de Padé con escalado y cuadrado (Al-Mohy y Higham, 2009): se divide $A$ entre una potencia de $2$ para que sea chica, se aproxima su exponencial con un cociente de polinomios y se eleva al cuadrado las veces necesarias. La razón es la de la práctica de abajo: la forma de Jordan es discontinua, y una perturbación de $10^{-16}$ por redondeo cambia el tamaño de los bloques. Jordan sirve para demostrar y entender, no para calcular.

### Práctica (en la terminal): Jordan con SymPy, y por qué no en punto flotante

Vas a obtener $P$ y $J$ con `Matrix.jordan_form()` para $A_J$, verificar $A=PJP^{-1}$, y mirar qué le pasa a la forma de Jordan cuando una entrada cambia en $10^{-10}$. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `jordan.py` dentro de `algebra-lineal-avanzada`.

```
"""Forma de Jordan con SymPy, y por qué no se calcula en punto flotante.

Uso: python jordan.py
"""
import numpy as np
import sympy as sp

A = sp.Matrix([[2, 1, -1, 1], [0, 2, 0, 0], [0, 0, 2, 1], [0, 0, 0, 3]])
P, J = A.jordan_form()
print("J =", J.tolist())
print("P =", P.tolist())
print("A == P J P^-1:", A == P * J * P.inv())

# Rangos de (A - 2I)^k: de ahí salen los bloques
I4 = sp.eye(4)
print("rangos de (A-2I)^k, k = 0..3:", [((A - 2 * I4) ** k).rank() for k in range(4)])

Af = np.array(A.tolist(), dtype=float)

# Una perturbación de 1e-10 en una sola entrada rompe el bloque J2(2)
eps = 1e-10
B = Af.copy()
B[1, 0] = eps
print("autovalores con la entrada (2,1) = 1e-10:", np.sort(np.linalg.eigvals(B).real))
print("rango de (B - 2I):", np.linalg.matrix_rank(B - 2 * np.eye(4)), "  rango de (A - 2I):", np.linalg.matrix_rank(Af - 2 * np.eye(4)))

# Un bloque J4(0) y una perturbación de 1e-12 en la esquina
J4 = np.diag(np.ones(3), 1)
J4[3, 0] = 1e-12
print("módulo de los autovalores de J4(0) con 1e-12 en la esquina:", np.round(np.abs(np.linalg.eigvals(J4)), 6))
```

2. Córrelo:

```
# Windows
python jordan.py

# macOS y Linux
python3 jordan.py
```

En esta máquina, la salida fue (SymPy puede elegir otra base de Jordan $P$, pero la $J$ es la misma):

```
J = [[2, 1, 0, 0], [0, 2, 0, 0], [0, 0, 2, 0], [0, 0, 0, 3]]
P = [[1, 0, 0, 0], [0, 1, 1, 0], [0, 0, 1, 1], [0, 0, 0, 1]]
A == P J P^-1: True
rangos de (A-2I)^k, k = 0..3: [4, 2, 1, 1]
autovalores con la entrada (2,1) = 1e-10: [1.99999 2.      2.00001 3.     ]
rango de (B - 2I): 3   rango de (A - 2I): 2
módulo de los autovalores de J4(0) con 1e-12 en la esquina: [0.001 0.001 0.001 0.001]
```

**Qué observar:** $J=J_2(2)\oplus J_1(2)\oplus J_1(3)$ y los rangos $4,2,1,1$ dan los bloques $(2,1)$, como en el texto; la $P$ de SymPy no es la $P_J$ del texto, pero también es una base de Jordan. Con un cambio de $10^{-10}$ en una entrada, los autovalores $2,2$ pasan a $1{,}99999$ y $2{,}00001$ (se mueven $10^{-5}$, la raíz cuadrada de la perturbación) y el rango de $B-2I$ sube de $2$ a $3$: el bloque $J_2(2)$ se rompe. Y con $J_4(0)$, una perturbación de $10^{-12}$ lleva los cuatro autovalores a módulo $10^{-3}$ (la raíz cuarta). Por eso la forma de Jordan no se calcula en punto flotante: cambia de golpe con la menor perturbación.

## Clasificar matrices por semejanza

Dos matrices son semejantes si son la misma transformación en bases distintas ([capítulo 11 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html)). Decidir si lo son parecía difícil; con la forma de Jordan es una comparación.

**Teorema 6.15** (clasificación por semejanza). Dos matrices $A,B\in M_n(\mathbb C)$ son semejantes si y solo si tienen la misma forma de Jordan, salvo el orden de los bloques; equivalentemente, si $\operatorname{rg}(A-\lambda I)^k=\operatorname{rg}(B-\lambda I)^k$ para todo $\lambda\in\mathbb C$ y todo $k\ge1$.

**Demostración · [Teorema 6.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-clasificacion).** Si $B=Q^{-1}AQ$ entonces $(B-\lambda I)^k=Q^{-1}(A-\lambda I)^kQ$ y los rangos coinciden. Los rangos determinan los autovalores (los $\lambda$ con $\operatorname{rg}(A-\lambda I)<n$) y, por [Teorema 6.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-unicidad), los tamaños de los bloques de cada uno: la misma forma de Jordan. Recíprocamente, si $A=PJP^{-1}$ y $B=QJ'Q^{-1}$ con $J'$ igual a $J$ salvo el orden de los bloques, reordenar los vectores de la base da $J'=RJR^{-1}$ con $R$ una matriz de permutación (de reordenamiento), y $B=(QRP^{-1})A(QRP^{-1})^{-1}$. $\blacksquare$

∎

Tres consecuencias. Primera, cada clase tiene un representante único, la forma de Jordan, y se cuenta: con característico $(\lambda-2)^3(\lambda-3)$ hay tantas clases como maneras de partir $3$ en tamaños de bloque, $(1,1,1)$, $(2,1)$ y $(3)$, es decir, tres. Segunda, el polinomio característico y el minimal no bastan para decidir: con $m_a=4$, las particiones $(2,2)$ y $(2,1,1)$ dan los dos $(x-\lambda)^4$ y $(x-\lambda)^2$, y solo $m_g$ las distingue. Con $m_a\le3$ sí bastan.

*Diagrama: **Las formas posibles.** Para cada multiplicidad algebraica de 1 a 4, las particiones, su $m_g$, el exponente del minimal y si diagonalizan.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#06-diagrama-7))

*Diagrama: **Tres clases con el mismo característico.** $A_J$ es la del medio; los rangos de $(A-2I)^k$ las separan.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#06-diagrama-8))

La tercera es una sorpresa agradable: toda matriz es semejante a su transpuesta.

**Corolario 6.16** (A y la transpuesta). Toda $A\in M_n(\mathbb C)$ es semejante a $A^{\mathsf T}$.

**Demostración · [Corolario 6.16](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-transpuesta).** Sea $R_k$ la matriz de $k\times k$ con unos en la antidiagonal ($R_k^2=I$). Conjugar $N_k$ con $R_k$ invierte el orden de filas y de columnas: $R_kN_kR_k=N_k^{\mathsf T}$, y así $R_kJ_k(\lambda)R_k=J_k(\lambda)^{\mathsf T}$. Si $A=PJP^{-1}$, entonces $A^{\mathsf T}=P^{-\mathsf T}J^{\mathsf T}P^{\mathsf T}$, y $J^{\mathsf T}$ es semejante a $J$ bloque a bloque. $\blacksquare$

∎

> **Laboratorio interactivo: ¿Semejantes? Propón dos matrices con el mismo polinomio característico y mira si sus formas de Jordan coinciden**
>
> Elige una pareja de ejemplo o escribe dos matrices de autovalores enteros. El laboratorio compara polinomios característicos, minimales y formas de Jordan, y dice si son semejantes. El botón $B:=A^{\mathsf T}$ pone la transpuesta.
>
> Escribe dos matrices (enteros) con el mismo polinomio característico, o parte de una pareja de ejemplo. El veredicto compara los rangos de (A − λI)ᵏ, es decir, los bloques de Jordan. B := Aᵀ pone la transpuesta: ¿será semejante a A?
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#06-lab-5

*Diagrama: **Cuatro fechas.** De Cayley a la exponencial de matrices que se usa hoy.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#06-diagrama-9))

Sobre $\mathbb R$ hay una versión de la forma de Jordan que evita los complejos: un par de autovalores complejos conjugados $a\pm bi$ da un bloque de $2\times2$ real, $\begin{pmatrix}a&-b\\b&a\end{pmatrix}$, en lugar de dos bloques complejos. Y dos matrices reales semejantes sobre $\mathbb C$ lo son sobre $\mathbb R$, un hecho que se prueba con la forma canónica racional.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Escribe $J=J_2(3)\oplus J_2(3)\oplus J_1(3)$ y calcula los rangos de $(J-3I)^k$, $k=0,1,2$.

**Pista.** $(J-3I)$ es la suma directa de $N_2,N_2,N_1=(0)$. Un $N_2$ tiene rango $1$ y $N_2^2=O$.

**Solución.** $J-3I$ tiene un $1$ encima de la diagonal en dos bloques y nada en el otro: rango $2$. $(J-3I)^2=O$: rango $0$. Los rangos son $5,2,0$. Con la fórmula: bloques de tamaño $\ge1$: $5-2=3$; de tamaño $\ge2$: $2-0=2$: tres bloques, dos de ellos de tamaño $2$.

**Ejercicio 6.2** ★☆☆. Una matriz de $6\times6$ con único autovalor $\lambda$ cumple $\operatorname{rg}(A-\lambda I)=3$, $\operatorname{rg}(A-\lambda I)^2=1$, $\operatorname{rg}(A-\lambda I)^3=0$. Halla su forma de Jordan, $m_g$ y el minimal.

**Pista.** Usa $r_{k-1}-r_k$ para los bloques de tamaño $\ge k$, con $r_0=6$.

**Solución.** Bloques de tamaño $\ge1$: $6-3=3$; $\ge2$: $3-1=2$; $\ge3$: $1-0=1$. Exactos: tamaño $1$: $3-2=1$; tamaño $2$: $2-1=1$; tamaño $3$: $1$. La forma es $J_3(\lambda)\oplus J_2(\lambda)\oplus J_1(\lambda)$, $m_g=3$ y el minimal es $(x-\lambda)^3$.

**Ejercicio 6.3** ★★☆. Halla la forma de Jordan $J$ y una base de Jordan $P$ de $C=\begin{pmatrix}3&1\\-1&1\end{pmatrix}$.

**Pista.** El característico es $(\lambda-2)^2$. Mira el rango de $C-2I$ y elige una cabeza fuera del núcleo.

**Solución.** $C-2I=\begin{pmatrix}1&1\\-1&-1\end{pmatrix}$ tiene rango $1$: un solo bloque, $J_2(2)$. El núcleo es $\operatorname{gen}\{(1,-1)\}$; con $\mathbf v=(1,0)$ se tiene $N\mathbf v=(1,-1)$, y $P=\begin{pmatrix}1&1\\-1&0\end{pmatrix}$ cumple $P^{-1}CP=\begin{pmatrix}2&1\\0&2\end{pmatrix}$.

**Ejercicio 6.4** ★★☆. Calcula $e^{tN}$ para $N=J_3(0)$ y comprueba que $\dfrac{d}{dt}e^{tN}=Ne^{tN}$. ¿Qué hace $e^{tD}$ sobre los polinomios si $D$ es la derivada?

**Pista.** $N^3=O$, así que la serie tiene tres términos. Para la derivada, $D$ en $\mathcal P_3$ es una cadena $J_4(0)$.

**Solución.** $e^{tN}=I+tN+\tfrac{t^2}2N^2=\begin{pmatrix}1&t&t^2/2\\0&1&t\\0&0&1\end{pmatrix}$. Derivando cada entrada se obtiene $\begin{pmatrix}0&1&t\\0&0&1\\0&0&0\end{pmatrix}=Ne^{tN}$. Para la derivada, $e^{tD}p(x)=\sum\frac{t^j}{j!}p^{(j)}(x)=p(x+t)$ (la serie de Taylor): $e^{tD}$ desplaza el polinomio $t$ unidades.

**Ejercicio 6.5** ★★★. Demuestra que $A^m\to O$ si y solo si todos los autovalores de $A$ tienen módulo menor que $1$. Usa solo $J^m$.

**Pista.** Para $\Rightarrow$ basta un autovector. Para $\Leftarrow$, acota $\binom mj\le m^j$ y recuerda que $m^jr^m\to0$ si $0\le r<1$.

**Solución.** Es [Corolario 6.14](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-convergencia). ($\Rightarrow$) Si $A\mathbf v=\lambda\mathbf v$, $A^m\mathbf v=\lambda^m\mathbf v\to\mathbf 0$ obliga a $\lvert\lambda\rvert<1$. ($\Leftarrow$) Las entradas de $J^m$ son $\binom mj\lambda^{m-j}$ con $j<k$, y $\bigl\lvert\binom mj\lambda^{m-j}\bigr\rvert\le m^j\lvert\lambda\rvert^{m-j}\to0$ (si $\lambda=0$ son $0$ para $m\ge k$). Así $J^m\to O$ y $A^m=PJ^mP^{-1}\to O$.

**Ejercicio 6.6** ★★☆. Sean $A=J_2(1)\oplus J_2(1)$ y $B=J_2(1)\oplus J_1(1)\oplus J_1(1)$. Comprueba que tienen el mismo característico y el mismo minimal. ¿Son semejantes?

**Pista.** Calcula $\operatorname{rg}(A-I)$ y $\operatorname{rg}(B-I)$.

**Solución.** Los dos tienen característico $(\lambda-1)^4$ y minimal $(x-1)^2$ (el mayor bloque mide $2$ en ambos). Pero $\operatorname{rg}(A-I)=2$ y $\operatorname{rg}(B-I)=1$, así que $m_g(1)=2$ para $A$ y $3$ para $B$. Por [Teorema 6.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-clasificacion) no son semejantes.

**Ejercicio 6.7** ★★☆. Demuestra que $\begin{pmatrix}2&0\\1&2\end{pmatrix}$ es semejante a $J_2(2)$ y da la matriz que lo muestra.

**Pista.** Intercambia el orden de los vectores de la base canónica.

**Solución.** Con $R=\begin{pmatrix}0&1\\1&0\end{pmatrix}=R^{-1}$: $R\begin{pmatrix}2&0\\1&2\end{pmatrix}R=\begin{pmatrix}2&1\\0&2\end{pmatrix}=J_2(2)$. Es la base $(\mathbf e_2,\mathbf e_1)$: el $1$ debajo se convierte en un $1$ encima. Es el caso $k=2$ de [Corolario 6.16](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-transpuesta).

**Ejercicio 6.8** ★★★. Sea $A\in M_n(\mathbb C)$ con $(A-\lambda I)^2=O$ y $\operatorname{rg}(A-\lambda I)=r$. Halla su forma de Jordan en función de $n$ y $r$.

**Pista.** Los bloques miden a lo sumo $2$. Usa $r_0=n$, $r_1=r$, $r_2=0$.

**Solución.** Bloques de tamaño $\ge2$: $r_1-r_2=r$. Bloques de tamaño $\ge1$: $n-r$. Hay $r$ bloques de tamaño $2$ y $(n-r)-r=n-2r$ de tamaño $1$, es decir, $J_2(\lambda)^{\oplus r}\oplus J_1(\lambda)^{\oplus(n-2r)}$ (con $2r\le n$). Para $n=4$, $r=2$ sale $(2,2)$ y para $r=1$ sale $(2,1,1)$.

## Con la IA

### Prompt para la IA: Jordan a mano, con verificación

```
Voy a darte una matriz de $4\times4$ con autovalores enteros. Guíame sin darme la respuesta: primero hazme calcular los rangos de $(A-\lambda I)^k$, luego los tamaños de los bloques, luego las cabezas de cadena. Cuando termine, pídeme que compruebe $AP=PJ$ con SymPy, y si falla, ayúdame a encontrar en qué paso me equivoqué.
```

### Prompt para la IA: Contraejemplos de semejanza

```
Dame tres parejas de matrices $A,B$ de $4\times4$ con el mismo polinomio característico y el mismo minimal, de modo que una pareja sea semejante y las otras dos no. No me digas cuál es cuál: pídeme que decida con los rangos de $(A-\lambda I)^k$ y después revisa mi razonamiento. Cuéntame también por qué con $3\times3$ nunca pasa que el característico y el minimal coincidan sin ser semejantes.
```

## La idea clave

Sobre los complejos, todo operador es semejante a una matriz de bloques de Jordan, única salvo el orden.

## Pruébate

### Pruébate

- **¿Cómo es el bloque $J_k(\lambda)$?**
  Respuesta: $k\times k$, con $\lambda$ en la diagonal, $1$ justo encima y $0$ en el resto.
- **¿Qué dicen los bloques de un autovalor $\lambda$?**
  Respuesta: Su número es $m_g(\lambda)$, la suma de tamaños es $m_a(\lambda)$ y el mayor es el exponente en el minimal.
- **¿Cómo se sabe cuántos bloques de tamaño al menos $k$ tiene $\lambda$?**
  Respuesta: $\operatorname{rg}(A-\lambda I)^{k-1}-\operatorname{rg}(A-\lambda I)^k$.
- **¿Cuál es la entrada $(i,i+j)$ de $J_k(\lambda)^m$?**
  Respuesta: $\binom mj\lambda^{m-j}$.
- **¿Cuándo $A^m\to O$?**
  Respuesta: Cuando todos los autovalores tienen valor absoluto menor que $1$.
- **¿Por qué no se calcula la forma de Jordan en punto flotante?**
  Respuesta: Porque cambia de golpe con la menor perturbación: un bloque se rompe y los autovalores se mueven con una raíz de la perturbación.
- **¿Bastan el característico y el minimal para saber si dos matrices son semejantes?**
  Respuesta: No en general (sí si $m_a\le3$); hacen falta los rangos de $(A-\lambda I)^k$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la forma canónica racional (de Frobenius) y por qué existe aunque el polinomio característico no se factorice en $\mathbb K$?
   Pista: busca «rational canonical form Frobenius normal form».
2. ¿Qué es el pseudoespectro de una matriz y por qué, para matrices muy lejos de ser normales, los autovalores dicen poco sobre el comportamiento de $A^k$?
   Pista: busca «pseudospectra Trefethen Embree».
3. ¿Qué es el número de condición de una matriz diagonalizable y por qué, cerca de un bloque de Jordan, se vuelve enorme?
   Pista: busca «eigenvector condition number defective matrix».
4. ¿Qué es la forma de Schur y por qué los programas numéricos la prefieren a la de Jordan para calcular funciones de matriz?
   Pista: busca «Schur decomposition Schur–Parlett algorithm».

## Para saber más

### Para saber más

- [Jordan normal form](https://en.wikipedia.org/wiki/Jordan_normal_form) · definición, ejemplos, unicidad y un apartado histórico, en inglés
- [Generalized eigenvector](https://en.wikipedia.org/wiki/Generalized_eigenvector) · las cadenas de Jordan y la base que forman, en inglés
- [Matrix exponential](https://en.wikipedia.org/wiki/Matrix_exponential) · propiedades y cálculo con la forma de Jordan, en inglés
- [scipy.linalg.expm](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.expm.html) · la función de SciPy, con la referencia a Al-Mohy y Higham, en inglés
- [Matrices en SymPy](https://docs.sympy.org/latest/modules/matrices/matrices.html) · documentación de jordan_form y de nullspace, en inglés
- [Linear Algebra Done Right, de Sheldon Axler](https://linear.axler.net/) · el libro de texto, de acceso abierto, con la forma de Jordan, en inglés
