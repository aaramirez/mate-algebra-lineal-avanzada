---
titulo: "Hacia dimensión infinita: espacios de Hilbert"
curso: "Álgebra lineal avanzada"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Hacia dimensión infinita: espacios de Hilbert

*Casi todo lo que se hizo en este curso (ángulos, perpendiculares, proyecciones, mejor aproximación) vale con vectores de tres coordenadas y también con sucesiones infinitas y con funciones, siempre que se cuide una condición: que no falte ningún límite. A un espacio con producto interno al que no le falta ninguno se le llama espacio de Hilbert. Este capítulo lleva la geometría de las proyecciones a ese terreno y muestra que ahí «predecir» y «proyectar» son la misma palabra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Del producto escalar de $\mathbb R^n$ a sucesiones y funciones

En $\mathbb R^n$ el producto interno es una suma de $n$ productos, $\langle\mathbf x,\mathbf y\rangle=\sum_{k=1}^n x_ky_k$ ([Definición 7.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-producto-interno)), y de él salen la norma, los ángulos y las proyecciones. Si se agregan coordenadas, nada se rompe mientras la lista sea finita. La pregunta del capítulo es qué pasa cuando la lista no termina: una **sucesión** $\mathbf x=(x_1,x_2,x_3,\dots)$ o, mirándola como lista de valores en cada punto, una **función**. Una función $f$ en $[a,b]$ es un vector con una coordenada $f(t)$ por cada $t$, y la suma sobre coordenadas se vuelve una integral:

$$
\langle f,g\rangle=\int_a^b f(t)\,\overline{g(t)}\,dt.
$$

La barra es la conjugación del producto hermítico ([Definición 7.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-hermitico)), necesaria si las funciones toman valores complejos; en el caso real no hace nada. Para ver por qué es natural, se muestrea $f$ en $n$ puntos igualmente espaciados con separación $h=\tfrac{b-a}{n}$: el producto escalar de los vectores muestreados, multiplicado por $h$, es una suma de Riemann que tiende a esa integral cuando $n\to\infty$.

*Diagrama: **Tres espacios, una idea.** En $\mathbb R^n$ la suma es finita; en $\ell^2$ es una serie, y por eso hay que exigir que converja; en $L^2$ la suma sobre coordenadas es una integral.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#14-diagrama-1))

Hay dos cuidados. Primero, con infinitos términos el producto puede no existir, así que se restringe a las sucesiones y funciones de norma finita. Segundo, y más delicado, hay que decidir qué espacio de funciones se toma: las continuas en $[a,b]$ con este producto interno son un espacio con producto interno ([Definición 7.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-producto-interno), o [Definición 7.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-hermitico) si son complejas) al que le faltan límites, como se ve en la sección siguiente. Todo lo que se demostró en el curso con la geometría (Cauchy-Schwarz [Teorema 7.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-cauchy-schwarz), Pitágoras [Teorema 7.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-pitagoras), la mejor aproximación [Teorema 8.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-mejor-aproximacion)) sigue valiendo sin cambios en cualquier espacio con producto interno, porque sus demostraciones solo usaron los axiomas. Lo que cambia con la dimensión infinita es la existencia del límite.

## Espacios de Hilbert: $\ell^2$ y $L^2$ como ejemplos (la integral de Lebesgue está en Teoría de la medida)

Una sucesión $(\mathbf x_k)$ de vectores es de **Cauchy** (*Cauchy sequence*) si sus términos se acercan entre sí: $\lVert\mathbf x_j-\mathbf x_k\rVert\to0$ cuando $j,k\to\infty$. En $\mathbb R^n$ toda sucesión de Cauchy converge (es la completitud de $\mathbb R$ coordenada a coordenada). En un espacio con producto interno cualquiera, no.

**Definición 14.1** (espacio de Hilbert). Un **espacio de Hilbert** (*Hilbert space*) es un espacio vectorial $\mathcal H$ sobre $\mathbb K$ con un producto interno $\langle\cdot,\cdot\rangle$ que es **completo** (*complete*) con la norma $\lVert\mathbf x\rVert=\sqrt{\langle\mathbf x,\mathbf x\rangle}$: toda sucesión de Cauchy de $\mathcal H$ converge a un elemento de $\mathcal H$.

*Diagrama: **Capas.** Cada nivel agrega una exigencia al anterior: una norma, que venga de un producto interno, que no falten límites. $\mathbb R^n$ y $\mathbb C^n$ ya son de Hilbert; la novedad está en dimensión infinita.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#14-diagrama-2))

Que la completitud no sobra lo muestra un ejemplo. Sea $f_n(t)=\max(-1,\min(1,nt))$, continua en $[-1,1]$: sube de $-1$ a $1$ en un tramo cada vez más corto alrededor del cero. Para $m>n$, $\lVert f_n-f_m\rVert^2\le\int_{-1/n}^{1/n}4\,dt=\tfrac8n\to0$, así que $(f_n)$ es de Cauchy para la norma $\lVert f\rVert^2=\int_{-1}^1f^2$. Aquí las funciones son reales y la barra sobra. Pero su límite natural es la función signo, $-1$ a la izquierda y $1$ a la derecha, que no es continua: no hay límite dentro de $C[-1,1]$. Con $\lVert f_n-\operatorname{sgn}\rVert^2=\tfrac2{3n}\to0$, el límite existe si se amplía el espacio.

**Ejemplo 14.2** (los dos espacios de Hilbert del capítulo). El espacio $\ell^2$ está formado por las sucesiones $\mathbf x=(x_k)_{k\ge1}$ con $\sum\lvert x_k\rvert^2<\infty$, con $\langle\mathbf x,\mathbf y\rangle=\sum x_k\overline{y_k}$ (el producto hermítico de [Definición 7.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-hermitico), en dimensión infinita). El espacio $L^2[a,b]$ está formado por las funciones medibles $f$ con $\int_a^b\lvert f\rvert^2<\infty$, donde se identifican dos funciones que difieren solo en un conjunto de medida cero, con $\langle f,g\rangle=\int_a^bf\bar g$; para variables aleatorias, $L^2(\Omega,\mathcal F,P)$ con $\langle X,Y\rangle=E[X\bar Y]$. Ambos son espacios de Hilbert.

La integral en $L^2$ es la de Lebesgue, y que $L^2$ sea completo (teorema de Riesz-Fischer) se demuestra en [Teoría de la medida](https://aaramirez.github.io/medida/08-espacios-lp.html); aquí se usa. Para $\ell^2$ la demostración cabe en un párrafo.

**Proposición 14.3** (ℓ² es de Hilbert). El producto de $\ell^2$ está bien definido y $\ell^2$ es completo.

**Demostración · [Proposición 14.3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#c14-l2).** De $\lvert ab\rvert\le\tfrac12(\lvert a\rvert^2+\lvert b\rvert^2)$ sale $\sum\lvert x_ky_k\rvert\le\tfrac12(\lVert\mathbf x\rVert^2+\lVert\mathbf y\rVert^2)<\infty$, así que la serie del producto converge absolutamente. Sea $(\mathbf x^{(j)})$ de Cauchy. Para cada coordenada $k$, $\lvert x^{(j)}_k-x^{(i)}_k\rvert\le\lVert\mathbf x^{(j)}-\mathbf x^{(i)}\rVert$, así que $(x^{(j)}_k)_j$ es de Cauchy en $\mathbb K$ y converge a un número $x_k$. Dado $\varepsilon>0$ hay $J$ con $\lVert\mathbf x^{(j)}-\mathbf x^{(i)}\rVert<\varepsilon$ para $i,j\ge J$; para cada $M$, $\sum_{k\le M}\lvert x^{(j)}_k-x^{(i)}_k\rvert^2<\varepsilon^2$, y haciendo $i\to\infty$ y luego $M\to\infty$ queda $\sum_k\lvert x^{(j)}_k-x_k\rvert^2\le\varepsilon^2$ para $j\ge J$. Eso dice que $\mathbf x^{(j)}-\mathbf x\in\ell^2$, luego $\mathbf x\in\ell^2$ y $\mathbf x^{(j)}\to\mathbf x$. $\blacksquare$

∎

¿Está una sucesión en $\ell^2$? Hay que sumar los cuadrados, y no basta con que los términos tiendan a cero: $x_k=1/k$ tiene $\sum1/k^2=\tfrac{\pi^2}6<\infty$ y está en $\ell^2$, pero $x_k=1/\sqrt k$ tiene $\sum1/k=\infty$ y no. En general $1/k^p$ está en $\ell^2$ si y solo si $2p>1$.

*Diagrama: **Dos sucesiones.** A la izquierda, los cuadrados de los términos de $1/k$ y de $1/\sqrt k$. A la derecha, sus sumas parciales: la primera se estabiliza en $\pi^2/6\approx1{,}645$ y la segunda, la serie armónica, no deja de crecer.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#14-diagrama-3))

> **Laboratorio interactivo: ¿Está en ℓ²? Elige una sucesión y mira las sumas parciales de sus cuadrados; 1/n entra y 1/√n no**
>
> Mueve el exponente de $1/n^p$ (o cambia a una sucesión geométrica) y mira la suma de cuadrados al aumentar el número de términos: se aplana si la sucesión está en $\ell^2$ (despacio si $p$ está cerca de $0{,}5$) y sigue subiendo sin límite si no. La lectura da las sumas con $10,\ 10^2,\dots,10^5$ términos.
>
> Mueve el exponente: la sucesión entra en ℓ² cuando la suma de sus cuadrados termina. Con xₙ = 1/nᵖ eso pasa si y solo si 2p > 1, y 1/n entra pero 1/√n no, aunque las dos tienden a 0.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#14-lab-3

## Conjuntos ortogonales y ortonormales

Lo que hace útil al producto interno es la ortogonalidad. Un **sistema ortonormal** (*orthonormal system*) en $\mathcal H$ es una familia $(\mathbf q_k)_{k\ge1}$ con $\langle\mathbf q_j,\mathbf q_k\rangle=\delta_{jk}$ (se escribe $\mathbf q_k$, como en el [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html), y se deja $\mathbf e_k$ para la base canónica). En dimensión finita ([Proposición 8.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-ortonormal)) los coeficientes $c_k=\langle\mathbf x,\mathbf q_k\rangle$ reconstruyen $\mathbf x$ y $\lVert\mathbf x\rVert^2=\sum c_k^2$. Aquí la suma es infinita y hay que averiguar qué sobrevive. El resultado básico es una desigualdad.

**Teorema 14.4** (desigualdad de Bessel e identidad de Parseval). Sea $(\mathbf q_k)$ un sistema ortonormal en un espacio de Hilbert $\mathcal H$ y $c_k=\langle\mathbf x,\mathbf q_k\rangle$. Entonces:

- **Bessel**: $\sum_{k=1}^\infty\lvert c_k\rvert^2\le\lVert\mathbf x\rVert^2$; en particular la serie converge y $c_k\to0$.
- **Riesz-Fischer**: para toda sucesión $(c_k)\in\ell^2$ la serie $\sum c_k\mathbf q_k$ converge en $\mathcal H$, y su suma tiene esos coeficientes.
- **Parseval**: son equivalentes (a) las combinaciones lineales finitas de los $\mathbf q_k$ son densas en $\mathcal H$ (se dice que el sistema es una **base ortonormal**, *orthonormal basis*, o que es **completo**); (b) $\mathbf x=\sum c_k\mathbf q_k$ para todo $\mathbf x$; (c) $\lVert\mathbf x\rVert^2=\sum\lvert c_k\rvert^2$ para todo $\mathbf x$ (identidad de Parseval); (d) si $\langle\mathbf x,\mathbf q_k\rangle=0$ para todo $k$, entonces $\mathbf x=\mathbf 0$.

*Diagrama: **Bessel en una imagen.** A la izquierda, $\mathbf v=(3,4)$: con $\mathbf e_1$ solo, $9\le25$; con $\mathbf e_1$ y $\mathbf e_2$, $9+16=25$. A la derecha, los coeficientes de $(1,\tfrac12,\tfrac13,\dots)$ en la base canónica: las sumas parciales suben sin pasar de $\pi^2/6$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#14-diagrama-5))

> **Laboratorio interactivo: Bessel en vivo: proyecta un vector sobre más y más vectores ortonormales y mira la suma de cuadrados acercarse a la norma**
>
> Elige un vector de $\mathbb R^8$ y un sistema ortonormal, y sube el número $k$ de vectores usados. Una gráfica muestra la suma $\sum_{j\le k}c_j^2$ frente a $\lVert\mathbf v\rVert^2$; otra, la reconstrucción pegándose al vector. Con el sistema incompleto, la igualdad nunca llega.
>
> Sube k y mira dos cosas a la vez: la suma de cuadrados (izquierda) nunca pasa de ‖v‖², y la reconstrucción (derecha) se pega al vector. Con el sistema incompleto la suma se queda corta para siempre.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#14-lab-4

La idea: con $N$ términos, el residuo es perpendicular a los $\mathbf q_k$ usados, y Pitágoras reparte la norma.

**Demostración · [Teorema 14.4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#c14-bessel).** Sea $\mathbf s_N=\sum_{k\le N}c_k\mathbf q_k$. Como $\mathbf x-\mathbf s_N\perp\mathbf q_k$ para $k\le N$ (porque $\langle\mathbf x-\mathbf s_N,\mathbf q_k\rangle=c_k-c_k=0$), Pitágoras da $\lVert\mathbf x\rVert^2=\lVert\mathbf s_N\rVert^2+\lVert\mathbf x-\mathbf s_N\rVert^2=\sum_{k\le N}\lvert c_k\rvert^2+\lVert\mathbf x-\mathbf s_N\rVert^2$ $(\ast)$. Esto da Bessel, porque el último término es $\ge0$. Riesz-Fischer: para $M<N$, $\lVert\sum_{M<k\le N}c_k\mathbf q_k\rVert^2=\sum_{M<k\le N}\lvert c_k\rvert^2$, que es pequeño si $\sum\lvert c_k\rvert^2<\infty$: las sumas parciales son de Cauchy y, por completitud, convergen; el producto con cada $\mathbf q_j$ pasa al límite y da $c_j$. Parseval: (c)$\Leftrightarrow$(b) es $(\ast)$ con $N\to\infty$, porque $\lVert\mathbf x-\mathbf s_N\rVert\to0$ equivale a que la suma de cuadrados llegue a $\lVert\mathbf x\rVert^2$. (b)$\Rightarrow$(a) es inmediato, pues $\mathbf s_N$ son combinaciones finitas. (a)$\Rightarrow$(d): si $\mathbf x\perp\mathbf q_k$ para todo $k$ es perpendicular a todas las combinaciones finitas y, por densidad y continuidad del producto, a sí mismo: $\mathbf x=\mathbf 0$. (d)$\Rightarrow$(b): $\mathbf s=\sum c_k\mathbf q_k$ existe por Riesz-Fischer y $\mathbf x-\mathbf s$ es perpendicular a todos los $\mathbf q_k$, así que es $\mathbf 0$. $\blacksquare$

∎

Hay dos sistemas ortonormales clásicos de funciones. En $L^2[-1,1]$, los **polinomios de Legendre** (*Legendre polynomials*) $P_0=1$, $P_1=x$, $P_2=\tfrac12(3x^2-1)$, $P_3=\tfrac12(5x^3-3x)$,… cumplen $\int_{-1}^1P_mP_n=\tfrac2{2n+1}\delta_{mn}$, y $\sqrt{\tfrac{2n+1}2}P_n$ es ortonormal; se obtienen aplicando Gram-Schmidt ([Teorema 8.4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html#c08-gram-schmidt)) a $1,x,x^2,\dots$. En $L^2[-\pi,\pi]$, el sistema trigonométrico $\tfrac1{\sqrt{2\pi}}$, $\tfrac{\cos kt}{\sqrt\pi}$, $\tfrac{\sin kt}{\sqrt\pi}$. Ambos son completos: los polinomios son densos por el teorema de Weierstrass, y los trigonométricos por el de Fejér (se demuestran en Análisis; aquí se usan).

*Diagrama: **Los primeros polinomios de Legendre.** Cada $P_n$ cruza el cero $n$ veces y es ortogonal a todos los de grado menor, por eso los coeficientes de una función no cambian al agregar términos.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#14-diagrama-4))

**Ejemplo 14.5** (Parseval y π²/8). La onda cuadrada $f(t)=-1$ en $(-\pi,0)$ y $1$ en $(0,\pi)$ tiene $\lVert f\rVert^2=2\pi$ y, respecto de $\tfrac{\sin kt}{\sqrt\pi}$, coeficiente $\tfrac1{\sqrt\pi}\cdot2\int_0^\pi\sin kt\,dt=\tfrac4{k\sqrt\pi}$ para $k$ impar y $0$ para $k$ par; los coeficientes de cosenos son $0$ por ser $f$ impar. Parseval da $2\pi=\sum_{k\ \text{impar}}\tfrac{16}{\pi k^2}$, es decir $\sum_{k\ \text{impar}}\tfrac1{k^2}=1+\tfrac19+\tfrac1{25}+\cdots=\tfrac{\pi^2}8$, y de ahí $\sum\tfrac1{k^2}=\tfrac43\cdot\tfrac{\pi^2}8=\tfrac{\pi^2}6$: una suma de series sacada de una igualdad de normas.

**Ejemplo 14.6** (la serie de f(t) = t). La función $f(t)=t$ en $[-\pi,\pi]$ tiene $\lVert f\rVert^2=\int_{-\pi}^{\pi}t^2\,dt=\tfrac{2\pi^3}3$. Es impar, así que solo cuentan los senos: $\langle f,\tfrac{\sin kt}{\sqrt\pi}\rangle=\tfrac1{\sqrt\pi}\int_{-\pi}^{\pi}t\sin kt\,dt=\tfrac{2\sqrt\pi\,(-1)^{k+1}}k$. Parseval da $\tfrac{2\pi^3}3=\sum_{k\ge1}\tfrac{4\pi}{k^2}$, otra vez $\sum\tfrac1{k^2}=\tfrac{\pi^2}6$, ahora con todos los $k$. Dos funciones distintas, el mismo número: la identidad de Parseval es una máquina de sumas.

## El teorema de la proyección ortogonal

La mejor aproximación de un vector por un subespacio es el corazón de los capítulos 8 y 13. El **teorema de la proyección** (*projection theorem*) la extiende a dimensión infinita. En dimensión finita todo subespacio es cerrado y completo; en infinita hay que pedirlo.

**Teorema 14.7** (teorema de la proyección). Sea $M$ un subespacio **cerrado** de un espacio de Hilbert $\mathcal H$ y $\mathbf x\in\mathcal H$. Existe un único $\mathbf m\in M$ que minimiza $\lVert\mathbf x-\mathbf m\rVert$, y se caracteriza por $\mathbf x-\mathbf m\perp M$. Así, todo $\mathbf x$ se escribe de una sola manera como $\mathbf x=\mathbf m+\mathbf n$ con $\mathbf m\in M$ y $\mathbf n\in M^\perp$: $\mathcal H=M\oplus M^\perp$. Si $(\mathbf q_k)$ es una base ortonormal de $M$, $\mathbf m=P_M\mathbf x=\sum\langle\mathbf x,\mathbf q_k\rangle\mathbf q_k$.

**Ejemplo 14.8** (proyectar x² sobre las rectas de L²[−1, 1]). Sea $M=\operatorname{gen}\{1,x\}$, subespacio de dimensión finita (y por tanto cerrado) de $L^2[-1,1]$. Como $1\perp x$, la proyección de $x^2$ es $\tfrac{\langle x^2,1\rangle}{\langle1,1\rangle}\cdot1+\tfrac{\langle x^2,x\rangle}{\langle x,x\rangle}x=\tfrac{2/3}2=\tfrac13$, pues $\langle x^2,x\rangle=0$. El error es $\lVert x^2-\tfrac13\rVert^2=\lVert x^2\rVert^2-\lVert\tfrac13\rVert^2=\tfrac25-\tfrac29=\tfrac8{45}$. Con $P_2=\tfrac12(3x^2-1)$, $x^2=\tfrac13+\tfrac23P_2$: tres polinomios de Legendre bastan y el error pasa a $0$.

> **Laboratorio interactivo: Proyectar una función: aproxima una función con polinomios ortogonales y mira cómo baja el error en media cuadrática**
>
> Elige una función y sube el grado $N$: la gráfica muestra $P_Nf$, la proyección de $f$ sobre los polinomios de grado $\le N$ en $L^2[-1,1]$, y otra gráfica el error $\lVert f-P_Nf\rVert$. La lectura da los coeficientes, que no cambian al subir $N$, y la igualdad de Pitágoras.
>
> Sube el grado N con el deslizador: la proyección se pega a la función y el error (a la derecha) baja. Los coeficientes de la lectura no cambian al subir el grado: solo se agregan nuevos.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#14-lab-1

La idea: una sucesión de puntos de $M$ cada vez más cerca de $\mathbf x$ es de Cauchy por la **ley del paralelogramo** (*parallelogram law*), y como $M$ es completo converge; el límite es el punto más cercano.

**Demostración · [Teorema 14.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#c14-proyeccion).** Sea $d=\inf_{\mathbf y\in M}\lVert\mathbf x-\mathbf y\rVert$ y $\mathbf m_k\in M$ con $\lVert\mathbf x-\mathbf m_k\rVert\to d$. La ley del paralelogramo, $\lVert\mathbf u+\mathbf v\rVert^2+\lVert\mathbf u-\mathbf v\rVert^2=2\lVert\mathbf u\rVert^2+2\lVert\mathbf v\rVert^2$, con $\mathbf u=\mathbf x-\mathbf m_j$ y $\mathbf v=\mathbf x-\mathbf m_k$, da

$$
\lVert\mathbf m_j-\mathbf m_k\rVert^2=2\lVert\mathbf x-\mathbf m_j\rVert^2+2\lVert\mathbf x-\mathbf m_k\rVert^2-4\Bigl\lVert\mathbf x-\tfrac{\mathbf m_j+\mathbf m_k}2\Bigr\rVert^2\le2\lVert\mathbf x-\mathbf m_j\rVert^2+2\lVert\mathbf x-\mathbf m_k\rVert^2-4d^2,
$$

porque el punto medio está en $M$ y dista de $\mathbf x$ al menos $d$. El lado derecho tiende a $2d^2+2d^2-4d^2=0$: $(\mathbf m_k)$ es de Cauchy. Como $\mathcal H$ es completa, converge a algún $\mathbf m$, y como $M$ es cerrado, $\mathbf m\in M$, con $\lVert\mathbf x-\mathbf m\rVert=d$. Perpendicularidad: para $\mathbf y\in M$ y $t$ real, $\lVert\mathbf x-\mathbf m-t\mathbf y\rVert^2=d^2-2t\operatorname{Re}\langle\mathbf x-\mathbf m,\mathbf y\rangle+t^2\lVert\mathbf y\rVert^2\ge d^2$ para todo $t$, lo que obliga a $\operatorname{Re}\langle\mathbf x-\mathbf m,\mathbf y\rangle=0$; con $\mathrm i\mathbf y$ en lugar de $\mathbf y$ se obtiene la parte imaginaria. Unicidad: si $\mathbf m'$ cumple también $\mathbf x-\mathbf m'\perp M$, entonces $\mathbf m-\mathbf m'\in M$ es perpendicular a $\mathbf m-\mathbf m'=(\mathbf x-\mathbf m')-(\mathbf x-\mathbf m)$, y $\lVert\mathbf m-\mathbf m'\rVert^2=0$. La descomposición es $\mathbf x=\mathbf m+(\mathbf x-\mathbf m)$, y la fórmula con la base ortonormal es la de Parseval aplicada a $M$. $\blacksquare$

∎

Por Pitágoras, para todo $\mathbf y\in M$ se tiene $\lVert\mathbf x-\mathbf y\rVert^2=\lVert\mathbf x-\mathbf m\rVert^2+\lVert\mathbf m-\mathbf y\rVert^2$, y por eso $\mathbf m$ gana. Es el mismo teorema que en $\mathbb R^3$, con la completitud como único ingrediente nuevo.

*Diagrama: **La proyección.** El punto $\mathbf m=P_M\mathbf x$ es el más cercano de $M$, el residuo $\mathbf x-\mathbf m$ es perpendicular a $M$ y cualquier otro $\mathbf y\in M$ queda más lejos, por Pitágoras.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#14-diagrama-6))

### Práctica (en la terminal): Proyectar una función sobre polinomios de Legendre

Vas a proyectar $e^x$ sobre los primeros polinomios de Legendre con NumPy, a ver que el error baja con cada término y que los coeficientes anteriores no cambian, y a compararlo con el ajuste en la base de monomios, donde sí cambian (el mismo polinomio, escrito en otra base). Las prácticas del curso usan una misma carpeta, `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `legendre.py`.

```
"""Proyectar una función sobre polinomios de Legendre con NumPy.

Uso: python legendre.py
"""
import numpy as np
from numpy.polynomial import legendre as L
from numpy.polynomial import polynomial as P

np.set_printoptions(precision=4, suppress=True)

# Muestreo en los nodos de Gauss-Legendre: sum(w * g(x)) aproxima la integral de g en [-1, 1]
x, w = L.leggauss(200)
f = np.exp(x)  # la función que se proyecta

def producto(g, h):
    """Producto interno de L2[-1, 1], por cuadratura."""
    return np.sum(w * g * h)

N = 6
base = [L.legval(x, [0] * n + [1]) for n in range(N + 1)]  # P_0, ..., P_N muestreados
G = np.array([[producto(a, b) for b in base] for a in base])
print("diagonal de la matriz de Gram de los P_n:", np.diag(G))
print("2/(2n+1)                                :", 2 / (2 * np.arange(N + 1) + 1))
print("mayor entrada fuera de la diagonal      :", np.abs(G - np.diag(np.diag(G))).max())

c = np.array([producto(f, p) / producto(p, p) for p in base])  # coeficientes de Fourier-Legendre
print("\ncoeficientes c_n:", c)
for k in range(N + 1):
    resto = f - L.legval(x, c[: k + 1])
    print(f"hasta grado {k}: error en media cuadrática = {np.sqrt(producto(resto, resto)):.6f}")

# En la base de monomios, en cambio, los coeficientes cambian al agregar términos.
# Los pesos w de la cuadratura (polyfit pide su raíz) hacen que el ajuste sea la proyección en L2
for grado in (2, 4):
    monomios = P.polyfit(x, f, grado, w=np.sqrt(w))
    print(f"\nmonomios, grado {grado}, ajuste con pesos      :", monomios)
    print(f"Legendre, grado {grado}, escrita en monomios   :", L.leg2poly(c[: grado + 1]))
print("\ncoeficientes de Legendre, grado 2:", c[:3])
print("coeficientes de Legendre, grado 4:", c[:5])
```

2. Córrelo:

```
# Windows
python legendre.py

# macOS y Linux
python3 legendre.py
```

En esta máquina, la salida fue:

```
diagonal de la matriz de Gram de los P_n: [2.     0.6667 0.4    0.2857 0.2222 0.1818 0.1538]
2/(2n+1)                                : [2.     0.6667 0.4    0.2857 0.2222 0.1818 0.1538]
mayor entrada fuera de la diagonal      : 1.1737139038459077e-14

coeficientes c_n: [1.1752 1.1036 0.3578 0.0705 0.01   0.0011 0.0001]
hasta grado 0: error en media cuadrática = 0.929873
hasta grado 1: error en media cuadrática = 0.229462
hasta grado 2: error en media cuadrática = 0.037955
hasta grado 3: error en media cuadrática = 0.004721
hasta grado 4: error en media cuadrática = 0.000470
hasta grado 5: error en media cuadrática = 0.000039
hasta grado 6: error en media cuadrática = 0.000003

monomios, grado 2, ajuste con pesos      : [0.9963 1.1036 0.5367]
Legendre, grado 2, escrita en monomios   : [0.9963 1.1036 0.5367]

monomios, grado 4, ajuste con pesos      : [1.     0.998  0.4994 0.1761 0.0436]
Legendre, grado 4, escrita en monomios   : [1.     0.998  0.4994 0.1761 0.0436]

coeficientes de Legendre, grado 2: [1.1752 1.1036 0.3578]
coeficientes de Legendre, grado 4: [1.1752 1.1036 0.3578 0.0705 0.01  ]
```

**Qué observar:** la matriz de Gram es diagonal, con $2/(2n+1)$ (los $P_n$ son ortogonales). Cada término nuevo reduce el error, de $0{,}93$ a $0{,}000003$ en seis pasos, y los coeficientes $c_0,c_1,c_2$ son los mismos en la proyección de grado 2 y en la de grado 4. En la base de monomios, al pasar de grado 2 a grado 4 cambian todos los coeficientes ($0{,}9963\to1{,}0000$, $1{,}1036\to0{,}9980$…), porque los monomios no son ortogonales: ese es el valor práctico de una base ortonormal. Los pesos `w` de la cuadratura hacen que el ajuste de `polyfit` sea la proyección en $L^2[-1,1]$ y no un ajuste sobre puntos sueltos: por eso el polinomio de Legendre, convertido a monomios con `leg2poly`, coincide con él cifra por cifra.

## Convergencia en media cuadrática

Con la norma de $L^2$ aparece una manera nueva de converger.

**Definición 14.9** (convergencia en media cuadrática). Una sucesión $(f_n)$ **converge en media cuadrática** (*converges in mean square*, o en $L^2$) a $f$ si $\lVert f_n-f\rVert^2=\int_a^b\lvert f_n-f\rvert^2\to0$. Para variables aleatorias, $E[\lvert X_n-X\rvert^2]\to0$.

No coincide con converger en cada punto (convergencia **puntual**, *pointwise convergence*), ni uniformemente (convergencia **uniforme**, *uniform convergence*), y conviene verlo con ejemplos. Si $f_n\to f$ uniformemente en $[a,b]$, entonces $\lVert f_n-f\rVert^2\le(b-a)\sup\lvert f_n-f\rvert^2\to0$: la convergencia uniforme implica la de media cuadrática. Las otras direcciones fallan.

- **Media cuadrática sin convergencia puntual** (la «máquina de escribir»). Para cada $m\ge0$ y $0\le j<2^m$ se toma el indicador del intervalo $[\,j2^{-m},(j+1)2^{-m})$, que vale $1$ dentro y $0$ fuera, y se ordenan: primero el de $m=0$, luego los dos de $m=1$, luego los cuatro de $m=2$, etc. Su norma es $\lVert f_n\rVert=\sqrt{2^{-m}}\to0$, de modo que $f_n\to0$ en media cuadrática. Pero cada $t_0\in[0,1)$ cae, en cada piso $m$, en exactamente un intervalo: $f_n(t_0)=1$ infinitas veces y, como en cada piso desde $m=1$ hay otros intervalos, $f_n(t_0)=0$ infinitas veces. No converge en ningún punto de $[0,1)$.
- **Convergencia puntual sin media cuadrática.** $f_n=n\cdot\mathbf 1_{(0,1/n)}$ cumple $f_n(t)\to0$ para todo $t$ (en cuanto $1/n\le t$ vale $0$), pero $\lVert f_n\rVert^2=n^2\cdot\tfrac1n=n\to\infty$.

*Diagrama: **Quién implica a quién.** La uniforme implica a las otras dos en un intervalo finito; ni la puntual ni la de media cuadrática se implican entre sí, y cada contraejemplo es una de las dos sucesiones de arriba.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#14-diagrama-7))

> **Laboratorio interactivo: Media cuadrática frente a puntual: mira una sucesión de intervalos cada vez más estrechos cuya integral se apaga aunque en ningún punto converja**
>
> Recorre $n$ en la sucesión de indicadores de intervalos que barren $[0,1)$: la norma $\lVert f_n\rVert_2$ baja a $0$, pero $f_n(t_0)$ en un punto fijo vale $1$ y $0$ una y otra vez, sin converger. La segunda opción, el pico en el origen, hace lo contrario: converge en cada punto y la norma explota o se queda quieta según el exponente.
>
> A la izquierda, la función fₙ y el punto t₀ (cámbialo con su deslizador). A la derecha, para todos los n: la norma ‖fₙ‖₂ (azul) y el valor fₙ(t₀) (naranja). Mira qué sucesión tiende a 0 de una manera y no de la otra.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#14-lab-5

Parseval convierte la convergencia en media cuadrática en un problema de series. Si $(\mathbf q_k)$ es una base ortonormal, por $(\ast)$ del teorema de Bessel $\lVert\mathbf x-\mathbf s_N\rVert^2=\sum_{k>N}\lvert c_k\rvert^2\to0$: las sumas parciales de la serie de Fourier de **cualquier** $f\in L^2$ convergen a $f$ en media cuadrática. Eso no dice nada puntual (la convergencia puntual casi en todas partes es el teorema de Carleson, de 1966, bastante más difícil), y se nota en la onda cuadrada: cerca del salto las sumas parciales se pasan de $1$ y su máximo tiende a $1{,}179$, no a $1$ (**fenómeno de Gibbs**, *Gibbs phenomenon*), pero la región donde se pasan se hace tan angosta que el error cuadrático se apaga.

*Diagrama: **La onda cuadrada y sus sumas parciales** $S_M=\tfrac4\pi\sum_{k\le M,\,k\text{ impar}}\tfrac{\operatorname{sen}kt}k$. El error en media cuadrática, $2\pi-\tfrac{16}\pi\sum_{k\le M,\,k\text{ impar}}\tfrac1{k^2}$, baja a $0$ aunque el sobrepaso de Gibbs permanezca.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#14-diagrama-9))

## La mejor predicción lineal y la esperanza condicional como proyecciones en $L^2$

El espacio $L^2(\Omega,\mathcal F,P)$ de las variables aleatorias reales de varianza finita, con $\langle X,Y\rangle=E[XY]$, es de Hilbert. Allí la norma al cuadrado es el error cuadrático medio, $\lVert Y-\hat Y\rVert^2=E[(Y-\hat Y)^2]$, y «la mejor predicción de $Y$ dentro de una familia» es la proyección de $Y$ sobre esa familia. Que la familia sea un subespacio cerrado es lo que garantiza el [Teorema 14.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#c14-proyeccion).

Si se quiere predecir $Y$ con una función cualquiera de $X$, la familia es $\mathcal H_X=\{g(X):E[g(X)^2]<\infty\}$, un subespacio cerrado de $L^2$. Es subespacio porque la suma y los múltiplos de funciones de $X$ son funciones de $X$. Es cerrado porque, con $P_X$ la ley de $X$, $E[g(X)^2]=\int g^2\,dP_X$: $g(X)\mapsto g$ conserva la norma y lleva $\mathcal H_X$ sobre $L^2(P_X)$, que es completo, y un subespacio completo de un espacio normado es cerrado.

**Teorema 14.10** (la esperanza condicional es una proyección). Sea $Y\in L^2$. La proyección ortogonal de $Y$ sobre $\mathcal H_X$ es $E[Y\mid X]$, la **esperanza condicional** (*conditional expectation*) de $Y$ dado $X$. Por lo tanto, $E[Y\mid X]$ es la función de $X$ que minimiza $E[(Y-g(X))^2]$, y

$$
E[Y^2]=E\bigl[E[Y\mid X]^2\bigr]+E\bigl[(Y-E[Y\mid X])^2\bigr],
$$

de donde, aplicando esto a $Y-E[Y]$, $\operatorname{Var}Y=\operatorname{Var}E[Y\mid X]+E[\operatorname{Var}(Y\mid X)]$.

**Demostración · [Teorema 14.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#c14-esperanza).** La esperanza condicional se define por la propiedad de promedios parciales: $E[Y\mid X]$ es la variable $\sigma(X)$-medible $W$ con $E[(Y-W)\mathbf 1_A]=0$ para todo evento $A$ determinado por $X$. Sea $P_{X}Y$ la proyección de $Y$ sobre $\mathcal H_X$, que existe y es única por el teorema de la proyección. Cumple $Y-P_XY\perp\mathcal H_X$; en particular, $\mathbf 1_A=g(X)\in\mathcal H_X$ para cada evento $A=\{X\in B\}$, así que $E[(Y-P_XY)\mathbf 1_A]=0$: $P_XY$ tiene la propiedad que define a $E[Y\mid X]$. Como esa propiedad determina la variable salvo conjuntos de probabilidad cero, $P_XY=E[Y\mid X]$. Lo demás es el teorema de la proyección: el mínimo del error cuadrático y, por Pitágoras, $\lVert Y\rVert^2=\lVert P_XY\rVert^2+\lVert Y-P_XY\rVert^2$. $\blacksquare$

∎

Si solo se permiten **rectas**, $\hat Y=a+bX$, la familia es el subespacio de dimensión 2 $\operatorname{gen}\{1,X\}$, y las condiciones de perpendicularidad $E[Y-a-bX]=0$ y $E[(Y-a-bX)X]=0$ son las ecuaciones normales del capítulo 13 con la matriz de Gram $\begin{pmatrix}1&E[X]\\E[X]&E[X^2]\end{pmatrix}$. Se resuelven en

$$
b=\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}X},\qquad a=E[Y]-b\,E[X],\qquad E[(Y-\hat Y)^2]=(1-\rho^2)\operatorname{Var}Y,
$$

con $\rho$ la correlación, que ya se vio ([Definición 7.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-correlacion)) como el coseno entre $X-E[X]$ y $Y-E[Y]$. La recta de regresión del capítulo 13 es la misma proyección, con $\langle u,v\rangle=\tfrac1n\sum u_iv_i$ en lugar de la esperanza.

*Diagrama: **Una cadena de proyecciones.** $Y$ se proyecta sobre las funciones de $X$ y da $E[Y\mid X]$; esa se proyecta sobre las rectas y da la mejor predicción lineal; y esa, sobre las constantes, da $E[Y]$. Con $X$ uniforme en $\{-1,0,1\}$ y $Y=X^2$, los errores son $0$, $\tfrac29$ y $\tfrac29$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#14-diagrama-8))

**Ejemplo 14.11** (cuando la recta no basta). Sea $X$ uniforme en $\{-1,0,1\}$ y $Y=X^2$. Como $Y$ es función de $X$, $E[Y\mid X]=X^2$ y el error es $0$. Pero $\operatorname{Cov}(X,Y)=E[X^3]-E[X]E[X^2]=0$, así que $b=0$, $a=E[Y]=\tfrac23$ y la mejor recta es la constante $\tfrac23$, con error $\operatorname{Var}Y=\tfrac23-\tfrac49=\tfrac29$. La esperanza condicional siempre predice al menos tan bien como la mejor recta; coinciden, por ejemplo, cuando $(X,Y)$ es normal bivariante, y en ese caso la proyección sobre las funciones de $X$ ya es una recta.

> **Laboratorio interactivo: La mejor predicción: mueve la correlación entre dos variables y mira la recta de predicción como proyección**
>
> Con $X$ e $Y$ estandarizadas y correlación $\rho$, cambia la pendiente $m$ de la recta $y=mx$ y mira cómo cambia el error cuadrático medio, $1-2\rho m+m^2$: el mínimo, $1-\rho^2$, está en $m=\rho$, la proyección. La lectura da el ángulo entre $X$ e $Y$ en $L^2$ y el triángulo rectángulo del error.
>
> Arrastra el punto naranja de la recta (en x = 2) para cambiar su pendiente, o usa el deslizador. A la derecha, el error cuadrático medio de cada recta: el mínimo está exactamente en m = ρ, que es proyectar Y sobre X.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html#14-lab-2

> **En la práctica.** **Fourier, compresión y Kalman.** Una base ortonormal permite guardar una señal con pocos números: se expresa en la base y se conservan solo los coeficientes grandes, y por Parseval el error cuadrático es exactamente la suma de los cuadrados de los descartados. Eso hacen, con variantes de la transformada del coseno, el formato de imagen JPEG (*Joint Photographic Experts Group*) y los de audio MP3 (*MPEG-1 Audio Layer III*) y AAC (*Advanced Audio Coding*). Y el filtro de Kalman (1960), que se usó en la navegación del programa Apollo y hoy corre en teléfonos y vehículos, calcula en cada instante la mejor predicción lineal del estado de un sistema dadas las mediciones hasta ese momento: es la proyección de este capítulo, actualizada con cada medición nueva.

## Operadores y la teoría general están en Análisis funcional

Quedan fuera tres cosas que este capítulo no desarrolla. Los **operadores** lineales entre espacios de Hilbert: su continuidad, su adjunto y el teorema espectral para los compactos autoadjuntos, que es el teorema espectral del [capítulo 9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html) en dimensión infinita. El **teorema de representación de Riesz**, que dice que todo funcional lineal continuo es $\langle\cdot,\mathbf y\rangle$ para un único $\mathbf y$: en dimensión finita es el isomorfismo $V\cong V^*$ del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html), y en dimensión infinita exige continuidad. Y la clasificación de los espacios de Hilbert: todo espacio de Hilbert separable de dimensión infinita es isométrico a $\ell^2$, y la elección de una base ortonormal es la que da el isomorfismo. Todo esto se desarrolla en [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/temario.html).

## Ejercicios

**Ejercicio 14.1** ★☆☆. Decide cuáles de las sucesiones están en $\ell^2$: $(1/k)$, $(1/\sqrt k)$, $(k^{-0{,}6})$, $(2^{-k})$, $((-1)^k)$. Calcula $\lVert(2^{-k})_{k\ge1}\rVert$.

**Pista.** Suma los cuadrados: $1/k^{2p}$ converge si y solo si $2p>1$.

**Solución.** $(1/k)$: sí, $\sum1/k^2=\tfrac{\pi^2}6$. $(1/\sqrt k)$: no, $\sum1/k$ diverge. $(k^{-0{,}6})$: sí, $\sum k^{-1{,}2}<\infty$. $(2^{-k})$: sí. $((-1)^k)$: no, sus cuadrados son todos $1$. Para $(2^{-k})$: $\sum_{k\ge1}4^{-k}=\tfrac13$, norma $\tfrac1{\sqrt3}\approx0{,}577$.

**Ejercicio 14.2** ★☆☆. Comprueba que $P_1=x$ y $P_2=\tfrac12(3x^2-1)$ son ortogonales en $L^2[-1,1]$ y calcula $\lVert P_2\rVert^2$.

**Pista.** $xP_2$ es una función impar.

**Solución.** $\int_{-1}^1x\cdot\tfrac12(3x^2-1)\,dx=0$ por ser el integrando impar. $\lVert P_2\rVert^2=\tfrac14\int_{-1}^1(9x^4-6x^2+1)\,dx=\tfrac14\bigl(\tfrac{18}5-4+2\bigr)=\tfrac25$, igual a $\tfrac2{2\cdot2+1}$.

**Ejercicio 14.3** ★★☆. Halla la proyección de $f(x)=x^3$ sobre $M=\operatorname{gen}\{1,x\}$ en $L^2[-1,1]$ y el cuadrado del error.

**Pista.** $1\perp x$; usa $\langle x^3,x\rangle=\int x^4$ y $\langle x^3,1\rangle=0$.

**Solución.** El coeficiente de $x$ es $\tfrac{\langle x^3,x\rangle}{\langle x,x\rangle}=\tfrac{2/5}{2/3}=\tfrac35$ y el de $1$ es $0$: $P_Mf=\tfrac35x$. El error es $\lVert x^3\rVert^2-\lVert\tfrac35x\rVert^2=\tfrac27-\tfrac9{25}\cdot\tfrac23=\tfrac27-\tfrac6{25}=\tfrac8{175}$.

**Ejercicio 14.4** ★★☆. Con el ejemplo de Parseval de la onda cuadrada, deduce $\sum_{k\ge0}\tfrac1{(2k+1)^2}=\tfrac{\pi^2}8$ y luego $\sum_{k\ge1}\tfrac1{k^2}=\tfrac{\pi^2}6$.

**Pista.** Los términos pares son $\tfrac14\sum_{k\ge1}\tfrac1{k^2}$.

**Solución.** Parseval da $2\pi=\tfrac{16}\pi\sum_{k\text{ impar}}\tfrac1{k^2}$, luego esa suma es $\tfrac{\pi^2}8$. Si $S=\sum_{k\ge1}\tfrac1{k^2}$, los términos pares suman $\tfrac S4$, así que $S=\tfrac{\pi^2}8+\tfrac S4$ y $S=\tfrac43\cdot\tfrac{\pi^2}8=\tfrac{\pi^2}6$.

**Ejercicio 14.5** ★★★. Sea $M\subset\ell^2$ el subespacio de las sucesiones con solo un número finito de términos no nulos, y $\mathbf x=(1,\tfrac12,\tfrac13,\dots)\in\ell^2$. Demuestra que $M^\perp=\{\mathbf 0\}$ y que $\mathbf x$ no tiene un punto más cercano en $M$. ¿Qué hipótesis del teorema de la proyección falla?

**Pista.** Para la primera parte, los vectores canónicos $\mathbf e_k$ están en $M$. Para la segunda, corta $\mathbf x$ en el término $N$ y mide el resto.

**Solución.** Si $\mathbf y\perp M$, entonces $y_k=\langle\mathbf y,\mathbf e_k\rangle=0$ para todo $k$, y $\mathbf y=\mathbf 0$. Sea $\mathbf s_N=(1,\dots,\tfrac1N,0,\dots)\in M$: $\lVert\mathbf x-\mathbf s_N\rVert^2=\sum_{k>N}\tfrac1{k^2}\to0$, así que la distancia de $\mathbf x$ a $M$ es $0$; pero $\mathbf x\notin M$, y ningún punto de $M$ está a distancia $0$. No hay punto más cercano. Falla que $M$ sea cerrado (su cierre es todo $\ell^2$): además $M\oplus M^\perp=M\ne\ell^2$, y no hay descomposición de $\mathbf x$.

**Ejercicio 14.6** ★★☆. Demuestra que si $(\mathbf q_k)$ es ortonormal en un espacio de Hilbert, entonces $\langle\mathbf x,\mathbf q_k\rangle\to0$ para todo $\mathbf x$, aunque $\lVert\mathbf q_k\rVert=1$ para todo $k$.

**Pista.** Bessel dice que $\sum\lvert c_k\rvert^2$ converge.

**Solución.** Por Bessel, $\sum_k\lvert\langle\mathbf x,\mathbf q_k\rangle\rvert^2\le\lVert\mathbf x\rVert^2<\infty$, y el término general de una serie convergente tiende a $0$. Los $\mathbf q_k$ no tienden a $0$ en norma, pero «se alejan en perpendicular» de cualquier $\mathbf x$ fijo.

**Ejercicio 14.7** ★★★. Sea $f_n=n^a\mathbf 1_{(0,1/n)}$ en $[0,1]$. Muestra que $f_n\to0$ puntualmente para todo $a$, y decide para qué $a$ converge en media cuadrática.

**Pista.** Calcula $\lVert f_n\rVert^2=n^{2a}\cdot\tfrac1n$.

**Solución.** Para $t>0$, $f_n(t)=0$ en cuanto $n\ge1/t$; en $t=0$ la función vale $0$ (el intervalo es abierto). Así que $f_n\to0$ en todo punto para cualquier $a$. Pero $\lVert f_n\rVert^2=n^{2a-1}$: tiende a $0$ si y solo si $a<\tfrac12$; vale $1$ para todo $n$ si $a=\tfrac12$; y diverge si $a>\tfrac12$. Entonces converge en media cuadrática solo para $a<\tfrac12$.

**Ejercicio 14.8** ★★★. Sea $(X,Y)$ con $X$ uniforme en $\{-1,0,1\}$ y $Y=X^2$. Verifica el Pitágoras entre los tres niveles: $\lVert Y\rVert^2=\lVert E[Y]\rVert^2+\lVert E[Y\mid X]-E[Y]\rVert^2+\lVert Y-E[Y\mid X]\rVert^2$.

**Pista.** Como $E[Y\mid X]=Y$, el último sumando es $0$; calcula los otros dos.

**Solución.** $\lVert Y\rVert^2=E[Y^2]=\tfrac23$. Los tres sumandos valen $\tfrac49$, $\operatorname{Var}E[Y\mid X]=\operatorname{Var}Y=\tfrac29$ (porque $E[Y\mid X]=Y$) y $0$, y suman $\tfrac49+\tfrac29+0=\tfrac23$. Es el desglose «media, parte explicada por $X$, resto».

## Con la IA

### Prompt para la IA: Revisar mi demostración

```
Te paso mi demostración de que una sucesión de Cauchy en $\ell^2$ converge, o del teorema de la proyección. No me la reescribas: dime en qué línea uso completitud, si en algún paso doy por hecho que el límite pertenece al espacio o al subespacio, y qué falla si el subespacio no es cerrado.
```

### Prompt para la IA: Predecir es proyectar

```
Dame dos variables aleatorias discretas pequeñas, con $E[Y\mid X]$ distinta de la mejor recta. Para cada una, yo calculo $E[Y\mid X]$, la mejor recta y los dos errores cuadráticos, y tú me dices si el orden de los errores es el correcto y por qué la esperanza condicional nunca puede perder contra la recta.
```

## La idea clave

La geometría de las proyecciones sigue valiendo en dimensión infinita, con una condición: que el espacio sea completo, es decir, un espacio de Hilbert. Entonces toda base ortonormal reparte la norma (Parseval), la mejor aproximación por un subespacio cerrado existe y es única (teorema de la proyección), y predecir es proyectar: $E[Y\mid X]$ es la proyección de $Y$ sobre las funciones de $X$.

## Pruébate

### Pruébate

- **¿Qué agrega «Hilbert» a «con producto interno»?**
  Respuesta: Completitud: toda sucesión de Cauchy converge en el espacio.
- **¿Cuándo una sucesión está en $\ell^2$?**
  Respuesta: Cuando la suma de los cuadrados de sus términos es finita; $1/k$ sí y $1/\sqrt k$ no.
- **¿Qué dicen Bessel y Parseval?**
  Respuesta: Bessel: $\sum\lvert c_k\rvert^2\le\lVert\mathbf x\rVert^2$ para un sistema ortonormal. Parseval: igualdad cuando el sistema es una base ortonormal.
- **¿Qué afirma el teorema de la proyección?**
  Respuesta: Si $M$ es un subespacio cerrado, cada vector tiene un único punto más cercano en $M$, y el residuo es perpendicular a $M$.
- **¿Qué significa $f_n\to f$ en media cuadrática, y por qué no implica convergencia puntual?**
  Respuesta: Que $\int\lvert f_n-f\rvert^2\to0$; los indicadores de intervalos que barren $[0,1)$ tienen norma que tiende a $0$ y no convergen en ningún punto.
- **¿Qué es $E[Y\mid X]$ en $L^2$?**
  Respuesta: La proyección ortogonal de $Y$ sobre las funciones de $X$: la mejor predicción en error cuadrático medio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se demuestra que los polinomios son densos en las funciones continuas (teorema de Weierstrass) y por qué eso hace completos a los polinomios de Legendre?
   Pista: busca «Weierstrass approximation theorem Bernstein proof».
2. ¿Cómo se suaviza el fenómeno de Gibbs con los promedios de las sumas parciales (sumas de Fejér)?
   Pista: busca «Fejér kernel Cesàro means Fourier series Gibbs».
3. ¿Qué son los espacios $L^p$ y por qué solo para $p=2$ la norma viene de un producto interno?
   Pista: busca «Lp spaces parallelogram law only p = 2 Hilbert».
4. ¿Qué es un espacio de Hilbert de núcleo reproductor y qué papel juega en aprendizaje automático?
   Pista: busca «reproducing kernel Hilbert space machine learning».
5. ¿Cómo se deduce el filtro de Kalman como una proyección en $L^2$?
   Pista: busca «Kalman filter orthogonal projection innovation».

## Para saber más

### Para saber más

- [Hilbert space](https://en.wikipedia.org/wiki/Hilbert_space) · definición, ejemplos y teoremas básicos, en inglés
- [Parseval's identity](https://en.wikipedia.org/wiki/Parseval%27s_identity) · Parseval en series de Fourier y en espacios de Hilbert, en inglés
- [Legendre polynomials](https://en.wikipedia.org/wiki/Legendre_polynomials) · el sistema ortogonal de la práctica, en inglés
- [Conditional expectation](https://en.wikipedia.org/wiki/Conditional_expectation) · incluye la interpretación como proyección ortogonal en L^2, en inglés
- [Fourier series](https://en.wikipedia.org/wiki/Fourier_series) · convergencia, Gibbs y Parseval, en inglés
- [numpy.polynomial.legendre](https://numpy.org/doc/stable/reference/routines.polynomials.legendre.html) · los polinomios de Legendre en NumPy, en inglés
