---
titulo: "Gram-Schmidt, proyecciones y mejor aproximación"
curso: "Álgebra lineal avanzada"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Gram-Schmidt, proyecciones y mejor aproximación

*Para decir dónde está un punto en una ciudad con calles torcidas hay que resolver un sistema de ecuaciones; en una cuadrícula de calles perpendiculares basta con medir cuántas cuadras hacia el norte y cuántas hacia el este. Las bases ortonormales son esa cuadrícula en cualquier espacio con producto interno. Este capítulo enseña a fabricarlas (Gram-Schmidt), muestra la factorización QR que sale de ahí y usa la misma idea para proyectar un vector sobre un subespacio: la sombra que deja caer es el punto del subespacio más cercano. De esa frase cuelga todo el método de mínimos cuadrados.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Bases ortonormales y coordenadas con productos internos

En el [capítulo 7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html) apareció la ortogonalidad. Ahora se le saca partido: si además de perpendiculares los vectores de una base miden 1, escribir cualquier vector en esa base cuesta un producto interno por coordenada. Es la diferencia entre ubicarse en una ciudad de calles torcidas, donde hay que resolver un sistema, y en una cuadrícula, donde se mide.

**Definición 8.1** (conjunto y base ortonormal). Un conjunto $\{\mathbf q_1,\dots,\mathbf q_k\}$ de un espacio con producto interno es **ortonormal** (*orthonormal*) si $\langle\mathbf q_i,\mathbf q_j\rangle=\delta_{ij}$: vectores de norma 1 y perpendiculares de dos en dos. Una **base ortonormal** (*orthonormal basis*) es una base que además es ortonormal.

Por la [Proposición 7.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-independientes), un conjunto ortonormal es siempre linealmente independiente; si tiene tantos vectores como la dimensión, es una base. La base canónica de $\mathbb R^n$ lo es, y también $\{\tfrac1{\sqrt2}(1,1),\tfrac1{\sqrt2}(1,-1)\}$ y $\{(\tfrac35,\tfrac45),(-\tfrac45,\tfrac35)\}$. En $C[-\pi,\pi]$ lo es, aunque con infinitos vectores, el sistema $\tfrac1{\sqrt{2\pi}},\ \tfrac{\cos nx}{\sqrt\pi},\ \tfrac{\operatorname{sen}nx}{\sqrt\pi}$ de las series de Fourier.

**Proposición 8.2** (coeficientes de Fourier). Si $\{\mathbf q_1,\dots,\mathbf q_n\}$ es una base ortonormal de $V$, para todo $\mathbf v,\mathbf u\in V$:

$$
\mathbf v=\sum_{i=1}^n\langle\mathbf v,\mathbf q_i\rangle\,\mathbf q_i,\qquad\langle\mathbf u,\mathbf v\rangle=\sum_i\langle\mathbf u,\mathbf q_i\rangle\overline{\langle\mathbf v,\mathbf q_i\rangle},\qquad\lVert\mathbf v\rVert^2=\sum_i|\langle\mathbf v,\mathbf q_i\rangle|^2.
$$

Los números $\langle\mathbf v,\mathbf q_i\rangle$ son las coordenadas de $\mathbf v$, llamadas **coeficientes de Fourier** (*Fourier coefficients*) respecto de la base.

La idea: escribir $\mathbf v$ con coeficientes desconocidos y tomar el producto interno con cada $\mathbf q_j$, que hace desaparecer a todos menos uno.

**Demostración · [Proposición 8.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-ortonormal).** Sea $\mathbf v=\sum_ic_i\mathbf q_i$ (existe porque es base). Entonces $\langle\mathbf v,\mathbf q_j\rangle=\sum_ic_i\langle\mathbf q_i,\mathbf q_j\rangle=c_j$. Para el producto, se expande $\langle\sum_ic_i\mathbf q_i,\sum_jd_j\mathbf q_j\rangle=\sum_{i}c_i\bar d_i$ con $c_i=\langle\mathbf u,\mathbf q_i\rangle$ y $d_i=\langle\mathbf v,\mathbf q_i\rangle$; la tercera fórmula es la segunda con $\mathbf u=\mathbf v$. $\blacksquare$

∎

**Ejemplo 8.3** (el vector (3, 4)). Con $\mathbf q_1=\tfrac1{\sqrt2}(1,1)$ y $\mathbf q_2=\tfrac1{\sqrt2}(1,-1)$: $\langle\mathbf v,\mathbf q_1\rangle=\tfrac7{\sqrt2}\approx4{,}950$ y $\langle\mathbf v,\mathbf q_2\rangle=-\tfrac1{\sqrt2}\approx-0{,}707$, y se comprueba $\tfrac{49}2+\tfrac12=25=\lVert\mathbf v\rVert^2$. Sin ortonormalidad habría que resolver el sistema que da $[\mathbf v]_{\mathcal B}=P^{-1}\mathbf v$ ([capítulo 11 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html)); aquí, con $Q$ de columnas ortonormales, es $[\mathbf v]_{\mathcal B}=Q^{\mathsf T}\mathbf v$: la inversa es la transpuesta ([capítulo 3 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html)).

*Diagrama: **Coordenadas sin resolver nada.** En la base ortonormal $\{\mathbf q_1,\mathbf q_2\}$, $\mathbf v=(3,4)$ se descompone en sus componentes sobre cada eje, y cada coeficiente es un producto interno.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-diagrama-1))

> **Laboratorio interactivo: Coordenadas gratis: en una base ortonormal, mira cada coordenada como un producto interno y compáralo con resolver un sistema en una base cualquiera**
>
> Elige una base del plano y arrastra $\mathbf v$. La lectura calcula, con fracciones exactas, las coordenadas resolviendo el sistema $P\mathbf c=\mathbf v$ y también con los cocientes $\langle\mathbf v,\mathbf b_i\rangle/\langle\mathbf b_i,\mathbf b_i\rangle$. Solo coinciden si la base es ortogonal, y son simplemente $\langle\mathbf v,\mathbf q_i\rangle$ si además es ortonormal.
>
> Arrastra el punto naranja (v, coordenadas enteras) o escribe sus entradas. Los guiones verdes son la descomposición v = c₁b₁ + c₂b₂ (resolver el sistema); los grises, la caída perpendicular de v sobre cada eje.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-lab-3

## El proceso de Gram-Schmidt

¿Cómo se consigue una base así? Se parte de una base cualquiera y se la endereza vector por vector. La idea es la del [capítulo 7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html): al vector nuevo se le resta su sombra sobre lo que ya se construyó, y lo que queda es perpendicular a todo eso.

**Teorema 8.4** (Gram-Schmidt). Sean $\mathbf v_1,\dots,\mathbf v_k$ linealmente independientes en un espacio con producto interno. Los vectores

$$
\mathbf u_1=\mathbf v_1,\qquad\mathbf u_j=\mathbf v_j-\sum_{i<j}\frac{\langle\mathbf v_j,\mathbf u_i\rangle}{\langle\mathbf u_i,\mathbf u_i\rangle}\,\mathbf u_i,\qquad\mathbf q_j=\frac{\mathbf u_j}{\lVert\mathbf u_j\rVert}
$$

están bien definidos, $\{\mathbf q_1,\dots,\mathbf q_k\}$ es ortonormal y $\operatorname{gen}\{\mathbf q_1,\dots,\mathbf q_j\}=\operatorname{gen}\{\mathbf v_1,\dots,\mathbf v_j\}$ para todo $j$.

**Demostración · [Teorema 8.4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-gram-schmidt).** Por inducción sobre $j$, suponiendo que $\mathbf u_1,\dots,\mathbf u_{j-1}$ son no nulos, perpendiculares de dos en dos y generan lo mismo que $\mathbf v_1,\dots,\mathbf v_{j-1}$. Por construcción $\mathbf u_j=\mathbf v_j-(\text{combinación de }\mathbf u_1,\dots,\mathbf u_{j-1})$, que está en $\operatorname{gen}\{\mathbf v_1,\dots,\mathbf v_j\}$. Si fuera $\mathbf u_j=\mathbf 0$, $\mathbf v_j$ estaría en $\operatorname{gen}\{\mathbf u_1,\dots,\mathbf u_{j-1}\}=\operatorname{gen}\{\mathbf v_1,\dots,\mathbf v_{j-1}\}$, contra la independencia; así $\mathbf u_j\neq\mathbf 0$ y se puede dividir por su norma. Para $m<j$, como $\langle\mathbf u_i,\mathbf u_m\rangle=0$ si $i\neq m$,

$$
\langle\mathbf u_j,\mathbf u_m\rangle=\langle\mathbf v_j,\mathbf u_m\rangle-\frac{\langle\mathbf v_j,\mathbf u_m\rangle}{\langle\mathbf u_m,\mathbf u_m\rangle}\langle\mathbf u_m,\mathbf u_m\rangle=0.
$$

Por último, $\mathbf v_j=\mathbf u_j+(\text{combinación de los anteriores})$ da la inclusión contraria de los generados, y los generados coinciden. $\blacksquare$

∎

*Diagrama: **El algoritmo.** Para cada vector se resta lo que ya está cubierto, se comprueba que no quede cero y se normaliza.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-diagrama-2))

*Diagrama: **Un paso en el plano.** Con $\mathbf v_1=(3,1)$ y $\mathbf v_2=(2,2)$, la sombra de $\mathbf v_2$ sobre $\mathbf v_1$ es $0{,}8\,\mathbf v_1$; al restarla queda $\mathbf u_2=(-0{,}4;\,1{,}2)$, perpendicular a $\mathbf v_1$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-diagrama-3))

El resultado deja en evidencia una consecuencia sencilla: si $\mathbf v_1,\dots,\mathbf v_k$ ya empiezan siendo ortonormales, el proceso no los toca. Por eso todo espacio de dimensión finita tiene bases ortonormales, y cualquier conjunto ortonormal se completa hasta una (se completa a una base cualquiera y se aplica Gram-Schmidt).

**Corolario 8.5** (existencia de bases ortonormales). Todo espacio con producto interno de dimensión finita tiene una base ortonormal, y todo conjunto ortonormal se extiende a una.

**Ejemplo 8.6** (el ejemplo de tres vectores). Con $\mathbf v_1=(1,1,0)$, $\mathbf v_2=(1,0,1)$, $\mathbf v_3=(0,1,1)$: $\mathbf u_1=(1,1,0)$; $\mathbf u_2=\mathbf v_2-\tfrac12\mathbf u_1=(\tfrac12,-\tfrac12,1)$, con $\lVert\mathbf u_2\rVert^2=\tfrac32$; y $\mathbf u_3=\mathbf v_3-\tfrac12\mathbf u_1-\tfrac13\mathbf u_2=(-\tfrac23,\tfrac23,\tfrac23)$, con $\lVert\mathbf u_3\rVert^2=\tfrac43$. Normalizando, $\mathbf q_1=\tfrac1{\sqrt2}(1,1,0)$, $\mathbf q_2=\tfrac1{\sqrt6}(1,-1,2)$ y $\mathbf q_3=\tfrac1{\sqrt3}(-1,1,1)$.

*Diagrama: **Los tres pasos con números.** Cada $\mathbf u_j$ se obtiene restando de $\mathbf v_j$ las sombras sobre los anteriores; los productos internos por pares dan cero.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-diagrama-4))

> **Laboratorio interactivo: Gram-Schmidt paso a paso: arrastra tres vectores en R³ y mira cada resta de proyecciones dejarlos perpendiculares**
>
> Arrastra las puntas de $\mathbf v_1,\mathbf v_2,\mathbf v_3$ (coordenadas enteras) o escribe las columnas. «Siguiente paso» construye $\mathbf u_1$, $\mathbf u_2$, $\mathbf u_3$ de uno en uno: en cada paso se dibujan en guiones las sombras que se restan y, al final, el plano generado por los dos primeros. La lectura da cada $\mathbf u_j$ con fracciones exactas y comprueba que los productos por pares son cero.
>
> Arrastra los puntos naranjas (las puntas de v₁, v₂, v₃; coordenadas enteras) o escribe las columnas. Arrastrar en el vacío gira la vista. «Siguiente paso» construye u₁, u₂, u₃ de uno en uno.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-lab-1

Lo que sale depende del orden en que se presenten los vectores: los $\mathbf u_j$ miran la parte de $\mathbf v_j$ que los anteriores no alcanzan. Con los mismos tres vectores en el orden $(0,1,1),(1,0,1),(1,1,0)$ se obtienen $\mathbf q_1=\tfrac1{\sqrt2}(0,1,1)$, $\mathbf q_2=\tfrac1{\sqrt6}(2,-1,1)$ y $\mathbf q_3=\tfrac1{\sqrt3}(1,1,-1)$: otra base ortonormal del mismo espacio. Lo único que no depende de la elección es el espacio generado en cada paso; y, fijado el orden, la base ortonormal con $\langle\mathbf v_j,\mathbf q_j\rangle>0$ es única, lo que prueba la unicidad de la factorización QR en la sección siguiente.

> **Laboratorio interactivo: El orden importa: ortogonaliza los mismos vectores en dos órdenes y compara las bases que salen**
>
> Elige un ejemplo (o escribe tus vectores) y dos órdenes. El espacio dibuja las dos bases ortonormales, una con flechas continuas y otra con discontinuas, y la lectura calcula el producto interno entre las dos: una matriz ortogonal que es la identidad solo si salió la misma base.
>
> Escribe los vectores (columnas) o elige un ejemplo, y elige dos órdenes. Las flechas continuas son la base ortonormal del orden A; las discontinuas, la del orden B (longitud 1). Arrastrar en el vacío gira la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-lab-4

## La factorización QR

Si se registra, columna por columna, cómo cada $\mathbf a_j$ se escribe en la base $\mathbf q_1,\dots,\mathbf q_j$ que construyó Gram-Schmidt, aparece una factorización de matrices. Los coeficientes son los productos internos, y quedan en una matriz triangular.

**Teorema 8.7** (factorización QR). Sea $A\in M_{m\times n}(\mathbb R)$ con columnas linealmente independientes. Entonces existe una única factorización $A=QR$ con $Q\in M_{m\times n}(\mathbb R)$ de columnas ortonormales ($Q^{\mathsf T}Q=I_n$) y $R\in M_n(\mathbb R)$ triangular superior con diagonal positiva.

**Demostración · [Teorema 8.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-qr).** Existencia. Sean $\mathbf q_1,\dots,\mathbf q_n$ los vectores de Gram-Schmidt de las columnas $\mathbf a_1,\dots,\mathbf a_n$. Como $\mathbf a_j=\mathbf u_j+\sum_{i<j}\langle\mathbf a_j,\mathbf q_i\rangle\mathbf q_i$ y $\mathbf u_j=\lVert\mathbf u_j\rVert\mathbf q_j$, se tiene $\mathbf a_j=\sum_{i\le j}r_{ij}\mathbf q_i$ con $r_{ij}=\langle\mathbf a_j,\mathbf q_i\rangle$ para $i<j$ y $r_{jj}=\lVert\mathbf u_j\rVert>0$. Eso dice, columna por columna, que $A=QR$ con $R=(r_{ij})$ triangular superior y $r_{ij}=0$ si $i>j$.

Unicidad. Si $QR=Q'R'$, entonces $R^{\mathsf T}R=A^{\mathsf T}A=R'^{\mathsf T}R'$. Sea $M=R'R^{-1}$, triangular superior con diagonal positiva. Se calcula $M^{\mathsf T}M=R^{-\mathsf T}R'^{\mathsf T}R'R^{-1}=R^{-\mathsf T}R^{\mathsf T}RR^{-1}=I$, así que $M^{-1}=M^{\mathsf T}$ es a la vez triangular superior (inversa de una) e inferior (transpuesta de una): es diagonal, con entradas $\pm1$ y positivas, o sea $M=I$. Luego $R'=R$ y $Q'=AR'^{-1}=Q$. $\blacksquare$

∎

**Ejemplo 8.8** (la QR del ejemplo). Para $A=\begin{pmatrix}1&1&0\\1&0&1\\0&1&1\end{pmatrix}$, con los $\mathbf q_j$ de arriba, $R=\begin{pmatrix}\sqrt2&\tfrac{\sqrt2}2&\tfrac{\sqrt2}2\\0&\tfrac{\sqrt6}2&\tfrac{\sqrt6}6\\0&0&\tfrac{2\sqrt3}3\end{pmatrix}$. El producto de la diagonal es $\sqrt2\cdot\tfrac{\sqrt6}2\cdot\tfrac{2\sqrt3}3=2=|\det A|$: el volumen del paralelepípedo es el producto de las alturas que fue midiendo Gram-Schmidt.

*Diagrama: **QR del ejemplo.** $A=QR$: cada columna de $A$ se lee en la base de las $\mathbf q_j$ y sus coeficientes llenan una columna de $R$, triangular porque $\mathbf a_j$ solo usa $\mathbf q_1,\dots,\mathbf q_j$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-diagrama-5))

> **Laboratorio interactivo: QR a la vista: aplica Gram-Schmidt a las columnas de A y mira los coeficientes guardarse en R, triangular superior**
>
> Elige o escribe una matriz $A$ de $3\times3$ y procesa sus columnas una a una. Cada paso añade una columna a $Q$ y llena una columna de $R$ con $r_{ij}=\langle\mathbf a_j,\mathbf q_i\rangle$ y $r_{jj}=\lVert\mathbf u_j\rVert$; la lectura comprueba $QR=A$ y $Q^{\mathsf T}Q=I$. Con columnas dependientes el laboratorio avisa por qué falla.
>
> Cada pulsación procesa una columna de A: Gram-Schmidt da la columna de Q y los productos ⟨a_j, q_i⟩ y ‖u_j‖ llenan la columna de R. Edita A o elige un ejemplo; arrastrar en el vacío gira la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-lab-5

La factorización sirve para resolver sistemas sin invertir nada: si $A$ es cuadrada e invertible, $A\mathbf x=\mathbf b$ equivale a $R\mathbf x=Q^{\mathsf T}\mathbf b$, que se resuelve hacia atrás porque $R$ es triangular. Y cuando $A$ es alta (más ecuaciones que incógnitas, sin solución exacta), la misma igualdad dará la mejor solución aproximada en el [capítulo 13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html).

## Complemento ortogonal

Cada subespacio $W$ tiene un compañero natural: todo lo que es perpendicular a $W$. En $\mathbb R^3$, el compañero de un plano por el origen es la recta normal, y el de una recta es el plano perpendicular.

**Definición 8.9** (complemento ortogonal). El **complemento ortogonal** (*orthogonal complement*) de un subespacio $W$ de un espacio con producto interno es $W^\perp=\{\mathbf v:\langle\mathbf v,\mathbf w\rangle=0\ \text{para todo }\mathbf w\in W\}$.

Es un subespacio, porque el producto es lineal. Si $\mathbf w_1,\dots,\mathbf w_k$ generan $W$, basta pedir $\langle\mathbf v,\mathbf w_i\rangle=0$ para $i=1,\dots,k$.

**Teorema 8.10** (un espacio es un subespacio más su complemento). Si $V$ tiene dimensión finita y $W$ es un subespacio, entonces $V=W\oplus W^\perp$. En particular $\dim W^\perp=\dim V-\dim W$ y $(W^\perp)^\perp=W$.

**Demostración · [Teorema 8.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-descomposicion).** Sea $\mathbf q_1,\dots,\mathbf q_k$ una base ortonormal de $W$, completada a una base ortonormal $\mathbf q_1,\dots,\mathbf q_n$ de $V$ (corolario anterior). Se afirma $W^\perp=\operatorname{gen}\{\mathbf q_{k+1},\dots,\mathbf q_n\}$. La inclusión $\supseteq$ es clara. Y si $\mathbf v\in W^\perp$, sus coeficientes $\langle\mathbf v,\mathbf q_i\rangle$ valen $0$ para $i\le k$ y, por la [Proposición 8.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-ortonormal), $\mathbf v$ queda en el generado de los otros. Entonces $V=W\oplus W^\perp$ y las dimensiones suman $n$. Por último, $W\subseteq(W^\perp)^\perp$, y ambos tienen dimensión $n-(n-k)=k$, así que son iguales. $\blacksquare$

∎

Para matrices, el complemento se calcula resolviendo un sistema. El producto $A^{\mathsf T}\mathbf x$ es la lista de productos internos de $\mathbf x$ con las columnas de $A$.

**Proposición 8.11** (los cuatro subespacios). Para $A\in M_{m\times n}(\mathbb R)$: $\operatorname{Col}(A)^\perp=\operatorname{Nu}(A^{\mathsf T})$ y $\operatorname{Fil}(A)^\perp=\operatorname{Nu}(A)$.

**Demostración · [Proposición 8.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-subespacios).** $\mathbf x\in\operatorname{Nu}(A^{\mathsf T})$ si y solo si cada entrada de $A^{\mathsf T}\mathbf x$, que es $\langle\text{columna}_i,\mathbf x\rangle$, es cero, es decir, si $\mathbf x$ es perpendicular a todas las columnas, o sea a $\operatorname{Col}(A)$. La segunda igualdad es la primera aplicada a $A^{\mathsf T}$. $\blacksquare$

∎

Por esto $\mathbb R^n=\operatorname{Fil}(A)\oplus\operatorname{Nu}(A)$ y $\mathbb R^m=\operatorname{Col}(A)\oplus\operatorname{Nu}(A^{\mathsf T})$: es el teorema del rango del [capítulo 8 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html), ahora con los dos pedazos perpendiculares. Para $A=\begin{pmatrix}1&2\\2&4\\3&6\end{pmatrix}$, de rango 1, $\operatorname{Col}(A)=\operatorname{gen}\{(1,2,3)\}$ y $\operatorname{Col}(A)^\perp=\operatorname{Nu}(A^{\mathsf T})=\operatorname{gen}\{(-2,1,0),(-3,0,1)\}$, de dimensión $3-1=2$.

El complemento ortogonal $W^\perp$ no es el anulador $W^0$ del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html) (aquel vive en el dual, este en $V$), pero el producto interno los identifica: la correspondencia $\mathbf v\mapsto\langle\cdot,\mathbf v\rangle$ lleva $W^\perp$ exactamente sobre $W^0$. Por eso, en un espacio con producto interno, un funcional que se anula en $W$ «es» un vector perpendicular a $W$.

*Diagrama: **El plano y su recta.** En $\mathbb R^3$, $\dim W+\dim W^\perp=3$; las igualdades de la derecha son las que usa todo el capítulo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-diagrama-6))

> **Laboratorio interactivo: Complemento ortogonal: gira un plano en R³ y mira la recta perpendicular seguirlo**
>
> Gira el plano con dos deslizadores (la dirección de su normal). La recta $W^\perp$ siempre es la normal; la lectura comprueba que es perpendicular a una base ortonormal de $W$ y descompone un punto $\mathbf b$ como $\mathbf p+\mathbf q$ con $\mathbf p\in W$ y $\mathbf q\in W^\perp$. El botón fija el plano $x+y+z=0$.
>
> Gira el plano con θ (la dirección de su normal alrededor del eje z) y φ (su inclinación). La recta W⊥ es siempre la normal. Arrastrar en el vacío también gira la vista, pero no el plano.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-lab-6

## Proyección ortogonal sobre un subespacio y su matriz

Por el [Teorema 8.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-descomposicion), cada $\mathbf v\in V$ se escribe de una sola manera como $\mathbf v=\mathbf p+\mathbf r$ con $\mathbf p\in W$ y $\mathbf r\in W^\perp$. Es lo que se llama la sombra de $\mathbf v$ sobre $W$.

**Definición 8.12** (proyección ortogonal). La **proyección ortogonal** (*orthogonal projection*) de $\mathbf v$ sobre $W$ es el vector $P_W\mathbf v=\mathbf p\in W$ de la descomposición $\mathbf v=\mathbf p+\mathbf r$, $\mathbf r\in W^\perp$. La aplicación $P_W$ es lineal. Si $\mathbf q_1,\dots,\mathbf q_k$ es una base ortonormal de $W$, entonces $P_W\mathbf v=\sum_i\langle\mathbf v,\mathbf q_i\rangle\mathbf q_i$, y su matriz es $QQ^{\mathsf T}$ con $Q=(\mathbf q_1\ \cdots\ \mathbf q_k)$.

La fórmula con la base ortonormal sale de la [Proposición 8.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-ortonormal): $\mathbf r$ es perpendicular a cada $\mathbf q_i$, así que los coeficientes de $\mathbf p$ son los de $\mathbf v$. Si en cambio se tiene una base cualquiera de $W$, hay una fórmula directa, sin pasar por Gram-Schmidt.

**Teorema 8.13** (la matriz de la proyección). Sea $A\in M_{m\times k}(\mathbb R)$ cuyas columnas son una base de $W\subseteq\mathbb R^m$. Entonces $A^{\mathsf T}A$ es invertible y la matriz de $P_W$ es $P=A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$.

**Demostración · [Teorema 8.13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-proyeccion-matriz).** Si $A^{\mathsf T}A\mathbf x=\mathbf 0$, entonces $\lVert A\mathbf x\rVert^2=\mathbf x^{\mathsf T}A^{\mathsf T}A\mathbf x=0$, así que $A\mathbf x=\mathbf 0$ y $\mathbf x=\mathbf 0$ por la independencia: $A^{\mathsf T}A$ es invertible. Ahora $\mathbf p=P_W\mathbf b$ es de la forma $A\hat{\mathbf x}$ y $\mathbf b-A\hat{\mathbf x}\perp W$ significa $A^{\mathsf T}(\mathbf b-A\hat{\mathbf x})=\mathbf 0$ (perpendicular a cada columna), o sea $A^{\mathsf T}A\hat{\mathbf x}=A^{\mathsf T}\mathbf b$, de donde $\hat{\mathbf x}=(A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf b$ y $\mathbf p=A(A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf b$. $\blacksquare$

∎

La ecuación $A^{\mathsf T}A\hat{\mathbf x}=A^{\mathsf T}\mathbf b$ es la de las ecuaciones normales, el centro del [capítulo 13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html). En $\mathbb C^m$ se cambia $^{\mathsf T}$ por $^*$.

**Ejemplo 8.14** (el plano x + y + z = 0). Una base del plano es $(1,-1,0),(0,1,-1)$; con ellas, $A^{\mathsf T}A=\begin{pmatrix}2&-1\\-1&2\end{pmatrix}$, cuya inversa es $\tfrac13\begin{pmatrix}2&1\\1&2\end{pmatrix}$, y

$$
P_W=A(A^{\mathsf T}A)^{-1}A^{\mathsf T}=\tfrac13\begin{pmatrix}2&-1&-1\\-1&2&-1\\-1&-1&2\end{pmatrix}=I-\tfrac13\mathbf 1\mathbf 1^{\mathsf T}.
$$

La última forma tiene sentido: $W^\perp=\operatorname{gen}\{\mathbf 1\}$ y $\mathbf 1\mathbf 1^{\mathsf T}/3$ proyecta sobre $W^\perp$. El punto $\mathbf b=(1,2,6)$ va a $P_W\mathbf b=(-2,-1,3)$, y lo que se resta, $(3,3,3)$, es múltiplo de $\mathbf 1$.

*Diagrama: **La proyección y el punto más cercano.** $\mathbf b=\mathbf p+(\mathbf b-\mathbf p)$ con $\mathbf p\in W$ y el residuo perpendicular a $W$. Cualquier otro punto $\mathbf w$ de $W$ queda más lejos, por Pitágoras.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-diagrama-7))

Los datos del curso son un ejemplo más. Restar la media a una columna es proyectar: $\mathbf x_c=\mathbf x-\bar x\mathbf 1$ es la proyección de $\mathbf x$ sobre $\mathbf 1^\perp$, con matriz $I-\tfrac1n\mathbf 1\mathbf 1^{\mathsf T}$ (la que se usó en el [capítulo 7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html) para centrar). Para $\mathbf x=(10,4,8,2,6)$, $\bar x=6$ y se obtiene $(4,-2,2,-4,0)$.

## El teorema de la mejor aproximación

Aquí está la razón por la que las proyecciones importan: el punto de $W$ más parecido a $\mathbf b$ es su sombra. «Más parecido» quiere decir «a menor distancia», y la demostración es un solo uso de Pitágoras.

**Teorema 8.15** (la mejor aproximación). Sea $W$ un subespacio de dimensión finita de un espacio con producto interno y $\mathbf b\in V$, con $\mathbf p=P_W\mathbf b$. Para todo $\mathbf w\in W$, $\lVert\mathbf b-\mathbf w\rVert\ge\lVert\mathbf b-\mathbf p\rVert$, con igualdad si y solo si $\mathbf w=\mathbf p$.

**Demostración · [Teorema 8.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-mejor-aproximacion).** Se escribe $\mathbf b-\mathbf w=(\mathbf b-\mathbf p)+(\mathbf p-\mathbf w)$. El primer sumando es perpendicular a $W$ y el segundo está en $W$, así que por Pitágoras ([Teorema 7.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-pitagoras))

$$
\lVert\mathbf b-\mathbf w\rVert^2=\lVert\mathbf b-\mathbf p\rVert^2+\lVert\mathbf p-\mathbf w\rVert^2\ge\lVert\mathbf b-\mathbf p\rVert^2.
$$

La igualdad ocurre exactamente si $\lVert\mathbf p-\mathbf w\rVert=0$, es decir, $\mathbf w=\mathbf p$. (Si $V$ tiene dimensión infinita, $\mathbf p$ se define igual, como $\sum\langle\mathbf b,\mathbf q_i\rangle\mathbf q_i$ con una base ortonormal de $W$, y $\mathbf b-\mathbf p$ es perpendicular a cada $\mathbf q_i$, es decir, a $W$.) $\blacksquare$

∎

Con el plano de antes, la distancia mínima de $\mathbf b=(1,2,6)$ a $W$ es $\lVert(3,3,3)\rVert=3\sqrt3\approx5{,}196$, y para $\mathbf w=(-3,0,3)\in W$, $\lVert\mathbf b-\mathbf w\rVert^2=29=27+2$, justo lo que predice Pitágoras. Con funciones pasa igual. La mejor aproximación de $f(x)=x$ en $C[-\pi,\pi]$ por múltiplos de $\operatorname{sen}$ tiene coeficiente $\langle x,\operatorname{sen}\rangle/\langle\operatorname{sen},\operatorname{sen}\rangle=2\pi/\pi=2$, es decir, $2\operatorname{sen}x$, con error cuadrático $\tfrac{2\pi^3}3-4\pi\approx8{,}10$. Añadir $\operatorname{sen}2x$ (ortogonal a $\operatorname{sen}$) agrega el término $-\operatorname{sen}2x$, y así se van armando las series de Fourier del [capítulo 14](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html).

*Diagrama: **Una línea de tiempo.** Mínimos cuadrados (Legendre, Gauss), ortogonalización (Gram, Schmidt) y la implementación numérica moderna (Householder).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-diagrama-9))

La historia es la de un solo problema visto de dos lados. Legendre publicó el método de mínimos cuadrados en 1805 y Gauss en 1809, que dijo usarlo desde 1795. Jørgen Gram describió la ortogonalización en 1883 al ajustar funciones, y Erhard Schmidt la formalizó en 1907 para ecuaciones integrales. En 1958 Alston Householder propuso las reflexiones con que hoy se calcula QR en la práctica.

> **Laboratorio interactivo: El punto más cercano: mueve un punto y mira su proyección sobre un plano y la distancia mínima**
>
> Elige un plano por su normal y arrastra el punto $\mathbf b$. El laboratorio dibuja la proyección $\mathbf p$ y el residuo, y calcula con fracciones exactas $\mathbf p$ y $\lVert\mathbf b-\mathbf p\rVert^2$. Un segundo punto $\mathbf w$ del plano, que mueves con $s$ y $t$, muestra que $\lVert\mathbf b-\mathbf w\rVert^2=\lVert\mathbf b-\mathbf p\rVert^2+s^2+t^2$.
>
> Arrastra el punto naranja b (coordenadas enteras) o escribe sus entradas; arrastrar en el vacío gira la vista. Mueve w por el plano con s y t: nunca queda más cerca de b que la proyección p.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-lab-2

## Matrices de proyección: simétricas e idempotentes

¿Cuándo una matriz cuadrada es una proyección ortogonal? Una proyección repetida no cambia nada (la sombra de la sombra es la sombra), y la ortogonalidad añade una simetría. Esas dos propiedades, y solo ellas, la caracterizan. Las idempotentes ($P^2=P$) se vieron en el [capítulo 2 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html).

**Teorema 8.16** (proyección si y solo si simétrica e idempotente). Una matriz $P\in M_n(\mathbb R)$ es la proyección ortogonal sobre $\operatorname{Col}(P)$ si y solo si $P^2=P$ y $P^{\mathsf T}=P$.

**Demostración · [Teorema 8.16](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-proyeccion-simetrica).** ($\Rightarrow$) Con $P=QQ^{\mathsf T}$ y $Q^{\mathsf T}Q=I$: $P^{\mathsf T}=P$ y $P^2=Q(Q^{\mathsf T}Q)Q^{\mathsf T}=P$. ($\Leftarrow$) Sea $W=\operatorname{Col}(P)$. Si $\mathbf x=P\mathbf y\in W$, $P\mathbf x=P^2\mathbf y=\mathbf x$. Para cualquier $\mathbf v$ y $\mathbf x=P\mathbf y\in W$: $\langle\mathbf v-P\mathbf v,P\mathbf y\rangle=\mathbf y^{\mathsf T}P^{\mathsf T}(\mathbf v-P\mathbf v)=\mathbf y^{\mathsf T}(P\mathbf v-P^2\mathbf v)=0$. Así $\mathbf v=P\mathbf v+(\mathbf v-P\mathbf v)$ con $P\mathbf v\in W$ y el resto en $W^\perp$: $P\mathbf v=P_W\mathbf v$. $\blacksquare$

∎

De aquí salen más propiedades. La matriz $I-P$ también es simétrica e idempotente, y proyecta sobre $W^\perp$. La traza es la dimensión: $\operatorname{tr}P=\operatorname{tr}(QQ^{\mathsf T})=\operatorname{tr}(Q^{\mathsf T}Q)=k$. Y $\lVert P\mathbf v\rVert\le\lVert\mathbf v\rVert$, porque $\mathbf v=P\mathbf v+(I-P)\mathbf v$ es una suma de perpendiculares. Que la simetría hace falta lo muestra $P'=\begin{pmatrix}1&-1\\0&0\end{pmatrix}$: cumple $P'^2=P'$ y proyecta sobre el eje $x$, pero siguiendo la dirección $(1,1)$ (lleva $(2,1)$ a $(1,0)$), no la perpendicular; $P'^{\mathsf T}\neq P'$.

*Diagrama: **Ortogonal frente a oblicua.** Las dos son idempotentes sobre el mismo eje; solo la simétrica deja el residuo perpendicular.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#08-diagrama-8))

### Práctica (en la terminal): Proyecciones y QR con NumPy

Vas a construir la matriz de proyección sobre el plano $x+y+z=0$ con la fórmula $P=A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$, a comprobar que es simétrica e idempotente, y a obtener lo mismo con la $Q$ de `np.linalg.qr`. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `proyecciones.py` dentro de `algebra-lineal-avanzada`.

```
"""Matriz de proyección sobre el plano x + y + z = 0, con la fórmula y con QR.

Uso: python proyecciones.py
"""
import numpy as np

np.set_printoptions(precision=4, suppress=True)

A = np.array([[1, 0], [-1, 1], [0, -1]], dtype=float)  # columnas: una base del plano
b = np.array([1, 2, 6], dtype=float)

P = A @ np.linalg.inv(A.T @ A) @ A.T
print("P =\n", P)
print("P @ P = P:", np.allclose(P @ P, P), "  P.T = P:", np.allclose(P.T, P))
print("traza de P (la dimensión del plano):", round(np.trace(P), 6))
print("P @ b =", P @ b, "  distancia de b al plano:", round(np.linalg.norm(b - P @ b), 6))

Q, R = np.linalg.qr(A)
print("Q =\n", Q)
print("R =\n", R)
print("Q @ Q.T = P:", np.allclose(Q @ Q.T, P))
print("Q.T @ Q = I:", np.allclose(Q.T @ Q, np.eye(2)), "  Q @ R = A:", np.allclose(Q @ R, A))

# Una idempotente que NO es simétrica: proyecta, pero no ortogonalmente
Pp = np.array([[1, -1], [0, 0]], dtype=float)
print("Pp @ Pp = Pp:", np.allclose(Pp @ Pp, Pp), "  Pp.T = Pp:", np.allclose(Pp.T, Pp))
```

2. Córrelo:

```
# Windows
python proyecciones.py

# macOS y Linux
python3 proyecciones.py
```

En esta máquina, la salida fue:

```
P =
 [[ 0.6667 -0.3333 -0.3333]
 [-0.3333  0.6667 -0.3333]
 [-0.3333 -0.3333  0.6667]]
P @ P = P: True   P.T = P: True
traza de P (la dimensión del plano): 2.0
P @ b = [-2. -1.  3.]   distancia de b al plano: 5.196152
Q =
 [[-0.7071 -0.4082]
 [ 0.7071 -0.4082]
 [-0.      0.8165]]
R =
 [[-1.4142  0.7071]
 [ 0.     -1.2247]]
Q @ Q.T = P: True
Q.T @ Q = I: True   Q @ R = A: True
Pp @ Pp = Pp: True   Pp.T = Pp: False
```

**Qué observar:** `P @ P = P` y `P.T = P` dan `True` (idempotente y simétrica), la traza es 2, la dimensión del plano, y $P\mathbf b=(-2,-1,3)$ con distancia $5{,}196=3\sqrt3$, como en el ejemplo. `Q @ Q.T` da la misma $P$: la $Q$ de la factorización lleva una base ortonormal del plano. Fíjate en que `R` tiene la diagonal negativa: NumPy no exige diagonal positiva, y su $Q$ difiere de la de Gram-Schmidt en el signo de las columnas; la matriz $QQ^{\mathsf T}$ es la misma. La última línea muestra una proyección oblicua: idempotente, no simétrica.

> **En la práctica.** **QR en la práctica: Householder frente a Gram-Schmidt.** `numpy.linalg.qr` no usa Gram-Schmidt: llama a LAPACK, que calcula la factorización con reflexiones de Householder (la rutina `geqrf`). La razón es la estabilidad numérica. En aritmética de computador, el Gram-Schmidt clásico pierde la ortogonalidad cuando las columnas son casi paralelas, porque resta números casi iguales y arrastra el error; al calcularlo con la matriz de Hilbert de $8\times8$ (columnas casi paralelas) el $Q$ clásico no cumple $Q^{\mathsf T}Q\approx I$ ni de lejos, el Gram-Schmidt modificado (que resta las sombras una por una sobre el vector ya reducido) lo cumple con un error del orden de $10^{-7}$, y Householder del orden de $10^{-15}$. Por eso las bibliotecas de álgebra lineal usan reflexiones, y Gram-Schmidt queda para entender el método, para pocas columnas bien separadas y para el trabajo con funciones. La factorización QR resuelve mínimos cuadrados sin formar $A^{\mathsf T}A$ (cuyo mal condicionamiento es el cuadrado del de $A$), lo que se verá en el [capítulo 13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html), y es también la base del algoritmo QR para calcular autovalores.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Con la base ortonormal $\mathbf q_1=(\tfrac35,\tfrac45)$, $\mathbf q_2=(-\tfrac45,\tfrac35)$, halla las coordenadas de $\mathbf v=(2,-1)$ y comprueba $\lVert\mathbf v\rVert^2=\sum\langle\mathbf v,\mathbf q_i\rangle^2$.

**Pista.** Cada coordenada es un producto interno: $\langle\mathbf v,\mathbf q_i\rangle$.

**Solución.** $\langle\mathbf v,\mathbf q_1\rangle=\tfrac65-\tfrac45=\tfrac25$ y $\langle\mathbf v,\mathbf q_2\rangle=-\tfrac85-\tfrac35=-\tfrac{11}5$. Entonces $\tfrac4{25}+\tfrac{121}{25}=5=\lVert\mathbf v\rVert^2$.

**Ejercicio 8.2** ★☆☆. Aplica Gram-Schmidt a $\mathbf v_1=(1,1)$ y $\mathbf v_2=(1,0)$.

**Pista.** $\mathbf u_2=\mathbf v_2-\frac{\langle\mathbf v_2,\mathbf u_1\rangle}{\langle\mathbf u_1,\mathbf u_1\rangle}\mathbf u_1$.

**Solución.** $\mathbf u_1=(1,1)$, $\mathbf u_2=(1,0)-\tfrac12(1,1)=(\tfrac12,-\tfrac12)$. Normalizando, $\mathbf q_1=\tfrac1{\sqrt2}(1,1)$ y $\mathbf q_2=\tfrac1{\sqrt2}(1,-1)$.

**Ejercicio 8.3** ★★☆. Ortogonaliza $(1,1,1),(0,1,1),(0,0,1)$ y halla $\mathbf q_3$.

**Pista.** Los coeficientes son $\frac{\langle\mathbf v_j,\mathbf u_i\rangle}{\lVert\mathbf u_i\rVert^2}$; $\lVert\mathbf u_2\rVert^2=\tfrac23$.

**Solución.** $\mathbf u_1=(1,1,1)$; $\mathbf u_2=(0,1,1)-\tfrac23(1,1,1)=(-\tfrac23,\tfrac13,\tfrac13)$; $\mathbf u_3=(0,0,1)-\tfrac13\mathbf u_1-\tfrac12\mathbf u_2=(0,-\tfrac12,\tfrac12)$, con $\lVert\mathbf u_3\rVert^2=\tfrac12$. Así $\mathbf q_3=\tfrac1{\sqrt2}(0,-1,1)$.

**Ejercicio 8.4** ★★☆. Halla la factorización QR de $A=\begin{pmatrix}1&1\\1&0\\0&1\end{pmatrix}$ (solo $R$).

**Pista.** Las columnas son $(1,1,0)$ y $(1,0,1)$, las dos primeras del ejemplo del capítulo.

**Solución.** $r_{11}=\lVert\mathbf a_1\rVert=\sqrt2$, $r_{12}=\langle\mathbf a_2,\mathbf q_1\rangle=\tfrac1{\sqrt2}$ y $r_{22}=\lVert\mathbf u_2\rVert=\sqrt{3/2}=\tfrac{\sqrt6}2$: $R=\begin{pmatrix}\sqrt2&\tfrac{\sqrt2}2\\0&\tfrac{\sqrt6}2\end{pmatrix}$.

**Ejercicio 8.5** ★★☆. Halla una base de $W^\perp$ para $W=\operatorname{gen}\{(1,1,0),(0,1,1)\}\subseteq\mathbb R^3$.

**Pista.** $W^\perp=\operatorname{Nu}(A^{\mathsf T})$ con $A$ de columnas los generadores del plano.

**Solución.** Se resuelve $x+y=0$, $y+z=0$: $\mathbf x=(1,-1,1)$ genera el núcleo. Comprobación: $\langle(1,-1,1),(1,1,0)\rangle=0$ y $\langle(1,-1,1),(0,1,1)\rangle=-1+1=0$. Dimensión $1=3-2$.

**Ejercicio 8.6** ★★☆. En $C[0,1]$ con $\langle f,g\rangle=\int_0^1fg$, halla la mejor aproximación de $f(x)=x^2$ por una función constante.

**Pista.** Proyecta sobre $W=\operatorname{gen}\{1\}$, con $\lVert1\rVert=1$.

**Solución.** $P_W f=\langle f,1\rangle\,1=\int_0^1x^2dx=\tfrac13$. La mejor constante es el valor medio de $f$, y el error cuadrático es $\lVert x^2\rVert^2-\tfrac19=\tfrac15-\tfrac19=\tfrac4{45}$.

**Ejercicio 8.7** ★★★. Si $P^2=P$ y $P^{\mathsf T}=P$, demuestra que $\langle P\mathbf v,\mathbf v\rangle=\lVert P\mathbf v\rVert^2$ y que $\lVert P\mathbf v\rVert\le\lVert\mathbf v\rVert$.

**Pista.** Usa $\langle P\mathbf v,\mathbf v\rangle=\langle P^2\mathbf v,\mathbf v\rangle$ y pasa un $P$ al otro lado con la simetría.

**Solución.** $\langle P\mathbf v,\mathbf v\rangle=\langle P(P\mathbf v),\mathbf v\rangle=\langle P\mathbf v,P^{\mathsf T}\mathbf v\rangle=\langle P\mathbf v,P\mathbf v\rangle$. Además $P\mathbf v\perp(I-P)\mathbf v$ (porque $\langle P\mathbf v,(I-P)\mathbf v\rangle=\langle\mathbf v,P(I-P)\mathbf v\rangle=0$) y por Pitágoras $\lVert\mathbf v\rVert^2=\lVert P\mathbf v\rVert^2+\lVert(I-P)\mathbf v\rVert^2\ge\lVert P\mathbf v\rVert^2$.

**Ejercicio 8.8** ★★★. Sean $\mathbf q_1,\dots,\mathbf q_k$ ortonormales (no necesariamente una base). Demuestra la versión finita de la desigualdad de Bessel (que en el [capítulo 14](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html) será una serie): $\sum_{i=1}^k|\langle\mathbf v,\mathbf q_i\rangle|^2\le\lVert\mathbf v\rVert^2$.

**Pista.** Sea $W=\operatorname{gen}\{\mathbf q_1,\dots,\mathbf q_k\}$ y usa Pitágoras con $P_W\mathbf v$ y $\mathbf v-P_W\mathbf v$.

**Solución.** $P_W\mathbf v=\sum\langle\mathbf v,\mathbf q_i\rangle\mathbf q_i$ tiene norma al cuadrado $\sum|\langle\mathbf v,\mathbf q_i\rangle|^2$ (la fórmula de la [Proposición 8.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-ortonormal) en $W$). Como $\mathbf v-P_W\mathbf v\perp P_W\mathbf v$, Pitágoras da $\lVert\mathbf v\rVert^2=\lVert P_W\mathbf v\rVert^2+\lVert\mathbf v-P_W\mathbf v\rVert^2\ge\lVert P_W\mathbf v\rVert^2$. La igualdad vale justo cuando $\mathbf v\in W$.

## Con la IA

### Prompt para la IA: Gram-Schmidt clásico y modificado

```
Quiero comparar el Gram-Schmidt clásico, el modificado y `numpy.linalg.qr` con la matriz de Hilbert de 8×8. Escribe el código en Python con NumPy y guíame para medir $\lVert Q^{\mathsf T}Q-I\rVert$ en cada caso. Después explícame, sin dar la respuesta de golpe, por qué restar las sombras sobre el vector ya reducido ayuda, y por qué Householder es aún más estable.
```

### Prompt para la IA: Revisar mi proyección

```
Voy a proyectar el vector $\mathbf b$ sobre el subespacio generado por las columnas de $A$ con $P=A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$. Te paso mi $A$ y mi resultado. Sin darme el número final, pídeme que compruebe que $P^2=P$, que $P^{\mathsf T}=P$ y que $\mathbf b-P\mathbf b$ es perpendicular a cada columna de $A$, y dime qué error probable explica cada comprobación que falle.
```

## La idea clave

La mejor aproximación desde un subespacio es la proyección ortogonal: el error queda perpendicular. Con una base ortonormal (que Gram-Schmidt fabrica, y que da $A=QR$) la proyección es $\sum\langle\mathbf v,\mathbf q_i\rangle\mathbf q_i$, con matriz $QQ^{\mathsf T}=A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$, y las matrices de proyección ortogonal son exactamente las simétricas e idempotentes. Todo se apoya en Pitágoras y en que $V=W\oplus W^\perp$.

## Pruébate

### Pruébate

- **¿Cómo se calcula la coordenada $i$ de $\mathbf v$ en una base ortonormal?**
  Respuesta: Como el producto interno $\langle\mathbf v,\mathbf q_i\rangle$, sin resolver ningún sistema.
- **¿Qué se le resta a $\mathbf v_j$ en el paso $j$ de Gram-Schmidt?**
  Respuesta: Sus proyecciones sobre $\mathbf u_1,\dots,\mathbf u_{j-1}$; lo que queda es perpendicular a todos ellos.
- **¿Cómo son $Q$ y $R$ en $A=QR$?**
  Respuesta: $Q$ tiene columnas ortonormales y $R$ es triangular superior con diagonal positiva.
- **¿Cuál es el complemento ortogonal de $\operatorname{Col}(A)$?**
  Respuesta: $\operatorname{Nu}(A^{\mathsf T})$.
- **¿Por qué la proyección es el punto más cercano?**
  Respuesta: Porque para cualquier otro $\mathbf w\in W$, $\lVert\mathbf b-\mathbf w\rVert^2=\lVert\mathbf b-\mathbf p\rVert^2+\lVert\mathbf p-\mathbf w\rVert^2$ (Pitágoras).
- **¿Qué dos propiedades caracterizan una matriz de proyección ortogonal?**
  Respuesta: $P^2=P$ (idempotente) y $P^{\mathsf T}=P$ (simétrica).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una reflexión de Householder y cómo se usa para triangularizar una matriz sin Gram-Schmidt?
   Pista: busca «Householder reflection QR decomposition».
2. ¿Qué es la reortogonalización y por qué, según la regla «twice is enough», una segunda pasada de Gram-Schmidt basta para conservar la ortogonalidad?
   Pista: busca «Gram-Schmidt reorthogonalization twice is enough».
3. ¿Qué dice el teorema de representación de Riesz y cómo identifica los funcionales con vectores?
   Pista: busca «Riesz representation theorem finite-dimensional».
4. ¿Qué es la matriz sombrero (*hat matrix*) de una regresión y qué indica su diagonal?
   Pista: busca «hat matrix leverage projection regression».
5. ¿Qué es la factorización QR con pivoteo de columnas y cómo revela el rango numérico de una matriz?
   Pista: busca «column pivoted QR rank revealing».

## Para saber más

### Para saber más

- [Gram–Schmidt process](https://en.wikipedia.org/wiki/Gram%E2%80%93Schmidt_process) · el proceso, su versión modificada y su historia, en inglés
- [QR decomposition](https://en.wikipedia.org/wiki/QR_decomposition) · las formas de calcular QR (Gram-Schmidt, Householder, Givens), en inglés
- [Projection (linear algebra)](https://en.wikipedia.org/wiki/Projection_(linear_algebra)) · proyecciones ortogonales y oblicuas, en inglés
- [numpy.linalg.qr](https://numpy.org/doc/stable/reference/generated/numpy.linalg.qr.html) · la función de la práctica, en inglés
- [MIT 18.06 Linear Algebra](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) · las clases de Gilbert Strang sobre proyecciones y Gram-Schmidt, en inglés
