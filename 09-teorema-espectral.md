---
titulo: "Operadores adjuntos y el teorema espectral"
curso: "Álgebra lineal avanzada"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Operadores adjuntos y el teorema espectral

*Una matriz simétrica es la que no tuerce el espacio: solo lo estira a lo largo de ejes perpendiculares. Si escoges esos ejes como base, la matriz se vuelve diagonal sin deformar ni una longitud. Este capítulo demuestra por qué toda matriz simétrica real (y toda hermítica compleja) tiene ese privilegio, lo extiende a los operadores normales, descompone la matriz en una suma de proyecciones y lo usa para enderezar elipses, hiperboloides y la nube de datos del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html.

El material de Matemática está en proceso de curado: puede tener errores.

## El adjunto de un operador

En el [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html) la transpuesta de una transformación actuaba sobre funcionales, en el dual. Con un producto interno ([capítulo 7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html)) hay una versión que vive en el mismo espacio: la que traslada un operador de un lado del producto al otro.

**Definición 9.1** (adjunto de un operador). Sea $V$ un espacio con producto interno, de dimensión finita, y $T\colon V\to V$ lineal. El **adjunto** (*adjoint*) de $T$ es el operador $T^*\colon V\to V$ que cumple

$$
\langle T\mathbf u,\mathbf v\rangle=\langle \mathbf u,T^*\mathbf v\rangle\qquad\text{para todos }\mathbf u,\mathbf v\in V.
$$

**Proposición 9.2** (existencia y matriz del adjunto). El adjunto existe y es único. Si $\mathcal B=\{\mathbf q_1,\dots,\mathbf q_n\}$ es una base ortonormal y $A=[T]_{\mathcal B}$, entonces $[T^*]_{\mathcal B}=A^*=\overline A^{\mathsf T}$ (en reales, $A^{\mathsf T}$).

La idea: en una base ortonormal la entrada $(i,j)$ de $A$ es $\langle T\mathbf q_j,\mathbf q_i\rangle$ ([Proposición 8.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-ortonormal)), y el adjunto intercambia los papeles de $i$ y $j$.

**Demostración · [Proposición 9.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-adjunto-matriz).** Por [Proposición 8.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-ortonormal), $a_{ij}=\langle T\mathbf q_j,\mathbf q_i\rangle$. Sea $S$ el operador cuya matriz en $\mathcal B$ es $A^*$, es decir, $s_{ij}=\overline{a_{ji}}$. Entonces $\langle S\mathbf q_j,\mathbf q_i\rangle=\overline{a_{ji}}=\overline{\langle T\mathbf q_i,\mathbf q_j\rangle}=\langle\mathbf q_j,T\mathbf q_i\rangle$ y, por ser $\mathbf q_i,\mathbf q_j$ una base y el producto lineal en cada argumento (conjugado en el segundo), $\langle T\mathbf u,\mathbf v\rangle=\langle\mathbf u,S\mathbf v\rangle$ para todo par: $S$ cumple la definición. Si $S'$ también la cumple, $\langle\mathbf u,(S-S')\mathbf v\rangle=0$ para todo $\mathbf u$; con $\mathbf u=(S-S')\mathbf v$ sale $(S-S')\mathbf v=\mathbf 0$. $\blacksquare$

∎

**Ejemplo 9.3** (un adjunto complejo). Con $A=\begin{pmatrix}1&i\\2&3-i\end{pmatrix}$ se tiene $A^*=\begin{pmatrix}1&2\\-i&3+i\end{pmatrix}$: se transpone y se conjuga cada entrada. En reales no hay conjugación: el adjunto de $\begin{pmatrix}1&2\\3&4\end{pmatrix}$ es su transpuesta. Cuidado: la matriz de $T^*$ es $A^*$ **solo en una base ortonormal**; en una base cualquiera no lo es.

*Diagrama: **El adjunto traslada el operador.** $\langle T\mathbf u,\mathbf v\rangle=\langle\mathbf u,T^*\mathbf v\rangle$: $T$ actúa sobre el primer vector, $T^*$ sobre el segundo, y el número es el mismo. En una base ortonormal, su matriz es la conjugada transpuesta.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#09-diagrama-1))

Por qué el conjugado: en $\mathbb C^n$ el producto interno es conjugado-lineal en el segundo argumento, así que al pasar $T$ de un lado al otro también se conjuga la matriz; en reales la conjugación no hace nada y queda la transpuesta de siempre. Un caso para fijar ideas: la matriz de un giro $R_\theta$ cumple $R_\theta^{\mathsf T}=R_{-\theta}=R_\theta^{-1}$, es decir, el adjunto de un giro es el giro contrario, lo que es natural: rotar $\mathbf u$ y comparar con $\mathbf v$ es lo mismo que comparar $\mathbf u$ con $\mathbf v$ rotado hacia atrás.

Las reglas se heredan de las de la transpuesta: $(S+T)^*=S^*+T^*$, $(c\,T)^*=\bar c\,T^*$, $(ST)^*=T^*S^*$ y $(T^*)^*=T$. La conexión con el dual, en reales: el producto interno identifica cada vector con el funcional $\langle\cdot,\mathbf v\rangle$, y con esa identificación $T^*$ es la transpuesta $T^{\mathsf T}$ del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html) (en complejos la identificación es conjugado-lineal, y por eso aparece la conjugación). La correspondencia entre el complemento ortogonal $W^\perp$ y el anulador $W^0$ ya está en el [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html). Los dos resultados siguientes se usan a cada paso.

**Proposición 9.4** (núcleo e imagen del adjunto). Para todo operador $T$: $\ker T^*=(\operatorname{Im}T)^\perp$ y $\operatorname{Im}T^*=(\ker T)^\perp$. Además, si $W$ es $T$-invariante, entonces $W^\perp$ es $T^*$-invariante.

**Demostración · [Proposición 9.4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-nucleo-imagen).** $\mathbf v\in\ker T^*\iff\langle\mathbf u,T^*\mathbf v\rangle=0\ \forall\mathbf u\iff\langle T\mathbf u,\mathbf v\rangle=0\ \forall\mathbf u\iff\mathbf v\perp\operatorname{Im}T$. Aplicando esto a $T^*$ y tomando complemento ortogonal ([Definición 8.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-complemento)) queda la segunda igualdad. Si $T W\subseteq W$ y $\mathbf v\in W^\perp$, para $\mathbf w\in W$ se cumple $\langle T^*\mathbf v,\mathbf w\rangle=\langle\mathbf v,T\mathbf w\rangle=0$, así que $T^*\mathbf v\in W^\perp$. $\blacksquare$

∎

## Operadores autoadjuntos: matrices simétricas y hermíticas

**Definición 9.5** (operador autoadjunto). Un operador $T$ es **autoadjunto** (*self-adjoint*) si $T^*=T$, es decir, $\langle T\mathbf u,\mathbf v\rangle=\langle\mathbf u,T\mathbf v\rangle$ para todo par. En una base ortonormal, es lo mismo que $A=A^*$: **simétrica** ($A=A^{\mathsf T}$) en el caso real y **hermítica** (*Hermitian*, $A=\overline A^{\mathsf T}$) en el complejo.

Ejemplos: $A_1=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ es simétrica; $\begin{pmatrix}1&i\\-i&1\end{pmatrix}$ es hermítica (la diagonal es real y las entradas simétricas respecto de ella son conjugadas). Un contraejemplo: $\begin{pmatrix}1&i\\i&1\end{pmatrix}$ es simétrica pero **no** hermítica. En el caso complejo lo que cuenta es la conjugación, no la transposición sola.

**Proposición 9.6** (autovalores reales y autovectores perpendiculares). Si $T$ es autoadjunto, todos sus autovalores son reales, y autovectores de autovalores distintos son ortogonales.

La idea: se calcula $\langle T\mathbf v,\mathbf v\rangle$ de dos maneras y el producto interno hace aparecer el conjugado de $\lambda$.

**Demostración · [Proposición 9.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-reales).** Si $T\mathbf v=\lambda\mathbf v$ con $\mathbf v\ne\mathbf 0$: $\lambda\langle\mathbf v,\mathbf v\rangle=\langle T\mathbf v,\mathbf v\rangle=\langle\mathbf v,T\mathbf v\rangle=\bar\lambda\langle\mathbf v,\mathbf v\rangle$, y como $\langle\mathbf v,\mathbf v\rangle>0$, $\lambda=\bar\lambda$. Si $T\mathbf w=\mu\mathbf w$ con $\mu\ne\lambda$ (también real): $\lambda\langle\mathbf v,\mathbf w\rangle=\langle T\mathbf v,\mathbf w\rangle=\langle\mathbf v,T\mathbf w\rangle=\mu\langle\mathbf v,\mathbf w\rangle$, luego $(\lambda-\mu)\langle\mathbf v,\mathbf w\rangle=0$ y $\langle\mathbf v,\mathbf w\rangle=0$. $\blacksquare$

∎

**Ejemplo 9.7** (la simétrica A₁ y una que no lo es). $A_1$ tiene autovalores $3$ y $1$ con autovectores $(1,1)$ y $(1,-1)$, perpendiculares: $1\cdot1+1\cdot(-1)=0$. Con la no simétrica $\begin{pmatrix}1&2\\0&3\end{pmatrix}$ los autovalores son $1$ y $3$, pero los autovectores $(1,0)$ y $(1,1)$ forman un ángulo de $45^\circ$. Sin simetría no hay garantía de perpendicularidad.

*Diagrama: **La elipse de una simétrica.** La curva $2x^2+2xy+2y^2=1$ (la forma de $A_1$) tiene sus ejes en las direcciones $(1,1)$ y $(1,-1)$, perpendiculares, con semiejes $1/\sqrt3$ y $1$: el autovalor mayor da el semieje corto.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#09-diagrama-2))

> **Laboratorio interactivo: Ejes principales: arrastra una matriz simétrica 2×2 y mira la elipse que define, con sus autovectores perpendiculares**
>
> Cambia las entradas $a$, $b$ y $d$ de la simétrica $\begin{pmatrix}a&b\\b&d\end{pmatrix}$ con los deslizadores o las casillas. Se dibuja la curva $\mathbf x^{\mathsf T}A\mathbf x=1$ con sus autovectores, y la lectura da los autovalores, el producto interno de los dos autovectores (siempre cero) y el tipo de curva. Con autovalores de signos distintos la curva es una hipérbola.
>
> Mueve a, b y d con los deslizadores o las casillas: los autovectores (flechas) siempre quedan perpendiculares y son los ejes de la curva.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#09-lab-1

## Operadores ortogonales y unitarios: los que conservan longitudes

**Definición 9.8** (operador ortogonal y unitario). Un operador $T$ es **unitario** (*unitary*) si $T^*T=I$, es decir, $T^*=T^{-1}$. En un espacio real se llama **ortogonal** (*orthogonal*) y su matriz en una base ortonormal cumple $Q^{\mathsf T}Q=I$ (el [capítulo 3 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html) las usó con esa condición; ahora se ve qué significa). En el caso complejo, $U^*U=I$.

**Proposición 9.9** (los que conservan longitudes). Para un operador $T$ son equivalentes: (a) $T^*T=I$; (b) $\langle T\mathbf u,T\mathbf v\rangle=\langle\mathbf u,\mathbf v\rangle$ para todo par; (c) $\lVert T\mathbf v\rVert=\lVert\mathbf v\rVert$ para todo $\mathbf v$; (d) las columnas de su matriz en una base ortonormal son una base ortonormal. Además, los autovalores de un operador unitario cumplen $\lvert\lambda\rvert=1$ y $\lvert\det T\rvert=1$ (en reales, $\det=\pm1$).

La idea: el producto interno se recupera de las normas (identidad de polarización), así que conservar longitudes y conservar productos es lo mismo.

**Demostración · [Proposición 9.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-isometria).** (a)$\iff$(b): $\langle T\mathbf u,T\mathbf v\rangle=\langle T^*T\mathbf u,\mathbf v\rangle$, y esto es $\langle\mathbf u,\mathbf v\rangle$ para todo par exactamente cuando $T^*T=I$. (b)$\Rightarrow$(c): $\mathbf u=\mathbf v$. (c)$\Rightarrow$(b): el producto se escribe con normas, $\langle\mathbf u,\mathbf v\rangle=\tfrac14\sum_{k=0}^{3}i^k\lVert\mathbf u+i^k\mathbf v\rVert^2$ en complejos (en reales, $\tfrac14(\lVert\mathbf u+\mathbf v\rVert^2-\lVert\mathbf u-\mathbf v\rVert^2)$), y $T$ lineal da $T(\mathbf u+i^k\mathbf v)=T\mathbf u+i^kT\mathbf v$; si conserva las normas conserva el producto. (a)$\iff$(d): el elemento $(i,j)$ de $U^*U$ es el producto de la columna $j$ por la conjugada de la columna $i$, y es $\delta_{ij}$ exactamente cuando las columnas son ortonormales. Si $T\mathbf v=\lambda\mathbf v$, de (c) sale $\lVert\mathbf v\rVert=\lvert\lambda\rvert\lVert\mathbf v\rVert$, luego $\lvert\lambda\rvert=1$; y $1=\det(U^*U)=\overline{\det U}\det U=\lvert\det U\rvert^2$. $\blacksquare$

∎

**Ejemplo 9.10** (giros y reflexiones). Las ortogonales de $\mathbb R^2$ son los giros $R_\theta=\begin{pmatrix}\cos\theta&-\operatorname{sen}\theta\\\operatorname{sen}\theta&\cos\theta\end{pmatrix}$ (determinante $1$, autovalores $e^{\pm i\theta}$ sobre la circunferencia unidad) y las reflexiones $\begin{pmatrix}\cos\theta&\operatorname{sen}\theta\\\operatorname{sen}\theta&-\cos\theta\end{pmatrix}$ (determinante $-1$, autovalores $1$ y $-1$). Un contraejemplo: la cizalla $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ tiene determinante $1$ pero estira el vector $(1,1)$ hasta $(2,1)$: no conserva longitudes, y sus columnas no son perpendiculares. La matriz de una rotación de $\mathbb R^3$ tiene siempre un autovalor $1$ (el eje).

**Ejemplo 9.11** (una ortogonal de 3×3). La matriz $Q=\tfrac13\begin{pmatrix}2&-1&2\\2&2&-1\\-1&2&2\end{pmatrix}$ tiene columnas de norma $\tfrac13\sqrt{4+4+1}=1$ y productos como $\tfrac19(-2+4-2)=0$ entre ellas, así que $Q^{\mathsf T}Q=I$. Su determinante es $1$: es una rotación del espacio, y por tanto tiene un eje, el autovector de autovalor $1$ (aquí $(1,1,1)$, porque $Q(1,1,1)=(1,1,1)$).

Los unitarios forman un **grupo**: el producto de dos unitarios es unitario ($(UV)^*(UV)=V^*U^*UV=I$), el inverso $U^*$ también lo es, y la identidad lo es. Por eso componer giros y reflexiones nunca deforma nada.

*Diagrama: **Lo que conserva un unitario.** A la izquierda, un giro y una reflexión mandan el círculo unidad sobre sí mismo. A la derecha, el plano complejo: los autovalores de un unitario están sobre la circunferencia $\lvert\lambda\rvert=1$, y los de un autoadjunto sobre el eje real.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#09-diagrama-3))

> **Laboratorio interactivo: Lo que conserva longitudes: aplica una matriz ortogonal y una cualquiera al mismo polígono y compara lados y ángulos**
>
> A la izquierda, la casita transformada por una ortogonal (elige el ángulo y si refleja); a la derecha, por una matriz que editas. La lectura compara la longitud de cada lado y el producto $M^{\mathsf T}M$: solo con $M^{\mathsf T}M=I$ las longitudes y los ángulos quedan intactos.
>
> Izquierda: la casita por Q (gira el ángulo, o refleja). Derecha: por una matriz M que escribes. Compara las tablas de lados y ángulos.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#09-lab-3

## Operadores normales

Los autoadjuntos y los unitarios tienen algo en común, y la propiedad que comparten es la que hace funcionar la demostración del teorema espectral.

**Definición 9.12** (operador normal). Un operador $T$ es **normal** (*normal*) si $TT^*=T^*T$; una matriz, si $AA^*=A^*A$.

Son normales los autoadjuntos ($T^*=T$), los unitarios ($T^*T=I=TT^*$), los **antiautoadjuntos** (*skew-adjoint*, $T^*=-T$, como las antisimétricas reales) y toda diagonal compleja ($DD^*=D^*D$ porque las diagonales conmutan). También lo es $\begin{pmatrix}a&-b\\b&a\end{pmatrix}$, un giro seguido de un cambio de escala. No es normal $\begin{pmatrix}1&1\\0&1\end{pmatrix}$: $AA^{\mathsf T}=\begin{pmatrix}2&1\\1&1\end{pmatrix}$ pero $A^{\mathsf T}A=\begin{pmatrix}1&1\\1&2\end{pmatrix}$.

*Diagrama: **La familia de operadores.** Los autoadjuntos, los unitarios y los antiautoadjuntos están dentro de los normales; la intersección entre autoadjuntos y unitarios son los de autovalores $\pm1$ (reflexiones); la de unitarios y antiautoadjuntos, los de autovalores $\pm i$, como el giro de $90^\circ$. Fuera de los normales quedan matrices como la cizalla.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#09-diagrama-4))

**Lema 9.13** (propiedades de los normales). Si $T$ es normal: (a) $\lVert T\mathbf v\rVert=\lVert T^*\mathbf v\rVert$ para todo $\mathbf v$; (b) $T-\lambda I$ es normal para todo $\lambda$; (c) si $T\mathbf v=\lambda\mathbf v$, entonces $T^*\mathbf v=\bar\lambda\mathbf v$; (d) autovectores de autovalores distintos son ortogonales.

**Demostración · [Lema 9.13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-normal-lema).** (a) $\lVert T\mathbf v\rVert^2=\langle T^*T\mathbf v,\mathbf v\rangle=\langle TT^*\mathbf v,\mathbf v\rangle=\lVert T^*\mathbf v\rVert^2$. (b) $(T-\lambda I)^*=T^*-\bar\lambda I$ y las dos se conmutan, porque $T$ y $T^*$ lo hacen. (c) Por (b) y (a) con $T-\lambda I$: $\lVert(T^*-\bar\lambda I)\mathbf v\rVert=\lVert(T-\lambda I)\mathbf v\rVert=0$. (d) Si $T\mathbf w=\mu\mathbf w$, $\lambda\langle\mathbf v,\mathbf w\rangle=\langle T\mathbf v,\mathbf w\rangle=\langle\mathbf v,T^*\mathbf w\rangle=\langle\mathbf v,\bar\mu\mathbf w\rangle=\mu\langle\mathbf v,\mathbf w\rangle$, y $\lambda\neq\mu$ fuerza $\langle\mathbf v,\mathbf w\rangle=0$. $\blacksquare$

∎

*Diagrama: **El diccionario.** Cada clase con su condición en operadores, su versión real y compleja, y dónde caen sus autovalores: reales, sobre la circunferencia unidad, en el eje imaginario o en cualquier parte del plano complejo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#09-diagrama-5))

> **Laboratorio interactivo: ¿Normal? Mueve una entrada y mira AAᵀ y AᵀA; cuando coinciden aparecen autovectores ortogonales**
>
> Edita la matriz $A$ de $2\times2$. La lectura muestra $AA^{\mathsf T}$, $A^{\mathsf T}A$ y su diferencia, y los autovectores: si $A$ es normal son perpendiculares (reales) o ortogonales en $\mathbb C^2$ (complejos); si no, el ángulo entre ellos se aleja de $90^\circ$.
>
> Cambia una entrada de A. Las dos curvas miden ‖Ax‖ (azul) y ‖Aᵀx‖ (anaranjado) en cada dirección: solo coinciden cuando A es normal.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#09-lab-4

## El teorema espectral, con demostración

Es el resultado central, el **teorema espectral** (*spectral theorem*): los operadores que acaban de aparecer son exactamente los que se diagonalizan en una base **ortonormal**. Se demuestra primero el caso autoadjunto, que cubre las simétricas reales, y luego el normal.

**Teorema 9.14** (teorema espectral). (a) **Real.** Sea $A\in M_n(\mathbb R)$. Existe una base ortonormal de $\mathbb R^n$ formada por autovectores de $A$ si y solo si $A$ es simétrica. Equivalentemente, $A=Q\Lambda Q^{\mathsf T}$ con $Q$ ortogonal y $\Lambda$ diagonal real. (b) **Complejo.** Sea $A\in M_n(\mathbb C)$. Existe una base ortonormal de $\mathbb C^n$ de autovectores de $A$ si y solo si $A$ es normal; es decir, $A=U\Lambda U^*$ con $U$ unitaria y $\Lambda$ diagonal. Si $A$ es hermítica, $\Lambda$ es real.

La idea del caso real: un autovalor real existe, su recta se separa, lo que queda es perpendicular a ella y sigue siendo invariante; en ese espacio más pequeño se repite el argumento.

*Diagrama: **Esqueleto de la demostración.** Cuatro pasos: existe un autovector; su perpendicular es invariante; la restricción conserva la hipótesis (simétrica o normal); por inducción, base ortonormal en dimensión $n-1$ más el autovector.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#09-diagrama-6))

**Demostración · [Teorema 9.14](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-espectral).** (a) Si $A=Q\Lambda Q^{\mathsf T}$, entonces $A^{\mathsf T}=Q\Lambda^{\mathsf T}Q^{\mathsf T}=A$. Recíprocamente, se hace inducción sobre la dimensión $n$, con el enunciado para operadores autoadjuntos de cualquier espacio con producto interno (la restricción a $W$ es un operador de $W$, no una matriz de $n\times n$); con $n=1$ no hay nada que probar. Sea $A$ simétrica de $n\times n$. Vista en $\mathbb C^n$, es hermítica, y su polinomio característico tiene una raíz en $\mathbb C$ (teorema fundamental del álgebra, [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/10-complejos.html)); por [Proposición 9.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-reales) esa raíz $\lambda$ es real. Entonces $A-\lambda I$ es una matriz real no invertible, así que existe un $\mathbf q_1\in\mathbb R^n$ con $A\mathbf q_1=\lambda\mathbf q_1$ y $\lVert\mathbf q_1\rVert=1$. Sea $W=\mathbf q_1^{\perp}$, de dimensión $n-1$. Si $\mathbf w\in W$, entonces $\langle A\mathbf w,\mathbf q_1\rangle=\langle\mathbf w,A\mathbf q_1\rangle=\lambda\langle\mathbf w,\mathbf q_1\rangle=0$: $W$ es $A$-invariante (es [Proposición 9.4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-nucleo-imagen) con $A^*=A$). La restricción $A|_W$ es autoadjunta, y por hipótesis de inducción $W$ tiene una base ortonormal $\mathbf q_2,\dots,\mathbf q_n$ de autovectores de $A$. Con $\mathbf q_1$ forman una base ortonormal de $\mathbb R^n$, porque los vectores de $W$ son perpendiculares a él.

(b) Si $A=U\Lambda U^*$, entonces $AA^*=U\Lambda\Lambda^*U^*=U\Lambda^*\Lambda U^*=A^*A$. Recíprocamente, con $A$ normal se hace la misma inducción. Hay un autovector unitario $\mathbf q_1$ (el polinomio característico tiene una raíz en $\mathbb C$). Por [Lema 9.13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-normal-lema), $A^*\mathbf q_1=\bar\lambda\mathbf q_1$: la recta $\operatorname{gen}\{\mathbf q_1\}$ es invariante por $A$ y por $A^*$, y entonces $W=\mathbf q_1^\perp$ también es invariante por $A^*$ y por $A$ ([Proposición 9.4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-nucleo-imagen) aplicada a $A$ y a $A^*$). La restricción $A|_W$ tiene adjunto $A^*|_W$ y sigue siendo normal, y se concluye igual. Por último, si $A$ es hermítica los $\lambda_i$ son reales por [Proposición 9.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-reales). $\blacksquare$

∎

**Ejemplo 9.15** (A₁ y un giro, diagonalizados). Con $A_1$: $Q=\tfrac1{\sqrt2}\begin{pmatrix}1&1\\1&-1\end{pmatrix}$ cumple $Q^{\mathsf T}Q=I$ y $Q^{\mathsf T}A_1Q=\operatorname{diag}(3,1)$; como $Q^{\mathsf T}=Q^{-1}$, es a la vez cambio de base de operador y de forma ([capítulo 10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html)). Con el giro $R_{90^\circ}=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$, que es normal pero no simétrico, el teorema real no se aplica (no tiene autovalores reales), pero el complejo sí: $U=\tfrac1{\sqrt2}\begin{pmatrix}1&1\\-i&i\end{pmatrix}$ es unitaria y $U^*R_{90^\circ}U=\operatorname{diag}(i,-i)$, con los autovectores $(1,-i)/\sqrt2$ y $(1,i)/\sqrt2$ del [primer vistazo](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html).

**Ejemplo 9.16** (una simétrica de 3×3). La definida positiva $H=\begin{pmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{pmatrix}$ tiene autovalores $2-\sqrt2,\ 2,\ 2+\sqrt2$ con autovectores $(1,\sqrt2,1)$, $(1,0,-1)$ y $(1,-\sqrt2,1)$. Sus productos dos a dos son $1+0-1=0$, $1-\sqrt2\cdot\sqrt2+1=0$ y $1+0-1=0$: perpendiculares, como pide [Proposición 9.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-reales). Dividiendo cada uno por su longitud ($2$, $\sqrt2$, $2$) se obtienen las columnas de $Q$.

La conclusión práctica es de álgebra: una simétrica real es diagonalizable (así que cumple el [criterio de diagonalización](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html)), su polinomio minimal no tiene raíces repetidas ([Teorema 4.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-diag-minimal)) y cada autovalor tiene multiplicidad geométrica igual a la algebraica. La cizalla, que no es normal, es el ejemplo de que la hipótesis hace falta.

## La descomposición espectral $A=\sum\lambda_iP_i$

El teorema dice más de lo que parece: agrupa los autovectores por autovalor y la matriz queda como una suma de proyecciones, la **descomposición espectral** (*spectral decomposition*).

**Teorema 9.17** (descomposición espectral). Sea $A$ simétrica real (o normal) con autovalores distintos $\lambda_1,\dots,\lambda_k$ y autoespacios $E_1,\dots,E_k$, y sea $P_i$ la proyección ortogonal sobre $E_i$. Entonces

$$
A=\lambda_1P_1+\cdots+\lambda_kP_k,\qquad P_iP_j=O\ (i\neq j),\qquad P_1+\cdots+P_k=I,\qquad P_i^2=P_i=P_i^*.
$$

Si $\mathbf q_1,\dots,\mathbf q_n$ es una base ortonormal de autovectores (con $A\mathbf q_j=\mu_j\mathbf q_j$), también $A=\sum_{j=1}^n\mu_j\,\mathbf q_j\mathbf q_j^*$, una suma de $n$ matrices de rango 1.

**Demostración · [Teorema 9.17](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-descomposicion).** Por el teorema espectral, $\mathbb K^n$ es la suma directa ortogonal de los $E_i$ (los autovectores de autovalores distintos son ortogonales y juntos forman una base). Cada $\mathbf v$ se escribe $\mathbf v=\sum\mathbf v_i$ con $\mathbf v_i=P_i\mathbf v\in E_i$ ([Definición 8.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-proyeccion)); entonces $\sum P_i\mathbf v=\mathbf v$ y $A\mathbf v=\sum A\mathbf v_i=\sum\lambda_iP_i\mathbf v$. La proyección sobre $E_i$ es $P_i=\sum_{j:\,\mu_j=\lambda_i}\mathbf q_j\mathbf q_j^*$, de donde salen $P_i^2=P_i=P_i^*$ y $P_iP_j=O$ (columnas ortogonales), y la segunda fórmula. $\blacksquare$

∎

**Ejemplo 9.18** (A₁ como 3P₁ + 1P₂). Para $A_1$: $P_1=\tfrac12\begin{pmatrix}1&1\\1&1\end{pmatrix}$ proyecta sobre la recta de $(1,1)$ y $P_2=\tfrac12\begin{pmatrix}1&-1\\-1&1\end{pmatrix}$ sobre la de $(1,-1)$. Se comprueba $3P_1+P_2=\begin{pmatrix}2&1\\1&2\end{pmatrix}=A_1$ y $P_1+P_2=I$. Con $\mathbf v=(3,1)$: $P_1\mathbf v=(2,2)$, $P_2\mathbf v=(1,-1)$ y $A_1\mathbf v=3(2,2)+1(1,-1)=(7,5)$, que coincide con $A_1(3,1)$.

*Diagrama: **El vector se parte en dos.** $\mathbf v=(3,1)$ se descompone en su proyección sobre el autovector de autovalor $3$ y sobre el de autovalor $1$; $A_1$ estira la primera componente tres veces y deja igual la segunda, y la suma reconstruye $A_1\mathbf v=(7,5)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#09-diagrama-7))

Esta forma de ver la matriz explica por qué el conjunto de autovalores se llama «espectro» (*spectrum*): la matriz queda como una lista de «colores» $\lambda_i$, cada uno con su «luz» (la proyección $P_i$), y la suma recompone la imagen completa. Una vez descompuesta, cualquier función de la matriz se calcula sobre los autovalores: $A^m=\sum\lambda_i^mP_i$ (con $A_1$, $3^mP_1+P_2$, la fórmula del [primer vistazo](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html)), $A^{-1}=\sum\lambda_i^{-1}P_i$ si ninguno es cero, o $\sqrt A=\sum\sqrt{\lambda_i}\,P_i$ si todos son $\ge0$. Y los $P_i$ no dependen de la base escogida: están determinados por $A$.

> **Laboratorio interactivo: A = Σ λᵢPᵢ: descompón una matriz simétrica 2×2 en dos proyecciones, aplícalas por separado a un vector y mira la suma reconstruir Av**
>
> Elige la simétrica y arrastra el vector $\mathbf v$. Se dibujan sus dos proyecciones sobre los ejes propios, las componentes estiradas $\lambda_iP_i\mathbf v$ y su suma, que es $A\mathbf v$. La lectura escribe las matrices $P_1$ y $P_2$ y comprueba $P_1+P_2=I$.
>
> Arrastra la punta del vector v (naranja) o usa las casillas y los deslizadores. A v se reconstruye sumando las dos componentes estiradas.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#09-lab-5

### Práctica (en la terminal): Descomposición espectral con NumPy

Vas a descomponer la matriz de covarianza de la nube de datos del curso (horas de estudio y nota de las cinco personas) con `np.linalg.eigh`, la función de NumPy para matrices simétricas, y a reconstruirla como suma de $\lambda_i\mathbf v_i\mathbf v_i^{\mathsf T}$. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan la carpeta `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `espectral.py` dentro de la carpeta.

```
"""Teorema espectral con NumPy: covarianza de la nube de datos.

Uso: python espectral.py
"""
import numpy as np

np.set_printoptions(precision=4, suppress=True)

estudio = np.array([10, 4, 8, 2, 6], dtype=float)
nota = np.array([16, 11, 14, 9, 10], dtype=float)
C = np.cov(estudio, nota)  # covarianza muestral = S / 4
print("covarianza C =\n", C)

lam, Q = np.linalg.eigh(C)  # autovalores en orden creciente; columnas de Q = autovectores
print("autovalores:", lam)
print("Q =\n", Q)
print("Q^T Q =\n", np.round(Q.T @ Q, 10) + 0.0)  # + 0.0 evita mostrar -0.

suma = sum(l * np.outer(Q[:, k], Q[:, k]) for k, l in enumerate(lam))
print("suma de lambda_i v_i v_i^T =\n", suma)
print("¿es igual a C?", np.allclose(suma, C))
for k in range(2):
    P = np.outer(Q[:, k], Q[:, k])
    print(f"P{k + 1}: simétrica {np.allclose(P, P.T)}, idempotente {np.allclose(P @ P, P)}, traza {np.trace(P):.0f}")
print("fracción de la varianza total en el eje mayor:", lam[-1] / lam.sum())

# Una matriz que no es simétrica: los autovectores no son perpendiculares
N = np.array([[1.0, 2.0], [0.0, 3.0]])
valores, V = np.linalg.eig(N)
valores, V = valores.real, V.real  # aquí los autovalores son reales (1 y 3)
print("no simétrica, autovalores:", valores)
print("V^T V =\n", V.T @ V)
```

2. Córrelo:

```
# Windows
python espectral.py

# macOS y Linux
python3 espectral.py
```

En esta máquina, la salida fue (el orden y el signo de los autovectores pueden cambiar de una versión a otra):

```
covarianza C =
 [[10.   8.5]
 [ 8.5  8.5]]
autovalores: [ 0.717 17.783]
Q =
 [[ 0.6753 -0.7375]
 [-0.7375 -0.6753]]
Q^T Q =
 [[1. 0.]
 [0. 1.]]
suma de lambda_i v_i v_i^T =
 [[10.   8.5]
 [ 8.5  8.5]]
¿es igual a C? True
P1: simétrica True, idempotente True, traza 1
P2: simétrica True, idempotente True, traza 1
fracción de la varianza total en el eje mayor: 0.961244545023676
no simétrica, autovalores: [1. 3.]
V^T V =
 [[1.     0.7071]
 [0.7071 1.    ]]
```

**Qué observar:** `Q^T Q` es la identidad (los autovectores son ortonormales) y la suma de los términos $\lambda_i\mathbf v_i\mathbf v_i^{\mathsf T}$ devuelve la covarianza; cada $\mathbf v_i\mathbf v_i^{\mathsf T}$ es simétrica, idempotente y de traza 1, es decir, una proyección sobre una recta. Los autovalores de la covarianza son $0{,}717$ y $17{,}783$ (la cuarta parte de los de $S$) y el eje mayor concentra el $96\,\%$ de la varianza total. Con la matriz no simétrica, en cambio, `V^T V` no es la identidad: sus autovectores no son perpendiculares.

## El teorema de los ejes principales y la clasificación de las cuádricas

**Teorema 9.19** (ejes principales). Sea $A$ simétrica real con $A=Q\Lambda Q^{\mathsf T}$, $\Lambda=\operatorname{diag}(\lambda_1,\dots,\lambda_n)$. Con el cambio de variables $\mathbf x=Q\mathbf y$ (un giro o una reflexión, que conserva longitudes),

$$
\mathbf x^{\mathsf T}A\mathbf x=\lambda_1y_1^2+\cdots+\lambda_ny_n^2.
$$

Las columnas de $Q$ son los **ejes principales** (*principal axes*): las direcciones en que la expresión no tiene términos cruzados.

**Demostración · [Teorema 9.19](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-ejes).** $\mathbf x^{\mathsf T}A\mathbf x=(Q\mathbf y)^{\mathsf T}(Q\Lambda Q^{\mathsf T})(Q\mathbf y)=\mathbf y^{\mathsf T}(Q^{\mathsf T}Q)\Lambda(Q^{\mathsf T}Q)\mathbf y=\mathbf y^{\mathsf T}\Lambda\mathbf y$. $\blacksquare$

∎

El cambio $\mathbf x=Q\mathbf y$ no deforma la superficie, solo la mira desde otros ejes. Con $\mathbf x^{\mathsf T}A\mathbf x=1$ se obtiene la geometría. En el plano, con $\lambda_1,\lambda_2>0$ es una elipse de semiejes $1/\sqrt{\lambda_1}$ y $1/\sqrt{\lambda_2}$ sobre los ejes principales; con signos distintos, una hipérbola. En el espacio, los signos de los autovalores (con $\lambda\ne0$) deciden la superficie.

*Diagrama: **Qué curva o superficie sale según los signos de los autovalores.** $\lambda_1,\lambda_2>0$: elipse; signos opuestos: hipérbola. En $\mathbb R^3$: tres positivos, elipsoide; dos positivos y uno negativo, hiperboloide de una hoja; uno positivo y dos negativos, de dos hojas. Un autovalor nulo da cilindros o planos paralelos.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#09-diagrama-8))

**Ejemplo 9.20** (la cuádrica de x² + 4xy + y² − z²). La matriz $\begin{pmatrix}1&2&0\\2&1&0\\0&0&-1\end{pmatrix}$ tiene autovalores $3,-1,-1$ con ejes $\tfrac1{\sqrt2}(1,1,0)$, $\tfrac1{\sqrt2}(1,-1,0)$ y $(0,0,1)$. La ecuación $x^2+4xy+y^2-z^2=1$ se vuelve $3u^2-v^2-w^2=1$: un hiperboloide de dos hojas, con eje $u$ en la diagonal del plano $xy$, que corta ese eje en $u=\pm1/\sqrt3$. El estudio de las cuádricas con términos lineales, que además trasladan el centro, es el de [Geometría](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html).

> **Laboratorio interactivo: Una cuádrica que se endereza: rota los ejes de una superficie en R³ hasta que su ecuación queda sin términos cruzados**
>
> Elige una de cuatro superficies y gira los ejes (los anaranjados) alrededor de $z$ con el deslizador. La lectura escribe la ecuación en los ejes que llevas; los términos cruzados desaparecen justo en los ejes principales, a los que te lleva un botón.
>
> Mueve el deslizador de giro: la superficie no cambia, cambian los ejes y con ellos la ecuación. Arrastra en un espacio vacío del dibujo para girar la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#09-lab-2

**Ejemplo 9.21** (los ejes de la nube de datos). La matriz de dispersión de la nube, $S=\begin{pmatrix}40&34\\34&34\end{pmatrix}$, tiene autovalores $37\pm\sqrt{1165}\approx71{,}13$ y $2{,}87$, con autovectores $\approx(0{,}738;\,0{,}675)$ y $(-0{,}675;\,0{,}738)$. Son los ejes de la elipse de los datos: el mayor, de pendiente $0{,}675/0{,}738\approx0{,}91$, recoge $71{,}13/74\approx96\,\%$ de la dispersión total (la traza, $74$), y el segundo apenas el $4\,\%$.

*Diagrama: **Los ejes de la nube.** Las cinco personas (centradas en las medias, $(6,12)$) con la elipse de $S$ y sus dos ejes principales: uno largo, casi sobre la diagonal, y otro corto, perpendicular. Es la primera aparición de los «componentes principales» (*principal components*): las direcciones de mayor dispersión.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#09-diagrama-9))

> **En la práctica.** **Agrupamiento espectral y observables cuánticos.** Para repartir los nodos de una red en grupos se construye el *laplaciano* del grafo (*graph Laplacian*), $L=D-W$ (con $W$ las conexiones y $D$ la diagonal de sus grados), que es simétrico, y se miran sus autovectores de menor autovalor: por el teorema espectral forman una base ortonormal, y el segundo (el vector de Fiedler) separa la red en dos. `sklearn.cluster.SpectralClustering` hace esto. En mecánica cuántica, cada magnitud que se puede medir se representa por un operador hermítico: sus autovalores, reales por [Proposición 9.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-reales), son los resultados posibles de la medición, y los autovectores de resultados distintos son ortogonales, es decir, estados perfectamente distinguibles.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Calcula el adjunto de $A=\begin{pmatrix}2&1+i\\3&i\end{pmatrix}$ y decide si $A$ es hermítica.

**Pista.** Transpón y conjuga cada entrada.

**Solución.** $A^*=\begin{pmatrix}2&3\\1-i&-i\end{pmatrix}$. Como $A^*\ne A$ (por ejemplo, $a_{12}=1+i$ pero $\overline{a_{21}}=3$), $A$ no es hermítica.

**Ejercicio 9.2** ★☆☆. Para $B_1=\begin{pmatrix}0&1\\1&0\end{pmatrix}$, $B_2=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$, $B_3=\begin{pmatrix}1&1\\0&1\end{pmatrix}$ y $B_4=\begin{pmatrix}1&i\\-i&1\end{pmatrix}$, decide cuáles son autoadjuntas, ortogonales o unitarias, y normales.

**Pista.** Mira $B^*$, luego $B^*B$ y $BB^*$.

**Solución.** $B_1$ es simétrica y ortogonal (intercambia coordenadas): autoadjunta, ortogonal y normal. $B_2$ es un giro de $90^\circ$: ortogonal, antiautoadjunta ($B_2^*=-B_2$) y normal, no autoadjunta. $B_3$ no es normal ($BB^*\ne B^*B$, como en el texto). $B_4$ es hermítica, luego normal; no es unitaria, porque $B_4^*B_4=B_4^2=\begin{pmatrix}2&2i\\-2i&2\end{pmatrix}\neq I$.

**Ejercicio 9.3** ★★☆. Halla la descomposición espectral $A=\lambda_1P_1+\lambda_2P_2$ de $A=\begin{pmatrix}5&2\\2&2\end{pmatrix}$ y la matriz ortogonal $Q$ con $A=Q\Lambda Q^{\mathsf T}$.

**Pista.** Traza $7$, determinante $6$. Un autovector de $6$ es $(2,1)$.

**Solución.** $\lambda_1=6$ con $(2,1)$ y $\lambda_2=1$ con $(1,-2)$ (perpendiculares). $P_1=\tfrac15\begin{pmatrix}4&2\\2&1\end{pmatrix}$, $P_2=\tfrac15\begin{pmatrix}1&-2\\-2&4\end{pmatrix}$, y $6P_1+P_2=\tfrac15\begin{pmatrix}25&10\\10&10\end{pmatrix}=A$. $Q=\tfrac1{\sqrt5}\begin{pmatrix}2&1\\1&-2\end{pmatrix}$, $\Lambda=\operatorname{diag}(6,1)$.

**Ejercicio 9.4** ★★☆. Demuestra que si $A$ es simétrica real y $A^2=O$, entonces $A=O$. ¿Es cierto sin simetría?

**Pista.** Calcula $\lVert A\mathbf v\rVert^2$ o usa $A=Q\Lambda Q^{\mathsf T}$.

**Solución.** $\lVert A\mathbf v\rVert^2=\langle A\mathbf v,A\mathbf v\rangle=\langle A^{\mathsf T}A\mathbf v,\mathbf v\rangle=\langle A^2\mathbf v,\mathbf v\rangle=0$, así que $A\mathbf v=\mathbf 0$ para todo $\mathbf v$. Sin simetría es falso: $\begin{pmatrix}0&1\\0&0\end{pmatrix}^2=O$ y no es cero (es el nilpotente de Jordan, [capítulo 5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html)).

**Ejercicio 9.5** ★★☆. Prueba que si una matriz $Q$ es a la vez simétrica y ortogonal, entonces $Q^2=I$ y sus autovalores son $1$ o $-1$.

**Pista.** Usa $Q^{\mathsf T}Q=I$ con $Q^{\mathsf T}=Q$, y [Proposición 9.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-isometria).

**Solución.** $I=Q^{\mathsf T}Q=Q^2$. Si $Q\mathbf v=\lambda\mathbf v$, entonces $\lambda^2\mathbf v=Q^2\mathbf v=\mathbf v$, así que $\lambda=\pm1$. Ejemplos: $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ (autovalores $1$ y $-1$) y las reflexiones respecto de un plano.

**Ejercicio 9.6** ★★★. Comprueba que $A=\begin{pmatrix}1&-1\\1&1\end{pmatrix}$ es normal, halla sus autovalores y una base ortonormal de $\mathbb C^2$ de autovectores, y escribe $A=U\Lambda U^*$.

**Pista.** Autovalores $1\pm i$. Prueba con $(1,-i)$ y $(1,i)$.

**Solución.** $AA^{\mathsf T}=2I=A^{\mathsf T}A$, así que es normal. $p(\lambda)=\lambda^2-2\lambda+2$, con raíces $1\pm i$. $A(1,-i)=(1+i,\,1-i)=(1+i)(1,-i)$ y $A(1,i)=(1-i,\,1+i)=(1-i)(1,i)$. El producto interno hermítico es $1\cdot1+(-i)\overline{i}=1+(-i)(-i)=0$. Con $U=\tfrac1{\sqrt2}\begin{pmatrix}1&1\\-i&i\end{pmatrix}$ y $\Lambda=\operatorname{diag}(1+i,\,1-i)$ se cumple $A=U\Lambda U^*$. Los autovalores no son reales porque $A$ no es hermítica.

**Ejercicio 9.7** ★★★. Sean $A$ y $B$ simétricas reales con $AB=BA$. Demuestra que existe una base ortonormal de $\mathbb R^n$ que diagonaliza a las dos.

**Pista.** Cada autoespacio de $A$ es $B$-invariante. Aplica el teorema espectral a $B$ restringida a cada uno.

**Solución.** Si $A\mathbf v=\lambda\mathbf v$, entonces $A(B\mathbf v)=BA\mathbf v=\lambda B\mathbf v$, así que $B$ manda $E_\lambda(A)$ en sí mismo y $B|_{E_\lambda}$ es autoadjunta. Por el teorema espectral, $E_\lambda$ tiene una base ortonormal de autovectores de $B$, que también lo son de $A$. Como $\mathbb R^n=\bigoplus E_\lambda(A)$ con los autoespacios ortogonales entre sí, la unión de esas bases es una base ortonormal de $\mathbb R^n$ que diagonaliza ambas.

**Ejercicio 9.8** ★★★. Reduce a ejes principales y clasifica $5x^2+4xy+2y^2=6$ y $x^2+y^2+z^2+2xy+2xz+2yz=1$.

**Pista.** La primera usa la matriz del ejercicio 3. La segunda es $\mathbf x^{\mathsf T}J\mathbf x$ con $J$ la matriz de unos, de rango 1.

**Solución.** Primera: autovalores $6$ y $1$, así que en los ejes $(2,1)/\sqrt5$ y $(1,-2)/\sqrt5$ queda $6u^2+v^2=6$, es decir $u^2+v^2/6=1$: una elipse de semiejes $1$ (en la dirección de $(2,1)$) y $\sqrt6$ (en la de $(1,-2)$). Segunda: $J$ tiene autovalores $3,0,0$ (traza $3$, rango $1$), y la ecuación es $3u^2=1$, con $u=(x+y+z)/\sqrt3$: son los dos planos paralelos $x+y+z=\pm1$. El autovalor nulo hace que la superficie sea degenerada.

## Con la IA

### Prompt para la IA: Mi demostración del teorema espectral

```
Te pego mi demostración de que toda matriz simétrica real tiene una base ortonormal de autovectores. No la reescribas: dime en qué paso uso la simetría, si justifico que existe un autovalor real y si compruebo que el complemento ortogonal es invariante. Señala el paso más débil y pídeme que lo arregle yo.
```

### Prompt para la IA: Clasificar con los ejes principales

```
Dame cinco ecuaciones cuadráticas de dos y tres variables (con términos cruzados y sin términos lineales). Para cada una, yo te propongo los autovalores y el tipo de curva o de superficie; tú me dices si acerté y, si no, me haces calcular el polinomio característico antes de darme la respuesta.
```

## La idea clave

Toda matriz simétrica real (y toda hermítica, y más en general toda normal) se diagonaliza en una base ortonormal: $A=Q\Lambda Q^{\mathsf T}$, una rotación, estiramientos sobre ejes perpendiculares y la rotación de vuelta. Eso equivale a descomponer $A=\sum\lambda_iP_i$ en proyecciones sobre autoespacios perpendiculares, y es lo que enderezar una elipse o una cuádrica significa.

## Pruébate

### Pruébate

- **¿Qué cumple el adjunto $T^*$?**
  Respuesta: $\langle T\mathbf u,\mathbf v\rangle=\langle\mathbf u,T^*\mathbf v\rangle$ para todo par; en una base ortonormal su matriz es $A^*=\overline A^{\mathsf T}$.
- **¿Por qué los autovalores de una matriz hermítica son reales?**
  Respuesta: Porque $\lambda\langle\mathbf v,\mathbf v\rangle=\langle A\mathbf v,\mathbf v\rangle=\langle\mathbf v,A\mathbf v\rangle=\bar\lambda\langle\mathbf v,\mathbf v\rangle$, y $\langle\mathbf v,\mathbf v\rangle>0$.
- **¿Qué es un operador unitario y qué conserva?**
  Respuesta: Uno con $U^*U=I$; conserva productos internos, longitudes y ángulos, y sus autovalores tienen módulo 1.
- **¿Cuándo es normal una matriz?**
  Respuesta: Cuando $AA^*=A^*A$; son normales las hermíticas, las unitarias y las antihermíticas, y solo las normales tienen una base ortonormal de autovectores en $\mathbb C^n$.
- **¿Qué dice la descomposición espectral?**
  Respuesta: Que $A=\sum\lambda_iP_i$, con $P_i$ la proyección ortogonal sobre el autoespacio de $\lambda_i$ y $\sum P_i=I$.
- **Una forma $\mathbf x^{\mathsf T}A\mathbf x$ con autovalores $2,\,1,\,-1$, ¿qué superficie define al igualarla a 1?**
  Respuesta: Un hiperboloide de una hoja: dos autovalores positivos y uno negativo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice la forma real del teorema espectral para matrices normales que no son simétricas, como una rotación en $\mathbb R^3$?
   Pista: busca «real normal matrix block diagonal 2x2 rotation blocks».
2. ¿Por qué los autovalores del laplaciano de un grafo no son negativos?
   Pista: busca «graph Laplacian eigenvalues Fiedler vector».
3. ¿Qué es la descomposición espectral de un operador autoadjunto en un espacio de Hilbert de dimensión infinita?
   Pista: busca «spectral theorem for compact self-adjoint operators».
4. ¿Por qué `numpy.linalg.eigh` es más rápida y más precisa que `eig` para una simétrica?
   Pista: busca «eigh versus eig symmetric LAPACK syevd».
5. ¿Cuál es el teorema de Schur y cómo implica el teorema espectral?
   Pista: busca «Schur decomposition normal matrix unitarily diagonalizable».

## Para saber más

### Para saber más

- [Spectral theorem](https://en.wikipedia.org/wiki/Spectral_theorem) · enunciados real, complejo y en dimensión infinita, en inglés
- [Normal matrix](https://en.wikipedia.org/wiki/Normal_matrix) · las equivalencias de «normal», en inglés
- [Hermitian adjoint](https://en.wikipedia.org/wiki/Hermitian_adjoint) · el adjunto y sus propiedades, en inglés
- [numpy.linalg.eigh](https://numpy.org/doc/stable/reference/generated/numpy.linalg.eigh.html) · la función de la práctica, en inglés
- [SpectralClustering de scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.SpectralClustering.html) · el agrupamiento espectral, en inglés
