---
titulo: "Pseudoinversas y sistemas sin solución exacta"
curso: "Álgebra lineal avanzada"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Pseudoinversas y sistemas sin solución exacta

*Un sistema de ecuaciones puede no tener solución (cinco mediciones, una recta, ninguna recta pasa por los cinco puntos) o tener infinitas (una ecuación, tres incógnitas). Una matriz que no se puede invertir parecería no servir para nada, pero tiene una «casi inversa» que hace lo mejor posible en los dos casos: si no hay solución, entrega el punto que queda más cerca; si hay muchas, entrega la más corta. Este capítulo la construye, la calcula con los valores singulares y la usa para ajustar una recta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Existencia y número de soluciones, revisados con el rango

Un sistema $A\mathbf x=\mathbf b$ con $A\in M_{m\times n}(\mathbb K)$ es una pregunta: ¿se puede escribir $\mathbf b$ como combinación de las columnas de $A$? El [capítulo 8 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html) respondió con el rango (teorema de Rouché-Frobenius: hay solución si y solo si $\operatorname{rg}[A\mid\mathbf b]=\operatorname{rg}A$). Aquí solo se lo traduce a subespacios, porque el resto del capítulo gira alrededor de esa lectura: la condición dice que $\mathbf b\in\operatorname{Col}(A)$.

**Proposición 13.1** (cuántas soluciones tiene Ax = b). Sea $A\in M_{m\times n}(\mathbb K)$ de rango $r$. Entonces:

- $A\mathbf x=\mathbf b$ tiene solución si y solo si $\mathbf b\in\operatorname{Col}(A)$.
- Si $\mathbf x_p$ es una solución, el conjunto de todas es $\mathbf x_p+\operatorname{Nu}(A)$, de dimensión $n-r$.
- La solución es única (cuando existe) si y solo si $r=n$; existe para todo $\mathbf b$ si y solo si $r=m$.

La razón es una línea: $A\mathbf x=A\mathbf x_p$ equivale a $A(\mathbf x-\mathbf x_p)=\mathbf 0$. Los cuatro casos posibles según $r$ se resumen así.

*Diagrama: **Cuatro casos.** Con $A$ de $m\times n$ y rango $r$: cuadrada invertible ($r=m=n$, una solución para todo $\mathbf b$), alta ($r=n<m$, a lo sumo una), ancha ($r=m<n$, infinitas para todo $\mathbf b$) y deficiente ($r<m$ y $r<n$, a veces ninguna y a veces infinitas).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#13-diagrama-1))

Dos sistemas de la vida diaria caen en extremos opuestos. Cinco personas con sus horas de estudio y su nota dan cinco ecuaciones $a+b\,x_i=y_i$ con dos incógnitas (un sistema **sobredeterminado**, *overdetermined*: más ecuaciones que incógnitas): $A$ es alta, de rango 2, y $\mathbf b$ casi nunca está en el plano $\operatorname{Col}(A)$ de $\mathbb R^5$. La ecuación $x+y+z=6$ (al revés, *underdetermined*: menos ecuaciones que incógnitas) es una sola ecuación con tres incógnitas: $A=(1\ 1\ 1)$ es ancha, de rango 1, y las soluciones son un plano entero, de dimensión $3-1=2$. El caso mixto, una matriz cuadrada de rango menor que el orden, que según $\mathbf b$ tiene una recta de soluciones o ninguna, es el del [capítulo 8 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html) y el del ejercicio 1 de este capítulo.

*Diagrama: **Cuando no hay solución.** El plano es $\operatorname{Col}(A)$ y $\mathbf b$ queda fuera. El punto más cercano de $\operatorname{Col}(A)$ a $\mathbf b$ es su proyección ortogonal $\mathbf p=A\hat{\mathbf x}$, y el residuo $\mathbf r=\mathbf b-\mathbf p$ es perpendicular al plano.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#13-diagrama-2))

Hay entonces dos tareas. Cuando hay infinitas soluciones, **elegir** una con una regla (la de menor norma). Cuando no hay ninguna, **reemplazar** el problema por otro que sí la tenga (acercarse lo más posible). Las dos las resuelve una misma matriz, la pseudoinversa, y las dos se apoyan en lo que se sabe de proyecciones del [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html).

## La inversa generalizada y la inversa condicional

Si $A$ es invertible, $\mathbf x=A^{-1}\mathbf b$ resuelve todo. Para una $A$ cualquiera se rebaja la exigencia: no se pide que $G$ deshaga a $A$ por completo, sino lo mínimo para que $G\mathbf b$ sea solución.

**Definición 13.2** (inversa generalizada). Una **inversa generalizada** (*generalized inverse*, o *g-inverse*) de $A\in M_{m\times n}(\mathbb K)$ es una matriz $G\in M_{n\times m}(\mathbb K)$ con

$$
AGA=A.
$$

Se escribe también $A^-$. Si $A$ es invertible, $A^{-1}$ lo es; y como $AGA=A$ multiplicada por $A^{-1}$ a ambos lados da $G=A^{-1}$, es la única.

**Definición 13.3** (inversa condicional). Una matriz $G\in M_{n\times m}(\mathbb K)$ es una **inversa condicional** (*conditional inverse*) de $A$ si, para todo $\mathbf b$ tal que $A\mathbf x=\mathbf b$ tiene solución, $\mathbf x=G\mathbf b$ es una solución. El nombre dice la condición: $G\mathbf b$ resuelve el sistema *con la condición de que* el sistema sea compatible.

Parecen dos ideas distintas, una algebraica y otra de resolver sistemas, y son la misma.

**Teorema 13.4** (generalizada y condicional coinciden). $G$ es una inversa condicional de $A$ si y solo si $AGA=A$. En ese caso, si $A\mathbf x=\mathbf b$ es compatible, sus soluciones son exactamente

$$
\mathbf x=G\mathbf b+(I-GA)\mathbf z,\qquad \mathbf z\in\mathbb K^n\ \text{arbitrario}.
$$

**Demostración · [Teorema 13.4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#c13-equivalencia).** Si $AGA=A$ y $\mathbf b=A\mathbf y$, entonces $A(G\mathbf b)=AGA\mathbf y=A\mathbf y=\mathbf b$: $G\mathbf b$ es solución. Recíprocamente, si $G$ es condicional, para cada $\mathbf y$ el vector $\mathbf b=A\mathbf y$ es compatible, luego $A(GA\mathbf y)=A\mathbf y$, es decir $AGA=A$. Para la fórmula: $A(I-GA)\mathbf z=(A-AGA)\mathbf z=\mathbf 0$, así que $(I-GA)\mathbf z\in\operatorname{Nu}(A)$. Y si $\mathbf x$ es una solución, $\mathbf w=\mathbf x-G\mathbf b$ cumple $A\mathbf w=\mathbf b-AG\mathbf b=\mathbf 0$, luego $GA\mathbf w=\mathbf 0$ y $\mathbf w=(I-GA)\mathbf w$. Tomando $\mathbf z=\mathbf w$ se ve que toda solución es de esa forma. $\blacksquare$

∎

Falta saber que existen, y cuántas hay. La clave es la forma normal de una matriz ([capítulo 11 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html)): hay matrices invertibles $P$ y $Q$ con $PAQ=N=\begin{pmatrix}I_r&O\\O&O\end{pmatrix}$.

**Teorema 13.5** (existencia y descripción de todas las inversas generalizadas). Toda $A\in M_{m\times n}(\mathbb K)$ de rango $r$ tiene inversas generalizadas, y son exactamente las matrices $G=Q\begin{pmatrix}I_r&X\\Y&Z\end{pmatrix}P$ con $X$, $Y$, $Z$ de los tamaños adecuados y arbitrarias. Hay $mn-r^2$ parámetros libres.

**Demostración · [Teorema 13.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#c13-familia).** De $PAQ=N$ sale $A=P^{-1}NQ^{-1}$. Para $G=QHP$ con $H$ cualquiera, $AGA=P^{-1}NHNQ^{-1}$, y $NHN$ solo conserva el bloque superior izquierdo de $H$: $NHN=\begin{pmatrix}H_{11}&O\\O&O\end{pmatrix}$. Entonces $AGA=A$ equivale a $NHN=N$, es decir, a $H_{11}=I_r$; los otros tres bloques quedan libres, y son $r(m-r)+r(n-r)+(m-r)(n-r)=mn-r^2$ números. $\blacksquare$

∎

**Ejemplo 13.6** (tres inversas de una misma matriz singular). Sea $A=\begin{pmatrix}1&2\\2&4\end{pmatrix}=\mathbf u\mathbf u^{\mathsf T}$ con $\mathbf u=(1,2)$. Como $AGA=\mathbf u\,(\mathbf u^{\mathsf T}G\mathbf u)\,\mathbf u^{\mathsf T}$, $G$ es inversa generalizada si y solo si $\mathbf u^{\mathsf T}G\mathbf u=g_{11}+2g_{12}+2g_{21}+4g_{22}=1$: tres parámetros libres, como dice el teorema ($4-1=3$). Sirven $G_1=\begin{pmatrix}1&0\\0&0\end{pmatrix}$, $G_2=\begin{pmatrix}0&0\\0&\tfrac14\end{pmatrix}$ y $G_3=\tfrac1{25}\begin{pmatrix}1&2\\2&4\end{pmatrix}$. El sistema $A\mathbf x=(3,6)$ equivale a $x+2y=3$, con infinitas soluciones, y cada $G_i$ entrega una distinta, las tres sobre la misma recta: $G_1\mathbf b=(3,0)$, $G_2\mathbf b=(0,\tfrac32)$ y $G_3\mathbf b=(\tfrac35,\tfrac65)$.

*Diagrama: **La solución general.** Las soluciones de un sistema compatible son una solución particular, $G\mathbf b$, más cualquier vector del núcleo, $(I-GA)\mathbf z$. Distintas $G$ eligen puntos distintos de la misma recta paralela a $\operatorname{Nu}(A)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#13-diagrama-3))

> **Laboratorio interactivo: Inversas generalizadas: para una matriz singular, elige distintas G con $AGA=A$ y mira las distintas soluciones que entregan**
>
> Edita $A$, $G$ y $\mathbf b$. La lectura comprueba $AGA=A$ con fracciones exactas; si se cumple y el sistema es compatible, $G\mathbf b$ cae sobre la recta de soluciones. Guarda varios puntos de distintas $G$ y compáralos con la solución de Moore-Penrose, que aparece en verde.
>
> Cambia A, G o b. Si G cumple AGA = A y el sistema es compatible, el punto naranja G b cae sobre la recta de soluciones; distintas G dan distintos puntos de la misma recta. «Guardar este punto» los acumula para compararlos con la solución de Moore-Penrose, la verde.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#13-lab-3

El defecto de las inversas generalizadas es la arbitrariedad: eligen una solución entre infinitas, y no dicen nada de lo que pasa si $\mathbf b\notin\operatorname{Col}(A)$. Para arreglarlo hacen falta más condiciones, y la geometría las dicta.

## La solución mínimo-cuadrática: ecuaciones normales

Si $\mathbf b\notin\operatorname{Col}(A)$, ningún $\mathbf x$ cumple $A\mathbf x=\mathbf b$. Se renuncia a la igualdad y se pide el menor error.

**Definición 13.7** (solución mínimo-cuadrática y ecuaciones normales). Una **solución mínimo-cuadrática** (*least-squares solution*) de $A\mathbf x=\mathbf b$ es un vector $\hat{\mathbf x}$ con $\lVert\mathbf b-A\hat{\mathbf x}\rVert\le\lVert\mathbf b-A\mathbf x\rVert$ para todo $\mathbf x$. El vector $\mathbf r=\mathbf b-A\hat{\mathbf x}$ es el **residuo** (*residual*). Las **ecuaciones normales** (*normal equations*) son

$$
A^{\mathsf T}A\,\hat{\mathbf x}=A^{\mathsf T}\mathbf b.\tag{13.1}
$$

La palabra «normal» es «perpendicular»: las ecuaciones dicen que el residuo es perpendicular a cada columna de $A$.

**Ejemplo 13.8** (un sistema alto, resuelto por mínimos cuadrados). Con $A=\begin{pmatrix}1&0\\0&1\\1&1\end{pmatrix}$ y $\mathbf b=(1,1,3)$ no hay solución (la tercera ecuación pediría $x+y=3$ y las dos primeras dan $x=y=1$). Se tiene $A^{\mathsf T}A=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ y $A^{\mathsf T}\mathbf b=(4,4)$, de modo que $\hat{\mathbf x}=\tfrac13\begin{pmatrix}2&-1\\-1&2\end{pmatrix}(4,4)=(\tfrac43,\tfrac43)$. El residuo es $\mathbf r=\mathbf b-A\hat{\mathbf x}=(-\tfrac13,-\tfrac13,\tfrac13)$, y $A^{\mathsf T}\mathbf r=(0,0)$ confirma la perpendicularidad.

**Teorema 13.9** (las ecuaciones normales resuelven los mínimos cuadrados). Sea $A\in M_{m\times n}(\mathbb R)$. Para $\hat{\mathbf x}\in\mathbb R^n$ son equivalentes: (a) $\hat{\mathbf x}$ es solución mínimo-cuadrática; (b) $A\hat{\mathbf x}$ es la proyección ortogonal de $\mathbf b$ sobre $\operatorname{Col}(A)$; (c) $A^{\mathsf T}(\mathbf b-A\hat{\mathbf x})=\mathbf 0$. Siempre existen soluciones, todas dan el mismo residuo, y el conjunto de ellas es $\hat{\mathbf x}+\operatorname{Nu}(A)$. Si $r=n$ la solución es única: $\hat{\mathbf x}=(A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf b$.

**Demostración · [Teorema 13.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#c13-normales-teorema).** (c)$\Rightarrow$(a): si $A^{\mathsf T}\mathbf r=\mathbf 0$, entonces $\mathbf r\perp\operatorname{Col}(A)$. Para cualquier $\mathbf x$, $\mathbf b-A\mathbf x=\mathbf r+A(\hat{\mathbf x}-\mathbf x)$ y los dos sumandos son perpendiculares, de modo que por Pitágoras ([Teorema 7.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-pitagoras)) $\lVert\mathbf b-A\mathbf x\rVert^2=\lVert\mathbf r\rVert^2+\lVert A(\hat{\mathbf x}-\mathbf x)\rVert^2\ge\lVert\mathbf r\rVert^2$. (a)$\Rightarrow$(c): si $\hat{\mathbf x}$ minimiza, para cada $\mathbf v$ la función $f(t)=\lVert\mathbf r-tA\mathbf v\rVert^2=\lVert\mathbf r\rVert^2-2t\,\mathbf r^{\mathsf T}A\mathbf v+t^2\lVert A\mathbf v\rVert^2$ tiene mínimo en $t=0$, así que $f'(0)=-2\,\mathbf r^{\mathsf T}A\mathbf v=0$ para todo $\mathbf v$, o sea $A^{\mathsf T}\mathbf r=\mathbf 0$. (b)$\Leftrightarrow$(c): $A\hat{\mathbf x}\in\operatorname{Col}A$ con $\mathbf b-A\hat{\mathbf x}\perp\operatorname{Col}A$ es la definición de proyección ([Definición 8.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-proyeccion)). Existencia: la proyección $\mathbf p$ está en $\operatorname{Col}(A)$, luego $\mathbf p=A\hat{\mathbf x}$ para algún $\hat{\mathbf x}$; y como $\mathbf p$ es única, $\mathbf r=\mathbf b-\mathbf p$ es el mismo para todas, y dos soluciones difieren en $\operatorname{Nu}(A)$. Por último, $\operatorname{Nu}(A^{\mathsf T}A)=\operatorname{Nu}(A)$, porque $A^{\mathsf T}A\mathbf x=\mathbf 0$ da $0=\mathbf x^{\mathsf T}A^{\mathsf T}A\mathbf x=\lVert A\mathbf x\rVert^2$; así, si $r=n$, $A^{\mathsf T}A$ es invertible. $\blacksquare$

∎

> **Laboratorio interactivo: Mínimos cuadrados: arrastra los puntos de la nube y mira la recta de ajuste y los residuos perpendiculares al espacio columna**
>
> Arrastra los cinco puntos de la nube (o cambia sus números). La recta es la solución de las ecuaciones normales con $X=[\mathbf 1\ \mathbf x]$; la lectura da los residuos y comprueba $X^{\mathsf T}\mathbf r=\mathbf 0$. A la derecha, el mismo ajuste visto en $\mathbb R^5$: el vector de notas, sin su media, se parte en un cateto dentro de $\operatorname{Col}(X)$ y un residuo perpendicular.
>
> Arrastra cualquier punto (o elige la persona y cambia sus números). A la derecha, el mismo ajuste visto en R⁵: el vector de notas (restada su media) se parte en la parte ajustada, dentro del espacio columna de X, y el residuo, perpendicular a él.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#13-lab-1

Las ecuaciones normales no son la mejor manera de calcular $\hat{\mathbf x}$. Con columnas independientes, la factorización QR ([Teorema 8.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-qr)) escribe $A=QR$, con $Q^{\mathsf T}Q=I$ y $R$ triangular superior invertible. Entonces $A^{\mathsf T}A=R^{\mathsf T}Q^{\mathsf T}QR=R^{\mathsf T}R$ y $A^{\mathsf T}\mathbf b=R^{\mathsf T}Q^{\mathsf T}\mathbf b$, así que las ecuaciones normales quedan $R^{\mathsf T}R\,\hat{\mathbf x}=R^{\mathsf T}Q^{\mathsf T}\mathbf b$, y como $R^{\mathsf T}$ es invertible se simplifican a

$$
R\,\hat{\mathbf x}=Q^{\mathsf T}\mathbf b,
$$

un sistema triangular que se resuelve hacia atrás, sin formar nunca $A^{\mathsf T}A$. La razón de preferirlo es numérica: $\kappa(R)=\kappa(A)$, mientras que $\kappa(A^{\mathsf T}A)=\kappa(A)^2$ ([capítulo 12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html)), de modo que QR pierde la mitad de las cifras que pierden las ecuaciones normales. Es lo que hace `lm` en R.

Para ver la ecuación [(13.1)](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#eq:c13-normales) trabajar, conviene armarla paso a paso con datos de verdad.

> **Laboratorio interactivo: Ecuaciones normales paso a paso: forma AᵀA y Aᵀb y mira resolverse el sistema que sale**
>
> Elige el modelo (una recta, o una recta con el sueño como segunda variable), cambia las notas si quieres y avanza: la página forma $X^{\mathsf T}X$, forma $X^{\mathsf T}\mathbf y$ y resuelve el sistema por eliminación con fracciones exactas, hasta comprobar que el residuo es perpendicular a cada columna.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#13-lab-4

*Diagrama: **De «no hay solución» a las ecuaciones normales.** Se exige que el residuo sea perpendicular a las columnas, eso se escribe $A^{\mathsf T}(\mathbf b-A\mathbf x)=\mathbf 0$ y se reordena como $A^{\mathsf T}A\mathbf x=A^{\mathsf T}\mathbf b$, un sistema cuadrado siempre compatible.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#13-diagrama-5))

Cuando las columnas de $A$ son dependientes, $A^{\mathsf T}A$ no se invierte y la solución mínimo-cuadrática ya no es única: aparece de nuevo el núcleo. Para elegir una, hace falta la regla de la sección siguiente.

## La inversa mínimo-cuadrática y la de Moore-Penrose

La pregunta natural es qué debe cumplir $G$ para que $G\mathbf b$ sea siempre la solución mínimo-cuadrática. El teorema de la sección anterior dice que $AG\mathbf b$ debe ser la proyección de $\mathbf b$ sobre $\operatorname{Col}(A)$.

**Definición 13.10** (inversa mínimo-cuadrática). Una **inversa mínimo-cuadrática** (*least-squares g-inverse*) de $A$ es una $G$ con $AGA=A$ y $(AG)^{\mathsf T}=AG$.

**Proposición 13.11** (Gb siempre es mínimo-cuadrática). $G$ es una inversa mínimo-cuadrática de $A$ si y solo si $AG=P_{\operatorname{Col}(A)}$, y entonces $G\mathbf b$ es una solución mínimo-cuadrática de $A\mathbf x=\mathbf b$ para todo $\mathbf b$.

**Demostración · [Proposición 13.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#c13-mc-propiedad).** Si $AGA=A$ y $AG$ es simétrica, $(AG)^2=AGAG=AG$: es simétrica e idempotente, luego la proyección ortogonal sobre su imagen ([Teorema 8.16](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-proyeccion-simetrica)); y $\operatorname{Col}(AG)=\operatorname{Col}(A)$ porque $AG\mathbf b\in\operatorname{Col}A$ y $A=AGA$ muestra la inclusión contraria. Recíprocamente, si $AG=P_{\operatorname{Col}A}$, es simétrica, y $AGA=P_{\operatorname{Col}A}A=A$. Por último, $A(G\mathbf b)=P_{\operatorname{Col}A}\mathbf b$ es la condición (b) del teorema anterior. $\blacksquare$

∎

Aún queda la ambigüedad del núcleo: si $A$ tiene núcleo no trivial, $G\mathbf b$ puede cambiar sumando vectores de $\operatorname{Nu}(A)$. La regla para escoger es la de menor norma. Entre todas las soluciones $\mathbf x_p+\operatorname{Nu}(A)$ hay una sola en $\operatorname{Nu}(A)^{\perp}=\operatorname{Fil}(A)$: es la más corta, porque para $\mathbf x=\mathbf f+\mathbf n$ con $\mathbf f\in\operatorname{Fil}A$ y $\mathbf n\in\operatorname{Nu}A$ se cumple $\lVert\mathbf x\rVert^2=\lVert\mathbf f\rVert^2+\lVert\mathbf n\rVert^2$. Pedir las dos cosas a la vez, mejor aproximación y menor norma, da la definición central del capítulo.

**Definición 13.12** (pseudoinversa de Moore-Penrose). La **pseudoinversa de Moore-Penrose** (*Moore-Penrose pseudoinverse*) de $A\in M_{m\times n}(\mathbb R)$ es la matriz $A^+\in M_{n\times m}(\mathbb R)$ que cumple las cuatro **condiciones de Penrose** (*Penrose conditions*):

- (1) $AA^+A=A$;
- (2) $A^+AA^+=A^+$;
- (3) $(AA^+)^{\mathsf T}=AA^+$;
- (4) $(A^+A)^{\mathsf T}=A^+A$.

Fue introducida por E. H. Moore en 1920 y redescubierta con las cuatro condiciones por Roger Penrose en 1955; en el medio, Arne Bjerhammar la había estudiado en 1951.

*Diagrama: **Quién cumple qué.** La inversa condicional exige solo (1); la mínimo-cuadrática, (1) y (3); la de mínima norma, (1) y (4); la de Moore-Penrose, las cuatro. Cada condición añadida quita arbitrariedad.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#13-diagrama-4))

**Teorema 13.13** (la pseudoinversa es única y da la solución de menor norma). Si existe $A^+$ es única. Además, para todo $\mathbf b$, $A^+\mathbf b$ es la solución mínimo-cuadrática de $A\mathbf x=\mathbf b$ de menor norma; si el sistema es compatible, es su solución de menor norma.

**Demostración · [Teorema 13.13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#c13-mp-unica).** Si $G$ y $H$ cumplen las cuatro condiciones: $G=GAG=G(AG)^{\mathsf T}=GG^{\mathsf T}A^{\mathsf T}=GG^{\mathsf T}(AHA)^{\mathsf T}=G(G^{\mathsf T}A^{\mathsf T})(H^{\mathsf T}A^{\mathsf T})=G(AG)(AH)=(GAG)AH=GAH$, usando (3) para $G$ y para $H$. Con (4) se tiene, simétricamente, $H=HAH=(HA)^{\mathsf T}H=A^{\mathsf T}H^{\mathsf T}H=(AGA)^{\mathsf T}H^{\mathsf T}H=(GA)(HA)H=GAH$. Luego $G=H$. Para la segunda afirmación, (1) y (3) dicen que $A^+$ es mínimo-cuadrática, así que $A^+\mathbf b$ es solución mínimo-cuadrática. Además $A^+A$ es simétrica e idempotente (por (2) y (4)) y su núcleo es $\operatorname{Nu}(A)$ (por (1)), luego su imagen es $\operatorname{Nu}(A)^{\perp}=\operatorname{Fil}(A)$, y $A^+\mathbf b=A^+AA^+\mathbf b\in\operatorname{Fil}(A)$. Las demás soluciones mínimo-cuadráticas son $A^+\mathbf b$ más un vector de $\operatorname{Nu}A$, perpendicular a $\operatorname{Fil}A$, y son más largas por Pitágoras. $\blacksquare$

∎

La existencia se demuestra construyéndola, en la sección siguiente. Antes, tres casos en que se escribe sin esfuerzo:

- Columnas independientes ($r=n$): $A^+=(A^{\mathsf T}A)^{-1}A^{\mathsf T}$, una inversa por la izquierda.
- Filas independientes ($r=m$): $A^+=A^{\mathsf T}(AA^{\mathsf T})^{-1}$, una inversa por la derecha.
- Rango 1: $A^+=A^{\mathsf T}/\lVert A\rVert_F^2$, con $\lVert A\rVert_F^2$ la suma de los cuadrados de las entradas.

**Ejemplo 13.14** (dos pseudoinversas). Para $A=(1\ 1\ 1)$, de rango 1 con $\lVert A\rVert_F^2=3$, es $A^+=\tfrac13(1,1,1)^{\mathsf T}$, y la solución de menor norma de $x+y+z=6$ es $A^+\cdot6=(2,2,2)$, de norma $\sqrt{12}\approx3{,}46$; otra solución como $(6,0,0)$ mide $6$. Para $A=\begin{pmatrix}1&2\\2&4\end{pmatrix}$, con $\lVert A\rVert_F^2=25$, es $A^+=\tfrac1{25}A$: es la $G_3$ del ejemplo anterior, y $A^+(3,6)=(\tfrac35,\tfrac65)$ es el punto de la recta $x+2y=3$ más cercano al origen.

**Ejemplo 13.15** (una columna repetida). Si a $X=[\mathbf 1\ \mathbf x]$ se le agrega una tercera columna $2\mathbf x$, el rango sigue siendo 2 y $X^{\mathsf T}X$, de $3\times3$, no se invierte. Los coeficientes $(a,b,c)$ del ajuste $a+bx+c\,(2x)$ solo importan por la combinación $b+2c$, así que las soluciones mínimo-cuadráticas son todas las ternas con $a=6{,}9$ y $b+2c=0{,}85$: una recta en $\mathbb R^3$, de dirección $(0,2,-1)\in\operatorname{Nu}(X)$. La de menor norma es la que está en $\operatorname{Fil}(X)$, perpendicular a esa dirección: $(b,c)$ proporcional a $(1,2)$, es decir $(6{,}9;\ 0{,}17;\ 0{,}34)$, que es justo lo que `pinv` entrega en la práctica.

La misma idea funciona sin pedir (3): una **inversa de mínima norma** (*minimum-norm g-inverse*) es una $G$ con (1) y (4). Como $GA$ es entonces la proyección ortogonal sobre $\operatorname{Fil}(A)$, para todo $\mathbf b$ compatible $G\mathbf b$ es la solución de menor norma; y la de Moore-Penrose es la única que, además, es mínimo-cuadrática (3) y recíproca (2).

*Diagrama: **La solución de menor norma.** Las soluciones de $x+y+z=6$ forman un plano que no pasa por el origen. El punto más cercano es el pie de la perpendicular, $(2,2,2)$, múltiplo de la fila $(1,1,1)$ de $A$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#13-diagrama-8))

> **Laboratorio interactivo: Infinitas soluciones, una elegida: en un sistema indeterminado, mira cómo Moore-Penrose escoge la de menor norma**
>
> Con una ecuación $ax+by=c$ de dos incógnitas, desliza un punto sobre la recta de soluciones y mira cómo crece la norma; el mínimo, en verde, es $A^+c$. La lectura verifica $\lVert\mathbf x\rVert^2=\lVert A^+c\rVert^2+t^2$.
>
> Arrastra el punto naranja a lo largo de la recta de soluciones (o usa el deslizador). A la derecha, la norma al cuadrado de cada solución: la parábola toca su mínimo exactamente en la solución que elige A⁺.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#13-lab-2

## Calcular la pseudoinversa con valores singulares

Los valores singulares ([capítulo 12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html)) dan la receta completa, con $A=U\Sigma V^{\mathsf T}$ y $\Sigma\in M_{m\times n}$ con $\sigma_1\ge\cdots\ge\sigma_r>0$ en la diagonal. La idea: una matriz diagonal se invierte invirtiendo sus entradas, y las ortogonales se invierten transponiendo; lo que no se puede invertir, el cero, se deja en cero.

**Teorema 13.16** (la pseudoinversa por valores singulares). Si $A=U\Sigma V^{\mathsf T}$ es una descomposición en valores singulares de $A$, entonces

$$
A^+=V\Sigma^+U^{\mathsf T},
$$

donde $\Sigma^+\in M_{n\times m}$ es la matriz con $1/\sigma_1,\dots,1/\sigma_r$ en la diagonal y ceros en el resto. En particular, $A^+$ existe y no depende de la descomposición.

**Demostración · [Teorema 13.16](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#c13-pinv-svd).** Sea $G=V\Sigma^+U^{\mathsf T}$. Como $U$ y $V$ son ortogonales, $\Sigma\Sigma^+=\operatorname{diag}(I_r,O)\in M_m$ y $\Sigma^+\Sigma=\operatorname{diag}(I_r,O)\in M_n$, ambas diagonales y simétricas. Entonces: (1) $AGA=U\Sigma\Sigma^+\Sigma V^{\mathsf T}=U\Sigma V^{\mathsf T}=A$, porque $\Sigma\Sigma^+\Sigma=\Sigma$. (2) $GAG=V\Sigma^+\Sigma\Sigma^+U^{\mathsf T}=G$. (3) $AG=U(\Sigma\Sigma^+)U^{\mathsf T}$ es simétrica. (4) $GA=V(\Sigma^+\Sigma)V^{\mathsf T}$ es simétrica. Cumple las cuatro condiciones, y por el [Teorema 13.13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#c13-mp-unica) es la única. $\blacksquare$

∎

*Diagrama: **Tres pasos.** Descomponer $A=U\Sigma V^{\mathsf T}$, invertir cada $\sigma>0$ y dejar los ceros, y armar $A^+=V\Sigma^+U^{\mathsf T}$. Con $A=\begin{pmatrix}1&2\\2&4\end{pmatrix}$ el único valor singular es 5 y sale $\tfrac1{25}A$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#13-diagrama-9))

**Ejemplo 13.17** (una singular y una invertible). Para $A=\begin{pmatrix}1&2\\2&4\end{pmatrix}=5\,\mathbf v\mathbf v^{\mathsf T}$ con $\mathbf v=\tfrac1{\sqrt5}(1,2)$, solo $\sigma_1=5$ es no nulo y $A^+=\tfrac15\mathbf v\mathbf v^{\mathsf T}=\tfrac1{25}\begin{pmatrix}1&2\\2&4\end{pmatrix}$, como antes. Para $M_s=\begin{pmatrix}3&0\\4&5\end{pmatrix}$, con $\sigma_1=3\sqrt5$ y $\sigma_2=\sqrt5$, todos son no nulos y $M_s^+=M_s^{-1}=\tfrac1{15}\begin{pmatrix}5&0\\-4&3\end{pmatrix}$: la pseudoinversa de una matriz invertible es su inversa, y sus valores singulares son $\tfrac1{\sigma_i}$.

Los cuatro subespacios del capítulo 12 muestran qué hace $A^+$: lleva $\operatorname{Col}(A)$ de vuelta a $\operatorname{Fil}(A)$, deshaciendo a $A$ allí donde es biyectiva, y manda a cero lo que $A$ no alcanza, $\operatorname{Nu}(A^{\mathsf T})$.

*Diagrama: **La pseudoinversa y los cuatro subespacios.** $A$ es una biyección de $\operatorname{Fil}(A)$ en $\operatorname{Col}(A)$ y anula $\operatorname{Nu}(A)$; $A^+$ hace el camino inverso y anula $\operatorname{Nu}(A^{\mathsf T})$. Por eso $AA^+$ proyecta sobre $\operatorname{Col}(A)$ y $A^+A$ sobre $\operatorname{Fil}(A)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#13-diagrama-7))

Hay una trampa práctica. «Valor singular cero» es una condición de todo o nada, pero en un computador un valor que debería ser cero sale como $10^{-16}$, y al invertirlo $A^+$ se llena de números del tamaño de $10^{16}$. Por eso se fija un umbral por debajo del cual un $\sigma$ cuenta como cero (en NumPy, `rcond`, relativo a $\sigma_1$). La pseudoinversa no es continua: una matriz de rango 1 con una perturbación diminuta pasa a rango 2 y su pseudoinversa cambia por completo.

> **Laboratorio interactivo: La pseudoinversa por valores singulares: invierte los valores singulares no nulos, deja los ceros y mira A⁺ armarse**
>
> Elige una matriz $2\times2$ y un umbral. La página calcula $\sigma_1,\sigma_2$, $V$ y $U$, invierte solo los $\sigma$ que superan el umbral, arma $A^+=V\Sigma^+U^{\mathsf T}$ y comprueba las cuatro condiciones de Penrose. Con la casi singular $(1\ 2;2\ 4{,}01)$ y un umbral muy bajo se ve lo que pasa al invertir un $\sigma$ minúsculo.
>
> Cambia la matriz o el umbral. Los valores singulares σ que no superan el umbral se tratan como cero y no se invierten; con A⁺ = Σ (1/σᵢ) vᵢ uᵢᵀ solo entran los demás.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#13-lab-5

## Aplicación: la recta de regresión (la regresión como modelo estadístico está en Modelos lineales)

Ajustar una recta $\hat y=a+bx$ a datos es un problema de este capítulo. Con la nube de cinco personas ($x$ = horas de estudio por semana, $y$ = nota sobre 20), la matriz del sistema es $X=[\mathbf 1\ \mathbf x]$ y se tiene $X^{\mathsf T}X=\begin{pmatrix}5&30\\30&220\end{pmatrix}$ y $X^{\mathsf T}\mathbf y=(60,394)$. Las ecuaciones normales dan $5a+30b=60$ y $30a+220b=394$, con solución

$$
\hat y=\tfrac{69}{10}+\tfrac{17}{20}\,x=6{,}9+0{,}85\,x.
$$

Los residuos son $(\tfrac35,\tfrac7{10},\tfrac3{10},\tfrac25,-2)$: suman 0 (porque $\mathbf 1$ es una columna de $X$ y $X^{\mathsf T}\mathbf r=\mathbf 0$), $\sum x_ir_i=0$, y la suma de sus cuadrados es $\tfrac{51}{10}$, la más pequeña que cualquier recta puede lograr.

*Diagrama: **La recta de las cinco personas.** Los segmentos verticales son los residuos. Ninguna otra recta consigue una suma de cuadrados menor que $5{,}1$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#13-diagrama-6))

Hay un atajo con lo ya visto del curso. Si se centran los datos, la pendiente es $b=S_{xy}/S_{xx}=\tfrac{34}{40}$ y la recta pasa por el punto de medias $(6,12)$, de donde $a=12-0{,}85\cdot6=6{,}9$. La correlación de [Definición 7.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-correlacion), $r=\sqrt{85}/10$, es el coseno del ángulo entre $\mathbf x_c$ y $\mathbf y_c$, y la fracción de la variación de la nota que la recta explica es $r^2=\tfrac{34}{40}=0{,}85$: es lo que muestra el triángulo rectángulo del laboratorio de la sección 3, $\lVert\mathbf y_c\rVert^2=34=28{,}9+5{,}1$. Si se agrega el sueño como segunda variable, $X$ tiene tres columnas y $\hat{\boldsymbol\beta}=(-\tfrac14,\tfrac{35}{32},\tfrac{13}{16})$, con suma de cuadrados $\tfrac78$: bajó de $5{,}1$ a $0{,}875$, como debe, porque ahora se proyecta sobre un subespacio más grande. El modelo estadístico detrás (errores aleatorios, intervalos, pruebas) pertenece a [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/temario.html); aquí solo está el álgebra.

> **En la práctica.** **Quién resuelve los mínimos cuadrados.** La función `lm` de R y `LinearRegression` de scikit-learn no calculan $(X^{\mathsf T}X)^{-1}$: usan la factorización QR ([capítulo 8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html); `lm`) o la descomposición en valores singulares, SVD (`LinearRegression`, vía `scipy.linalg.lstsq`), porque formar $X^{\mathsf T}X$ eleva al cuadrado el número de condición y pierde cifras. Cuando las columnas son casi dependientes, la pseudoinversa con umbral es la salida estable. Y un receptor del sistema de posicionamiento global (*Global Positioning System*, GPS) calcula su posición resolviendo, por mínimos cuadrados, un sistema con más ecuaciones (los satélites que ve) que incógnitas (tres coordenadas y el error de su reloj).

### Práctica (en la terminal): Mínimos cuadrados con NumPy y con R

Vas a resolver un sistema sobredeterminado de tres maneras (`lstsq`, `pinv` y las ecuaciones normales), a comprobar que el residuo es perpendicular a las columnas de $X$, y a repetirlo con `lm` en R. Las prácticas del curso usan una misma carpeta, `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `minimos_cuadrados.py`.

```
"""Mínimos cuadrados con NumPy: lstsq, pinv y ecuaciones normales.

Uso: python minimos_cuadrados.py
"""
import numpy as np

np.set_printoptions(precision=4, suppress=True)

estudio = np.array([10, 4, 8, 2, 6], dtype=float)
nota = np.array([16, 11, 14, 9, 10], dtype=float)
X = np.column_stack([np.ones(5), estudio])  # columnas: constante y horas de estudio

beta_lstsq, suma_cuadrados, rango, valores_singulares = np.linalg.lstsq(X, nota, rcond=None)
beta_pinv = np.linalg.pinv(X) @ nota
beta_normal = np.linalg.solve(X.T @ X, X.T @ nota)
print("lstsq :", beta_lstsq)
print("pinv  :", beta_pinv)
print("normal:", beta_normal)
print("rango de X:", rango, "  valores singulares de X:", valores_singulares)

r = nota - X @ beta_lstsq
print("residuos:", r)
print("X^T r   :", X.T @ r)
print("suma de cuadrados:", r @ r, "(lstsq dice:", suma_cuadrados[0], ")")

# Un sistema indeterminado: x + y + z = 6, la solución de norma mínima
B = np.array([[1.0, 1.0, 1.0]])
print("\npinv(B) @ [6] =", (np.linalg.pinv(B) @ np.array([6.0])))

# Una matriz singular: A+ = A/25
A = np.array([[1.0, 2.0], [2.0, 4.0]])
print("25 * pinv(A) =\n", 25 * np.linalg.pinv(A))

# Con una columna repetida, X^T X no se invierte, pero lstsq y pinv siguen funcionando
X2 = np.column_stack([np.ones(5), estudio, 2 * estudio])
print("\nrango de X2:", np.linalg.matrix_rank(X2))
print("lstsq con columna repetida:", np.linalg.lstsq(X2, nota, rcond=None)[0])
print("X2^T r:", X2.T @ (nota - X2 @ np.linalg.lstsq(X2, nota, rcond=None)[0]))
```

2. Córrelo:

```
# Windows
python minimos_cuadrados.py

# macOS y Linux
python3 minimos_cuadrados.py
```

En esta máquina, la salida fue (las últimas cifras de la suma de cuadrados pueden variar):

```
lstsq : [6.9  0.85]
pinv  : [6.9  0.85]
normal: [6.9  0.85]
rango de X: 2   valores singulares de X: [14.9702  0.9447]
residuos: [ 0.6  0.7  0.3  0.4 -2. ]
X^T r   : [0. 0.]
suma de cuadrados: 5.100000000000004 (lstsq dice: 5.099999999999996 )

pinv(B) @ [6] = [2. 2. 2.]
25 * pinv(A) =
 [[1. 2.]
 [2. 4.]]

rango de X2: 2
lstsq con columna repetida: [6.9  0.17 0.34]
X2^T r: [0. 0. 0.]
```

3. Ahora en R. Guarda este programa como `regresion.R`. Se corre con R instalado (`Rscript regresion.R`) o, sin instalar nada, pegándolo en la consola de webR, en `https://webr.r-wasm.org/latest/` (gratis y sin registro).

```
# Mínimos cuadrados en R: lm frente a las ecuaciones normales
estudio <- c(10, 4, 8, 2, 6)
nota <- c(16, 11, 14, 9, 10)
ajuste <- lm(nota ~ estudio)
print(coef(ajuste))
X <- cbind(1, estudio)
print(t(X) %*% residuals(ajuste))
print(sum(residuals(ajuste)^2))
print(solve(t(X) %*% X, t(X) %*% nota))
```

La salida de R fue:

```
(Intercept)     estudio 
       6.90        0.85 
        [,1]
           0
estudio    0
[1] 5.1
        [,1]
        6.90
estudio 0.85
```

**Qué observar:** `lstsq`, `pinv`, las ecuaciones normales y `lm` dan los mismos coeficientes, $6{,}9$ y $0{,}85$, y el vector de residuos es ortogonal a las columnas de $X$ (`X^T r` sale $0$ salvo errores de redondeo). Con la columna repetida, `lstsq` sigue dando una respuesta, la de menor norma, $(6{,}9;\ 0{,}17;\ 0{,}34)$, con $0{,}17+2\cdot0{,}34=0{,}85$; esa es la pseudoinversa trabajando, y `solve(X2.T @ X2, …)` fallaría por singular. Y `pinv` de $(1\ 1\ 1)$ aplicada a $6$ da $(2,2,2)$.

## Ejercicios

**Ejercicio 13.1** ★☆☆. Sea $A=\begin{pmatrix}1&2&3\\4&5&6\\7&8&9\end{pmatrix}$. Decide cuántas soluciones tiene $A\mathbf x=\mathbf b$ para $\mathbf b=(1,2,3)$ y para $\mathbf b=(1,0,0)$.

**Pista.** El rango de $A$ es 2. Mira si $\mathbf b$ es combinación de las dos primeras columnas.

**Solución.** $\operatorname{rg}A=2$ y $\operatorname{nul}A=1$. Para $\mathbf b=(1,2,3)$: $-\tfrac13(1,4,7)+\tfrac23(2,5,8)=(1,2,3)$, así que $\mathbf b\in\operatorname{Col}A$ y hay una recta de soluciones. Para $\mathbf b=(1,0,0)$ el rango de $[A\mid\mathbf b]$ es 3, mayor que $\operatorname{rg}A$: ninguna solución.

**Ejercicio 13.2** ★☆☆. Comprueba que $G=\begin{pmatrix}0&\tfrac12\\0&0\end{pmatrix}$ es una inversa generalizada de $A=\begin{pmatrix}1&2\\2&4\end{pmatrix}$ y calcula $G\mathbf b$ para $\mathbf b=(3,6)$. ¿Es $G$ la de Moore-Penrose?

**Pista.** Usa $g_{11}+2g_{12}+2g_{21}+4g_{22}=1$, o multiplica $AGA$.

**Solución.** $g_{11}+2g_{12}+2g_{21}+4g_{22}=0+1+0+0=1$, así que $AGA=A$. $G\mathbf b=(3,0)$ y $A(3,0)=(3,6)$. No es la de Moore-Penrose: $AG=\begin{pmatrix}0&\tfrac12\\0&1\end{pmatrix}$ no es simétrica, y la solución $(3,0)$ no es la de menor norma, que es $(\tfrac35,\tfrac65)$.

**Ejercicio 13.3** ★★☆. Con $A=\begin{pmatrix}1&0\\0&1\\1&1\end{pmatrix}$ y $\mathbf b=(1,2,0)$, halla la solución mínimo-cuadrática, el residuo y $\lVert\mathbf r\rVert^2$.

**Pista.** Resuelve $A^{\mathsf T}A\mathbf x=A^{\mathsf T}\mathbf b$ con $A^{\mathsf T}A=\begin{pmatrix}2&1\\1&2\end{pmatrix}$.

**Solución.** $A^{\mathsf T}\mathbf b=(1,2)$ y $\hat{\mathbf x}=\tfrac13\begin{pmatrix}2&-1\\-1&2\end{pmatrix}(1,2)=(0,1)$. Entonces $A\hat{\mathbf x}=(0,1,1)$, $\mathbf r=(1,1,-1)$, $A^{\mathsf T}\mathbf r=(0,0)$ y $\lVert\mathbf r\rVert^2=3$.

**Ejercicio 13.4** ★★☆. Usando solo las cuatro condiciones de Penrose y la unicidad ([Teorema 13.13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html#c13-mp-unica)), demuestra que $(A^+)^+=A$ y que $(A^{\mathsf T})^+=(A^+)^{\mathsf T}$.

**Pista.** Para la primera, comprueba que $A$ cumple las cuatro condiciones como candidata a pseudoinversa de $A^+$; para la segunda, haz lo mismo con $(A^+)^{\mathsf T}$ y $A^{\mathsf T}$.

**Solución.** Con $G=A^+$ en el papel de la matriz y $A$ en el de candidata: $A^+AA^+=A^+$ y $AA^+A=A$ son las condiciones (2) y (1) de $A$; y $(A^+A)^{\mathsf T}=A^+A$, $(AA^+)^{\mathsf T}=AA^+$ son (4) y (3). Las cuatro condiciones para $(A^+,A)$ se cumplen, y por unicidad $(A^+)^+=A$. Para la segunda, sea $H=(A^+)^{\mathsf T}$: $A^{\mathsf T}HA^{\mathsf T}=(AA^+A)^{\mathsf T}=A^{\mathsf T}$, $HA^{\mathsf T}H=(A^+AA^+)^{\mathsf T}=H$, $A^{\mathsf T}H=(A^+A)^{\mathsf T}=A^+A$ es simétrica y $HA^{\mathsf T}=(AA^+)^{\mathsf T}=AA^+$ también. Por unicidad, $H=(A^{\mathsf T})^+$.

**Ejercicio 13.5** ★★☆. Ajusta por mínimos cuadrados la recta $y=a+bx$ a los puntos $(0,1)$, $(1,2)$, $(2,2)$ y comprueba que los residuos suman cero.

**Pista.** $X=\begin{pmatrix}1&0\\1&1\\1&2\end{pmatrix}$, $X^{\mathsf T}X=\begin{pmatrix}3&3\\3&5\end{pmatrix}$, $X^{\mathsf T}\mathbf y=(5,6)$.

**Solución.** $\det X^{\mathsf T}X=6$, $(X^{\mathsf T}X)^{-1}=\tfrac16\begin{pmatrix}5&-3\\-3&3\end{pmatrix}$ y $(a,b)=\tfrac16(25-18,\,-15+18)=(\tfrac76,\tfrac12)$. Los residuos son $(-\tfrac16,\tfrac13,-\tfrac16)$ y suman $0$; además $\sum x_ir_i=0+\tfrac13-\tfrac13=0$.

**Ejercicio 13.6** ★★☆. Calcula $A^+$ para $A=\begin{pmatrix}1&1\\1&1\end{pmatrix}$ con la fórmula de rango 1, y verifica las condiciones (1) y (3).

**Pista.** $A^+=A^{\mathsf T}/\lVert A\rVert_F^2$, con $\lVert A\rVert_F^2=4$.

**Solución.** $A^+=\tfrac14A$. Entonces $AA^+=\tfrac14A^2=\tfrac14\begin{pmatrix}2&2\\2&2\end{pmatrix}=\tfrac12\begin{pmatrix}1&1\\1&1\end{pmatrix}$, simétrica (condición 3), y $AA^+A=\tfrac12\begin{pmatrix}1&1\\1&1\end{pmatrix}A=\tfrac12\begin{pmatrix}2&2\\2&2\end{pmatrix}=A$ (condición 1).

**Ejercicio 13.7** ★★★. Sea $G$ una inversa generalizada de $A$. Demuestra que $AG$ y $GA$ son idempotentes de rango $\operatorname{rg}A$, y que $\operatorname{rg}G\ge\operatorname{rg}A$.

**Pista.** Usa $AGA=A$ y que el rango de un producto no supera el de ningún factor.

**Solución.** $(AG)^2=(AGA)G=AG$ y $(GA)^2=G(AGA)=GA$. Como $A=AGA=(AG)A$, $\operatorname{rg}A\le\operatorname{rg}(AG)$, y $\operatorname{rg}(AG)\le\operatorname{rg}A$ porque $AG$ es un producto con factor $A$: son iguales. Igual con $GA$. Y $\operatorname{rg}A=\operatorname{rg}(AGA)\le\operatorname{rg}G$.

**Ejercicio 13.8** ★★★. Si las columnas de $A$ son independientes, demuestra que $A^+=(A^{\mathsf T}A)^{-1}A^{\mathsf T}$ cumple las cuatro condiciones de Penrose.

**Pista.** Calcula $A^+A$ y $AA^+$; la primera es $I_n$.

**Solución.** $A^+A=(A^{\mathsf T}A)^{-1}A^{\mathsf T}A=I_n$, simétrica (condición 4). Entonces $AA^+A=A\,I_n=A$ (1) y $A^+AA^+=I_nA^+=A^+$ (2). Por último, $AA^+=A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$ es simétrica porque $(A^{\mathsf T}A)^{-1}$ lo es (3). Es la matriz de proyección sobre $\operatorname{Col}(A)$ del [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html).

## Con la IA

### Prompt para la IA: Revisar mi pseudoinversa

```
Te paso una matriz $A$ de $2\times2$ o $3\times2$ y la $A^+$ que calculé. No me des la respuesta: dime cuáles de las cuatro condiciones de Penrose cumple mi matriz y cuáles no, con las cuentas, y qué le falta para ser la de Moore-Penrose.
```

### Prompt para la IA: Elegir entre soluciones

```
Dame un sistema $A\mathbf x=\mathbf b$ con infinitas soluciones y otro sin solución, ambos pequeños. Para cada uno, yo te digo qué haría con la pseudoinversa y qué significa geométricamente el resultado; corrígeme si confundo «la de menor norma» con «la que mejor aproxima».
```

## La idea clave

Cuando $A\mathbf x=\mathbf b$ no tiene solución, se resuelve $A\mathbf x=$ la proyección de $\mathbf b$ sobre $\operatorname{Col}(A)$: el residuo queda perpendicular a las columnas y se obtienen las ecuaciones normales $A^{\mathsf T}A\hat{\mathbf x}=A^{\mathsf T}\mathbf b$. Cuando hay muchas soluciones se elige la de menor norma. La pseudoinversa $A^+=V\Sigma^+U^{\mathsf T}$ hace las dos cosas a la vez, para cualquier matriz.

## Pruébate

### Pruébate

- **¿Cuándo tiene solución $A\mathbf x=\mathbf b$ y cuántas?**
  Respuesta: Si y solo si $\mathbf b\in\operatorname{Col}(A)$; entonces son $\mathbf x_p+\operatorname{Nu}(A)$, de dimensión $n-\operatorname{rg}A$.
- **¿Qué cumple una inversa generalizada?**
  Respuesta: $AGA=A$; entonces $G\mathbf b$ resuelve el sistema siempre que sea compatible.
- **¿Qué dicen las ecuaciones normales?**
  Respuesta: $A^{\mathsf T}A\hat{\mathbf x}=A^{\mathsf T}\mathbf b$: el residuo $\mathbf b-A\hat{\mathbf x}$ es perpendicular a las columnas de $A$.
- **¿Cuáles son las cuatro condiciones de Penrose?**
  Respuesta: $AA^+A=A$, $A^+AA^+=A^+$, $(AA^+)^{\mathsf T}=AA^+$ y $(A^+A)^{\mathsf T}=A^+A$.
- **¿Cómo se calcula $A^+$ con la SVD?**
  Respuesta: $A^+=V\Sigma^+U^{\mathsf T}$: se invierten los $\sigma_i>0$ y los ceros se dejan.
- **¿Qué solución entrega $A^+\mathbf b$?**
  Respuesta: La mínimo-cuadrática de menor norma; si el sistema es compatible, su solución de menor norma.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuánto cuesta (en operaciones) resolver mínimos cuadrados con QR frente a la SVD, y cuándo vale la pena pagar el costo extra de la SVD?
   Pista: busca «least squares QR versus SVD cost rank-deficient».
2. ¿Qué es la regularización de Tikhonov (*ridge*) y qué tiene que ver con la pseudoinversa cuando el parámetro tiende a cero?
   Pista: busca «ridge regression pseudoinverse limit».
3. ¿Qué dice el teorema de Gauss-Markov sobre los estimadores de mínimos cuadrados?
   Pista: busca «Gauss-Markov theorem best linear unbiased estimator».
4. ¿Qué es la inversa de Drazin y en qué se diferencia de la de Moore-Penrose?
   Pista: busca «Drazin inverse».
5. ¿Cómo se resuelven mínimos cuadrados ponderados y cuándo se usan?
   Pista: busca «weighted least squares».

## Para saber más

### Para saber más

- [Moore-Penrose inverse](https://en.wikipedia.org/wiki/Moore%E2%80%93Penrose_inverse) · definición, propiedades y casos particulares, en inglés
- [Generalized inverse](https://en.wikipedia.org/wiki/Generalized_inverse) · la familia de inversas y sus condiciones, en inglés
- [Linear least squares](https://en.wikipedia.org/wiki/Linear_least_squares) · ecuaciones normales y otros métodos, en inglés
- [numpy.linalg.lstsq](https://numpy.org/doc/stable/reference/generated/numpy.linalg.lstsq.html) · la función de la práctica, en inglés
- [numpy.linalg.pinv](https://numpy.org/doc/stable/reference/generated/numpy.linalg.pinv.html) · la pseudoinversa por valores singulares, con su umbral rcond, en inglés
- [lm](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/lm.html) · el ajuste de modelos lineales en R, en inglés
