---
titulo: "Cayley-Hamilton, polinomio minimal y subespacios invariantes"
curso: "Álgebra lineal avanzada"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cayley-Hamilton, polinomio minimal y subespacios invariantes

*Todo operador es raíz de su propio polinomio característico, y de todos los polinomios que lo anulan hay uno, el minimal, que guarda lo esencial: sus raíces son los autovalores y su forma dice si el operador se puede diagonalizar. Este capítulo convierte los polinomios en operadores, demuestra el teorema de Cayley-Hamilton, estudia los subespacios que un operador deja en su sitio y usa todo eso para triangular cualquier operador cuyo polinomio característico se factorice.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Polinomios evaluados en un operador

Dado un polinomio $p(x)=a_0+a_1x+\cdots+a_dx^d$ y una matriz cuadrada $A$, tiene sentido sustituir $x$ por $A$: $p(A)=a_0I+a_1A+\cdots+a_dA^d$, con $A^0=I$ (el término constante se multiplica por la identidad, no por un número suelto). Lo mismo con un operador, $p(T)=a_0I+a_1T+\cdots+a_dT^d$, donde $T^k$ es $T$ compuesto $k$ veces. Con $A_1=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ y $p(x)=x^2-4x+3$ sale (el cálculo ya está en [Álgebra lineal, capítulo 12](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html), como recordatorio)

$$
p(A_1)=\begin{pmatrix}5&4\\4&5\end{pmatrix}-\begin{pmatrix}8&4\\4&8\end{pmatrix}+\begin{pmatrix}3&0\\0&3\end{pmatrix}=O.
$$

**Proposición 4.1** (evaluar un polinomio en una matriz). La función $p\mapsto p(A)$ de $\mathbb K[x]$ en $M_n(\mathbb K)$ es un **homomorfismo de anillos** (*ring homomorphism*): $(p+q)(A)=p(A)+q(A)$, $(cp)(A)=c\,p(A)$ y $(pq)(A)=p(A)\,q(A)$, con $1\mapsto I$. En particular $p(A)q(A)=q(A)p(A)$: los polinomios en una misma matriz conmutan. Además, si $A\mathbf v=\lambda\mathbf v$ entonces $p(A)\mathbf v=p(\lambda)\mathbf v$, y si $B=P^{-1}AP$ entonces $p(B)=P^{-1}p(A)P$.

**Demostración · [Proposición 4.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-evaluar).** La suma y el producto por escalares son inmediatos. Para el producto, basta con las potencias, porque ambos lados son bilineales en $(p,q)$: $x^j\cdot x^k=x^{j+k}$ se corresponde con $A^jA^k=A^{j+k}$. Como $pq=qp$ en $\mathbb K[x]$, resulta $p(A)q(A)=q(A)p(A)$. Si $A\mathbf v=\lambda\mathbf v$, entonces $A^k\mathbf v=\lambda^k\mathbf v$ ([ejercicio 7 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html)), y sumando con los coeficientes $a_k$ queda $p(A)\mathbf v=p(\lambda)\mathbf v$. Finalmente $(P^{-1}AP)^k=P^{-1}A^kP$ y se suma. $\blacksquare$

∎

Hay una sorpresa que el producto permite: $p(x)=(x-1)(x-3)$ da $(A_1-I)(A_1-3I)=O$ con ninguno de los dos factores nulo. Las matrices no forman un dominio de integridad (*integral domain*, un anillo donde un producto nulo obliga a un factor nulo): un producto puede ser $O$ sin que lo sea ningún factor. Es lo que hace interesante todo el capítulo.

> **Laboratorio interactivo: Polinomios de un operador: escribe p(x) y mira p(A) aplicado a una figura del plano**
>
> Escribe los coeficientes de $p(x)=a_3x^3+a_2x^2+a_1x+a_0$ y elige una matriz $A$ de $2\times2$. La casita gris es el original; la azul es la imagen bajo $p(A)$, y la matriz $p(A)$ se calcula con fracciones exactas. El botón «p = polinomio característico» pone en $p$ el polinomio $x^2-(\operatorname{tr}A)x+\det A$: la casita se aplasta en el origen.
>
> Cambia los coeficientes de p (enteros) o la matriz. Prueba el botón «p = polinomio característico»: p(A) es la matriz nula y la casita desaparece en el origen.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#04-lab-2

*Diagrama: **Evaluar es un homomorfismo.** El producto de polinomios en $\mathbb K[x]$ se convierte en el producto de matrices; con $p=(x-1)(x-3)$ y $A_1$ se ve que $p(A_1)=(A_1-I)(A_1-3I)=O$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#04-diagrama-1))

## El teorema de Cayley-Hamilton, con demostración

Con $A_1$ el polinomio $x^2-4x+3$ resultó ser el característico (aquí con $\det(xI-A)$, de signo $+$). No es casualidad.

**Teorema 4.2** (Cayley-Hamilton). Toda matriz cuadrada anula su polinomio característico: $p_A(A)=O$. Lo mismo vale para un operador $T$ en un espacio de dimensión finita: $p_T(T)=0$.

Una advertencia de entrada, porque la tentación es fuerte: la «demostración» $p_A(A)=\det(A-AI)=\det O=0$ es falsa. Sustituir $\lambda$ por una matriz dentro del determinante mezcla un producto de escalares con un producto de matrices; los dos lados ni siquiera son del mismo tipo, pues $\det(A-\lambda I)$ es un número para cada $\lambda$ y $p_A(A)$ es una matriz. La demostración correcta usa la adjunta ([Álgebra lineal, capítulo 4](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html)) y compara coeficientes.

La idea: la fórmula $(A-\lambda I)\operatorname{adj}(A-\lambda I)=p_A(\lambda)I$ es una igualdad entre polinomios con coeficientes matriciales, que vale porque $M\operatorname{adj}M=(\det M)I$ es una identidad polinomial en las entradas de $M$; al comparar coeficientes y multiplicar la ecuación número $k$ por $A^k$, todo se cancela por telescopía.

**Demostración · [Teorema 4.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-cayley-hamilton).** Sea $p_A(\lambda)=c_0+c_1\lambda+\cdots+c_n\lambda^n$. Los cofactores de $A-\lambda I$ son determinantes de tamaño $n-1$ con entradas lineales en $\lambda$, así que $\operatorname{adj}(A-\lambda I)=B_0+B_1\lambda+\cdots+B_{n-1}\lambda^{n-1}$ con $B_k\in M_n(\mathbb K)$. La identidad de la adjunta $M\operatorname{adj}M=(\det M)\,I$ es una identidad polinomial en las entradas de $M$: vale sobre cualquier anillo conmutativo, y $\mathbb K[\lambda]$ lo es. Por eso vale para $M=A-\lambda I$, con entradas en $\mathbb K[\lambda]$ (aquí $\lambda$ es una variable que conmuta con todo, no una matriz), y da

$$
(A-\lambda I)(B_0+B_1\lambda+\cdots+B_{n-1}\lambda^{n-1})=(c_0+c_1\lambda+\cdots+c_n\lambda^n)\,I.
$$

Los dos lados son polinomios en $\lambda$ con coeficientes matriciales; al igualar los de cada potencia ($\lambda$ conmuta con todo, $A$ no importa) queda

$$
AB_0=c_0I,\qquad AB_k-B_{k-1}=c_kI\ \ (1\le k\le n-1),\qquad -B_{n-1}=c_nI.
$$

Se multiplica la ecuación de $\lambda^k$ por $A^k$ **por la izquierda** y se suman todas: $AB_0+(A^2B_1-AB_0)+(A^3B_2-A^2B_1)+\cdots-A^nB_{n-1}=0$ (la suma telescópica se cancela por completo), y el lado derecho es $c_0I+c_1A+\cdots+c_nA^n=p_A(A)$. Así $p_A(A)=O$. Para un operador se aplica el resultado a su matriz en una base. $\blacksquare$

∎

*Diagrama: **La demostración en cuatro pasos.** Adjunta con coeficientes matriciales, comparar coeficientes de cada potencia de $\lambda$, multiplicar por $A^k$ y sumar: la suma telescópica deja $0=p_A(A)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#04-diagrama-2))

**Ejemplo 4.3** (comprobación en 2×2 con letras). Con $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ y $p_A=\lambda^2-(a+d)\lambda+(ad-bc)$: $A^2-(a+d)A=\begin{pmatrix}bc-ad&0\\0&bc-ad\end{pmatrix}$, y sumando $(ad-bc)I$ queda $O$. En 3×3 con $A_2$: $-(A_2-2I)^2(A_2-3I)=O$ (se comprueba en el laboratorio de abajo).

> **Laboratorio interactivo: Cayley-Hamilton a la vista: evalúa p(A) término a término y mira la matriz nula aparecer**
>
> Elige una matriz $A$ de $3\times3$ con entradas enteras. El polinomio es $p_A(\lambda)=-\lambda^3+(\operatorname{tr}A)\lambda^2-c\lambda+\det A$, con $c$ la suma de los menores principales de $2\times2$. Cada botón suma un término ($-A^3$, luego $(\operatorname{tr}A)A^2$, $-cA$ y $(\det A)I$); el mapa de calor muestra la suma parcial y, al final, queda toda en cero.
>
> Cada pulsación suma un término del polinomio característico evaluado en A. Las celdas verdes con un 0 ya valen cero; al final lo son las nueve.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#04-lab-1

Un corolario muy útil: $p_A(A)=O$ es una relación entre las potencias de $A$, y se puede despejar. Con $A=\begin{pmatrix}2&1\\1&1\end{pmatrix}$, de traza $3$ y determinante $1$, $A^2-3A+I=O$, es decir $A^2=3A-I$: toda potencia de $A$ es combinación de $A$ y $I$ (así $A^3=3A^2-A=8A-3I$), y si $\det A\ne0$ la inversa también: $A\,(3I-A)=I$, luego $A^{-1}=3I-A$.

**Corolario 4.4** (la inversa es un polinomio en A). Si $A\in M_n(\mathbb K)$ es invertible, $A^{-1}$ es un polinomio en $A$ de grado $\le n-1$: con $p_A(\lambda)=c_0+c_1\lambda+\cdots+c_n\lambda^n$ y $c_0=\det A\neq0$, de $p_A(A)=O$ se obtiene $A^{-1}=-\dfrac1{c_0}\,(c_1I+c_2A+\cdots+c_nA^{n-1})$. En general, $A^k$ para todo $k\ge n$ es combinación de $I,A,\dots,A^{n-1}$.

*Diagrama: **Para qué sirve.** Con $A=\begin{pmatrix}2&1\\1&1\end{pmatrix}$, $A^2=3A-I$ da la inversa $3I-A$ y reduce cualquier potencia a una combinación $uA+vI$; los coeficientes de $A^k$ son los números de Fibonacci.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#04-diagrama-3))

## El polinomio minimal y sus raíces

Cayley-Hamilton da un polinomio que anula a $A$ y tiene grado $n$. Puede haber uno más pequeño: a $D_2=\operatorname{diag}(2,2,3)$ lo anula $(x-2)(x-3)$, de grado 2, y el característico tiene grado 3.

**Definición 4.5** (polinomio minimal). El **polinomio minimal** (*minimal polynomial*) de $A\in M_n(\mathbb K)$ es el polinomio **mónico** (*monic*, de coeficiente principal $1$) $m_A$ de menor grado con $m_A(A)=O$. Para un operador $T$, $m_T$ es el mónico de menor grado con $m_T(T)=0$.

Existe: por Cayley-Hamilton hay un polinomio de grado $n$ que anula a $A$, y hay un mónico de menor grado entre los que la anulan. Que sea único y que divida a todos los demás es lo siguiente.

**Teorema 4.6** (el minimal divide a todo anulador). Si $p(A)=O$, entonces $m_A$ divide a $p$. En consecuencia $m_A$ es único y divide a $p_A$ (por [Teorema 4.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-cayley-hamilton)); su grado es a lo sumo $n$.

**Demostración · [Teorema 4.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-minimal-divide).** Por el algoritmo de la división, $p=q\,m_A+r$ con $r=0$ o $\deg r<\deg m_A$. Evaluando en $A$ con [Proposición 4.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-evaluar), $r(A)=p(A)-q(A)m_A(A)=O$. Si $r\ne0$ se podría dividir por su coeficiente principal y tener un mónico anulador de grado menor que el de $m_A$, contra su definición. Luego $r=0$. La unicidad: dos minimales mónicos se dividen mutuamente y por tanto son iguales. $\blacksquare$

∎

**Teorema 4.7** (el minimal y el característico tienen las mismas raíces). Un escalar $\lambda\in\mathbb K$ es raíz de $m_A$ si y solo si es raíz de $p_A$, es decir, si y solo si es autovalor de $A$.

**Demostración · [Teorema 4.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-minimal-raices).** Si $m_A(\lambda)=0$, como $m_A\mid p_A$ también $p_A(\lambda)=0$. Recíprocamente, sea $\lambda$ autovalor con $A\mathbf v=\lambda\mathbf v$, $\mathbf v\ne\mathbf 0$. Por [Proposición 4.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-evaluar), $\mathbf 0=m_A(A)\mathbf v=m_A(\lambda)\mathbf v$, y como $\mathbf v\neq\mathbf 0$, $m_A(\lambda)=0$. $\blacksquare$

∎

Lo que no iguala el teorema son las multiplicidades: $A_2$ y $D_2$ tienen los mismos autovalores con las mismas multiplicidades en $p$, y minimales distintos. Esa diferencia es la que decide la diagonalización, y se ve calculándolos.

**Ejemplo 4.8** (calcular el minimal de A₂). El minimal es un divisor mónico de $p=-(x-2)^2(x-3)$ que contiene todas las raíces: los candidatos son $(x-2)(x-3)$, de grado 2, y $(x-2)^2(x-3)$, de grado 3. Con $A_2-2I=\begin{pmatrix}0&1&0\\0&0&0\\0&0&1\end{pmatrix}$ y $A_2-3I=\begin{pmatrix}-1&1&0\\0&-1&0\\0&0&0\end{pmatrix}$: el producto $(A_2-2I)(A_2-3I)$ tiene entrada $(1,2)$ igual a $-1\ne0$, luego no anula; y $(A_2-2I)^2(A_2-3I)=O$ (el cuadrado es $\operatorname{diag}(0,0,1)$ y la tercera fila de $A_2-3I$ es nula). Así $m_{A_2}=(x-2)^2(x-3)$, igual al característico (salvo el signo). Para $D_2$, $(D_2-2I)(D_2-3I)=O$ y $m_{D_2}=(x-2)(x-3)$.

Hay una regla para armar minimales por bloques, que el [capítulo 5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html) usará sin pausa: si el espacio es suma directa de subespacios invariantes $W_1\oplus W_2$, el minimal de $T$ es el mínimo común múltiplo de los minimales de $T|_{W_1}$ y $T|_{W_2}$. La razón es que un polinomio anula a $T$ si y solo si anula a cada restricción. Con $A_J=J_2(2)\oplus J_1(2)\oplus J_1(3)$, los minimales de los bloques son $(x-2)^2$, $x-2$ y $x-3$, y su mínimo común múltiplo es $(x-2)^2(x-3)$, el minimal que dio la práctica.

Más ejemplos de lectura rápida: una matriz $kI$ tiene minimal $x-k$; una proyección ($A^2=A$) tiene minimal $x$, $x-1$ o $x^2-x$; una matriz **nilpotente** (*nilpotent*) de índice $q$ ($A^q=O$, $A^{q-1}\neq O$) tiene minimal $x^q$.

> **Laboratorio interactivo: Minimal frente a característico: elige matrices 3×3 con un autovalor repetido y compara el grado del minimal según la matriz sea diagonal o no**
>
> Elige una matriz $3\times3$ con autovalores enteros. El laboratorio escribe el característico, prueba sus divisores mónicos de menor a mayor grado con aritmética exacta y marca el primero que anula a $A$. Compara el grado del minimal con el del característico en $D_2$ y en $A_2$.
>
> Elige una de las matrices o cambia las entradas (el laboratorio solo trabaja con autovalores enteros). Compara el grado del minimal con el del característico.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#04-lab-3

*Diagrama: **Cómo se halla el minimal.** Factorizar $p_A$, listar sus divisores mónicos que conservan todas las raíces, ordenarlos por grado y quedarse con el primero que anula a $A$. El ejemplo es $A_2$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#04-diagrama-4))

*Diagrama: **Los posibles minimales de una matriz con $p=(x-2)^3(x-3)$.** Hay tres divisores posibles, desde $(x-2)(x-3)$ hasta $(x-2)^3(x-3)$, cada uno el minimal de una matriz $4\times4$ distinta (una diagonal, la $A_J$ de los capítulos 5 y 6 y un bloque grande).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#04-diagrama-5))

## Subespacios invariantes

Para entender un operador a veces basta con entender lo que hace sobre piezas pequeñas del espacio.

**Definición 4.9** (subespacio invariante). Un subespacio $W\subseteq V$ es **invariante** (*invariant subspace*) por $T$, o $T$-invariante, si $T(W)\subseteq W$: $T$ no saca ningún vector de $W$. Entonces la restricción $T|_W\colon W\to W$ es un operador de $W$.

**Ejemplo 4.10** (una lista de invariantes). Siempre son invariantes $\{\mathbf 0\}$ y $V$. También $\ker T$, $\operatorname{Im}T$ y cada $E_\lambda$. Más en general, para cualquier polinomio $p$, $\ker p(T)$ e $\operatorname{Im}p(T)$ son invariantes, porque $T$ conmuta con $p(T)$ ([Proposición 4.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-evaluar)): si $p(T)\mathbf w=\mathbf 0$ entonces $p(T)(T\mathbf w)=T\,p(T)\mathbf w=\mathbf 0$. Una recta $\operatorname{gen}\{\mathbf v\}$ es invariante si y solo si $\mathbf v$ es autovector. Y el subespacio $\operatorname{gen}\{\mathbf v,T\mathbf v,T^2\mathbf v,\dots\}$ es el menor invariante que contiene a $\mathbf v$. En el plano, la rotación de $90^\circ$ no tiene rectas invariantes, pero sí los dos invariantes triviales; en $\mathbb R^3$ la rotación en torno de un eje deja invariantes el eje y su plano perpendicular.

Si $W$ es invariante y se completa una base de $W$ a una base de $V$, la matriz queda triangular por bloques: la primera parte describe a $T|_W$ y la esquina inferior izquierda es cero.

**Proposición 4.11** (invariante y matriz por bloques). Sea $W$ un subespacio $T$-invariante con base $\mathbf w_1,\dots,\mathbf w_k$, completada a una base $\mathcal B$ de $V$. Entonces $[T]_{\mathcal B}=\begin{pmatrix}[T|_W]&*\\O&C\end{pmatrix}$ y $p_T=p_{T|_W}\cdot p_C$. En particular, $p_{T|_W}$ divide a $p_T$ y $m_{T|_W}$ divide a $m_T$.

**Demostración · [Proposición 4.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-bloques).** Como $T\mathbf w_j\in W$, las primeras $k$ columnas de $[T]_{\mathcal B}$ tienen ceros debajo de las $k$ primeras filas, y su bloque superior es la matriz de $T|_W$. El determinante de una matriz triangular por bloques es el producto de los de los bloques diagonales, y lo mismo vale restando $\lambda I$. Para el minimal: $m_T(T|_W)=m_T(T)|_W=0$, así que $m_{T|_W}$ divide a $m_T$ por [Teorema 4.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-minimal-divide). $\blacksquare$

∎

Un caso especial lleva el tema a la geometría y al [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html). Un plano de $\mathbb R^3$ es el núcleo de un funcional $\varphi$ ([Definición 1.20](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-hiperplano)); cuándo es invariante depende de la transpuesta.

**Proposición 4.12** (plano invariante y autovector del dual). Sea $W=\ker\varphi$ un hiperplano de $V$, con $\varphi\neq0$. Entonces $W$ es $T$-invariante si y solo si $\varphi$ es un autovector de la transpuesta: $T^{\mathsf T}\varphi=\varphi\circ T=c\,\varphi$ para algún $c$. En coordenadas de $\mathbb R^3$: el plano $\mathbf n\cdot\mathbf x=0$ es invariante por $A$ si y solo si $\mathbf n$ es un autovector de $A^{\mathsf T}$.

**Demostración · [Proposición 4.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-plano-invariante).** $W$ es invariante $\iff$ $T(W)\subseteq W=\ker\varphi$ $\iff$ $\varphi\circ T$ se anula en $\ker\varphi$ $\iff$ $\varphi\circ T\in W^0$. Pero $W^0=\operatorname{gen}\{\varphi\}$ tiene dimensión 1 ([Teorema 1.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-anulador-dim)), así que esto equivale a $\varphi\circ T=c\varphi$. En $\mathbb R^3$, $\varphi(\mathbf x)=\mathbf n\cdot\mathbf x$ y $\varphi\circ A$ tiene coordenadas $A^{\mathsf T}\mathbf n$ ([Definición 1.16](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-transpuesta)). $\blacksquare$

∎

Como toda matriz real de $3\times3$ tiene un autovalor real, toda $3\times3$ real tiene al menos un plano invariante. Con $D_2=\operatorname{diag}(2,2,3)$ hay muchos: el plano $xy$ y todos los planos que contienen al eje $z$. Con la matriz $\begin{pmatrix}1&-1&0\\1&1&0\\0&0&3\end{pmatrix}$, que gira y estira en el plano $xy$, hay uno solo, y dentro de él no hay un solo autovector real.

> **Laboratorio interactivo: Planos invariantes: gira un plano en R³ y mira cuándo A lo deja en sí mismo, también cuando dentro no hay autovectores reales**
>
> Mueve la normal del plano con los dos deslizadores. El plano (azul) y su imagen bajo $A$ (guiones) coinciden solo cuando $\mathbf n$ es autovector de $A^{\mathsf T}$; entonces la lectura da la matriz de $A$ restringida al plano y dice si dentro hay autovectores reales. Los botones llevan al plano a las posiciones invariantes.
>
> Arrastra en un espacio vacío del dibujo (o usa «Girar la vista») para girar. Mueve la normal n con los dos deslizadores: cuando la imagen punteada del plano coincide con él, el plano es invariante (si la imagen es muy grande se dibuja reducida: la forma y el plano que ocupa no cambian).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#04-lab-4

*Diagrama: **Invariantes y bloques.** A la izquierda, ejemplos de subespacios invariantes (el núcleo, la imagen, un subespacio propio, $\ker p(T)$). A la derecha, la forma de la matriz cuando se escoge una base que empieza por una base de $W$: un bloque $T|_W$ arriba a la izquierda y ceros debajo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#04-diagrama-6))

## Operadores triangulables y el lema de Schur

Si se encadenan invariantes cada vez más grandes, $V_1\subset V_2\subset\cdots\subset V_n=V$ con $\dim V_k=k$, y se escoge una base que los recorre, la matriz queda triangular superior. Un operador es **triangulable** (*triangularizable*) si tiene una base en la que su matriz es triangular superior.

**Teorema 4.13** (triangulación (lema de Schur)). Sea $T\colon V\to V$ un operador cuyo polinomio característico se factoriza en factores lineales sobre $\mathbb K$ (en particular, siempre que $\mathbb K=\mathbb C$). Entonces $T$ es triangulable, y en la diagonal de la matriz aparecen sus autovalores, cada uno tantas veces como su multiplicidad algebraica. Matricialmente: existe $P$ invertible con $P^{-1}AP$ triangular superior.

Una nota de nombres: aquí se llama lema de Schur a la triangulación por una base cualquiera; no tiene que ver con el complemento de Schur de Álgebra lineal, ni con el lema de Schur de la teoría de representaciones. La versión de Schur con una base **ortonormal** (más fuerte) llegará en el [capítulo 9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html).

La idea: un autovalor da una recta invariante; se completa la base, se mira lo que queda en el bloque de abajo y se repite.

**Demostración · [Teorema 4.13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-schur).** Por inducción sobre $n$. Con $n=1$ todo es triangular. Sea $n>1$. Como $p_T$ se factoriza, tiene una raíz $\lambda_1\in\mathbb K$, y existe un autovector $\mathbf v_1$. Se completa a una base $\mathcal B$ de $V$; como $\operatorname{gen}\{\mathbf v_1\}$ es invariante, [Proposición 4.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-bloques) da $[T]_{\mathcal B}=\begin{pmatrix}\lambda_1&*\\\mathbf 0&C\end{pmatrix}$ con $C\in M_{n-1}(\mathbb K)$ y $p_T=(\lambda_1-x)\,p_C$. Como $p_T$ es producto de factores lineales, $p_C$ también (por la factorización única de polinomios). La hipótesis de inducción da $Q$ invertible con $Q^{-1}CQ$ triangular superior. Con $P_1$ la matriz de cambio de base a $\mathcal B$ y $P=P_1\begin{pmatrix}1&0\\0&Q\end{pmatrix}$, $P^{-1}AP=\begin{pmatrix}\lambda_1&*\\0&Q^{-1}CQ\end{pmatrix}$ es triangular superior. Los elementos de la diagonal son las raíces de $p_T$, con multiplicidad. $\blacksquare$

∎

**Ejemplo 4.14** (triangular una matriz que no lo es). Sea $M=\begin{pmatrix}1&-1&0\\1&2&-1\\0&-1&1\end{pmatrix}$, de característico $-(\lambda-1)^2(\lambda-2)$. Un autovector de $\lambda=1$ es $\mathbf v_1=(1,0,1)$ (comprueba que $M\mathbf v_1=\mathbf v_1$). En la base $\{\mathbf v_1,\mathbf e_2,\mathbf e_3\}$, $M$ pasa a $M_1=\begin{pmatrix}1&-1&0\\0&2&-1\\0&0&1\end{pmatrix}$: la primera columna ya es $(1,0,0)$. Queda el bloque $B=\begin{pmatrix}2&-1\\0&1\end{pmatrix}$, que ya es triangular, pero si se toma el autovector $(1,1)$ de $\mu=1$ y se completa con $\mathbf e_2$, $B$ pasa a $\begin{pmatrix}1&-1\\0&2\end{pmatrix}$ (los autovalores en otro orden). Juntando las dos bases, con $P=\begin{pmatrix}1&0&0\\0&1&0\\1&1&1\end{pmatrix}$, resulta $P^{-1}MP=\begin{pmatrix}1&-1&0\\0&1&-1\\0&0&2\end{pmatrix}$: triangular, con $1,1,2$ en la diagonal. (No es diagonal ni puede serlo: $m_g(1)=1<2$.)

> **Laboratorio interactivo: Triangular con Schur: toma un autovector, completa la base y mira aparecer la primera columna triangular; repite en el bloque que queda**
>
> Elige una matriz $3\times3$ con autovalores enteros y el autovalor con que empezar. Arriba, el dibujo en el espacio con la cadena de subespacios $V_1\subset V_2\subset\mathbb R^3$; debajo, en cada paso, la base que se va armando y la matriz resultante, con los ceros nuevos en verde.
>
> Avanza paso a paso. Arrastra en un espacio vacío del dibujo (o «Girar la vista») para girar. Los ceros que van apareciendo debajo de la diagonal se marcan en verde.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#04-lab-5

*Diagrama: **Triangular en $\mathbb R^3$.** Un autovector da la recta $V_1$; completada la base, queda un bloque $2\times2$; un autovector de ese bloque da el plano $V_2$; al final la matriz es triangular superior con los autovalores en la diagonal.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#04-diagrama-7))

Con la triangulación hay una segunda demostración de Cayley-Hamilton sobre $\mathbb C$, más geométrica. En la base de Schur, con $V_k=\operatorname{gen}\{\mathbf p_1,\dots,\mathbf p_k\}$ y $V_0=\{\mathbf 0\}$, el operador $T-\lambda_kI$ lleva $V_k$ en $V_{k-1}$: su columna $k$ solo tiene entradas por encima de la diagonal. Entonces $(T-\lambda_1I)(T-\lambda_2I)\cdots(T-\lambda_nI)$ lleva $V_n=V$ a $V_{n-1}$, luego a $V_{n-2}$, y así hasta $V_0=\{\mathbf 0\}$: es el operador nulo, y ese producto es $p_T(T)$ salvo el signo $(-1)^n$.

Dos consecuencias rápidas. Como $P^{-1}AP$ es triangular, $\operatorname{tr}A$ es la suma y $\det A$ el producto de los autovalores con su multiplicidad (otra vez [Teorema 3.4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-coeficientes)). Y para cualquier polinomio $p$, $p(A)$ es también triangular, con diagonal $p(\lambda_1),\dots,p(\lambda_n)$: los autovalores de $p(A)$ son $p(\lambda_i)$, contados con multiplicidad.

## Diagonalizable si y solo si el minimal tiene raíces simples

El minimal convierte el criterio del [capítulo 3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html) en una pregunta sobre un solo polinomio.

**Teorema 4.15** (diagonalizable y minimal). Sea $T$ un operador en un espacio de dimensión finita sobre $\mathbb K$. $T$ es diagonalizable si y solo si $m_T$ se factoriza en $\mathbb K$ como un producto de factores lineales **distintos**: $m_T=(x-\lambda_1)\cdots(x-\lambda_k)$ con $\lambda_i\neq\lambda_j$.

La idea: si $T$ es diagonal, el producto de $(x-\lambda_i)$ sobre los autovalores distintos ya lo anula. Al revés, con raíces simples se puede escribir el vector $\mathbf v$ como suma de autovectores usando polinomios de interpolación de Lagrange.

**Demostración · [Teorema 4.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-diag-minimal).** ($\Rightarrow$) Si hay una base de autovectores, sea $q=\prod(x-\lambda_i)$ sobre los autovalores **distintos** $\lambda_1,\dots,\lambda_k$. Cada vector de la base cae en algún $E_{\lambda_i}$ y $q(T)$ lo anula (el factor $T-\lambda_iI$ lo hace); luego $q(T)=0$ y $m_T$ divide a $q$. Pero por [Teorema 4.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-minimal-raices) cada $\lambda_i$ es raíz de $m_T$: entonces $m_T=q$, de raíces simples. ($\Leftarrow$) Sea $m_T=(x-\lambda_1)\cdots(x-\lambda_k)$ con los $\lambda_i$ distintos. Los polinomios $L_i(x)=\prod_{j\ne i}\dfrac{x-\lambda_j}{\lambda_i-\lambda_j}$ cumplen $\sum_iL_i(x)=1$ (el polinomio $\sum L_i-1$ tiene grado $<k$ y se anula en los $k$ puntos $\lambda_i$, luego es cero). Evaluando en $T$ y aplicando a $\mathbf v$, $\mathbf v=\sum_iL_i(T)\mathbf v$. Y cada $L_i(T)\mathbf v$ está en $E_{\lambda_i}$: $(T-\lambda_iI)L_i(T)\mathbf v=\dfrac{m_T(T)}{\prod_{j\neq i}(\lambda_i-\lambda_j)}\mathbf v=\mathbf 0$. Así $V=\sum E_{\lambda_i}$, la suma es directa por [Proposición 3.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-independientes), y por el criterio [Teorema 3.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-criterio) $T$ es diagonalizable. $\blacksquare$

∎

**Ejemplo 4.16** (lo que se lee del minimal). Con los mismos autovalores, $m_{D_2}=(x-2)(x-3)$ tiene raíces simples ($D_2$ diagonalizable) y $m_{A_2}=(x-2)^2(x-3)$ tiene una raíz doble ($A_2$ no lo es). Una matriz con $A^2=A$ es diagonalizable (su minimal divide a $x^2-x=x(x-1)$); una con $A^2=I$ también, en cuerpos donde $1\neq-1$ (divide a $(x-1)(x+1)$); y una nilpotente no nula, con minimal $x^q$ y $q\ge2$, nunca. Sobre $\mathbb C$, toda $A$ con $A^k=I$ es diagonalizable, porque $x^k-1$ tiene $k$ raíces distintas. Y la restricción de un operador diagonalizable a un subespacio invariante es diagonalizable, porque su minimal divide al de $T$ ([Proposición 4.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-bloques)).

*Diagrama: **Árbol de decisión con el minimal.** ¿Se factoriza en $\mathbb K$? Si no, no hay base propia. Si sí, ¿tiene raíces simples? Con raíces simples, diagonalizable; con alguna doble, no. Debajo, las matrices de este capítulo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#04-diagrama-8))

*Diagrama: **Una línea de tiempo.** Hamilton (1853, cuaterniones) y Cayley (1858, matrices de 2×2 y 3×3) enuncian el teorema para casos particulares; Frobenius da la primera demostración general (1878) y con ella el minimal; Schur triangula con bases ortonormales (1909).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#04-diagrama-9))

> **En la práctica.** **Métodos de Krylov.** Cayley-Hamilton dice que $A^{-1}$, y cualquier potencia de $A$, es un polinomio en $A$ de grado menor que $n$. Los métodos de Krylov aprovechan esa idea al revés: para resolver $A\mathbf x=\mathbf b$ con una matriz enorme y casi vacía buscan la solución dentro del subespacio $\operatorname{gen}\{\mathbf b,A\mathbf b,A^2\mathbf b,\dots\}$, que es invariante en cuanto deja de crecer (a lo sumo en $n$ pasos), y se queda con una combinación de pocos términos. Es lo que hacen GMRES (*generalized minimal residual*, residuo mínimo generalizado) y el gradiente conjugado, disponibles en `scipy.sparse.linalg` (`gmres`, `cg`). El grado del minimal (más exactamente, el de $\mathbf b$ respecto de $A$) es el número máximo de pasos que pueden hacer falta.

### Práctica (en la terminal): Cayley-Hamilton y el minimal con SymPy

Vas a evaluar el polinomio característico en una matriz y a hallar su polinomio minimal probando divisores. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `minimal.py` dentro de la carpeta.

```
"""Cayley-Hamilton y polinomio minimal con SymPy (probando divisores del característico).

Uso: python minimal.py
"""
from itertools import product
from sympy import Matrix, symbols, factor, factor_list, eye, zeros, Poly

x = symbols("x")

def evaluar(p, A):
    """p(A) por el método de Horner; p es una expresión en x."""
    coefs = Poly(p, x).all_coeffs()
    R = zeros(*A.shape)
    for c in coefs:
        R = R * A + c * eye(A.shape[0])
    return R

def minimal(A):
    """El mónico de menor grado que anula a A, entre los divisores del característico con todas sus raíces."""
    _, factores = factor_list(A.charpoly(x).as_expr())  # [(x - 2, 2), (x - 3, 1)]
    candidatos = []
    for exps in product(*[range(1, m + 1) for _, m in factores]):
        q = 1
        for (f, _), e in zip(factores, exps):
            q *= f ** e
        candidatos.append(q)
    candidatos.sort(key=lambda q: Poly(q, x).degree())
    for q in candidatos:
        if evaluar(q, A) == zeros(*A.shape):
            return q

matrices = {
    "A2": Matrix([[2, 1, 0], [0, 2, 0], [0, 0, 3]]),
    "D2": Matrix([[2, 0, 0], [0, 2, 0], [0, 0, 3]]),
    "AJ": Matrix([[2, 1, -1, 1], [0, 2, 0, 0], [0, 0, 2, 1], [0, 0, 0, 3]]),
}

for nombre, A in matrices.items():
    p = A.charpoly(x).as_expr()  # det(xI - A): igual al de este curso salvo el signo (-1)^n
    m = minimal(A)
    print(nombre)
    print("  característico:", factor(p), "   p(A) = O ?", evaluar(p, A) == zeros(*A.shape))
    print("  minimal:", factor(m), "  grado", Poly(m, x).degree(), "de", A.shape[0])
    print("  divide al característico:", Poly(p, x).rem(Poly(m, x)).is_zero)
    print("  diagonalizable:", A.is_diagonalizable())
    print()
```

2. Córrelo:

```
# Windows
python minimal.py

# macOS y Linux
python3 minimal.py
```

En esta máquina, la salida fue:

```
A2
  característico: (x - 3)*(x - 2)**2    p(A) = O ? True
  minimal: (x - 3)*(x - 2)**2   grado 3 de 3
  divide al característico: True
  diagonalizable: False

D2
  característico: (x - 3)*(x - 2)**2    p(A) = O ? True
  minimal: (x - 3)*(x - 2)   grado 2 de 3
  divide al característico: True
  diagonalizable: True

AJ
  característico: (x - 3)*(x - 2)**3    p(A) = O ? True
  minimal: (x - 3)*(x - 2)**2   grado 3 de 4
  divide al característico: True
  diagonalizable: False
```

**Qué observar:** en las tres matrices el polinomio característico anula a la matriz (Cayley-Hamilton). El minimal siempre divide al característico y tiene las mismas raíces, pero puede ser más pequeño: `D2` tiene grado 2 de 3 y sus raíces son simples, y es diagonalizable; `A2` y `AJ` tienen una raíz doble en el minimal y no lo son.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Comprueba Cayley-Hamilton con $A=\begin{pmatrix}1&1\\0&2\end{pmatrix}$ calculando $p_A(A)$.

**Pista.** $p_A(\lambda)=\lambda^2-(\operatorname{tr}A)\lambda+\det A$, con traza 3 y determinante 2.

**Solución.** $A^2=\begin{pmatrix}1&3\\0&4\end{pmatrix}$; $A^2-3A+2I=\begin{pmatrix}1-3+2&3-3\\0&4-6+2\end{pmatrix}=O$.

**Ejercicio 4.2** ★☆☆. Si $A^2-5A+6I=O$, ¿qué autovalores puede tener $A$? ¿Es diagonalizable?

**Pista.** El minimal divide a $x^2-5x+6=(x-2)(x-3)$ y tiene las mismas raíces que el característico.

**Solución.** Los autovalores son raíces del minimal, y este divide a $(x-2)(x-3)$: solo pueden ser $2$ o $3$. Además el minimal es $x-2$, $x-3$ o $(x-2)(x-3)$, todos con raíces simples: $A$ es diagonalizable por [Teorema 4.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-diag-minimal).

**Ejercicio 4.3** ★★☆. Con $A=\begin{pmatrix}2&1\\1&1\end{pmatrix}$, usa Cayley-Hamilton para hallar $A^{-1}$ y $A^3$ sin multiplicar tres veces.

**Pista.** Traza 3, determinante 1: $A^2=3A-I$.

**Solución.** $A^{-1}=3I-A=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}$ (se verifica $AA^{-1}=I$). $A^3=3A^2-A=3(3A-I)-A=8A-3I=\begin{pmatrix}13&8\\8&5\end{pmatrix}$.

**Ejercicio 4.4** ★★☆. Halla el minimal de $J=\begin{pmatrix}1&1&0\\0&1&0\\0&0&1\end{pmatrix}$ y decide si es diagonalizable.

**Pista.** El característico es $-(x-1)^3$. Prueba $x-1$ y $(x-1)^2$ en $J$.

**Solución.** $J-I=\begin{pmatrix}0&1&0\\0&0&0\\0&0&0\end{pmatrix}\ne O$, así que $x-1$ no sirve; $(J-I)^2=O$, luego $m_J=(x-1)^2$, con una raíz doble: $J$ no es diagonalizable.

**Ejercicio 4.5** ★★☆. Una matriz de $3\times3$ tiene $p=-(x-2)^2(x-5)$. ¿Qué polinomios pueden ser su minimal? Da una matriz de cada caso.

**Pista.** Debe dividir a $p$ y tener las raíces $2$ y $5$.

**Solución.** Dos posibilidades: $(x-2)(x-5)$, con $\operatorname{diag}(2,2,5)$, y $(x-2)^2(x-5)$, con $\begin{pmatrix}2&1&0\\0&2&0\\0&0&5\end{pmatrix}$.

**Ejercicio 4.6** ★★★. Demuestra que la restricción de un operador diagonalizable a un subespacio invariante es diagonalizable.

**Pista.** Usa [Proposición 4.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-bloques) (el minimal de la restricción divide al de $T$) y [Teorema 4.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-diag-minimal).

**Solución.** Si $T$ es diagonalizable, $m_T=(x-\lambda_1)\cdots(x-\lambda_k)$ con raíces distintas. Por [Proposición 4.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-bloques), $m_{T|_W}$ divide a $m_T$, así que es un producto de algunos de esos mismos factores lineales distintos, y por [Teorema 4.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-diag-minimal) $T|_W$ es diagonalizable.

**Ejercicio 4.7** ★★★. Demuestra que una matriz nilpotente (*nilpotent*: $A^q=O$ para algún $q$) no nula no es diagonalizable.

**Pista.** Si $A^q=O$ con $q$ mínimo, el minimal es $x^q$. ¿Cuántas veces se repite la raíz $0$ si $q\ge2$?

**Solución.** Sea $q\ge2$ el menor entero con $A^q=O$ (existe $q\ge2$ porque $A\neq O$). El minimal divide a $x^q$, luego es $x^s$ con $s\le q$, y $s=q$ por minimalidad de $q$. Como $q\ge2$, la raíz $0$ es doble, y por [Teorema 4.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-diag-minimal) $A$ no es diagonalizable. (Directamente: un diagonalizable nilpotente tendría todos sus autovalores iguales a $0$ y sería $O$.)

**Ejercicio 4.8** ★★★. La matriz $B=\begin{pmatrix}3&1\\-1&1\end{pmatrix}$ tiene un solo autovalor. Calcula su minimal y triangularízala: halla $P$ con $P^{-1}BP$ triangular superior.

**Pista.** El característico es $(x-2)^2$. Un autovector es $(1,-1)$; complétalo con $\mathbf e_2$.

**Solución.** $B-2I=\begin{pmatrix}1&1\\-1&-1\end{pmatrix}\neq O$ y $(B-2I)^2=O$, así que $m_B=(x-2)^2$ (y $B$ no es diagonalizable). Con $\mathbf v_1=(1,-1)$, $\mathbf v_2=(0,1)$, $P=\begin{pmatrix}1&0\\-1&1\end{pmatrix}$ sale $P^{-1}BP=\begin{pmatrix}2&1\\0&2\end{pmatrix}$.

## Con la IA

### Prompt para la IA: Revisar una demostración de Cayley-Hamilton

```
Te pego una demostración de Cayley-Hamilton que escribí. No me la reescribas: dime si en algún paso sustituyo una matriz donde solo cabía un escalar, si comparo bien los coeficientes de las potencias de $\lambda$, y si el orden del producto por $A^k$ importa. Marca la línea exacta donde falla, si falla.
```

### Prompt para la IA: Practicar con el minimal

```
Dame diez matrices de $3\times3$ o $4\times4$ con autovalores enteros. Para cada una, pídeme primero el polinomio característico, luego los candidatos a minimal por grado y qué producto debo calcular; solo al final dime si es diagonalizable. Corrige mis pasos con la lógica del capítulo (divide al característico, mismas raíces, raíces simples).
```

## La idea clave

Todo operador es raíz de su polinomio característico (Cayley-Hamilton), y entre todos los polinomios que lo anulan hay uno mónico y mínimo que los divide a todos: el minimal. Sus raíces son los autovalores, su forma decide la diagonalización (raíces simples), y los subespacios invariantes que aparecen al hallar un autovalor permiten triangular cualquier operador cuyo característico se factorice.

## Pruébate

### Pruébate

- **¿Qué dice el teorema de Cayley-Hamilton?**
  Respuesta: Que $p_A(A)=O$: toda matriz cuadrada anula su polinomio característico.
- **¿Por qué no sirve «sustituir $\lambda$ por $A$ en $\det(A-\lambda I)$»?**
  Respuesta: Porque $\det(A-\lambda I)$ es un número para cada $\lambda$, y sustituir una matriz no respeta el determinante; hace falta comparar coeficientes en la identidad de la adjunta.
- **¿Qué relación hay entre el minimal y el característico?**
  Respuesta: El minimal divide al característico y tiene sus mismas raíces; puede tener menor grado.
- **¿Qué significa que $W$ sea invariante por $T$?**
  Respuesta: Que $T(W)\subseteq W$: la matriz, en una base que empiece por una de $W$, es triangular por bloques.
- **¿Qué se necesita para triangular un operador?**
  Respuesta: Que su polinomio característico se factorice en factores lineales sobre el cuerpo (siempre es el caso en $\mathbb C$).
- **¿Cómo decide el minimal si $T$ es diagonalizable?**
  Respuesta: $T$ es diagonalizable si y solo si su minimal tiene todas las raíces simples en $\mathbb K$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el polinomio minimal de un vector respecto de un operador y cómo se relaciona con los subespacios cíclicos?
   Pista: busca «annihilator polynomial of a vector cyclic subspace».
2. ¿Cómo prueba Cayley-Hamilton la demostración basada en densidad de las matrices diagonalizables?
   Pista: busca «Cayley-Hamilton proof diagonalizable matrices dense».
3. ¿Qué es la forma canónica racional (de Frobenius) y qué papel juegan en ella los factores invariantes del minimal?
   Pista: busca «rational canonical form invariant factors».
4. ¿Cuándo dos operadores diagonalizables se pueden diagonalizar con la misma base?
   Pista: busca «simultaneous diagonalization commuting matrices».
5. ¿Qué dice la descomposición de Jordan-Chevalley, que escribe un operador como una parte diagonalizable más una parte nilpotente que conmutan?
   Pista: busca «Jordan-Chevalley decomposition semisimple nilpotent».

## Para saber más

### Para saber más

- [Cayley-Hamilton theorem](https://en.wikipedia.org/wiki/Cayley%E2%80%93Hamilton_theorem) · enunciado, demostraciones e historia, en inglés
- [Minimal polynomial (linear algebra)](https://en.wikipedia.org/wiki/Minimal_polynomial_%28linear_algebra%29) · definición y relación con la diagonalización, en inglés
- [Invariant subspace](https://en.wikipedia.org/wiki/Invariant_subspace) · ejemplos y matrices por bloques, en inglés
- [Schur decomposition](https://en.wikipedia.org/wiki/Schur_decomposition) · la triangulación y su versión unitaria, en inglés
- [Krylov subspace](https://en.wikipedia.org/wiki/Krylov_subspace) · de Cayley-Hamilton a los métodos iterativos, en inglés
- [scipy.sparse.linalg.gmres](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.linalg.gmres.html) · GMRES en SciPy, en inglés
