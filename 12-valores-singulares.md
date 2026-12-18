---
titulo: "La descomposición en valores singulares"
curso: "Álgebra lineal avanzada"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La descomposición en valores singulares

*Una matriz cuadrada puede tener autovalores, pero una matriz rectangular (que lleva vectores de un espacio a otro de distinta dimensión) no. Sin embargo, toda matriz, de cualquier forma, hace siempre lo mismo: gira, estira por ejes y vuelve a girar. Los números del estiramiento se llaman valores singulares, y con ellos se mide cuánto cambia una matriz, cuán frágil es resolver con ella y cuál es la mejor manera de resumirla con menos datos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Del teorema espectral de AᵀA a la descomposición en valores singulares

Los autovalores del [capítulo 3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html) y el teorema espectral del [capítulo 9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html) son muy poderosos, pero tienen una limitación: piden una matriz cuadrada, y para el teorema espectral, además simétrica. Una tabla de datos, como cinco personas con tres medidas, es una matriz de $5\times3$. ¿Qué se puede decir de una matriz así?

La respuesta usa un truco: aunque $A$ sea rectangular, $A^{\mathsf T}A$ es cuadrada, simétrica y semidefinida positiva (es de Gram, [Teorema 11.16](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#c11-gram)). Entonces el teorema espectral le da una base ortonormal de autovectores $\mathbf v_1,\dots,\mathbf v_n$ con autovalores $\lambda_1\ge\cdots\ge\lambda_n\ge0$. Y cada autovalor es una longitud al cuadrado: $\lambda_i=\mathbf v_i^{\mathsf T}A^{\mathsf T}A\mathbf v_i=\lVert A\mathbf v_i\rVert^2$.

**Definición 12.1** (valores singulares). Los **valores singulares** (*singular values*) de $A\in M_{m\times n}(\mathbb R)$ son $\sigma_i=\sqrt{\lambda_i}$, las raíces de los autovalores de $A^{\mathsf T}A$, ordenadas $\sigma_1\ge\sigma_2\ge\cdots\ge\sigma_r>0=\sigma_{r+1}=\cdots$. El número $r$ de los no nulos es el rango de $A$.

La razón de que $r=\operatorname{rg}A$ es que $\operatorname{Nu}(A^{\mathsf T}A)=\operatorname{Nu}(A)$ ([Teorema 11.16](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#c11-gram)), así que $A^{\mathsf T}A$ tiene tantos autovalores no nulos como rango tiene $A$.

**Teorema 12.2** (descomposición en valores singulares). Toda matriz $A\in M_{m\times n}(\mathbb R)$ de rango $r$ se escribe $A=U\Sigma V^{\mathsf T}$ con $U\in M_m(\mathbb R)$ y $V\in M_n(\mathbb R)$ ortogonales, y $\Sigma\in M_{m\times n}$ con $\sigma_1,\dots,\sigma_r$ en las primeras posiciones de la diagonal y ceros en el resto. Las columnas de $V$ son autovectores de $A^{\mathsf T}A$ y las de $U$, de $AA^{\mathsf T}$. Los valores singulares están determinados por $A$; los vectores no (se pueden cambiar de signo, y si un valor singular se repite hay libertad dentro de su espacio).

Se llama **descomposición en valores singulares** (*singular value decomposition*, SVD). En el caso complejo se escribe $A=U\Sigma V^*$ con $U,V$ unitarias ([Definición 9.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-unitario)).

*Diagrama: **Cómo se calcula a mano.** Cuatro pasos: formar $A^{\mathsf T}A$; hallar sus autovalores y autovectores ortonormales (de ahí salen $V$ y los $\sigma_i=\sqrt{\lambda_i}$); calcular $\mathbf u_i=A\mathbf v_i/\sigma_i$; y completar $U$ si hace falta. Con $M_s$: $\lambda=45$ y $5$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#12-diagrama-2))

**Ejemplo 12.3** (la matriz de valores singulares). Sea $M_s=\begin{pmatrix}3&0\\4&5\end{pmatrix}$. Entonces $M_s^{\mathsf T}M_s=\begin{pmatrix}25&20\\20&25\end{pmatrix}$, con polinomio característico $\lambda^2-50\lambda+225=(\lambda-45)(\lambda-5)$. Los valores singulares son $\sigma_1=\sqrt{45}=3\sqrt5\approx6{,}708$ y $\sigma_2=\sqrt5\approx2{,}236$. Los autovectores de $M_s^{\mathsf T}M_s$ son $\mathbf v_1=\tfrac1{\sqrt2}(1,1)$ y $\mathbf v_2=\tfrac1{\sqrt2}(1,-1)$. Entonces $M_s\mathbf v_1=\tfrac1{\sqrt2}(3,9)$, de longitud $3\sqrt5$, así que $\mathbf u_1=\tfrac1{\sqrt{10}}(1,3)$; y $M_s\mathbf v_2=\tfrac1{\sqrt2}(3,-1)$, de longitud $\sqrt5$, así que $\mathbf u_2=\tfrac1{\sqrt{10}}(3,-1)$. Se verifica que $\sigma_1\mathbf u_1\mathbf v_1^{\mathsf T}+\sigma_2\mathbf u_2\mathbf v_2^{\mathsf T}=\begin{pmatrix}3&0\\4&5\end{pmatrix}$.

La idea de la demostración: $V$ sale del teorema espectral; las columnas de $U$ se obtienen llevando $\mathbf v_i$ con $A$ y normalizando.

**Demostración · [Teorema 12.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#c12-svd).** Sea $\mathbf v_1,\dots,\mathbf v_n$ una base ortonormal de autovectores de $A^{\mathsf T}A$ con autovalores $\sigma_i^2$. Para $i,j\le r$, $(A\mathbf v_i)\cdot(A\mathbf v_j)=\mathbf v_i^{\mathsf T}A^{\mathsf T}A\mathbf v_j=\sigma_j^2\,\mathbf v_i\cdot\mathbf v_j$, que es $0$ si $i\ne j$ y $\sigma_i^2$ si $i=j$. Luego $\mathbf u_i=A\mathbf v_i/\sigma_i$ ($i\le r$) son ortonormales. Se completan con $\mathbf u_{r+1},\dots,\mathbf u_m$ hasta una base ortonormal de $\mathbb R^m$ (Gram-Schmidt, [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html)). Para $i>r$, $\lVert A\mathbf v_i\rVert^2=0$, o sea $A\mathbf v_i=\mathbf 0$. Entonces $A\mathbf v_i=\sigma_i\mathbf u_i$ para todo $i$ (con $\sigma_i=0$ si $i>r$), que en forma matricial es $AV=U\Sigma$; como $V$ es ortogonal, $A=U\Sigma V^{\mathsf T}$. Además $AA^{\mathsf T}=U\Sigma\Sigma^{\mathsf T}U^{\mathsf T}$ muestra que las columnas de $U$ son autovectores de $AA^{\mathsf T}$, con los mismos autovalores no nulos. $\blacksquare$

∎

Escrita columna por columna, la descomposición es una suma de matrices de rango 1:

$$
A=\sigma_1\mathbf u_1\mathbf v_1^{\mathsf T}+\sigma_2\mathbf u_2\mathbf v_2^{\mathsf T}+\cdots+\sigma_r\mathbf u_r\mathbf v_r^{\mathsf T}.
$$

La versión **compacta** (*compact SVD*, también llamada reducida) usa solo las $r$ primeras columnas, $A=U_r\Sigma_rV_r^{\mathsf T}$, y no guarda ceros.

*Diagrama: **Las formas de $A=U\Sigma V^{\mathsf T}$.** Para una $A$ de $m\times n$ con $m>n$: $U$ cuadrada de $m\times m$, $\Sigma$ rectangular con la diagonal de los $\sigma_i$ y un bloque de ceros debajo, $V^{\mathsf T}$ de $n\times n$. A la derecha, la versión compacta, con solo las $r$ columnas útiles de cada uno.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#12-diagrama-1))

**Ejemplo 12.4** (una matriz de 3×2). Sea $B=\begin{pmatrix}1&0\\0&1\\1&1\end{pmatrix}$, que lleva el plano a un plano dentro de $\mathbb R^3$. $B^{\mathsf T}B=\begin{pmatrix}2&1\\1&2\end{pmatrix}=A_1$ tiene autovalores $3$ y $1$, de modo que $\sigma_1=\sqrt3$ y $\sigma_2=1$, con $\mathbf v_1=\tfrac1{\sqrt2}(1,1)$ y $\mathbf v_2=\tfrac1{\sqrt2}(1,-1)$. Entonces $\mathbf u_1=B\mathbf v_1/\sigma_1=\tfrac1{\sqrt6}(1,1,2)$ y $\mathbf u_2=B\mathbf v_2/\sigma_2=\tfrac1{\sqrt2}(1,-1,0)$; falta un tercer vector ortonormal, que es $\mathbf u_3=\tfrac1{\sqrt3}(1,1,-1)$ (perpendicular a los dos). La matriz $\Sigma$ es $3\times2$, con $\sqrt3$ y $1$ en la diagonal y una fila de ceros. Se comprueba que $\mathbf u_3$ es la base de $\operatorname{Nu}(B^{\mathsf T})$: $B^{\mathsf T}\mathbf u_3=\tfrac1{\sqrt3}(1-1,\ 1-1)=\mathbf 0$.

Dos cosas conviene no confundir. Los valores singulares de $M_s$ no son sus autovalores: $M_s$ es triangular y sus autovalores son $3$ y $5$, mientras que $\sigma_1=6{,}708$ y $\sigma_2=2{,}236$. Coinciden en valor absoluto, $\sigma_i=\lvert\lambda_i\rvert$, para las matrices normales ([Definición 9.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-normal)) como las simétricas, y en las semidefinidas positivas son iguales sin más. Lo que sí se cumple siempre es que el producto de los valores singulares de una matriz cuadrada es $\lvert\det A\rvert$: aquí $6{,}708\cdot2{,}236=15=\det M_s$.

> **Laboratorio interactivo: AᵀA por dentro: mira los autovalores de AᵀA y sus raíces aparecer como los semiejes de la elipse**
>
> Cambia las cuatro entradas de $A$. Se calcula $A^{\mathsf T}A$, sus dos autovalores y sus raíces cuadradas, y se dibuja la elipse imagen del círculo con sus semiejes. Gira también un vector unitario $\mathbf x$: la gráfica de $\lVert A\mathbf x\rVert^2$ contra el ángulo tiene su máximo y su mínimo en los autovalores de $A^{\mathsf T}A$.
>
> Gira x (arrastra el punto naranja o usa el deslizador). La curva de la derecha es ‖Ax‖² = xᵀ(AᵀA)x: su máximo y su mínimo son los autovalores de AᵀA, y sus raíces cuadradas son los semiejes de la elipse.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#12-lab-3

## La geometría: el círculo unidad se vuelve elipse

La descomposición $A=U\Sigma V^{\mathsf T}$ se lee de derecha a izquierda como tres gestos: $V^{\mathsf T}$ gira (o refleja) los ejes hasta los $\mathbf v_i$, $\Sigma$ estira cada eje $i$ en un factor $\sigma_i$ (y cambia de dimensión si $m\ne n$), y $U$ gira al resultado hasta los $\mathbf u_i$.

**Teorema 12.5** (la imagen del círculo). Si $A\in M_n(\mathbb R)$ es invertible, la imagen del círculo unitario $\{\mathbf x:\lVert\mathbf x\rVert=1\}$ es una elipse (elipsoide en dimensión mayor) cuyos semiejes son $\sigma_i\mathbf u_i$: apuntan en las direcciones $\mathbf u_i$ y miden $\sigma_i$.

**Demostración · [Teorema 12.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#c12-geometria).** Un punto del círculo es $\mathbf x=\sum y_i\mathbf v_i$ con $\sum y_i^2=1$ (la base $\mathbf v_i$ es ortonormal). Entonces $A\mathbf x=\sum\sigma_iy_i\mathbf u_i$: en la base $\{\mathbf u_i\}$ sus coordenadas son $z_i=\sigma_iy_i$, que cumplen $\sum(z_i/\sigma_i)^2=1$. Es la ecuación de una elipse con semiejes $\sigma_i$ sobre los ejes $\mathbf u_i$. $\blacksquare$

∎

Tres consecuencias salen de verlo así.

- **La norma espectral.** El mayor estiramiento de $A$ es $\max_{\lVert\mathbf x\rVert=1}\lVert A\mathbf x\rVert=\sigma_1$, porque $\lVert A\mathbf x\rVert^2=\mathbf x^{\mathsf T}A^{\mathsf T}A\mathbf x$ y el máximo de esa forma sobre los vectores unitarios es el mayor autovalor ([Teorema 11.22](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#c11-rayleigh-extremos)). Se llama **norma espectral** (*spectral norm*) y se escribe $\lVert A\rVert_2=\sigma_1$. El menor estiramiento es $\sigma_n$, el semieje corto.
- **El área.** Como $\lvert\det U\rvert=\lvert\det V\rvert=1$, el determinante de una cuadrada cumple $\lvert\det A\rvert=\sigma_1\cdots\sigma_n$: la elipse imagen de un círculo de área $\pi$ tiene área $\pi\sigma_1\sigma_2=\pi\lvert\det A\rvert$ (en 2D).
- **La norma de Frobenius.** La suma de los cuadrados de todas las entradas es $\lVert A\rVert_F^2=\operatorname{tr}(A^{\mathsf T}A)=\sum\lambda_i=\sum\sigma_i^2$. Se llama **norma de Frobenius** (*Frobenius norm*) y mide el tamaño total de la matriz. Siempre $\lVert A\rVert_2\le\lVert A\rVert_F$.

Con $M_s$: la elipse tiene semiejes $6{,}708$ (en la dirección $\mathbf u_1\approx(0{,}316;\,0{,}949)$) y $2{,}236$ (en $\mathbf u_2\approx(0{,}949;\,-0{,}316)$), y área $15\pi$. Y $\lVert M_s\rVert_F^2=9+16+25=50=45+5$.

*Diagrama: **Tres gestos.** El círculo unitario con una marca para seguir la rotación, y sus tres etapas con $M_s$: $V^{\mathsf T}$ lo gira (sigue siendo un círculo), $\Sigma$ lo estira en $6{,}708$ y $2{,}236$, y $U$ gira la elipse a su posición final.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#12-diagrama-3))

Cuando la matriz no es cuadrada el estiramiento cambia de dimensión. Una $3\times2$ lleva el plano a un plano dentro de $\mathbb R^3$, y el círculo se vuelve una elipse en ese plano: con $m>n$, $\Sigma$ agrega filas de ceros debajo de la diagonal. Una $2\times3$ lleva el espacio a un plano y aplasta la dirección del núcleo.

**Ejemplo 12.6** (tres casos que se leen sin calcular). (1) Una **rotación** o cualquier matriz ortogonal $Q$ cumple $Q^{\mathsf T}Q=I$, así que todos sus valores singulares valen $1$: el círculo se mueve pero sigue siendo un círculo, y $\kappa=1$. (2) Una matriz **diagonal** $\operatorname{diag}(2,-3)$ tiene $\sigma=3$ y $2$: los valores singulares son los valores absolutos de las entradas, ordenados, y el signo se absorbe en $U$ o en $V$. (3) Una **reflexión**, como $\operatorname{diag}(1,-1)$, también tiene $\sigma=1,1$, pero su $U$ o su $V$ tiene determinante $-1$: la orientación se invierte. Estos casos dicen que los valores singulares miden solo el estiramiento. Las rotaciones y las reflexiones van en $U$ y en $V$, y un valor propio complejo de $A$ no tiene nada que ver con ellos: la rotación de $90^\circ$ no tiene autovalores reales, y sin embargo su SVD es trivial.

*Diagrama: **Dos matrices rectangulares.** A la izquierda, $\mathbb R^2\to\mathbb R^3$: el círculo se vuelve una elipse dentro de un plano del espacio. A la derecha, una matriz $C$ de $2\times3$, $\mathbb R^3\to\mathbb R^2$: la esfera se aplasta sobre una elipse y la dirección del núcleo desaparece (es $\mathbf v_3$, con $C\mathbf v_3=\mathbf 0$).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#12-diagrama-4))

> **Laboratorio interactivo: Círculo a elipse: arrastra una matriz 2×2 y mira las dos rotaciones y el estiramiento por separado**
>
> Arrastra los dos puntos naranja (las imágenes de $\mathbf e_1$ y $\mathbf e_2$, o sea las columnas de $A$) o cambia las entradas. Elige la etapa: el círculo original, después de $V^{\mathsf T}$, después de $\Sigma$ y después de $U$ (el resultado es $A$ aplicada al círculo). Las dos marcas de colores siguen a $\mathbf v_1$ y $\mathbf v_2$ y muestran la rotación.
>
> Elige la etapa con los botones. En la etapa ④ puedes arrastrar los dos puntos naranja (las imágenes de e₁ y e₂, es decir, las columnas de A); en cualquier etapa puedes cambiar las entradas. Las flechas verde y rosa siguen a v₁ y v₂ y muestran las rotaciones.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#12-lab-1

## Rango, imagen y núcleo leídos en la descomposición

La SVD entrega de golpe bases ortonormales de los cuatro subespacios fundamentales ([capítulo 8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html)).

**Teorema 12.7** (los cuatro subespacios en la SVD). Sea $A=U\Sigma V^{\mathsf T}$ de rango $r$. Entonces:

- $\sigma_1,\dots,\sigma_r$ son los valores singulares no nulos, y $r=\operatorname{rg}A$;
- $\mathbf u_1,\dots,\mathbf u_r$ es una base ortonormal de $\operatorname{Col}(A)$, y $\mathbf u_{r+1},\dots,\mathbf u_m$ de su complemento ortogonal $\operatorname{Nu}(A^{\mathsf T})$;
- $\mathbf v_1,\dots,\mathbf v_r$ es una base ortonormal de $\operatorname{Fil}(A)$, y $\mathbf v_{r+1},\dots,\mathbf v_n$ de $\operatorname{Nu}(A)$.

**Demostración · [Teorema 12.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#c12-espacios).** Como $A\mathbf x=\sum_{i\le r}\sigma_i(\mathbf v_i^{\mathsf T}\mathbf x)\mathbf u_i$, todo $A\mathbf x$ está en $\operatorname{gen}\{\mathbf u_1,\dots,\mathbf u_r\}$, y $A\mathbf v_i=\sigma_i\mathbf u_i$ muestra que cada $\mathbf u_i$ se alcanza ($\sigma_i\ne0$): ese generado es $\operatorname{Col}(A)$. Además $A\mathbf x=\mathbf 0$ si y solo si $\mathbf v_i^{\mathsf T}\mathbf x=0$ para $i\le r$, o sea $\mathbf x\in\operatorname{gen}\{\mathbf v_{r+1},\dots,\mathbf v_n\}$ (la base $\mathbf v_i$ es ortonormal): ese es $\operatorname{Nu}(A)$. Aplicando lo mismo a $A^{\mathsf T}=V\Sigma^{\mathsf T}U^{\mathsf T}$, donde los papeles de $U$ y $V$ se intercambian, salen $\operatorname{Fil}(A)=\operatorname{Col}(A^{\mathsf T})$ y $\operatorname{Nu}(A^{\mathsf T})$. $\blacksquare$

∎

**Ejemplo 12.8** (una matriz de rango 1). Para $A=\begin{pmatrix}1&2\\2&4\end{pmatrix}$: $A^{\mathsf T}A=\begin{pmatrix}5&10\\10&20\end{pmatrix}$ tiene autovalores $25$ y $0$, así que $\sigma_1=5$, $\sigma_2=0$ y el rango es $1$. Los autovectores son $\mathbf v_1=\tfrac1{\sqrt5}(1,2)$ y $\mathbf v_2=\tfrac1{\sqrt5}(2,-1)$; con $A\mathbf v_1=\tfrac5{\sqrt5}(1,2)$ queda $\mathbf u_1=\tfrac1{\sqrt5}(1,2)$, y $\mathbf u_2=\tfrac1{\sqrt5}(2,-1)$ completa la base. Luego $A=5\,\mathbf u_1\mathbf v_1^{\mathsf T}$: la imagen es la recta de $(1,2)$, y el núcleo, la recta de $(2,-1)$.

Una advertencia sobre el rango en la práctica: con números de coma flotante, un $\sigma_2$ exactamente nulo casi nunca aparece, sino uno minúsculo (del orden de $10^{-16}$ por $\sigma_1$), que proviene del redondeo de un cero. Por eso el **rango numérico** (*numerical rank*) se define contando los valores singulares por encima de una tolerancia, no los exactamente nulos; la función `numpy.linalg.matrix_rank` usa $\sigma_1\cdot\max(m,n)\cdot\varepsilon$, con $\varepsilon$ la precisión de la máquina. El rango exacto es frágil (un cambio mínimo en $A$ lo sube), y calcularlo con eliminación gaussiana lo es por la misma razón; la SVD es la forma robusta de decidir «cuántas direcciones independientes hay de verdad», y sus valores muestran además *cuán cerca* está $A$ de tener rango menor, tema de la sección siguiente.

*Diagrama: **Dos espacios, cuatro subespacios.** A la izquierda, el espacio de entrada de dimensión $n$ dividido en $\operatorname{Fil}(A)$ (con $\mathbf v_1,\dots,\mathbf v_r$) y $\operatorname{Nu}(A)$ (con $\mathbf v_{r+1},\dots,\mathbf v_n$). A la derecha, el de llegada de dimensión $m$: $\operatorname{Col}(A)$ y $\operatorname{Nu}(A^{\mathsf T})$. Cada $\mathbf v_i$ va a $\sigma_i\mathbf u_i$; el núcleo va a $\mathbf 0$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#12-diagrama-5))

## Aproximación de rango bajo: el teorema de Eckart-Young

Si $A$ es una imagen, una tabla de datos o una matriz de preferencias, los primeros términos de la suma $\sum\sigma_i\mathbf u_i\mathbf v_i^{\mathsf T}$ pesan mucho y los últimos casi nada. ¿Cuál es la mejor manera de resumir $A$ con una matriz de rango $k$?

**Definición 12.9** (aproximación de rango $k$). La **aproximación de rango $k$** (*truncated SVD*) de $A$ es $A_k=\sum_{i=1}^{k}\sigma_i\mathbf u_i\mathbf v_i^{\mathsf T}=U_k\Sigma_kV_k^{\mathsf T}$, con las $k$ primeras columnas de $U$ y $V$.

**Teorema 12.10** (Eckart-Young). Para $0\le k<r$, $\lVert A-A_k\rVert_2=\sigma_{k+1}$, y para **toda** matriz $B$ de rango a lo sumo $k$ se cumple $\lVert A-B\rVert_2\ge\sigma_{k+1}$.

**Observación 12.11** (Eckart-Young en norma de Frobenius). Vale también, **sin demostración aquí**, la versión de Frobenius: $\lVert A-A_k\rVert_F=\sqrt{\sigma_{k+1}^2+\cdots+\sigma_r^2}$ (esto sí sale de $\lVert\cdot\rVert_F^2=\sum\sigma_i^2$ aplicado a $A-A_k$), y ninguna matriz $B$ de rango a lo sumo $k$ hace ese error menor (esto exige una desigualdad más, la de Weyl para valores singulares; se pide verla en *Para investigar*).

**Ejemplo 12.12** (la mejor recta para la nube). La matriz de datos centrados $X=[\mathbf x_c\ \mathbf y_c]$ de las cinco personas tiene valores singulares $\approx8{,}434$ y $1{,}693$. Su mejor aproximación de rango 1, $X_1=\sigma_1\mathbf u_1\mathbf v_1^{\mathsf T}$, reemplaza cada punto por su proyección sobre la recta de dirección $\mathbf v_1\approx(0{,}738;\,0{,}675)$. El error es $\sigma_2\approx1{,}693$: es la raíz de la suma de los cuadrados de las distancias de los cinco puntos a esa recta ($\sigma_2^2\approx2{,}87$). Ninguna otra recta por el origen deja una suma menor.

**Ejemplo 12.13** ($M_s$ con rango 1). $M_{s,1}=3\sqrt5\,\mathbf u_1\mathbf v_1^{\mathsf T}=\tfrac32\begin{pmatrix}1&1\\3&3\end{pmatrix}$. La diferencia $M_s-M_{s,1}=\begin{pmatrix}\tfrac32&-\tfrac32\\-\tfrac12&\tfrac12\end{pmatrix}$ tiene norma de Frobenius $\sqrt{\tfrac94+\tfrac94+\tfrac14+\tfrac14}=\sqrt5=\sigma_2$.

Es el teorema de Carl Eckart y Gale Young (1936), que extendieron un resultado de Erhard Schmidt (1907); Leon Mirsky (1960) lo generalizó a otras normas. Aquí se demuestra la versión en norma espectral, que es la que explica el nombre «mejor».

**Demostración · [Teorema 12.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#c12-eckart-young).** La resta $A-A_k=\sum_{i>k}\sigma_i\mathbf u_i\mathbf v_i^{\mathsf T}$ es una SVD con mayor valor singular $\sigma_{k+1}$, así que su norma espectral es $\sigma_{k+1}$. Sea ahora $B$ de rango $\le k$: su núcleo tiene dimensión $\ge n-k$. El subespacio $W=\operatorname{gen}\{\mathbf v_1,\dots,\mathbf v_{k+1}\}$ tiene dimensión $k+1$, y por la fórmula de Grassmann $\dim(W\cap\operatorname{Nu}B)\ge(k+1)+(n-k)-n=1$. Hay entonces un vector unitario $\mathbf x=\sum_{i\le k+1}y_i\mathbf v_i$ con $B\mathbf x=\mathbf 0$. Para él, $\lVert(A-B)\mathbf x\rVert^2=\lVert A\mathbf x\rVert^2=\sum_{i\le k+1}\sigma_i^2y_i^2\ge\sigma_{k+1}^2\sum y_i^2=\sigma_{k+1}^2$, porque $\sigma_i\ge\sigma_{k+1}$ para $i\le k+1$. Luego $\lVert A-B\rVert_2\ge\sigma_{k+1}$. $\blacksquare$

∎

El ahorro es concreto: $A_k$ se guarda con $k(m+n+1)$ números ($k$ vectores $\mathbf u_i$, $k$ vectores $\mathbf v_i$ y $k$ valores $\sigma_i$) en vez de $mn$. Una imagen de $64\times96$ con $k=10$ necesita el $26\,\%$ de los números originales.

*Diagrama: **Capa por capa.** Arriba, la imagen como suma de capas de rango 1; abajo, la caída de los valores singulares de la imagen de la práctica: unos pocos dominan, y el error de cada $A_k$ es el valor que se descarta.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#12-diagrama-6))

*Diagrama: **Una línea de tiempo.** Beltrami (1873) y Jordan (1874) hallan la descomposición para matrices cuadradas reales; Schmidt (1907) estudia la aproximación por rango bajo; Eckart y Young (1936) la demuestran para matrices rectangulares; Mirsky (1960) la extiende; Golub y Kahan (1965) dan el algoritmo numérico que usan las bibliotecas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#12-diagrama-7))

> **Laboratorio interactivo: Comprimir una imagen: quédate con k valores singulares y mira la calidad y el tamaño**
>
> Elige una imagen de $64\times64$ (generada por el programa) y mueve $k$. Se muestran la original y la aproximación $A_k$ calculada con una SVD hecha en el navegador, la gráfica de los valores singulares con los $k$ elegidos marcados, el porcentaje de números que se guardan y el error.
>
> Mueve k: a la izquierda la imagen original, a la derecha la aproximación de rango k, A_k = σ₁u₁v₁ᵀ + … + σ_kuₖvₖᵀ. Abajo, los valores singulares (barras) y la energía acumulada (línea verde).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#12-lab-2

> **Laboratorio interactivo: Eckart-Young: compara la mejor aproximación de rango 1 con otras matrices de rango 1 que tú propones y mira el error de cada una**
>
> Sobre la nube de cinco puntos centrados, elige una dirección (arrastrando una recta por el origen) y un factor de escala: la matriz $B$ de rango 1 es la que reemplaza cada punto por su proyección escalada sobre esa recta. Guarda tus intentos en una tabla y compáralos con el error mínimo posible, $\sigma_2\approx1{,}693$.
>
> Arrastra sobre el plano para girar la recta por el origen (o usa el deslizador) y cambia el factor s. La matriz de rango 1 B reemplaza cada punto p por s·(p·d)d. Guarda intentos y compáralos: ninguno baja de σ₂.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#12-lab-4

### Práctica (en la terminal): Comprimir una imagen con np.linalg.svd y comparar el error con el primer valor singular descartado

Vas a construir una imagen en escala de grises con NumPy (no se descarga nada), a calcular su SVD y a guardar aproximaciones con distintos $k$, midiendo el error de cada una. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `comprimir.py` dentro de `algebra-lineal-avanzada`.

```
"""Comprimir una imagen en escala de grises con los k mayores valores singulares.

Uso: python comprimir.py
"""
import numpy as np
import matplotlib

matplotlib.use("Agg")  # guardar archivos sin abrir ventanas
import matplotlib.pyplot as plt

# --- Una imagen de 64 x 96 construida con NumPy: nada se descarga ---
filas, columnas = 64, 96
yy, xx = np.mgrid[0:filas, 0:columnas]
imagen = 0.3 + 0.4 * xx / columnas                      # degradado horizontal
imagen[(xx - 30) ** 2 + (yy - 32) ** 2 < 15 ** 2] = 0.9  # un disco claro
imagen[40:56, 55:90] = 0.15                              # un rectángulo oscuro
imagen += 0.03 * np.random.default_rng(2026).normal(size=imagen.shape)  # un poco de ruido
imagen = np.clip(imagen, 0, 1)

U, s, Vt = np.linalg.svd(imagen, full_matrices=False)
print("tamaño de la imagen:", imagen.shape, " valores singulares:", len(s))
print("los cinco mayores:", np.round(s[:5], 3))

print("\n  k  almacenamiento  error espectral  sigma_{k+1}  error Frobenius  raíz de la cola")
for k in (1, 2, 5, 10, 20, 40):
    Ak = (U[:, :k] * s[:k]) @ Vt[:k, :]       # suma de los k primeros términos s_i u_i v_i^T
    almacen = k * (filas + columnas + 1) / (filas * columnas)
    e2 = np.linalg.norm(imagen - Ak, 2)        # norma espectral del error
    eF = np.linalg.norm(imagen - Ak, "fro")    # norma de Frobenius del error
    cola = np.sqrt(np.sum(s[k:] ** 2))
    print(f"{k:3d}  {almacen:12.1%}  {e2:15.4f}  {s[k]:11.4f}  {eF:15.4f}  {cola:15.4f}")
    plt.imsave(f"imagen_k{k}.png", np.clip(Ak, 0, 1), cmap="gray", vmin=0, vmax=1)

plt.imsave("imagen_original.png", imagen, cmap="gray", vmin=0, vmax=1)
print("\nGuardé imagen_original.png e imagen_k*.png en esta carpeta.")
```

2. Córrelo y abre después los archivos `imagen_k*.png` con tu visor de imágenes:

```
# Windows
python comprimir.py

# macOS y Linux
python3 comprimir.py
```

En esta máquina, la salida fue:

```
tamaño de la imagen: (64, 96)  valores singulares: 64
los cinco mayores: [41.69   8.723  5.009  2.657  1.744]

  k  almacenamiento  error espectral  sigma_{k+1}  error Frobenius  raíz de la cola
  1          2.6%           8.7226       8.7226          10.9161          10.9161
  2          5.2%           5.0085       5.0085           6.5632           6.5632
  5         13.1%           1.1181       1.1181           2.8094           2.8094
 10         26.2%           0.4897       0.4897           2.0501           2.0501
 20         52.4%           0.3721       0.3721           1.5388           1.5388
 40        104.8%           0.2140       0.2140           0.7467           0.7467

Guardé imagen_original.png e imagen_k*.png en esta carpeta.
```

**Qué observar:** la columna del error espectral es idéntica a la de $\sigma_{k+1}$: el error de la aproximación de rango $k$ es el primer valor singular descartado, y lo mismo pasa con el error de Frobenius y la raíz de la suma de los cuadrados de los descartados. Con $k=5$ ya se guarda el $13\,\%$ de los números y el error es pequeño comparado con $\sigma_1=41{,}7$; con $k=40$ se «guarda» más de lo que tenía la imagen: comprimir solo ahorra si $k(m+n+1)<mn$.

## Número de condición

Resolver $A\mathbf x=\mathbf b$ con una matriz invertible parece un problema cerrado. Pero los datos $\mathbf b$ vienen de mediciones con error, y la pregunta práctica es cuánto se mueve la solución cuando $\mathbf b$ cambia un poco.

**Definición 12.14** (número de condición). El **número de condición** (*condition number*) de una matriz invertible $A$ es $\kappa(A)=\sigma_1/\sigma_n=\lVert A\rVert_2\lVert A^{-1}\rVert_2$. Siempre $\kappa(A)\ge1$.

La igualdad de las dos expresiones viene de $A^{-1}=V\Sigma^{-1}U^{\mathsf T}$: sus valores singulares son $1/\sigma_i$ y el mayor es $1/\sigma_n$. Y $\kappa=1$ solo si todos los $\sigma_i$ son iguales: $A$ es un múltiplo de una ortogonal (ejercicio 7). Geométricamente, $\kappa$ mide cuán aplastada está la elipse: el cociente del semieje largo entre el corto.

**Teorema 12.15** (sensibilidad de la solución). Sea $A$ invertible, $A\mathbf x=\mathbf b$ y $A(\mathbf x+\delta\mathbf x)=\mathbf b+\delta\mathbf b$, con $\mathbf b\ne\mathbf 0$. Entonces

$$
\frac{\lVert\delta\mathbf x\rVert}{\lVert\mathbf x\rVert}\le\kappa(A)\,\frac{\lVert\delta\mathbf b\rVert}{\lVert\mathbf b\rVert}.
$$

La cota es la mejor posible: hay datos $\mathbf b$ y $\delta\mathbf b$ que la alcanzan.

**Demostración · [Teorema 12.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#c12-condicion-cota).** De $A\,\delta\mathbf x=\delta\mathbf b$ sale $\delta\mathbf x=A^{-1}\delta\mathbf b$, y $\lVert\delta\mathbf x\rVert\le\lVert A^{-1}\rVert_2\lVert\delta\mathbf b\rVert=\lVert\delta\mathbf b\rVert/\sigma_n$. Por otro lado, $\lVert\mathbf b\rVert=\lVert A\mathbf x\rVert\le\sigma_1\lVert\mathbf x\rVert$, o sea $1/\lVert\mathbf x\rVert\le\sigma_1/\lVert\mathbf b\rVert$. Se multiplican las dos desigualdades. Se alcanza con $\mathbf x=\mathbf v_1$ (así $\mathbf b=\sigma_1\mathbf u_1$) y $\delta\mathbf b=\epsilon\mathbf u_n$ (así $\delta\mathbf x=\tfrac\epsilon{\sigma_n}\mathbf v_n$). $\blacksquare$

∎

**Ejemplo 12.16** (una matriz casi singular). La matriz $A=\begin{pmatrix}1&1\\1&1{,}0001\end{pmatrix}$ tiene determinante $0{,}0001$ y $\kappa\approx40\,002$. Con $\mathbf b=(2,2)$ la solución es $\mathbf x=(2,0)$. Si $\mathbf b$ cambia a $(2;\,2{,}0001)$, una variación relativa de $\tfrac{0{,}0001}{\sqrt8}\approx3{,}5\cdot10^{-5}$, la solución pasa a $(1,1)$: un cambio relativo de $0{,}71$, unas $20\,000$ veces más grande. Con $M_s$, en cambio, $\kappa=3$: ninguna perturbación se amplifica más de tres veces.

Como regla práctica, al resolver con $\kappa\approx10^{k}$ se pierden unas $k$ cifras decimales de precisión. La matriz de Hilbert de $5\times5$ ($h_{ij}=1/(i+j-1)$), un caso típico, tiene $\kappa\approx4{,}8\cdot10^5$. Una interpretación más: por Eckart-Young con $k=n-1$, la matriz singular más cercana a $A$ está a distancia relativa $\sigma_n/\sigma_1=1/\kappa$: un $\kappa$ enorme dice que $A$ está a un pelo de no ser invertible.

Hay una consecuencia práctica de gran peso. Como $A^{\mathsf T}A$ tiene autovalores $\sigma_i^2$, su número de condición es $\kappa(A^{\mathsf T}A)=\kappa(A)^2$. Para la matriz casi singular del ejemplo, $\kappa(A)\approx4\cdot10^4$ pero $\kappa(A^{\mathsf T}A)\approx1{,}6\cdot10^9$. Por eso resolver mínimos cuadrados formando $A^{\mathsf T}A$ (las ecuaciones normales) pierde el doble de cifras que trabajar sobre $A$ con una factorización o con la propia SVD, y por eso el software serio evita calcular $A^{\mathsf T}A$ cuando $\kappa$ es grande. Lo mismo vale para las componentes principales: es mejor tomar la SVD de $X_c$ que los autovalores de $X_c^{\mathsf T}X_c$.

*Diagrama: **Aplastar la elipse.** A la izquierda, $\kappa=2$: elipse casi redonda, y un cambio pequeño en $\mathbf b$ mueve poco la solución. A la derecha, $\kappa=40$: elipse muy aplastada, y la misma perturbación de $\mathbf b$ cambia mucho a $\mathbf x$ si va en la dirección de $\mathbf u_n$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#12-diagrama-8))

> **Laboratorio interactivo: Número de condición: aplasta la elipse y mira cómo un cambio pequeño en b mueve mucho la solución de Ax = b**
>
> Elige una matriz $2\times2$. A la izquierda, el plano de $\mathbf x$ con el círculo; a la derecha, el plano de $\mathbf b$ con la elipse imagen. Arrastra $\mathbf b$ y gira la dirección de la perturbación: la lectura compara el cambio relativo de $\mathbf b$ con el de $\mathbf x$ y con la cota $\kappa$.
>
> Arrastra b (punto naranja de la derecha) dentro del plano de datos. El dato perturbado b + δb (rosa) cambia a x + δx a la izquierda. La lectura compara el cambio relativo de b con el de x y con la cota κ.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#12-lab-5

## Componentes principales como aplicación (su estudio estadístico está en Análisis multivariante)

Una tabla de datos tiene $N$ filas (observaciones) y $p$ columnas (variables): cada observación es un punto de $\mathbb R^p$ (la nube del curso son cinco puntos de $\mathbb R^2$ si se miran estudio y nota, o de $\mathbb R^3$ con las tres medidas) y cada columna es un vector de $\mathbb R^N$ (aquí $\mathbb R^5$). Si se restan las medias a cada columna, se obtiene la **matriz de datos centrada** $X_c\in M_{N\times p}$. Su SVD, $X_c=U\Sigma V^{\mathsf T}$, es el **análisis de componentes principales** (*principal component analysis*, PCA): las columnas $\mathbf v_i$ de $V$ son las **direcciones principales** (*principal components*, y $\mathbf v_1$ es la «primera componente principal», PC1), los números $\sigma_i^2/(N-1)$ son las varianzas a lo largo de ellas, y las columnas $\sigma_i\mathbf u_i=X_c\mathbf v_i$ son las coordenadas («puntuaciones») de cada observación en la nueva base.

**Proposición 12.17** (componentes principales y la SVD). Con $S=X_c^{\mathsf T}X_c=V\Sigma^{\mathsf T}\Sigma V^{\mathsf T}$: (a) la dirección unitaria que maximiza la varianza de las proyecciones es $\mathbf v_1$, y esa varianza máxima es $\sigma_1^2/(N-1)$; (b) la mejor aproximación de rango $k$ de $X_c$ es la proyección de los datos sobre $\operatorname{gen}\{\mathbf v_1,\dots,\mathbf v_k\}$; (c) la fracción de la variación total que explican las $k$ primeras componentes es $(\sigma_1^2+\cdots+\sigma_k^2)/(\sigma_1^2+\cdots+\sigma_r^2)$.

**Demostración · [Proposición 12.17](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#c12-pca).** (a) La varianza de las proyecciones sobre $\mathbf u$ unitario es $\tfrac1{N-1}\lVert X_c\mathbf u\rVert^2=\tfrac1{N-1}\mathbf u^{\mathsf T}S\mathbf u$, y su máximo es el mayor autovalor de $S$, en su autovector ([Teorema 11.22](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#c11-rayleigh-extremos)). (b) Es [Teorema 12.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#c12-eckart-young) (y su versión de Frobenius, [Observación 12.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#c12-ey-frobenius)), porque $X_cV_kV_k^{\mathsf T}=U_k\Sigma_kV_k^{\mathsf T}=(X_c)_k$. (c) Es $\lVert X_c\rVert_F^2=\sum\sigma_i^2=\operatorname{tr}S$, la variación total, repartida entre los términos. $\blacksquare$

∎

**Ejemplo 12.18** (la nube de cinco personas). En el plano (estudio, nota), los ejes y el $96\,\%$ ya salieron en el [Ejemplo 9.21](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-ej-nube); lo que agrega la SVD es que los valores singulares de $X_c$ son $\sigma=\sqrt\lambda\approx8{,}434$ y $1{,}693$ (de $\lambda\approx71{,}13$ y $2{,}87$), y que las varianzas a lo largo de los ejes son $\sigma_i^2/(N-1)=\lambda_i/4$. Con las tres variables (estudio, sueño, nota), los autovalores de $X_c^{\mathsf T}X_c$ son $\approx73{,}50;\ 10{,}20;\ 0{,}30$ (suman $84$) y $\sigma\approx8{,}573;\ 3{,}194;\ 0{,}547$: la primera componente explica el $87{,}5\,\%$ y las dos primeras, el $99{,}6\,\%$, así que casi todo el comportamiento de las cinco personas cabe en un plano de $\mathbb R^3$. La primera componente es $\approx(0{,}732;\,-0{,}190;\,0{,}654)$ (salvo el signo): mucho estudio y nota alta, y un poco menos de sueño.

*Diagrama: **Quedarse con la primera componente.** A la izquierda, las cinco personas centradas (estudio, nota) y su proyección sobre la recta de PC1, la primera componente principal: esa nube proyectada es la aproximación de rango 1 de $X_c$ ([Ejemplo 12.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#c12-ej-ey-nube)), y lo descartado suma $\sigma_2\approx1{,}693$. A la derecha, con las tres variables, la parte de la variación que explica cada componente: de la primera a la tercera, con sus rótulos.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#12-diagrama-9))

Lo que falta para usar esto en estadística (centrar o estandarizar, cuántas componentes quedarse, cómo interpretarlas, contrastes) es el tema de [Análisis multivariante](https://aaramirez.github.io/mate-multivariante/temario.html).

Dos observaciones para leer los resultados. Primero, el orden de los $\sigma_i$ es un orden de **importancia** solo si las variables están en unidades comparables: si una se mide en miles y otra en unidades, la primera componente la seguirá a ella sin que eso diga nada; por eso se suele estandarizar. Segundo, el signo de cada $\mathbf v_i$ es arbitrario (si $(\mathbf u_i,\mathbf v_i)$ sirve, $(-\mathbf u_i,-\mathbf v_i)$ también): lo que tiene sentido es la recta que genera, no el sentido en que la dibuja el programa.

> **En la práctica.** **Recomendadores, texto y datos.** La idea de «quedarse con los mayores estiramientos» está detrás de muchos sistemas de recomendación: una tabla de usuarios por películas (con muchos huecos) se aproxima por el producto de dos matrices delgadas, y cada película y cada usuario quedan descritos por unas pocas coordenadas. En el concurso Netflix Prize (2006-2009) las variantes de factorización de matrices fueron de las técnicas centrales (Koren, Bell y Volinsky, 2009). Con datos completos, la SVD truncada es la herramienta clásica: scikit-learn ofrece `TruncatedSVD` (la base del análisis semántico latente de textos) y `PCA` (el análisis de componentes principales, que centra los datos y calcula una SVD por dentro), y `numpy.linalg.svd` y `scipy.sparse.linalg.svds` son las funciones de más bajo nivel. Una aclaración: los formatos de imagen como JPEG (*Joint Photographic Experts Group*) no comprimen con la SVD, sino con la transformada de coseno discreta; la SVD de la práctica es una ilustración del teorema, no el estándar.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Halla los valores singulares de $D=\begin{pmatrix}3&0\\0&-2\end{pmatrix}$ y una SVD. ¿Qué relación tienen con los autovalores?

**Pista.** $D^{\mathsf T}D$ es diagonal. Los signos negativos se pueden esconder en $U$.

**Solución.** $D^{\mathsf T}D=\operatorname{diag}(9,4)$: $\sigma_1=3$, $\sigma_2=2$. Con $V=I$, $\mathbf u_1=\mathbf e_1$ y $\mathbf u_2=-\mathbf e_2$ (de $D\mathbf e_2=-2\mathbf e_2=2(-\mathbf e_2)$), queda $D=U\Sigma V^{\mathsf T}$ con $U=\operatorname{diag}(1,-1)$. Los autovalores son $3$ y $-2$: $\sigma_i=\lvert\lambda_i\rvert$.

**Ejercicio 12.2** ★☆☆. Halla los valores singulares y el rango de $A=\begin{pmatrix}1&1\\1&1\\0&0\end{pmatrix}$ y escribe $A=\sigma_1\mathbf u_1\mathbf v_1^{\mathsf T}$.

**Pista.** $A^{\mathsf T}A=\begin{pmatrix}2&2\\2&2\end{pmatrix}$.

**Solución.** Autovalores de $A^{\mathsf T}A$: $4$ y $0$, así que $\sigma_1=2$, $\sigma_2=0$ y el rango es $1$. Con $\mathbf v_1=\tfrac1{\sqrt2}(1,1)$ y $A\mathbf v_1=\sqrt2\,(1,1,0)$, queda $\mathbf u_1=\tfrac1{\sqrt2}(1,1,0)$. Entonces $2\,\mathbf u_1\mathbf v_1^{\mathsf T}=2\cdot\tfrac12\begin{pmatrix}1&1\\1&1\\0&0\end{pmatrix}=A$.

**Ejercicio 12.3** ★★☆. Halla los valores singulares de la cizalla $S_h=\begin{pmatrix}1&1\\0&1\end{pmatrix}$ y su número de condición. Comprueba que su producto es $\lvert\det S_h\rvert$.

**Pista.** $S_h^{\mathsf T}S_h=\begin{pmatrix}1&1\\1&2\end{pmatrix}$, con traza $3$ y determinante $1$.

**Solución.** $\lambda^2-3\lambda+1=0$ da $\lambda=\tfrac{3\pm\sqrt5}2$, y $\sigma=\sqrt\lambda=\tfrac{1\pm\sqrt5}2$ en valor absoluto: $\sigma_1=\tfrac{1+\sqrt5}2\approx1{,}618$ (la razón áurea) y $\sigma_2=\tfrac{\sqrt5-1}2\approx0{,}618$. Su producto es $\tfrac{5-1}4=1=\det S_h$ y $\kappa=\sigma_1/\sigma_2=\tfrac{3+\sqrt5}2\approx2{,}618$. (Aunque no sea diagonalizable, la cizalla sí tiene SVD.)

**Ejercicio 12.4** ★★☆. Demuestra que $\lVert A\rVert_F^2=\sigma_1^2+\cdots+\sigma_r^2$ y deduce $\lVert A\rVert_2\le\lVert A\rVert_F\le\sqrt r\,\lVert A\rVert_2$.

**Pista.** $\lVert A\rVert_F^2$ es la suma de los cuadrados de todas las entradas, es decir, $\operatorname{tr}(A^{\mathsf T}A)$. Usa que la traza es la suma de los autovalores.

**Solución.** $\sum_{i,j}a_{ij}^2=\operatorname{tr}(A^{\mathsf T}A)=\sum\lambda_i=\sum\sigma_i^2$. Como $\sigma_1^2\le\sum\sigma_i^2\le r\sigma_1^2$, sacando raíz sale la doble desigualdad.

**Ejercicio 12.5** ★★☆. Halla la mejor aproximación de rango 1 de $\begin{pmatrix}3&0\\4&5\end{pmatrix}$ en norma espectral y su error, y comprueba con las entradas.

**Pista.** Usa $A_1=\sigma_1\mathbf u_1\mathbf v_1^{\mathsf T}$ con los datos del [Ejemplo 12.3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#c12-ej-ms).

**Solución.** $A_1=\tfrac32\begin{pmatrix}1&1\\3&3\end{pmatrix}$ y el error es $\sigma_2=\sqrt5\approx2{,}236$. La diferencia $\begin{pmatrix}\tfrac32&-\tfrac32\\-\tfrac12&\tfrac12\end{pmatrix}$ tiene Frobenius $\sqrt5$, y su norma espectral también, porque tiene rango 1.

**Ejercicio 12.6** ★★☆. Si $A$ es invertible con valores singulares $\sigma_1\ge\cdots\ge\sigma_n$, ¿cuáles son los de $A^{-1}$, los de $A^{\mathsf T}$ y los de $cA$ ($c\ne0$)?

**Pista.** Escribe cada una con la SVD $A=U\Sigma V^{\mathsf T}$.

**Solución.** $A^{-1}=V\Sigma^{-1}U^{\mathsf T}$: valores $1/\sigma_n\ge\cdots\ge1/\sigma_1$. $A^{\mathsf T}=V\Sigma U^{\mathsf T}$: los mismos $\sigma_i$. $cA=U(\lvert c\rvert\Sigma)(\operatorname{sgn}(c)V)^{\mathsf T}$: los valores son $\lvert c\rvert\sigma_i$. De aquí $\kappa(A^{-1})=\kappa(A)$ y $\kappa(cA)=\kappa(A)$: el número de condición no depende de las unidades.

**Ejercicio 12.7** ★★★. Demuestra que $\kappa(A)\ge1$, y que $\kappa(A)=1$ si y solo si $A$ es un múltiplo no nulo de una matriz ortogonal.

**Pista.** Si $\sigma_1=\sigma_n$, todos los $\sigma_i$ son iguales. Mira $A=U\Sigma V^{\mathsf T}$ con $\Sigma=\sigma I$.

**Solución.** $\sigma_1\ge\sigma_n>0$ da $\kappa\ge1$. Si $\kappa=1$, $\Sigma=\sigma I$ y $A=\sigma UV^{\mathsf T}$, con $UV^{\mathsf T}$ ortogonal. Recíprocamente, si $A=cQ$ con $Q$ ortogonal, $A^{\mathsf T}A=c^2I$ y todos los $\sigma_i=\lvert c\rvert$.

**Ejercicio 12.8** ★★★. ¿Cuál es la matriz singular más cercana (en norma espectral) a $A=\operatorname{diag}(5,2)$ y a qué distancia está? Relaciona la distancia relativa con $\kappa(A)$.

**Pista.** Una matriz singular de $2\times2$ tiene rango $\le1$: aplica Eckart-Young con $k=1$.

**Solución.** La mejor de rango $\le1$ es $A_1=\operatorname{diag}(5,0)$, a distancia $\sigma_2=2$. La distancia relativa es $2/5=1/\kappa$, porque $\kappa=5/2$.

## Con la IA

### Prompt para la IA: Calcular una SVD a mano y revisarla

```
Te paso una matriz $2\times2$ o $3\times2$ y mi SVD calculada a mano (valores singulares, $V$ y $U$). Pídeme comprobar tres cosas, una por una: que $V$ y $U$ tienen columnas ortonormales, que $A\mathbf v_i=\sigma_i\mathbf u_i$ y que la suma $\sum\sigma_i\mathbf u_i\mathbf v_i^{\mathsf T}$ da $A$. No me des la respuesta: dime cuál de las tres falla.
```

### Prompt para la IA: Cuántos valores singulares conservar

```
Dame una lista de valores singulares de una matriz de datos y pídeme que decida cuántos conservar. Haz que justifique mi elección con el porcentaje de la suma de cuadrados que se explica, y con lo que se pierde (el error es el primer valor descartado). Después cambia los números para que haya un codo muy marcado y otro difuso.
```

## La idea clave

Toda matriz rota, estira por ejes y vuelve a rotar: $A=U\Sigma V^{\mathsf T}$, con los estiramientos $\sigma_i$ como raíces de los autovalores de $A^{\mathsf T}A$. Quedarse con los mayores estiramientos da la mejor aproximación de rango bajo, con error igual al primer valor descartado.

## Pruébate

### Pruébate

- **¿De dónde salen los valores singulares de $A$?**
  Respuesta: De las raíces cuadradas de los autovalores de $A^{\mathsf T}A$, que son no negativos porque $A^{\mathsf T}A$ es semidefinida positiva.
- **¿Qué hace cada factor de $A=U\Sigma V^{\mathsf T}$?**
  Respuesta: $V^{\mathsf T}$ gira (o refleja), $\Sigma$ estira cada eje por su $\sigma_i$ y $U$ gira otra vez.
- **¿Qué forma tiene la imagen del círculo unitario por una matriz invertible?**
  Respuesta: Una elipse con semiejes $\sigma_1$ y $\sigma_2$ en las direcciones $\mathbf u_1$ y $\mathbf u_2$.
- **¿Qué da la SVD sobre los subespacios fundamentales?**
  Respuesta: Las primeras $r$ columnas de $U$ forman una base de $\operatorname{Col}(A)$ y las últimas $n-r$ de $V$, una base de $\operatorname{Nu}(A)$; el resto completa $\operatorname{Nu}(A^{\mathsf T})$ y $\operatorname{Fil}(A)$.
- **¿Cuál es el error de la mejor aproximación de rango $k$ en norma espectral?**
  Respuesta: $\sigma_{k+1}$, el primer valor singular que se descarta.
- **¿Qué mide el número de condición y qué pasa si es muy grande?**
  Respuesta: Cuánto se puede amplificar un error relativo de $\mathbf b$ al resolver $A\mathbf x=\mathbf b$; si es enorme, la matriz está casi singular y la solución es inestable.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se demuestra la parte de Frobenius del teorema de Eckart-Young y qué es la desigualdad de Weyl para valores singulares?
   Pista: busca «Eckart-Young theorem Frobenius proof Weyl inequality singular values».
2. ¿Qué es una SVD aleatorizada y por qué sirve cuando la matriz es enorme?
   Pista: busca «randomized SVD Halko Martinsson Tropp».
3. ¿Qué son los ángulos principales entre dos subespacios y cómo se calculan con una SVD?
   Pista: busca «principal angles between subspaces SVD Björck Golub».
4. ¿Cómo se completa una tabla de usuarios y películas con huecos (*matrix completion*) y por qué sirve la norma nuclear?
   Pista: busca «matrix completion nuclear norm Candès Recht».
5. ¿Qué es la regularización por SVD truncada en problemas mal condicionados?
   Pista: busca «truncated SVD regularization ill-posed problems».

## Para saber más

### Para saber más

- [Singular value decomposition](https://en.wikipedia.org/wiki/Singular_value_decomposition) · la descomposición, su historia y sus aplicaciones, en inglés
- [Low-rank approximation](https://en.wikipedia.org/wiki/Low-rank_approximation) · el teorema de Eckart-Young y sus variantes, en inglés
- [Condition number](https://en.wikipedia.org/wiki/Condition_number) · sensibilidad de un sistema, en inglés
- [Principal component analysis](https://en.wikipedia.org/wiki/Principal_component_analysis) · la relación con la SVD, en inglés
- [numpy.linalg.svd](https://numpy.org/doc/stable/reference/generated/numpy.linalg.svd.html) · la función de la práctica, en inglés
- [TruncatedSVD de scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.TruncatedSVD.html) · la SVD truncada para matrices grandes, en inglés
