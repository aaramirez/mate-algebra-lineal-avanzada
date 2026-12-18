---
titulo: "Formas cuadráticas: clasificación y optimización"
curso: "Álgebra lineal avanzada"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Formas cuadráticas: clasificación y optimización

*Una fórmula donde todo es de grado dos, como la energía de un resorte, la distancia al cuadrado o la varianza de una cartera, describe una superficie: a veces un cuenco, a veces una silla de montar. Este capítulo enseña a reconocer cuál es sin dibujarla (basta mirar el signo de los autovalores), a derivar estas fórmulas con una sola regla y a encontrar su valor más grande y más pequeño sobre la esfera: ahí aparecen los autovectores otra vez.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Forma cuadrática y su matriz simétrica

Una pelota en un cuenco, una pelota en una silla de montar: las dos superficies se escriben con la misma clase de fórmula, $z=ax^2+bxy+cy^2$, en que cada término tiene grado dos. Esa clase de fórmula aparece como la energía de un resorte, como la distancia al cuadrado, como la varianza de una combinación de variables. Las preguntas son siempre las mismas: ¿la cantidad es positiva para todo vector no nulo? ¿Tiene un mínimo? ¿En qué dirección crece más? El [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html) dio la maquinaria (matrices de formas y congruencia); aquí se usa para responderlas.

**Definición 11.1** (forma cuadrática). Una **forma cuadrática** (*quadratic form*) en $\mathbb R^n$ es una función $q\colon\mathbb R^n\to\mathbb R$ de la forma

$$
q(\mathbf x)=\mathbf x^{\mathsf T}A\mathbf x=\sum_{i,j=1}^{n}a_{ij}x_ix_j,\qquad A\in M_n(\mathbb R)\ \text{simétrica}.
$$

La matriz $A$ es la **matriz de la forma**. Es la diagonal $q(\mathbf x)=B(\mathbf x,\mathbf x)$ de la forma bilineal simétrica de matriz $A$ ([Definición 10.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-bilineal)).

En $\mathbb C^n$ se usa la forma hermítica ([Definición 10.16](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-hermitica)); aquí todo es real. La matriz se lee de la fórmula sin hacer cuentas: los coeficientes de los cuadrados van en la diagonal, y el de cada término cruzado se reparte en dos mitades iguales fuera de ella.

*Diagrama: **De la fórmula a la matriz.** En $q=x^2+4xy+y^2-z^2$, los cuadrados $1,1,-1$ van a la diagonal; el término $4xy$ se parte en dos entradas iguales de $2$, una en la posición $(1,2)$ y otra en la $(2,1)$. Como no hay términos $xz$ ni $yz$, el resto son ceros.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#11-diagrama-1))

¿Por qué simétrica? Porque la matriz que da una fórmula no es única si se permite cualquiera, y la simétrica sí lo es.

**Proposición 11.2** (la matriz simétrica es única). Si $A_0\in M_n(\mathbb R)$ es cualquiera, entonces $\mathbf x^{\mathsf T}A_0\mathbf x=\mathbf x^{\mathsf T}A\mathbf x$ con $A=\tfrac12(A_0+A_0^{\mathsf T})$ simétrica. Y si dos matrices simétricas $A,A'$ dan la misma forma, entonces $A=A'$.

**Demostración · [Proposición 11.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#c11-unica).** El número $\mathbf x^{\mathsf T}A_0\mathbf x$ es una matriz de $1\times1$, igual a su transpuesta $\mathbf x^{\mathsf T}A_0^{\mathsf T}\mathbf x$; el promedio de las dos es $\mathbf x^{\mathsf T}A\mathbf x$. Para la unicidad, $C=A-A'$ es simétrica con $\mathbf x^{\mathsf T}C\mathbf x=0$ para todo $\mathbf x$. Con $\mathbf x=\mathbf e_i$ queda $c_{ii}=0$; con $\mathbf x=\mathbf e_i+\mathbf e_j$ queda $c_{ii}+2c_{ij}+c_{jj}=2c_{ij}=0$. Luego $C=O$. $\blacksquare$

∎

**Ejemplo 11.3** (dos matrices, una forma). La matriz $\begin{pmatrix}1&4&0\\0&1&0\\0&0&-1\end{pmatrix}$, que no es simétrica, da $x^2+4xy+y^2-z^2$, la misma forma que $\begin{pmatrix}1&2&0\\2&1&0\\0&0&-1\end{pmatrix}$. La segunda es la que se usa, y es la que la práctica de este capítulo comprueba. Y con $A_1=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ se obtiene $q=2x^2+2xy+2y^2$.

La superficie $z=q(x,y)$ pasa por el origen y su forma depende de $A$: el laboratorio la deja mover.

> **Laboratorio interactivo: La superficie z = xᵀAx: mueve las entradas de A y mira pasar de un cuenco a una silla de montar**
>
> Cambia las tres entradas distintas de una matriz simétrica $2\times2$ (la entrada de fuera de la diagonal se repite). La superficie $z=\mathbf x^{\mathsf T}A\mathbf x$ se dibuja en el espacio; arrástrala para girarla. La lectura da el tipo de superficie, los autovalores y la forma de las curvas de nivel.
>
> Arrastra sobre el dibujo para girar la superficie (o usa el deslizador «Girar la vista»). Las curvas verde y rosa son la superficie sobre las direcciones de los dos autovectores: sube con un autovalor positivo y baja con uno negativo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#11-lab-1

## Representación normal y canónica

Una fórmula como $x^2+4xy+y^2$ tiene un término cruzado que estorba. La idea es elegir nuevos ejes en que ese término desaparezca. Hay dos formas de hacerlo, con dos grados de limpieza.

**Teorema 11.4** (representación canónica y normal). Sea $\mathbf x^{\mathsf T}A\mathbf x$ una forma cuadrática real, con autovalores $\lambda_1,\dots,\lambda_n$ de $A$ (repetidos según su multiplicidad). En este enunciado la forma se escribe así, sin letra propia, porque $p$, $q$ y $z$ son las cantidades de autovalores positivos, negativos y nulos.

- **Forma canónica** (*principal axes form*). Existe una matriz ortogonal $Q$, de columnas autovectores ortonormales de $A$, tal que, si $\mathbf y=Q^{\mathsf T}\mathbf x$ son las coordenadas de $\mathbf x$ en esa base,

$$
\mathbf x^{\mathsf T}A\mathbf x=\lambda_1y_1^2+\cdots+\lambda_ny_n^2.
$$

- **Forma normal** (*normal form*). Existe una base en que, con coordenadas $u_1,\dots,u_n$,

$$
\mathbf x^{\mathsf T}A\mathbf x=u_1^2+\cdots+u_p^2-u_{p+1}^2-\cdots-u_{p+q}^2.
$$

La terna $(p,q,z)$ es la inercia de la forma y no depende de la base ([Teorema 10.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-sylvester)).

**Demostración · [Teorema 11.4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#c11-normal).** La primera parte es el teorema de los ejes principales ([Teorema 9.19](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-ejes)), que ya hizo ese cambio de variables. Para la segunda, se cambia de escala: $u_i=\sqrt{\lvert\lambda_i\rvert}\,y_i$ si $\lambda_i\ne0$, con lo que cada término $\lambda_iy_i^2$ pasa a ser $\pm u_i^2$; los términos con $\lambda_i=0$ no aparecen. La invarianza de $(p,q,z)$ es la ley de inercia de Sylvester. $\blacksquare$

∎

**Ejemplo 11.5** (la forma de referencia). La forma $x^2+4xy+y^2-z^2$ ya se enderezó en [Ejemplo 9.20](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-ej-cuadrica): autovalores $3,-1,-1$ y, en los ejes principales, $3u^2-v^2-w^2$. Esa es la forma canónica. Con el cambio de escala $s=\sqrt3\,u$ queda $s^2-v^2-w^2$, la forma normal: inercia $(1,2,0)$, rango $3$ y signatura $p-q=-1$.

**Ejemplo 11.6** (una forma con un autovalor nulo). La forma $x^2+2xy+2yz-z^2$ tiene matriz $\begin{pmatrix}1&1&0\\1&0&1\\0&1&-1\end{pmatrix}$, de determinante $0$ y traza $0$. Sus autovalores son $-\sqrt3,\ 0,\ \sqrt3$, así que la inercia es $(1,1,1)$: un signo positivo, uno negativo y un cero. El cero dice que hay una dirección en la que $q$ no cambia nunca, el núcleo de la matriz: $\mathbf x=(1,-1,-1)$ cumple $A\mathbf x=\mathbf 0$. El rango es $p+q=2$ y la **signatura** (*signature*), $p-q$, vale $0$. Como hay valores de los dos signos (en $\mathbf e_1$ vale $1$ y en $\mathbf e_3$ vale $-1$), la forma es indefinida aunque sea singular.

*Diagrama: **Dos grados de limpieza.** De la fórmula con términos cruzados se llega a la forma canónica con una base ortonormal de autovectores (ejes principales, los números son los autovalores) y de ahí a la forma normal con un cambio de escala (solo quedan los signos).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#11-diagrama-2))

La diferencia importa. La forma canónica conserva la geometría: el cambio es ortogonal, así que no deforma longitudes ni ángulos, y los números $\lambda_i$ dicen cuánto se estira cada eje. La forma normal olvida los números y se queda con los signos: sirve para clasificar, pero un cambio de escala deforma la figura. Es la misma diferencia entre semejanza y congruencia del [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html) ([Teorema 10.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-congruencia)).

## Clasificación: definida, semidefinida e indefinida

La pregunta del cuenco o la silla es la del signo de $q$.

**Definición 11.7** (clasificación de una forma). Una forma cuadrática $q$ (y su matriz simétrica $A$) es:

- **definida positiva** (*positive definite*) si $q(\mathbf x)>0$ para todo $\mathbf x\ne\mathbf 0$; se escribe $A\succ0$ y se lee «$A$ es definida positiva»;
- **semidefinida positiva** (*positive semidefinite*) si $q(\mathbf x)\ge0$ para todo $\mathbf x$ (las definidas también lo son; el árbol de abajo llama «semidefinida» solo a la que no es definida); se escribe $A\succeq0$;
- **definida negativa** (*negative definite*) y **semidefinida negativa** (*negative semidefinite*) si se cumple lo mismo con los signos invertidos ($A\prec0$ y $A\preceq0$);
- **indefinida** (*indefinite*) si toma valores positivos y negativos.

**Proposición 11.8** (clasificar con la inercia). Sea $\mathbf x^{\mathsf T}A\mathbf x$ una forma de inercia $(p,q,z)$ con $n=p+q+z$ (aquí $q$ cuenta autovalores negativos, y la forma no lleva letra). Es definida positiva si y solo si $p=n$; semidefinida positiva si y solo si $q=0$; definida negativa si y solo si $q=n$; semidefinida negativa si y solo si $p=0$; indefinida si y solo si $p\ge1$ y $q\ge1$.

**Demostración · [Proposición 11.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#c11-clasifica-inercia).** En la forma canónica $\mathbf x^{\mathsf T}A\mathbf x=\sum\lambda_iy_i^2$ y $\mathbf y\ne\mathbf 0$ si y solo si $\mathbf x\ne\mathbf 0$. Si todos los $\lambda_i>0$, la suma es positiva para $\mathbf y\ne\mathbf 0$; si algún $\lambda_i\le0$, el autovector unitario $\mathbf v_i$ de $\lambda_i$ da $\mathbf v_i^{\mathsf T}A\mathbf v_i=\lambda_i\le0$. Con $\lambda_i\ge0$ para todo $i$ la suma no baja de cero, y si hay un $\lambda_i<0$, la forma en $\mathbf v_i$ es negativa. Los otros casos son simétricos. $\blacksquare$

∎

**Ejemplo 11.9** (la clasificación vista como curvas de nivel). Las curvas de nivel $q(x,y)=1$ son cónicas, y su tipo lo decide la inercia. Para $A_1$, $2x^2+2xy+2y^2=1$ en los ejes principales es $3u^2+v^2=1$, una **elipse** de semiejes $1/\sqrt3\approx0{,}577$ y $1$: el semieje corto está sobre el autovector del autovalor mayor, porque ahí $q$ crece más deprisa. Para la forma de referencia restringida a $z=0$, $x^2+4xy+y^2=1$ se convierte en $3u^2-v^2=1$, una **hipérbola**. En el caso semidefinido, $x^2-2xy+y^2=(x-y)^2=1$ son dos rectas paralelas, $x-y=\pm1$. Es la clasificación de las cónicas del capítulo [Ecuación de segundo grado](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html) de Geometría, con una prueba única en cualquier dimensión: en $\mathbb R^3$ las superficies $q=1$ son elipsoides, hiperboloides o cilindros según los signos, como en [Teorema 9.19](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html#c09-ejes) y su diagrama de curvas y superficies en el [capítulo 9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html).

**Ejemplo 11.10** (un cuenco, una silla y un canal). La simétrica $A_1=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ tiene autovalores $3$ y $1$: definida positiva. La **silla** $\begin{pmatrix}1&2\\2&1\end{pmatrix}$ tiene $3$ y $-1$: indefinida, con $q(1,1)=6>0$ y $q(1,-1)=-2<0$. Y $\begin{pmatrix}1&-1\\-1&1\end{pmatrix}$ da $q=(x-y)^2$, con autovalores $2$ y $0$: semidefinida positiva, nula sobre toda la recta $y=x$.

Un error común es mirar solo los ejes. La forma $x^2+4xy+y^2$ vale $1$ en $(1,0)$ y en $(0,1)$, y sin embargo $q(1,-1)=-2$: es indefinida. El signo de los términos cuadrados no decide; decide la matriz completa.

*Diagrama: **Cuatro tipos y sus curvas de nivel.** Arriba, la superficie $z=q(x,y)$; abajo, las curvas $q=c$. Definida positiva: cuenco y elipses. Semidefinida: canal y rectas paralelas. Indefinida: silla e hipérbolas. Definida negativa: la copa invertida del cuenco.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#11-diagrama-3))

## Criterios: autovalores y menores principales

Calcular autovalores de una matriz grande es caro, y a veces basta saber su signo. Hay dos pruebas.

**Definición 11.11** (menores principales). El **menor principal** (*leading principal minor*) de orden $k$ de $A$ es $\Delta_k=\det A_k$, donde $A_k$ es la submatriz de las primeras $k$ filas y las primeras $k$ columnas.

**Teorema 11.12** (criterio de autovalores y de Sylvester). Sea $A\in M_n(\mathbb R)$ simétrica.

- (a) $A\succ0$ si y solo si todos sus autovalores son positivos; $A\succeq0$ si y solo si son no negativos; $A$ es indefinida si y solo si hay autovalores de los dos signos.
- (b) (**criterio de Sylvester**, *Sylvester's criterion*) $A\succ0$ si y solo si $\Delta_1>0,\Delta_2>0,\dots,\Delta_n>0$. Y $A\prec0$ si y solo si los signos alternan: $(-1)^k\Delta_k>0$ para todo $k$.

**Demostración · [Teorema 11.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#c11-criterios).** (a) Es la [Proposición 11.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#c11-clasifica-inercia) con la forma canónica. (b) Si $A\succ0$, la restricción de $q$ al subespacio $W_k=\operatorname{gen}\{\mathbf e_1,\dots,\mathbf e_k\}$ es la forma de matriz $A_k$, también definida positiva; sus autovalores son positivos, y su producto es $\Delta_k>0$. Recíprocamente, por inducción sobre $n$ (con $n=1$ evidente) supón $\Delta_1,\dots,\Delta_n>0$. Los primeros $n-1$ menores son los de $A_{n-1}$, que por hipótesis de inducción es definida positiva: $q>0$ sobre $W_{n-1}\setminus\{\mathbf 0\}$. Si $A$ tuviera dos autovalores $\lambda_i,\lambda_j\le0$ con autovectores ortonormales $\mathbf q_i,\mathbf q_j$, sobre $U=\operatorname{gen}\{\mathbf q_i,\mathbf q_j\}$ valdría $q=\lambda_iy_i^2+\lambda_jy_j^2\le0$. Por la fórmula de Grassmann, $\dim(U\cap W_{n-1})\ge2+(n-1)-n=1$, así que hay $\mathbf x\ne\mathbf 0$ en los dos con $q(\mathbf x)>0$ y $q(\mathbf x)\le0$: absurdo. Luego a lo sumo un autovalor es $\le0$. Como $\det A=\Delta_n=\prod\lambda_i>0$, ninguno es $0$, y la cantidad de negativos es par, o sea cero. Para $A\prec0$ se aplica lo anterior a $-A$, cuyos menores son $(-1)^k\Delta_k$. $\blacksquare$

∎

Para una matriz $\begin{pmatrix}a&b\\b&c\end{pmatrix}$ la regla se reduce a $a>0$ y $ac-b^2>0$.

**Ejemplo 11.13** (la definida positiva H y la forma de referencia). Con $H=\begin{pmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{pmatrix}$: $\Delta_1=2$, $\Delta_2=3$, $\Delta_3=4$, todos positivos, así que $H\succ0$; sus autovalores son $2-\sqrt2\approx0{,}586$, $2$ y $2+\sqrt2\approx3{,}414$, y su producto es $4$. En cambio, para $\begin{pmatrix}1&2&0\\2&1&0\\0&0&-1\end{pmatrix}$ salen $\Delta_1=1$, $\Delta_2=-3$ y $\Delta_3=3$: no es definida positiva ni negativa; como $q(\mathbf e_1)=1$ y $q(\mathbf e_3)=-1$, es indefinida.

*Diagrama: **¿Qué tipo de forma es?** Árbol de decisión sobre los autovalores: todos positivos, definida positiva; todos no negativos con alguno nulo, semidefinida; todos negativos, definida negativa; de los dos signos, indefinida. Al lado, el atajo con los menores principales.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#11-diagrama-4))

*Diagrama: **Los menores anidados.** Para $H$, los cuadrados encajados de $1\times1$, $2\times2$ y $3\times3$ en la esquina superior izquierda, con sus determinantes $2$, $3$ y $4$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#11-diagrama-5))

**Observación 11.14** (la semidefinida y los dos Sylvester). Con los menores principales **de arriba a la izquierda** solo se decide el caso definido. Para la semidefinida no basta que $\Delta_k\ge0$: en $\operatorname{diag}(0,-1)$ salen $\Delta_1=\Delta_2=0$ y sin embargo $q=-y^2$ no es semidefinida positiva. Se necesitan **todos** los menores principales (los de cualquier subconjunto de filas y columnas) no negativos. No se confunda el criterio de Sylvester, que mira los signos de los menores, con la ley de inercia de Sylvester, que dice que los signos de una diagonalización no dependen de la base ([Teorema 10.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-sylvester)).

> **Laboratorio interactivo: Menores principales: mueve las entradas de una 3×3 simétrica y mira los signos de los tres menores clasificarla, junto a sus autovalores**
>
> Cambia las seis entradas distintas de una matriz simétrica $3\times3$. Los menores $\Delta_1,\Delta_2,\Delta_3$ se calculan con enteros exactos, y los autovalores con el método de Jacobi. La lectura compara las dos pruebas: siempre llegan a la misma clasificación cuando la matriz es definida.
>
> Las entradas debajo de la diagonal se copian de las de arriba (la matriz es simétrica). Los menores son los determinantes de las esquinas superiores izquierdas de 1×1, 2×2 y 3×3.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#11-lab-3

En la práctica, para matrices grandes se prueba otra cosa: intentar la factorización de Cholesky ($A=LL^{\mathsf T}$ con $L$ triangular y diagonal positiva), que solo existe si $A\succ0$. Es más rápida que calcular autovalores y es lo que hacen las bibliotecas.

**Ejemplo 11.15** (completar cuadrados en H). Los pivotes de $H$ que dio la eliminación simétrica en [Ejemplo 10.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-ej-h) salen aquí de los menores: $\Delta_1=2$ y los cocientes $\Delta_2/\Delta_1=\tfrac32$ y $\Delta_3/\Delta_2=\tfrac43$. En la forma $2x^2-2xy+2y^2-2yz+2z^2$, completar un cuadrado por variable da $2\bigl(x-\tfrac y2\bigr)^2+\tfrac32\bigl(y-\tfrac23z\bigr)^2+\tfrac43z^2$, con esos pivotes como coeficientes. Que los menores sean todos positivos equivale a que todos los pivotes lo sean, y entonces la forma es una suma de cuadrados con coeficientes positivos: es definida positiva. Los autovalores darían los mismos signos, pero con otros coeficientes ([Teorema 10.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-sylvester)).

## Matrices de Gram y de proyección: siempre semidefinidas positivas

Hay una familia grande de matrices que nunca necesita pruebas, porque son semidefinidas por construcción.

**Teorema 11.16** (la matriz de Gram es semidefinida). Sea $X\in M_{m\times n}(\mathbb R)$. La **matriz de Gram** (*Gram matrix*) $G=X^{\mathsf T}X$ es simétrica y semidefinida positiva, con $\mathbf x^{\mathsf T}G\mathbf x=\lVert X\mathbf x\rVert^2$. Además $\operatorname{Nu}(G)=\operatorname{Nu}(X)$, así que $G\succ0$ si y solo si las columnas de $X$ son linealmente independientes. Lo mismo vale para $XX^{\mathsf T}$.

**Demostración · [Teorema 11.16](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#c11-gram).** $\mathbf x^{\mathsf T}X^{\mathsf T}X\mathbf x=(X\mathbf x)^{\mathsf T}(X\mathbf x)=\lVert X\mathbf x\rVert^2\ge0$. Si $X\mathbf x=\mathbf 0$ entonces $G\mathbf x=\mathbf 0$; y si $G\mathbf x=\mathbf 0$, entonces $0=\mathbf x^{\mathsf T}G\mathbf x=\lVert X\mathbf x\rVert^2$, luego $X\mathbf x=\mathbf 0$. Y $G\succ0$ significa que $\mathbf x^{\mathsf T}G\mathbf x=0$ solo ocurre con $\mathbf x=\mathbf 0$, es decir, que $\operatorname{Nu}(X)=\{\mathbf 0\}$. $\blacksquare$

∎

El recíproco es cierto: toda semidefinida es de Gram. Si $A\succeq0$, entonces $A=Q\Lambda Q^{\mathsf T}=B^{\mathsf T}B$ con $B=\Lambda^{1/2}Q^{\mathsf T}$, donde $\Lambda^{1/2}$ tiene en la diagonal las raíces $\sqrt{\lambda_i}$ (que existen porque $\lambda_i\ge0$). Por eso «semidefinida positiva» y «de la forma $B^{\mathsf T}B$» son lo mismo.

**Ejemplo 11.17** (la nube de datos). Con las columnas centradas de estudio y nota, $X=[\mathbf x_c\ \mathbf y_c]$, la matriz de dispersión $S=X^{\mathsf T}X=\begin{pmatrix}40&34\\34&34\end{pmatrix}$ es de Gram. Sus columnas son independientes, luego $S\succ0$: autovalores $\approx71{,}13$ y $2{,}87$. Con las tres columnas (estudio, sueño, nota) sale una $3\times3$ con autovalores $\approx73{,}50$, $10{,}20$ y $0{,}30$. Una matriz de covarianza siempre es semidefinida: la varianza de cualquier combinación de las variables no puede ser negativa.

La proyección ortogonal también es de Gram: si $P$ es simétrica e idempotente ([Teorema 8.16](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-proyeccion-simetrica)), entonces $P=P^{\mathsf T}P$, y $\mathbf x^{\mathsf T}P\mathbf x=\lVert P\mathbf x\rVert^2\ge0$. Sus autovalores son $1$ (sobre el subespacio) y $0$ (sobre su complemento): para el plano $x+y+z=0$ son $1,1,0$.

*Diagrama: **Cuatro caras de lo mismo.** $A\succeq0$ equivale a $q\ge0$, a autovalores $\ge0$ y a $A=B^{\mathsf T}B$; y $\mathbf x^{\mathsf T}B^{\mathsf T}B\mathbf x$ es la longitud al cuadrado del vector $B\mathbf x$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#11-diagrama-6))

> **Laboratorio interactivo: Gram siempre semidefinida: arrastra las columnas de X y mira que xᵀXᵀXx nunca baja de cero**
>
> Arrastra los dos puntos naranja, las columnas de $X$. Gira un vector unitario $\mathbf x$ y mira $X\mathbf x=\cos\theta\,\mathbf c_1+\operatorname{sen}\theta\,\mathbf c_2$ y su longitud al cuadrado, que es $q(\mathbf x)=\mathbf x^{\mathsf T}X^{\mathsf T}X\mathbf x$. Pon las dos columnas en la misma recta: aparece un vector unitario con $q=0$ y la forma deja de ser definida.
>
> Arrastra los puntos naranja c₁ y c₂ (las columnas de X) y gira el vector unitario x. La curva de la derecha es q(x) = xᵀXᵀXx = ‖Xx‖²: no baja de cero.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#11-lab-4

## Derivadas de formas lineales y cuadráticas respecto de un vector

Para optimizar hay que derivar. El **gradiente** (*gradient*) de $f\colon\mathbb R^n\to\mathbb R$ es el vector columna $\nabla f=\bigl(\tfrac{\partial f}{\partial x_1},\dots,\tfrac{\partial f}{\partial x_n}\bigr)$. Las formas lineales y cuadráticas tienen reglas tan simples como las del cálculo de una variable.

**Proposición 11.18** (gradiente de las formas lineales y cuadráticas). Para $\mathbf a\in\mathbb R^n$ y $A\in M_n(\mathbb R)$ cualquiera,

$$
\nabla(\mathbf a^{\mathsf T}\mathbf x)=\mathbf a,\qquad \nabla(\mathbf x^{\mathsf T}A\mathbf x)=(A+A^{\mathsf T})\mathbf x.
$$

Si $A$ es simétrica, esto es $2A\mathbf x$, y la derivada segunda (la matriz de las derivadas parciales $\partial^2 q/\partial x_i\partial x_j$, el hessiano, *Hessian*) es $2A$.

**Demostración · [Proposición 11.18](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#c11-derivadas).** Para la lineal, $\mathbf a^{\mathsf T}\mathbf x=\sum a_ix_i$ y $\partial/\partial x_k$ da $a_k$. Para la cuadrática, $q=\sum_{i,j}a_{ij}x_ix_j$; la variable $x_k$ aparece en los términos con $i=k$ y en los con $j=k$ (el término $a_{kk}x_k^2$ cuenta en los dos, y su derivada $2a_{kk}x_k$ es la suma de las dos contribuciones). Queda $\partial q/\partial x_k=\sum_ja_{kj}x_j+\sum_ia_{ik}x_i=\bigl(A\mathbf x\bigr)_k+\bigl(A^{\mathsf T}\mathbf x\bigr)_k$. $\blacksquare$

∎

**Ejemplo 11.19** (el gradiente de la forma de referencia). Con $q=x^2+4xy+y^2-z^2$: $\nabla q=(2x+4y,\ 4x+2y,\ -2z)=2A\mathbf x$, como dice la regla. En la matriz no simétrica del ejemplo anterior, $(B+B^{\mathsf T})\mathbf x$ da el mismo vector.

Una consecuencia geométrica: el gradiente es perpendicular a las curvas de nivel. Si $\mathbf x(t)$ recorre una curva con $q$ constante, entonces $0=\tfrac{d}{dt}q(\mathbf x(t))=\nabla q\cdot\mathbf x'(t)$: el gradiente es ortogonal a la tangente. Y apunta hacia donde $q$ sube más deprisa.

*Diagrama: **El campo $2A\mathbf x$.** Para $A_1$, las curvas de nivel son elipses y el gradiente en cada punto es una flecha perpendicular a la elipse que pasa por él, más larga cuanto más lejos del origen. En el origen vale $\mathbf 0$: es el único punto crítico.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#11-diagrama-7))

> **Laboratorio interactivo: El gradiente de xᵀAx: mira el campo 2Ax sobre las curvas de nivel, siempre perpendicular a ellas**
>
> Elige una matriz simétrica $2\times2$ y arrastra el punto naranja. Se dibujan las curvas de nivel de $q$, el campo $2A\mathbf x$ en una cuadrícula y, en el punto, el gradiente y la tangente a su curva de nivel. La lectura calcula el producto escalar entre los dos: siempre $0$.
>
> Arrastra el punto naranja (o usa los deslizadores). La flecha azul gruesa es el gradiente 2Ax, el segmento verde es la tangente a la curva de nivel que pasa por el punto: forman siempre un ángulo recto.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#11-lab-5

Hay un caso que se usa constantemente: la función $f(\mathbf x)=\tfrac12\mathbf x^{\mathsf T}A\mathbf x-\mathbf b^{\mathsf T}\mathbf x$ con $A\succ0$. Su gradiente es $A\mathbf x-\mathbf b$, que se anula solo en $\mathbf x^*=A^{-1}\mathbf b$, y completando el cuadrado,

$$
f(\mathbf x)=\tfrac12(\mathbf x-\mathbf x^*)^{\mathsf T}A(\mathbf x-\mathbf x^*)-\tfrac12\mathbf b^{\mathsf T}\mathbf x^*\ \ge\ -\tfrac12\mathbf b^{\mathsf T}\mathbf x^*.
$$

El mínimo es $\mathbf x^*$ porque el primer sumando no baja de cero y vale cero solo en $\mathbf x^*$. Con $A_1$ y $\mathbf b=(3,3)$: $\mathbf x^*=(1,1)$ y el mínimo vale $-3$. Resolver $A\mathbf x=\mathbf b$ y minimizar $f$ son el mismo problema, y de la misma idea salen las ecuaciones normales de los mínimos cuadrados ([Definición 13.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#c13-normales)). La derivación general de funciones de varias variables es de [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html).

**Ejemplo 11.20** (un mínimo con $\mathbf b$ distinto). Con $A_1$ y $\mathbf b=(3,0)$, el gradiente $A_1\mathbf x-\mathbf b=\mathbf 0$ da $2x+y=3$ y $x+2y=0$, así que $\mathbf x^*=(2,-1)$. El mínimo vale $f(\mathbf x^*)=-\tfrac12\mathbf b^{\mathsf T}\mathbf x^*=-3$, el mismo número que con $\mathbf b=(3,3)$ pero en otro punto: a mano, $f(2,-1)=x^2+xy+y^2-3x=4-2+1-6=-3$.

La fórmula de $f$ explica también por qué el descenso por gradiente (*gradient descent*) funciona. Si se avanza $\mathbf x_{k+1}=\mathbf x_k-\alpha\nabla f(\mathbf x_k)$, el error $\mathbf x_k-\mathbf x^*$ se multiplica por $I-\alpha A$ en cada paso. Esa matriz tiene autovalores $1-\alpha\lambda_i$, y el error se achica si y solo si $0<\alpha<2/\lambda_{\max}$. El mejor paso es $\alpha=2/(\lambda_{\max}+\lambda_{\min})$, con factor de reducción $\dfrac{\lambda_{\max}-\lambda_{\min}}{\lambda_{\max}+\lambda_{\min}}$ por paso. Para $A_1$ ($\lambda=3$ y $1$) es $\alpha=\tfrac12$ y el error se reduce a la mitad en cada paso. Cuanto más desiguales los autovalores (elipses más alargadas), más cerca de $1$ está ese factor y más lento el descenso; es el mismo cociente de extremos que reaparece, con otro nombre, como número de condición en el [Definición 12.14](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#c12-condicion).

## Máximos y mínimos de formas cuadráticas, libres y sobre la esfera: el cociente de Rayleigh

**Sin restricción**, una forma cuadrática no tiene mucho que optimizar: $q(\mathbf 0)=0$ y $q(t\mathbf x)=t^2q(\mathbf x)$, así que si $q$ toma algún valor positivo no tiene máximo (crece sin límite), y si toma alguno negativo no tiene mínimo. Si $A\succ0$, el mínimo es $0$, en el origen. La pregunta interesante exige una restricción: ¿cuánto vale $q$ entre los vectores de longitud $1$?

**Definición 11.21** (cociente de Rayleigh). El **cociente de Rayleigh** (*Rayleigh quotient*) de $A$ simétrica es

$$
R_A(\mathbf x)=\frac{\mathbf x^{\mathsf T}A\mathbf x}{\mathbf x^{\mathsf T}\mathbf x},\qquad \mathbf x\ne\mathbf 0.
$$

Como $R_A(t\mathbf x)=R_A(\mathbf x)$, basta mirar los vectores unitarios, donde $R_A(\mathbf x)=q(\mathbf x)$.

**Teorema 11.22** (los extremos sobre la esfera). Sea $A$ simétrica con autovalores $\lambda_1\ge\lambda_2\ge\cdots\ge\lambda_n$. Entonces para todo $\mathbf x\ne\mathbf 0$,

$$
\lambda_n\le R_A(\mathbf x)\le\lambda_1,
$$

el máximo $\lambda_1$ se alcanza en los autovectores de $\lambda_1$ y el mínimo $\lambda_n$ en los de $\lambda_n$.

La idea es que $R_A$ es un promedio ponderado de los autovalores.

**Demostración · [Teorema 11.22](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#c11-rayleigh-extremos).** Con una base ortonormal de autovectores y $\mathbf y=Q^{\mathsf T}\mathbf x$, $R_A(\mathbf x)=\dfrac{\sum\lambda_iy_i^2}{\sum y_i^2}=\sum_i\lambda_iw_i$, con pesos $w_i=y_i^2/\lVert\mathbf y\rVert^2\ge0$ que suman $1$. Un promedio ponderado está entre el menor y el mayor de los valores. Es igual a $\lambda_1$ solo si todo el peso cae en los $i$ con $\lambda_i=\lambda_1$, es decir, si $\mathbf x$ es un autovector de $\lambda_1$; igual con $\lambda_n$. $\blacksquare$

∎

**Ejemplo 11.23** (el círculo para A₁). Con $\mathbf x=(\cos\theta,\operatorname{sen}\theta)$, $q=2x^2+2xy+2y^2=2+\operatorname{sen}2\theta$, que va de $1$ a $3$: el máximo $3$ en $\theta=\tfrac\pi4$, es decir en $\tfrac1{\sqrt2}(1,1)$, y el mínimo $1$ en $\tfrac1{\sqrt2}(1,-1)$. Los dos son autovectores. Para la nube de datos, entre todas las direcciones unitarias la varianza de la proyección es máxima, $\approx71{,}13/4$, en la dirección $\approx(0{,}738;\,0{,}675)$: el eje largo de la nube.

La misma idea da el segundo autovalor. Si se restringe $\mathbf x$ a los vectores unitarios **ortogonales** a $\mathbf v_1$, el máximo de $R_A$ baja a $\lambda_2$: el promedio ya no puede poner peso en $\mathbf v_1$. Siguiendo así, $\lambda_k$ es el máximo de $R_A$ sobre los vectores ortogonales a $\mathbf v_1,\dots,\mathbf v_{k-1}$. En la nube de datos, $\lambda_2\approx2{,}87$ es la mayor variación que queda en la dirección perpendicular a la primera componente; en el [Proposición 12.17](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html#c12-pca) esto se llama segunda componente principal.

*Diagrama: **Rayleigh sobre el círculo.** La gráfica de $q(\cos\theta,\operatorname{sen}\theta)=2+\operatorname{sen}2\theta$ es una onda entre $1$ y $3$. Los picos caen en los ángulos de los autovectores, y la distancia entre ellos es $90^\circ$ porque los autovectores son ortogonales.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#11-diagrama-8))

> **Laboratorio interactivo: Rayleigh sobre el círculo: recorre los vectores unitarios y mira el máximo y el mínimo de xᵀAx caer en los autovectores**
>
> Gira el vector unitario $\mathbf x$ por el círculo (arrastrándolo o con el deslizador). A la derecha, la gráfica de $q$ contra el ángulo. Activa «mostrar autovectores» para ver que los picos y los valles caen exactamente sobre ellos.
>
> Arrastra el punto naranja sobre el círculo (o usa el deslizador) para recorrer los vectores unitarios. A la derecha, el valor de q = xᵀAx en cada ángulo: el máximo y el mínimo son los autovalores.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#11-lab-2

> **En la práctica.** **Varianza de una cartera.** En finanzas, si $\mathbf w$ reparte el dinero entre varios activos y $\Sigma$ es la matriz de covarianzas de sus rendimientos, el riesgo (la varianza) de la cartera es $\mathbf w^{\mathsf T}\Sigma\mathbf w$: una forma cuadrática. Como $\Sigma$ es de Gram, es semidefinida positiva, y por eso minimizarla con restricciones lineales (que los pesos sumen 1, un rendimiento mínimo) es un problema de optimización cuadrática convexa, con mínimo global. Harry Markowitz lo planteó en 1952 en el artículo *Portfolio Selection* (*The Journal of Finance*). Hoy se resuelve con bibliotecas como CVXPY (que tiene una función `quad_form` para $\mathbf w^{\mathsf T}\Sigma\mathbf w$) y solucionadores como OSQP, hechos para programas cuadráticos convexos.

### Práctica (en la terminal): Derivar una forma cuadrática con SymPy y comprobar el máximo de Rayleigh con NumPy

Vas a pedirle a SymPy el gradiente de $\mathbf x^{\mathsf T}A\mathbf x$ para comprobar la regla de la sección de derivadas (sale $(A+A^{\mathsf T})\mathbf x$, también con una matriz no simétrica), y a probar cien mil vectores unitarios al azar para ver hasta dónde llega $\mathbf x^{\mathsf T}A\mathbf x$. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `formas.py` dentro de `algebra-lineal-avanzada`.

```
"""Formas cuadráticas: la derivada con SymPy y el cociente de Rayleigh con NumPy.

Uso: python formas.py
"""
import numpy as np
import sympy as sp

# --- Parte 1: el gradiente de x^T A x con SymPy ---
x, y, z = sp.symbols("x y z")
v = sp.Matrix([x, y, z])
A = sp.Matrix([[1, 2, 0], [2, 1, 0], [0, 0, -1]])
q = sp.expand((v.T * A * v)[0])
print("q(x, y, z) =", q)

grad = sp.Matrix([sp.diff(q, s) for s in (x, y, z)])
print("gradiente  =", list(grad))
print("2 A x      =", list(2 * A * v))
print("diferencia =", list(sp.simplify(grad - 2 * A * v)))

# Una matriz NO simétrica con la misma forma: el gradiente es (B + B^T) x
B = sp.Matrix([[1, 4, 0], [0, 1, 0], [0, 0, -1]])
qB = sp.expand((v.T * B * v)[0])
gradB = sp.Matrix([sp.diff(qB, s) for s in (x, y, z)])
print("\nB no simétrica, ¿misma forma que A?", sp.simplify(qB - q) == 0)
print("gradiente - (B + B^T) x =", list(sp.simplify(gradB - (B + B.T) * v)))
print("(B + B^T) / 2 =", (B + B.T) / 2)

# --- Parte 2: Rayleigh sobre vectores unitarios al azar ---
An = np.array([[2.0, 1.0], [1.0, 2.0]])
rng = np.random.default_rng(2026)
V = rng.normal(size=(2, 100000))
V /= np.linalg.norm(V, axis=0)            # cada columna es un vector unitario
valores = np.einsum("ij,ij->j", V, An @ V)  # x^T A x para cada columna
autovalores = np.linalg.eigvalsh(An)
print("\nautovalores de A_1:", autovalores)
print("máximo encontrado :", round(float(valores.max()), 5))
print("mínimo encontrado :", round(float(valores.min()), 5))

# Con una matriz 3 x 3 (la nube de datos centrada: estudio, sueño, nota)
S = np.array([[40.0, -12.0, 34.0], [-12.0, 10.0, -5.0], [34.0, -5.0, 34.0]])
W = rng.normal(size=(3, 200000))
W /= np.linalg.norm(W, axis=0)
rayleigh = np.einsum("ij,ij->j", W, S @ W)
print("\nautovalores de S :", np.round(np.linalg.eigvalsh(S), 4))
print("máximo encontrado:", round(float(rayleigh.max()), 4))
print("mínimo encontrado:", round(float(rayleigh.min()), 4))
k = np.argmax(rayleigh)
vec = np.linalg.eigh(S)[1][:, -1]
print("|coseno| entre el mejor vector y el autovector mayor:", round(abs(float(W[:, k] @ vec)), 5))
```

2. Córrelo:

```
# Windows
python formas.py

# macOS y Linux
python3 formas.py
```

En esta máquina, la salida fue (los números al azar dependen de la versión de NumPy, y los últimos decimales pueden cambiar):

```
q(x, y, z) = x**2 + 4*x*y + y**2 - z**2
gradiente  = [2*x + 4*y, 4*x + 2*y, -2*z]
2 A x      = [2*x + 4*y, 4*x + 2*y, -2*z]
diferencia = [0, 0, 0]

B no simétrica, ¿misma forma que A? True
gradiente - (B + B^T) x = [0, 0, 0]
(B + B^T) / 2 = Matrix([[1, 2, 0], [2, 1, 0], [0, 0, -1]])

autovalores de A_1: [1. 3.]
máximo encontrado : 3.0
mínimo encontrado : 1.0

autovalores de S : [ 0.2987 10.2045 73.4968]
máximo encontrado: 73.4968
mínimo encontrado: 0.2994
|coseno| entre el mejor vector y el autovector mayor: 1.0
```

**Qué observar:** el gradiente de SymPy coincide con $2A\mathbf x$, y con la matriz no simétrica coincide con $(B+B^{\mathsf T})\mathbf x$, que es el de su parte simétrica. Entre los vectores unitarios al azar, el máximo de $\mathbf x^{\mathsf T}A\mathbf x$ se acerca por debajo al mayor autovalor ($3$ y $73{,}4968$) y el mínimo se acerca por arriba al menor ($1$ y $0{,}2987$); el mejor vector del sorteo es casi paralelo al autovector mayor.

## Los multiplicadores de Lagrange en general están en Cálculo en varias variables

El resultado de la sección anterior tiene un nombre en el cálculo: para optimizar $f$ sobre la curva o superficie $g(\mathbf x)=c$, en un extremo el gradiente de $f$ es paralelo al de $g$, $\nabla f=\mu\,\nabla g$, y el número $\mu$ es el **multiplicador de Lagrange** (*Lagrange multiplier*). Aquí $f=\mathbf x^{\mathsf T}A\mathbf x$ y $g=\mathbf x^{\mathsf T}\mathbf x=1$, con gradientes $2A\mathbf x$ y $2\mathbf x$, de modo que la condición es $A\mathbf x=\mu\mathbf x$: **el multiplicador es un autovalor y el punto crítico es un autovector**, y el valor de $q$ ahí es $\mathbf x^{\mathsf T}(\mu\mathbf x)=\mu$. Por eso los extremos son $\lambda_1$ y $\lambda_n$, sin derivar nada más.

*Diagrama: **Curva de nivel tangente a la restricción.** En el máximo de $q$ sobre el círculo unitario, la curva de nivel $q=\lambda_1$ toca al círculo sin cruzarlo, y los dos gradientes, $2A\mathbf x$ y $2\mathbf x$, apuntan en la misma dirección.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html#11-diagrama-9))

El método general (restricciones que no son esferas, varias restricciones a la vez, condiciones de segundo orden y por qué funciona) está en [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html); aquí solo se usa este caso.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Escribe la matriz simétrica de $q(x,y,z)=2x^2-6xy+y^2+4xz+5yz-z^2$.

**Pista.** Los coeficientes de los cuadrados van en la diagonal; el de cada término cruzado, dividido entre 2, en las dos posiciones simétricas.

**Solución.** $A=\begin{pmatrix}2&-3&2\\-3&1&\tfrac52\\2&\tfrac52&-1\end{pmatrix}$. Se comprueba al calcular $\mathbf x^{\mathsf T}A\mathbf x$: aparecen $-6xy$, $4xz$ y $2\cdot\tfrac52yz=5yz$.

**Ejercicio 11.2** ★☆☆. Clasifica con el criterio de los menores: (a) $\begin{pmatrix}2&3\\3&5\end{pmatrix}$, (b) $\begin{pmatrix}4&2\\2&1\end{pmatrix}$, (c) $\begin{pmatrix}-2&1\\1&-3\end{pmatrix}$.

**Pista.** Para $2\times2$: mira $\Delta_1$ y $\Delta_2=\det$. Con $\Delta_2=0$ no decide Sylvester: busca los autovalores o el núcleo.

**Solución.** (a) $\Delta_1=2$, $\Delta_2=1$: definida positiva. (b) $\Delta_1=4$, $\Delta_2=0$: autovalores $5$ y $0$, semidefinida positiva (no definida). (c) $\Delta_1=-2$, $\Delta_2=5$: los signos alternan, definida negativa.

**Ejercicio 11.3** ★★☆. Halla una forma normal de $q=2x^2+4xy+5y^2$ completando cuadrados, y su inercia.

**Pista.** Agrupa los términos con $x$: $2x^2+4xy=2(x+y)^2-2y^2$.

**Solución.** $q=2(x+y)^2+3y^2$. Con $u=\sqrt2\,(x+y)$ y $v=\sqrt3\,y$ queda $q=u^2+v^2$: inercia $(2,0,0)$, definida positiva. (Es un cambio de base que no es ortogonal: la forma normal no da los autovalores, que son $6$ y $1$.)

**Ejercicio 11.4** ★★☆. ¿Para qué valores de $k$ es definida positiva $\begin{pmatrix}1&k\\k&4\end{pmatrix}$?

**Pista.** $\Delta_1=1>0$ siempre; mira $\Delta_2$.

**Solución.** $\Delta_2=4-k^2>0$ si y solo si $\lvert k\rvert<2$. Con $k=\pm2$ es semidefinida positiva (autovalores $5$ y $0$), y con $\lvert k\rvert>2$ es indefinida.

**Ejercicio 11.5** ★★☆. Demuestra que si $A\succ0$ entonces todos los elementos de su diagonal son positivos. ¿Vale el recíproco?

**Pista.** Evalúa $q$ en un vector de la base canónica. Para el recíproco busca una $2\times2$ con diagonal positiva y un autovalor negativo.

**Solución.** $a_{ii}=q(\mathbf e_i)>0$. El recíproco es falso: la silla $\begin{pmatrix}1&2\\2&1\end{pmatrix}$ tiene diagonal positiva y autovalores $3$ y $-1$.

**Ejercicio 11.6** ★★☆. Minimiza $f(\mathbf x)=\tfrac12\mathbf x^{\mathsf T}A\mathbf x-\mathbf b^{\mathsf T}\mathbf x$ con $A=\begin{pmatrix}3&1\\1&2\end{pmatrix}$ y $\mathbf b=(1,1)$. ¿Cuánto vale el mínimo?

**Pista.** $A\succ0$ (mira $\Delta_1,\Delta_2$). El mínimo está donde $A\mathbf x=\mathbf b$, y vale $-\tfrac12\mathbf b^{\mathsf T}\mathbf x^*$.

**Solución.** $\Delta_1=3$, $\Delta_2=5$. $A^{-1}=\tfrac15\begin{pmatrix}2&-1\\-1&3\end{pmatrix}$, así que $\mathbf x^*=\tfrac15(1,2)$ y el mínimo vale $-\tfrac12\cdot\tfrac35=-\tfrac3{10}$.

**Ejercicio 11.7** ★★☆. Halla el máximo y el mínimo de $q=3x^2+2xy+3y^2$ sobre $x^2+y^2=1$, y los puntos donde se alcanzan.

**Pista.** La matriz es $\begin{pmatrix}3&1\\1&3\end{pmatrix}$. Los extremos son los autovalores, en sus autovectores unitarios.

**Solución.** Autovalores $4$ (autovector $(1,1)$) y $2$ (autovector $(1,-1)$). Máximo $4$ en $\pm\tfrac1{\sqrt2}(1,1)$ y mínimo $2$ en $\pm\tfrac1{\sqrt2}(1,-1)$. Se comprueba: con $x=\cos\theta$, $y=\operatorname{sen}\theta$, $2xy=\operatorname{sen}2\theta$ y $q=3+\operatorname{sen}2\theta$, que va de $2$ a $4$.

**Ejercicio 11.8** ★★★. Demuestra que si $A\succ0$ entonces $A^{-1}\succ0$, y que si $P$ es invertible entonces $P^{\mathsf T}AP\succ0$.

**Pista.** Para la primera, mira los autovalores de $A^{-1}$ ([ejercicio 7 del capítulo 12 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html)). Para la segunda, escribe $\mathbf x^{\mathsf T}P^{\mathsf T}AP\mathbf x$ como la forma de $A$ en el vector $P\mathbf x$.

**Solución.** Los autovalores de $A^{-1}$ son los inversos $1/\lambda_i>0$, y $A^{-1}$ es simétrica: es definida positiva. Para la segunda, $\mathbf x^{\mathsf T}(P^{\mathsf T}AP)\mathbf x=(P\mathbf x)^{\mathsf T}A(P\mathbf x)>0$ si $P\mathbf x\ne\mathbf 0$, es decir, si $\mathbf x\ne\mathbf 0$ (porque $P$ es invertible). Es la congruencia del [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html): conserva el tipo.

## Con la IA

### Prompt para la IA: Clasificar una forma sin dibujarla

```
Te voy a dar una matriz simétrica de $3\times3$. Pídeme primero los tres menores principales y los signos que obtuve, y luego los autovalores aproximados. No me digas la clasificación: dime si mis dos pruebas son coherentes y, si no, en cuál me equivoqué.
```

### Prompt para la IA: Rayleigh con tu propio ejemplo

```
Dame una matriz simétrica de $2\times2$ con autovalores distintos y pídeme que adivine, sin calcular, en qué direcciones del círculo unitario la forma $\mathbf x^{\mathsf T}A\mathbf x$ es máxima y mínima. Corrígeme con el argumento del promedio ponderado de los autovalores.
```

## La idea clave

El signo de una forma cuadrática lo deciden los autovalores de su matriz simétrica: todos positivos es un cuenco, de los dos signos es una silla. Sobre los vectores unitarios, su valor está siempre entre el menor y el mayor autovalor, y los extremos se alcanzan en los autovectores.

## Pruébate

### Pruébate

- **¿Por qué se exige que la matriz de una forma cuadrática sea simétrica?**
  Respuesta: Porque la fórmula no cambia al reemplazar $A_0$ por $\tfrac12(A_0+A_0^{\mathsf T})$, y la simétrica es la única que da la fórmula.
- **¿Cómo se lee la clasificación en los autovalores?**
  Respuesta: Todos positivos: definida positiva; todos $\ge0$: semidefinida; de los dos signos: indefinida; todos negativos: definida negativa.
- **¿Qué dice el criterio de Sylvester?**
  Respuesta: Que $A\succ0$ si y solo si los menores principales de la esquina superior izquierda, $\Delta_1,\dots,\Delta_n$, son todos positivos.
- **¿Por qué $X^{\mathsf T}X$ nunca es indefinida?**
  Respuesta: Porque $\mathbf x^{\mathsf T}X^{\mathsf T}X\mathbf x=\lVert X\mathbf x\rVert^2\ge0$.
- **¿Cuál es el gradiente de $\mathbf x^{\mathsf T}A\mathbf x$ si $A$ es simétrica?**
  Respuesta: $2A\mathbf x$, perpendicular a las curvas de nivel.
- **¿Entre qué valores se mueve el cociente de Rayleigh?**
  Respuesta: Entre el menor y el mayor autovalor, y los alcanza en los autovectores correspondientes.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Courant-Fischer sobre los autovalores intermedios $\lambda_2,\lambda_3,\dots$?
   Pista: busca «Courant-Fischer min-max theorem».
2. ¿Qué es el método del gradiente conjugado y por qué converge más rápido que el descenso por gradiente con la misma $A\succ0$?
   Pista: busca «conjugate gradient method quadratic form condition number».
3. ¿Qué relación hay entre una matriz hessiana semidefinida positiva y que una función sea convexa?
   Pista: busca «convex function Hessian positive semidefinite».
4. ¿Qué es una matriz diagonalmente dominante y por qué las que tienen diagonal positiva son definidas positivas?
   Pista: busca «diagonally dominant matrix positive definite Gershgorin».
5. ¿Cómo se generaliza el método de Lagrange a varias restricciones y qué cambia con restricciones de desigualdad?
   Pista: busca «KKT conditions Lagrange multipliers».

## Para saber más

### Para saber más

- [Definite matrix](https://en.wikipedia.org/wiki/Definite_matrix) · definida, semidefinida e indefinida, con los criterios, en inglés
- [Quadratic form](https://en.wikipedia.org/wiki/Quadratic_form) · formas cuadráticas sobre distintos cuerpos, en inglés
- [Sylvester's criterion](https://en.wikipedia.org/wiki/Sylvester%27s_criterion) · el criterio de los menores principales, en inglés
- [Rayleigh quotient](https://en.wikipedia.org/wiki/Rayleigh_quotient) · el cociente y sus extremos, en inglés
- [Matrix calculus](https://en.wikipedia.org/wiki/Matrix_calculus) · derivadas respecto de un vector, en inglés
- [Modern portfolio theory](https://en.wikipedia.org/wiki/Modern_portfolio_theory) · la varianza de una cartera de Markowitz, en inglés
- [CVXPY](https://www.cvxpy.org/) · optimización convexa en Python, en inglés
- [OSQP](https://osqp.org/) · el solucionador de programas cuadráticos, en inglés
