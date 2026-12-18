---
titulo: "Valores propios y diagonalización"
curso: "Álgebra lineal avanzada"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Valores propios y diagonalización

*Un operador lineal casi siempre tuerce los vectores; los pocos que solo estira o encoge son sus autovalores y autovectores (también llamados valores propios y vectores propios). Si alcanzan para formar una base, el operador se vuelve una lista de números, y todo lo difícil (potencias, iteraciones, sistemas dinámicos) se vuelve fácil. Este capítulo hace con demostraciones lo que Álgebra lineal mostró en 2×2: qué es la multiplicidad de un autovalor, cuándo los autovectores alcanzan para una base, qué se conserva al cambiar de base y qué pasa cuando los autovalores salen complejos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Autovalores y autovectores de un operador

[Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html) dejó un primer vistazo: en $\mathbb R^2$ hay direcciones que la matriz solo estira. Aquí se va a lo general: un **operador** (*linear operator*) es una transformación lineal $T\colon V\to V$ de un espacio vectorial de dimensión finita $n$ sobre $\mathbb K$ en sí mismo. Que salga al mismo espacio importa: se puede repetir, $T^2=T\circ T$, y comparar un vector con su imagen.

**Definición 3.1** (autovalor y autovector de un operador). Sea $T\colon V\to V$ lineal. Un escalar $\lambda\in\mathbb K$ es un **autovalor** de $T$ si existe $\mathbf v\neq\mathbf 0$ en $V$ con $T\mathbf v=\lambda\mathbf v$; ese $\mathbf v$ es un **autovector** para $\lambda$. El conjunto $E_\lambda=\ker(T-\lambda I)$, que reúne a $\mathbf 0$ y a los autovectores de $\lambda$, es el **subespacio propio** (*eigenspace*) de $\lambda$. El conjunto de autovalores es el **espectro** (*spectrum*) $\sigma(T)$.

Otros libros dicen *valor propio* y *vector propio* (el título del capítulo usa «valores propios»), y en inglés *eigenvalue* y *eigenvector* («eigen» es «propio» en alemán); aquí se dice autovalor y autovector. Para una matriz $A\in M_n(\mathbb K)$ todo es igual, con $T\mathbf x=A\mathbf x$. Si $\mathcal B$ es una base, los autovalores de $T$ son los de $[T]_{\mathcal B}$ y los autovectores son los vectores cuyas coordenadas son autovectores de la matriz: por eso se puede trabajar con matrices sin perder generalidad.

Un autovalor es un escalar para el cual $T-\lambda I$ no es inyectiva. En dimensión finita, inyectiva equivale a invertible (teorema de la dimensión, [Álgebra lineal, capítulo 10](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html)), así que $\lambda\in\sigma(T)$ si y solo si $T-\lambda I$ no es invertible. Con eso el autovalor $0$ queda leído de golpe: $0\in\sigma(T)$ exactamente cuando $\ker T\ne\{\mathbf 0\}$.

**Ejemplo 3.2** (tres operadores, tres espectros). **La reflexión** en la recta $y=x$ de $\mathbb R^2$: $(x,y)\mapsto(y,x)$. Fija $(1,1)$ y voltea $(1,-1)$: autovalores $1$ y $-1$. **La derivada** $D$ en $\mathcal P_3$: $Dp=\lambda p$ solo se cumple con $p$ constante y $\lambda=0$, porque derivar baja el grado; el espectro es $\{0\}$ y $E_0$ son las constantes. **La derivada** $D$ en $\operatorname{gen}\{e^{x},e^{2x}\}$ (funciones $\mathbb R\to\mathbb R$): $De^{x}=e^{x}$ y $De^{2x}=2e^{2x}$, dos autovectores en una base, y $[D]=\operatorname{diag}(1,2)$.

Los autovalores se llevan bien con las operaciones. Si $A\mathbf v=\lambda\mathbf v$, entonces $A^k\mathbf v=\lambda^k\mathbf v$, $(A+cI)\mathbf v=(\lambda+c)\mathbf v$ y, si $A$ es invertible (entonces $\lambda\ne0$), $A^{-1}\mathbf v=\lambda^{-1}\mathbf v$: el mismo vector es propio de todas esas matrices, con el valor transformado. Lo que no se conserva es la composición de dos operadores distintos: los autovalores de $AB$ no son los productos de los de $A$ y $B$, porque en general $A$ y $B$ no comparten autovectores. En cambio $A$ y $A^{\mathsf T}$ tienen los mismos autovalores (ejercicio 5), aunque con autovectores distintos.

Cuando los autovectores alcanzan para una base, la matriz en esa base es diagonal ([Álgebra lineal, capítulo 12](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html)). Al revés no siempre pasa: el primer laboratorio mueve una entrada de una matriz $2\times2$ hasta que sus dos direcciones propias se vuelven una sola.

> **Laboratorio interactivo: Diagonalizable o no: mueve una entrada de una matriz 2×2 y mira cómo dos autovectores se juntan hasta ser uno**
>
> Cambia $a_{22}$ con el deslizador (o las entradas de $A$). Las rectas de colores son las direcciones propias. Cuando los dos autovalores se acercan, las rectas se pegan; con $a_{22}=a_{11}$ y $a_{12}\ne0$ queda una sola y la matriz deja de ser diagonalizable.
>
> Mueve el deslizador de a₂₂ (o cambia las entradas): cuando a₂₂ se acerca a a₁₁ = 2, las dos rectas propias se pegan. Con a₂₂ = 2 y a₁₂ ≠ 0 queda una sola.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#03-lab-1

*Diagrama: **Dos matrices con los mismos autovalores.** Con $D_2=\operatorname{diag}(2,2,3)$, el autovalor 2 tiene un plano entero de autovectores y el 3, una recta: suman tres dimensiones. Con $A_2$, el 2 solo tiene una recta, y entre las dos rectas apenas se llega a dos dimensiones.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#03-diagrama-1))

## El polinomio característico

Cómo hallar los autovalores sin adivinar ya se vio en 2×2; ahora vale para cualquier tamaño y cualquier cuerpo.

**Definición 3.3** (polinomio característico). El **polinomio característico** (*characteristic polynomial*) de $A\in M_n(\mathbb K)$ es $p_A(\lambda)=\det(A-\lambda I)$, un polinomio de grado $n$ en $\lambda$. Los autovalores de $A$ en $\mathbb K$ son exactamente sus raíces en $\mathbb K$.

Una advertencia de convenciones: otros libros usan $\det(\lambda I-A)$, que es $(-1)^n\,p_A(\lambda)$ y tiene las mismas raíces; con él, el polinomio sale mónico (*monic*: el coeficiente de mayor grado es 1). Aquí se sigue la de Álgebra lineal. SymPy, en la práctica de abajo, usa la otra.

La razón de la equivalencia es la de siempre: $\lambda$ es autovalor $\iff$ $A-\lambda I$ no es invertible $\iff$ $\det(A-\lambda I)=0$. Y el polinomio no depende de la base elegida para escribir un operador (se prueba en la sección de semejanza), de modo que $p_T$ tiene sentido para un operador $T$.

**Teorema 3.4** (los coeficientes que se ven). Para $A\in M_n(\mathbb K)$, $p_A(\lambda)=(-1)^n\lambda^n+(-1)^{n-1}(\operatorname{tr}A)\,\lambda^{n-1}+\cdots+\det A$. Si $p_A$ se factoriza como $(-1)^n(\lambda-\lambda_1)\cdots(\lambda-\lambda_n)$ (raíces repetidas según su multiplicidad), entonces $\operatorname{tr}A=\lambda_1+\cdots+\lambda_n$ y $\det A=\lambda_1\cdots\lambda_n$.

La idea: en la fórmula de Leibniz, solo la permutación identidad produce potencias altas de $\lambda$.

**Demostración · [Teorema 3.4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-coeficientes).** Por la fórmula de Leibniz ([Teorema 2.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-leibniz)), $\det(A-\lambda I)$ es la suma de productos $\operatorname{sgn}\sigma\prod_i(A-\lambda I)_{i\sigma(i)}$. Una permutación $\sigma\neq\mathrm{id}$ mueve al menos dos índices y por eso su producto trae a lo sumo $n-2$ factores con $\lambda$: aporta grado $\le n-2$. El término de la identidad es $\prod_i(a_{ii}-\lambda)$, cuyo coeficiente de $\lambda^n$ es $(-1)^n$ y el de $\lambda^{n-1}$ es $(-1)^{n-1}\sum a_{ii}$. Con $\lambda=0$ queda $p_A(0)=\det A$. Si $p_A=(-1)^n\prod(\lambda-\lambda_i)$, al desarrollar el producto el coeficiente de $\lambda^{n-1}$ es $(-1)^n\cdot(-\sum\lambda_i)$ y el término constante es $(-1)^n(-1)^n\prod\lambda_i=\prod\lambda_i$. Comparar con lo anterior da la traza y el determinante. $\blacksquare$

∎

El segundo coeficiente solo ve la diagonal; el determinante ve todo. Para una matriz triangular el polinomio se escribe sin cuentas: $p_A(\lambda)=\prod(a_{ii}-\lambda)$, y los autovalores son los elementos de la diagonal.

**Ejemplo 3.5** (las dos 3×3 de autovalor repetido). $A_2=\begin{pmatrix}2&1&0\\0&2&0\\0&0&3\end{pmatrix}$ es triangular superior: $p_{A_2}(\lambda)=(2-\lambda)^2(3-\lambda)=-(\lambda-2)^2(\lambda-3)$. La diagonal $D_2=\operatorname{diag}(2,2,3)$ tiene **el mismo** polinomio. Traza $7=2+2+3$, determinante $12=2\cdot2\cdot3$ en las dos. Pero, como se verá, no son la misma matriz en ningún sentido: el polinomio característico no alcanza para describir un operador.

*Diagrama: **De la matriz a la base propia, en cinco pasos.** Se calcula $p_A$, se buscan sus raíces en $\mathbb K$, para cada raíz se halla el núcleo de $A-\lambda I$ y su dimensión, se comparan las dimensiones con las multiplicidades y se responde. Con $A_2$ el camino termina en «no».* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#03-diagrama-2))

## Subespacios propios: multiplicidad algebraica y geométrica

Un autovalor tiene dos «tamaños». Uno sale del polinomio, el otro del subespacio.

**Definición 3.6** (multiplicidad algebraica y geométrica). Sea $\lambda$ un autovalor del operador $T$. Su **multiplicidad algebraica** (*algebraic multiplicity*) $m_a(\lambda)$ es el exponente de $(\lambda-x)$ en $p_T(x)$, es decir, cuántas veces es raíz. Su **multiplicidad geométrica** (*geometric multiplicity*) $m_g(\lambda)=\dim E_\lambda$ es la dimensión de su subespacio propio.

En $A_2$, el autovalor $2$ tiene $m_a=2$ y $m_g=\dim\ker(A_2-2I)=\dim\ker\begin{pmatrix}0&1&0\\0&0&0\\0&0&1\end{pmatrix}=1$: el rango de esa matriz es 2 y por el teorema de la dimensión el núcleo tiene $3-2=1$. En $D_2$ la misma cuenta da $m_g(2)=3-1=2$. Siempre se cumple una cota:

**Teorema 3.7** (la geométrica nunca supera a la algebraica). Para todo autovalor $\lambda$ de $T$, $1\le m_g(\lambda)\le m_a(\lambda)$.

La idea: si el subespacio propio tiene dimensión $g$, se completa su base a una base de $V$ y la matriz sale con un bloque $\lambda I_g$ en la esquina, que le regala a $p_T$ el factor $(\lambda-x)^g$.

**Demostración · [Teorema 3.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-mg-ma).** Como $\lambda$ es autovalor, $E_\lambda\ne\{\mathbf 0\}$ y $g=m_g(\lambda)\ge1$. Sea $\mathbf v_1,\dots,\mathbf v_g$ una base de $E_\lambda$, completada con $\mathbf v_{g+1},\dots,\mathbf v_n$ a una base $\mathcal B$ de $V$ ([Álgebra lineal, capítulo 7](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html)). Como $T\mathbf v_j=\lambda\mathbf v_j$ para $j\le g$, las primeras $g$ columnas de $[T]_{\mathcal B}$ son $\lambda\mathbf e_j$, y

$$
[T]_{\mathcal B}=\begin{pmatrix}\lambda I_g&B\\O&C\end{pmatrix}.
$$

El determinante de una matriz triangular por bloques es el producto de los de sus bloques diagonales ([Álgebra lineal, capítulo 4](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html)), así que $p_T(x)=\det([T]_{\mathcal B}-xI)=(\lambda-x)^g\det(C-xI_{n-g})$. El factor $(\lambda-x)^g$ divide a $p_T$, y entonces $m_a(\lambda)\ge g$. $\blacksquare$

∎

> **Laboratorio interactivo: Multiplicidades: mueve las entradas de una 3×3 triangular hasta repetir un autovalor y compara la multiplicidad algebraica con la geométrica**
>
> Los autovalores de una triangular son su diagonal. Cambia las entradas hasta repetir uno y mira, para cada autovalor, cuántas veces es raíz ($m_a$) y qué dimensión tiene su subespacio propio ($m_g$). Las barras vacías son $m_a$; las llenas, $m_g$. Cuando una barra llena no llega a su vacía, faltan autovectores.
>
> Cambia las seis entradas de la parte triangular superior (los ceros de abajo están fijos). Para repetir un autovalor, haz iguales dos entradas de la diagonal.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#03-lab-3

*Diagrama: **Las dos multiplicidades.** Siempre $1\le m_g\le m_a$. Si un autovalor es simple ($m_a=1$), la desigualdad obliga a $m_g=1$; el desfase solo puede aparecer en raíces repetidas. A la derecha, los tres ejemplos del capítulo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#03-diagrama-3))

## Autovectores de autovalores distintos son independientes

Ahora, el resultado que hace que los subespacios propios no se estorben. Con vectores sueltos ya se demostró en [Álgebra lineal, capítulo 12](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#c12-independientes): autovectores de autovalores distintos son independientes. La novedad es la versión por subespacios completos, que dice que la suma de los $E_\lambda$ es directa.

**Proposición 3.8** (autovectores de autovalores distintos). Sean $\lambda_1,\dots,\lambda_k$ autovalores distintos de $T$. Si $\mathbf u_i\in E_{\lambda_i}$ y $\mathbf u_1+\cdots+\mathbf u_k=\mathbf 0$, entonces todos los $\mathbf u_i$ son $\mathbf 0$. En otras palabras, la suma $E_{\lambda_1}+\cdots+E_{\lambda_k}$ es **directa**. El resultado de Álgebra lineal es el caso en que cada $\mathbf u_i$ es un múltiplo de un solo autovector.

La idea, que ya se vio con vectores sueltos: una relación $c_1\mathbf v_1+c_2\mathbf v_2+c_3\mathbf v_3=\mathbf 0$ se acorta aplicando $T-\lambda_3I$, que mata el último término y deja los demás multiplicados por números distintos de cero, hasta que solo queda un término, que ya no puede valer cero. El laboratorio lo hace paso a paso.

**Demostración · [Proposición 3.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-independientes).** Por inducción sobre $k$. Con $k=1$, $\mathbf u_1=\mathbf 0$ es la hipótesis. Para $k>1$, aplica $T-\lambda_kI$ a $\sum\mathbf u_i=\mathbf 0$: como $(T-\lambda_kI)\mathbf u_i=(\lambda_i-\lambda_k)\mathbf u_i$ y $(T-\lambda_kI)\mathbf u_k=\mathbf 0$, queda $\sum_{i<k}(\lambda_i-\lambda_k)\mathbf u_i=\mathbf 0$, con $(\lambda_i-\lambda_k)\mathbf u_i\in E_{\lambda_i}$. Por la hipótesis de inducción cada $(\lambda_i-\lambda_k)\mathbf u_i=\mathbf 0$, y como $\lambda_i\ne\lambda_k$, $\mathbf u_i=\mathbf 0$ para $i<k$. Entonces $\mathbf u_k=\mathbf 0$ también. Esa propiedad es la definición de suma directa ([Álgebra lineal, capítulo 5](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html)); con $\mathbf u_i=c_i\mathbf v_i$ se recupera la independencia de autovectores sueltos. $\blacksquare$

∎

> **Laboratorio interactivo: Autovectores independientes, demostrado: mira cómo una combinación nula de autovectores se acorta al aplicar A − λI hasta llegar al absurdo**
>
> Se parte de una supuesta relación $c_1\mathbf v_1+c_2\mathbf v_2+c_3\mathbf v_3=\mathbf 0$ con coeficientes no nulos. Cada botón aplica un factor $T-\lambda I$ y las barras muestran cómo cambian los coeficientes en la base de autovectores. Si dos autovalores coinciden, el factor no mata nada y el argumento se rompe.
>
> Cambia los autovalores y los coeficientes de la relación supuesta (en la base de autovectores T actúa multiplicando cada coeficiente por su autovalor). Prueba λ₁ = λ₂ y mira por qué el argumento ya no funciona.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#03-lab-4

*Diagrama: **La relación que se acorta.** De tres términos a dos y a uno: después de $T-\lambda_3I$ y $T-\lambda_2I$ solo queda $c_1(\lambda_1-\lambda_3)(\lambda_1-\lambda_2)\mathbf v_1=\mathbf 0$, con $\mathbf v_1\ne\mathbf 0$. Los factores son distintos de cero, luego $c_1=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#03-diagrama-4))

## Criterio de diagonalización

Un operador es **diagonalizable** (*diagonalizable*) si existe una base de $V$ formada por autovectores suyos; equivale a que su matriz en alguna base sea diagonal. El criterio reúne todo lo anterior.

**Teorema 3.9** (criterio de diagonalización). Sea $T\colon V\to V$ un operador con $\dim V=n$. Las siguientes afirmaciones son equivalentes:

- (a) $T$ es diagonalizable.
- (b) $V=E_{\lambda_1}\oplus\cdots\oplus E_{\lambda_k}$, la suma directa de sus subespacios propios.
- (c) $\sum_\lambda m_g(\lambda)=n$.
- (d) $p_T$ se factoriza en factores lineales sobre $\mathbb K$ y $m_g(\lambda)=m_a(\lambda)$ para todo autovalor $\lambda$.

La idea: en cada paso se compara cuántas dimensiones de autovectores hay con las $n$ que se necesitan, y la desigualdad $m_g\le m_a$ cierra el círculo.

**Demostración · [Teorema 3.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-criterio).** (a)$\Rightarrow$(b): si hay una base de autovectores, agrúpalos según su autovalor: cada grupo está en un $E_\lambda$, así que $V$ es la suma de los $E_\lambda$, y la suma es directa por [Proposición 3.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-independientes). (b)$\Rightarrow$(c): la dimensión de una suma directa es la suma de las dimensiones. (c)$\Rightarrow$(d): $p_T$ tiene grado $n$, así que $\sum m_a(\lambda)\le n$ (una suma de multiplicidades de raíces distintas no supera el grado). Con [Teorema 3.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-mg-ma), $n=\sum m_g\le\sum m_a\le n$: son todas igualdades, y entonces $m_g=m_a$ en cada autovalor y los factores lineales agotan el grado $n$. (d)$\Rightarrow$(a): la unión de bases de los $E_\lambda$ es independiente por [Proposición 3.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-independientes) y tiene $\sum m_g=\sum m_a=n$ vectores: es una base de autovectores. $\blacksquare$

∎

Dos aclaraciones. Primero, $n$ autovalores distintos bastan (cada uno aporta $m_g\ge1$ y $\sum m_g\ge n$), pero no son necesarios: $D_2$ tiene solo dos y es diagonal. Segundo, el cuerpo importa: la rotación de $90^\circ$ en $\mathbb R^2$ no es diagonalizable sobre $\mathbb R$ (su polinomio $\lambda^2+1$ no se factoriza), y sobre $\mathbb C$ sí.

**Ejemplo 3.10** (aplicar el criterio a A₂ y a D₂). $A_2$: $p=-(\lambda-2)^2(\lambda-3)$ se factoriza, pero $m_g(2)=1<2=m_a(2)$ y $m_g(3)=1$: la suma es $2<3$. No es diagonalizable. $D_2$: $m_g(2)=2$ y $m_g(3)=1$ suman $3$: sí lo es, con $P=I$ y $D=D_2$.

**Ejemplo 3.11** (diagonalizar una 3×3 de punta a punta). Sea $A=\begin{pmatrix}4&-3&3\\2&-1&3\\2&-2&4\end{pmatrix}$, de traza $7$ y determinante $8$. Su polinomio es $p_A(\lambda)=-(\lambda-1)(\lambda-2)(\lambda-4)$: tres autovalores distintos, así que es diagonalizable sin mirar las multiplicidades. Resolviendo $(A-\lambda I)\mathbf v=\mathbf 0$ en cada caso: $E_1=\operatorname{gen}\{(1,1,0)\}$, $E_2=\operatorname{gen}\{(0,1,1)\}$ y $E_4=\operatorname{gen}\{(1,1,1)\}$. Con $P=\begin{pmatrix}1&0&1\\1&1&1\\0&1&1\end{pmatrix}$ (las columnas son esos vectores, $\det P=1$), se cumple $AP=PD$ con $D=\operatorname{diag}(1,2,4)$: por ejemplo, $A(1,1,1)=(4,4,4)=4\,(1,1,1)$. El orden de las columnas de $P$ fija el orden de la diagonal de $D$.

*Diagrama: **Árbol de decisión: ¿diagonalizable?** Primera pregunta: ¿el característico se factoriza en $\mathbb K$? Segunda: para cada autovalor, ¿$m_g=m_a$? Dos «no» posibles, dos razones distintas para no diagonalizar (faltan raíces, o faltan vectores).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#03-diagrama-5))

*Diagrama: **Qué implica qué.** $n$ autovalores distintos implica diagonalizable; diagonalizable equivale a las cuatro condiciones del criterio; y ninguna flecha vuelve: $D_2$ muestra que diagonalizable no obliga a autovalores distintos.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#03-diagrama-6))

> **Laboratorio interactivo: La base propia: la nube de puntos transformada, vista en la base canónica y en la base de autovectores**
>
> A la izquierda, una nube de puntos (centrada) y su imagen bajo $A$, en la base canónica: se estira y se tuerce. A la derecha, los mismos puntos en las coordenadas de la base de autovectores: allí $A$ solo multiplica cada coordenada por su autovalor. El deslizador mezcla la identidad con $A$ para ver el estiramiento. Con una matriz no diagonalizable no hay panel derecho.
>
> Izquierda: base canónica, A tuerce y estira. Derecha: coordenadas respecto de los autovectores (ejes v₁ y v₂): A solo multiplica cada coordenada. El deslizador va de «no hacer nada» (0) a «aplicar A» (1).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#03-lab-2

## Semejanza de matrices y lo que se conserva

Dos matrices son **semejantes** (*similar*) si $B=P^{-1}AP$ para alguna $P$ invertible: describen el mismo operador en dos bases ([Álgebra lineal, capítulo 11](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html)). Todo lo que sea propio del operador, y no de la base, debe ser igual en las dos.

**Proposición 3.12** (lo que conserva la semejanza). Si $B=P^{-1}AP$, entonces: (a) $p_B=p_A$; en particular tienen los mismos autovalores, la misma traza y el mismo determinante; (b) $E_\lambda(B)=P^{-1}E_\lambda(A)$, así que $m_g$ y $m_a$ coinciden en cada autovalor; (c) $A$ es diagonalizable si y solo si $B$ lo es.

**Demostración · [Proposición 3.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-semejanza).** (a) $B-\lambda I=P^{-1}AP-\lambda P^{-1}P=P^{-1}(A-\lambda I)P$, y $\det(P^{-1}MP)=\det P^{-1}\det M\det P=\det M$ por el producto de determinantes ([Teorema 2.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-producto)). La traza y el determinante son coeficientes de $p_A$ por [Teorema 3.4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-coeficientes). (b) $B\mathbf w=\lambda\mathbf w\iff P^{-1}AP\mathbf w=\lambda\mathbf w\iff A(P\mathbf w)=\lambda(P\mathbf w)$: $\mathbf w\in E_\lambda(B)\iff P\mathbf w\in E_\lambda(A)$. Como $P^{-1}$ es isomorfismo, las dimensiones coinciden. (c) sale de (b) y del criterio [Teorema 3.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-criterio). $\blacksquare$

∎

Por esto el polinomio característico de un operador $T$ no depende de la base: es $p_{[T]_{\mathcal B}}$ para cualquier $\mathcal B$. Lo que **no** se conserva: las entradas de la matriz, los autovectores como columnas (cambian a $P^{-1}\mathbf v$) y la simetría (solo un cambio de base ortogonal la preserva, como se verá en el [capítulo 9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html)).

La proposición es un criterio de **no** semejanza: si dos matrices difieren en algún invariante, no son semejantes. Pero la recíproca falla: $A_2$ y $D_2$ comparten polinomio, traza y determinante y no son semejantes, porque una es diagonalizable y la otra no. Lo que sí distingue a las semejantes se verá con el polinomio minimal ([capítulo 4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html)) y con la forma de Jordan ([capítulo 6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html)).

*Diagrama: **Lo que conserva la semejanza y lo que no.** A la izquierda, lo que no cambia al pasar de $A$ a $P^{-1}AP$ (polinomio, autovalores, traza, determinante, rango, $m_a$, $m_g$, ser diagonalizable). A la derecha, lo que cambia (las entradas, los autovectores como columnas, la simetría).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#03-diagrama-7))

*Diagrama: **El mismo operador en dos bases.** $P$ lleva coordenadas en la base nueva a coordenadas en la base canónica. Ir de arriba a abajo por $A$ y ir por $P^{-1}$, $B$ y $P$ da el mismo resultado: $AP=PB$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#03-diagrama-8))

## Autovalores complejos de matrices reales

Hay operadores reales sin una sola dirección fija: la rotación del plano. Pasar a $\mathbb C$ ([Sistemas numéricos, complejos](https://aaramirez.github.io/mate-numeros/10-complejos.html)) devuelve los autovalores que faltan, porque todo polinomio no constante tiene una raíz compleja. Si $A$ es real, sus raíces no reales vienen en pares conjugados, porque $p_A$ tiene coeficientes reales; y como un polinomio real de grado impar cambia de signo, toda matriz real de tamaño impar tiene al menos un autovalor real.

**Teorema 3.13** (autovalores complejos de una matriz real). Sea $A\in M_n(\mathbb R)$ y $\lambda=a+bi$ con $b\neq0$ un autovalor, con autovector $\mathbf v=\mathbf x+i\mathbf y$ ($\mathbf x,\mathbf y\in\mathbb R^n$). Entonces: (a) $\bar\lambda=a-bi$ es autovalor, con autovector $\bar{\mathbf v}=\mathbf x-i\mathbf y$; (b) $\mathbf x,\mathbf y$ son linealmente independientes; (c) el plano $W=\operatorname{gen}\{\mathbf y,\mathbf x\}$ es invariante por $A$ y, en esa base ordenada, $A|_W$ tiene la matriz $\begin{pmatrix}a&-b\\b&a\end{pmatrix}=r\begin{pmatrix}\cos\theta&-\operatorname{sen}\theta\\\operatorname{sen}\theta&\cos\theta\end{pmatrix}$ con $r=\lvert\lambda\rvert$ y $\lambda=r(\cos\theta+i\operatorname{sen}\theta)$.

La idea: tomar partes reales e imaginarias de $A\mathbf v=\lambda\mathbf v$ da dos igualdades entre vectores reales, y esas igualdades son la matriz de un giro con estiramiento.

**Demostración · [Teorema 3.13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-complejos).** (a) Conjugando $A\mathbf v=\lambda\mathbf v$ y usando que $A$ es real, $A\bar{\mathbf v}=\bar\lambda\bar{\mathbf v}$. (c) Se expande $A(\mathbf x+i\mathbf y)=(a+bi)(\mathbf x+i\mathbf y)=(a\mathbf x-b\mathbf y)+i(b\mathbf x+a\mathbf y)$ y se comparan partes real e imaginaria: $A\mathbf x=a\mathbf x-b\mathbf y$ y $A\mathbf y=b\mathbf x+a\mathbf y$. Así $A$ lleva $W$ en $W$; en la base $(\mathbf y,\mathbf x)$ las coordenadas de $A\mathbf y$ son $(a,b)$ y las de $A\mathbf x$, $(-b,a)$: son las columnas de la matriz. (b) Si $\mathbf x,\mathbf y$ fueran dependientes (no los dos nulos, porque $\mathbf v\ne\mathbf 0$), habría un vector real $\mathbf u\ne\mathbf 0$ y un complejo $z\ne0$ con $\mathbf v=z\mathbf u$; dividiendo por $z$ en $A\mathbf v=\lambda\mathbf v$ queda $A\mathbf u=\lambda\mathbf u$. Pero $A\mathbf u$ es real y $\lambda\mathbf u$ no lo es, porque $b\ne0$. $\blacksquare$

∎

**Ejemplo 3.14** (un giro con estiramiento escondido). $M=\begin{pmatrix}1&-2\\1&3\end{pmatrix}$ tiene traza 4 y determinante 5: $p_M(\lambda)=\lambda^2-4\lambda+5$, de raíces $2\pm i$. Para $2+i$ un autovector es $(-1+i,\,1)=\mathbf x+i\mathbf y$ con $\mathbf x=(-1,1)$ y $\mathbf y=(1,0)$. Con la base $(\mathbf y,\mathbf x)$, $P=\begin{pmatrix}1&-1\\0&1\end{pmatrix}$, resulta $P^{-1}MP=\begin{pmatrix}2&-1\\1&2\end{pmatrix}$: un giro de ángulo $\arctan\tfrac12\approx26{,}6^\circ$ con estiramiento $\sqrt5\approx2{,}236$.

La conclusión es la **forma normal real**: un operador real se descompone, cuando sus autovalores son simples, en rectas (autovalores reales) y planos donde actúa un giro con estiramiento (pares complejos). Sobre $\mathbb C$ el mismo operador es diagonal. Cuando el módulo $r$ es mayor que 1, las órbitas $A^k\mathbf x$ espiralan hacia afuera; menor que 1, hacia adentro; igual a 1, giran sin cambiar de tamaño.

> **Laboratorio interactivo: Autovalores complejos: pasa una matriz 2×2 real de estirar a girar y mira los autovalores salir del eje real como par conjugado**
>
> Mueve el parámetro $t$. A la izquierda, el círculo, su imagen, las rectas propias reales (si existen) y la órbita de un punto. A la derecha, el plano complejo con los autovalores: se acercan sobre el eje real, chocan y salen en vertical como $a\pm bi$.
>
> Mueve t. Mientras el discriminante sea positivo los dos autovalores están en el eje real; cuando vale 0 chocan (y la matriz deja de ser diagonalizable); después salen del eje real como a ± bi.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#03-lab-5

*Diagrama: **Los autovalores en el plano complejo.** Con $A$ real, los autovalores o están sobre el eje real o forman pares simétricos respecto a él. A la derecha, el bloque $\begin{pmatrix}a&-b\\b&a\end{pmatrix}$ y su lectura: módulo $r=\sqrt{a^2+b^2}$ y ángulo $\theta$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#03-diagrama-9))

> **En la práctica.** **Modos de vibración.** Las frecuencias con que vibra un puente, un edificio o una pieza de un motor son raíces cuadradas de los autovalores de una matriz construida con la rigidez y la masa de la estructura (en rigor, un problema de autovalores generalizado, $K\mathbf v=\omega^2M\mathbf v$); los autovectores son las formas de vibrar, llamadas modos. Es el *análisis modal* de la ingeniería estructural y mecánica. Como esas matrices son enormes y casi vacías, nadie usa el polinomio característico: se usan métodos iterativos que calculan solo algunos autovalores, como ARPACK, la biblioteca que está detrás de `scipy.sparse.linalg.eigs` y `eigsh`.

### Práctica (en la terminal): Autovalores con SymPy: cuando falta un vector

Vas a calcular el polinomio característico, los autovalores con sus multiplicidades y la diagonalización de dos matrices con el mismo polinomio, una que se diagonaliza y otra que no. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `propios.py` dentro de la carpeta.

```
"""Autovalores con SymPy: una matriz con autovalor repetido, con y sin base propia.

Uso: python propios.py
"""
from sympy import Matrix, symbols, factor

x = symbols("x")

matrices = {
    "A2 (un bloque que se pega)": Matrix([[2, 1, 0], [0, 2, 0], [0, 0, 3]]),
    "D2 (diagonal)": Matrix([[2, 0, 0], [0, 2, 0], [0, 0, 3]]),
}

for nombre, M in matrices.items():
    print(nombre)
    # charpoly de SymPy es det(xI - M): igual al p de este curso salvo el signo (-1)^n
    print("  polinomio:", factor(M.charpoly(x).as_expr()))
    suma_mg = 0
    for valor, m_a, vectores in M.eigenvects():
        m_g = len(vectores)
        suma_mg += m_g
        print(f"  autovalor {valor}: m_a = {m_a}, m_g = {m_g}, base de E: {[list(v) for v in vectores]}")
    print("  suma de las m_g:", suma_mg, "de", M.shape[0])
    try:
        P, D = M.diagonalize()
        print("  diagonalize: P =", P.tolist(), " D =", D.tolist())
    except Exception as error:
        print("  diagonalize falla:", error)
    print()

# Un caso con autovalores complejos: la rotación de 90 grados
R = Matrix([[0, -1], [1, 0]])
print("rotación de 90 grados, autovalores:", R.eigenvals())
P, D = R.diagonalize()
print("sobre los complejos sí diagonaliza: D =", D.tolist())
```

2. Córrelo:

```
# Windows
python propios.py

# macOS y Linux
python3 propios.py
```

En esta máquina, la salida fue (el orden de los autovalores puede cambiar entre versiones):

```
A2 (un bloque que se pega)
  polinomio: (x - 3)*(x - 2)**2
  autovalor 2: m_a = 2, m_g = 1, base de E: [[1, 0, 0]]
  autovalor 3: m_a = 1, m_g = 1, base de E: [[0, 0, 1]]
  suma de las m_g: 2 de 3
  diagonalize falla: Matrix is not diagonalizable

D2 (diagonal)
  polinomio: (x - 3)*(x - 2)**2
  autovalor 2: m_a = 2, m_g = 2, base de E: [[1, 0, 0], [0, 1, 0]]
  autovalor 3: m_a = 1, m_g = 1, base de E: [[0, 0, 1]]
  suma de las m_g: 3 de 3
  diagonalize: P = [[1, 0, 0], [0, 1, 0], [0, 0, 1]]  D = [[2, 0, 0], [0, 2, 0], [0, 0, 3]]

rotación de 90 grados, autovalores: {-I: 1, I: 1}
sobre los complejos sí diagonaliza: D = [[-I, 0], [0, I]]
```

**Qué observar:** las dos matrices tienen exactamente el mismo polinomio, pero `A2` suma solo 2 dimensiones de autovectores de las 3 que necesita ($m_g(2)=1<m_a(2)=2$) y `diagonalize` falla; `D2` suma 3 y diagonaliza. La rotación no tiene autovalores reales, pero `diagonalize` la resuelve sobre los complejos, con $\pm i$.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Halla los autovalores de $B=\begin{pmatrix}1&4\\1&1\end{pmatrix}$ y una base de cada subespacio propio.

**Pista.** Traza $2$ y determinante $-3$: el polinomio es $\lambda^2-2\lambda-3$.

**Solución.** $\lambda^2-2\lambda-3=(\lambda-3)(\lambda+1)$. Para $3$, $B-3I=\begin{pmatrix}-2&4\\1&-2\end{pmatrix}$ y $E_3=\operatorname{gen}\{(2,1)\}$. Para $-1$, $B+I=\begin{pmatrix}2&4\\1&2\end{pmatrix}$ y $E_{-1}=\operatorname{gen}\{(2,-1)\}$. Comprobación: $B(2,1)=(6,3)=3(2,1)$ y $B(2,-1)=(-2,1)=-(2,-1)$.

**Ejercicio 3.2** ★☆☆. Sea $D$ la derivada en $\mathcal P_3$. Halla su espectro, $m_a$ y $m_g$ y decide si es diagonalizable.

**Pista.** En la base $\{1,x,x^2,x^3\}$ la matriz de $D$ es triangular superior con ceros en la diagonal.

**Solución.** $p_D(\lambda)=\lambda^4$: el único autovalor es $0$ con $m_a=4$. $E_0=\ker D=$ las constantes, de dimensión 1, así que $m_g=1<4$. Por el criterio [Teorema 3.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-criterio), $D$ no es diagonalizable.

**Ejercicio 3.3** ★★☆. Para $M_k=\begin{pmatrix}2&k&0\\0&2&0\\0&0&3\end{pmatrix}$, decide para qué valores de $k$ es diagonalizable.

**Pista.** El autovalor 2 tiene $m_a=2$. Calcula el rango de $M_k-2I$ según $k$.

**Solución.** $p=-(\lambda-2)^2(\lambda-3)$ para todo $k$. $M_k-2I=\begin{pmatrix}0&k&0\\0&0&0\\0&0&1\end{pmatrix}$ tiene rango $2$ si $k\neq0$ (entonces $m_g(2)=1$: no diagonalizable) y rango $1$ si $k=0$ ($m_g(2)=2$ y $m_g(3)=1$: diagonalizable). Solo $k=0$.

**Ejercicio 3.4** ★★☆. Diagonaliza $C=\begin{pmatrix}1&2&0\\0&3&0\\2&-4&2\end{pmatrix}$: halla $P$ y $D$ con $P^{-1}CP=D$.

**Pista.** Desarrolla $\det(C-\lambda I)$ por la segunda fila, que solo tiene una entrada no nula.

**Solución.** Por la segunda fila, $p_C(\lambda)=(3-\lambda)(1-\lambda)(2-\lambda)$, con autovalores $1,2,3$ distintos: diagonalizable. $E_1$: $(C-I)(x,y,z)=(2y,\ 2y,\ 2x-4y+z)=\mathbf 0$ da $y=0$, $z=-2x$: $(1,0,-2)$. $E_2$: $(C-2I)(x,y,z)=(-x+2y,\ y,\ 2x-4y)=\mathbf 0$ da $x=y=0$: $(0,0,1)$. $E_3$: $(C-3I)(x,y,z)=(-2x+2y,\ 0,\ 2x-4y-z)=\mathbf 0$ da $x=y$, $z=-2x$: $(1,1,-2)$. Con $P=\begin{pmatrix}1&0&1\\0&0&1\\-2&1&-2\end{pmatrix}$ y $D=\operatorname{diag}(1,2,3)$, $CP=PD$.

**Ejercicio 3.5** ★★☆. Demuestra que $A$ y $A^{\mathsf T}$ tienen el mismo polinomio característico. ¿Tienen los mismos autovectores? Pruébalo con $A=\begin{pmatrix}2&1\\0&3\end{pmatrix}$.

**Pista.** $\det M=\det M^{\mathsf T}$ y $(A-\lambda I)^{\mathsf T}=A^{\mathsf T}-\lambda I$.

**Solución.** $p_{A^{\mathsf T}}(\lambda)=\det(A^{\mathsf T}-\lambda I)=\det\bigl((A-\lambda I)^{\mathsf T}\bigr)=\det(A-\lambda I)=p_A(\lambda)$. Los autovectores no coinciden: para $\lambda=2$, $A$ tiene $(1,0)$ y $A^{\mathsf T}=\begin{pmatrix}2&0\\1&3\end{pmatrix}$ tiene $(1,-1)$, porque $(A^{\mathsf T}-2I)(1,-1)=(0,\,1-1)=\mathbf 0$.

**Ejercicio 3.6** ★★☆. Si $A^2=A$, demuestra que todo autovalor de $A$ es $0$ o $1$. Da un ejemplo $2\times2$ con los dos autovalores y otro con solo uno.

**Pista.** Si $A\mathbf v=\lambda\mathbf v$, calcula $A^2\mathbf v$ de dos maneras.

**Solución.** $A^2\mathbf v=\lambda^2\mathbf v$ y también $A^2\mathbf v=A\mathbf v=\lambda\mathbf v$, así que $(\lambda^2-\lambda)\mathbf v=\mathbf 0$ y, como $\mathbf v\ne\mathbf 0$, $\lambda(\lambda-1)=0$. Con $\begin{pmatrix}1&0\\0&0\end{pmatrix}$ salen $1$ y $0$; con $I$ solo $1$ (o solo $0$ con $O$).

**Ejercicio 3.7** ★★★. Sean $A$ invertible y $B$ cualquiera, ambas $n\times n$. Demuestra que $AB$ y $BA$ tienen el mismo polinomio característico.

**Pista.** Escribe $BA=A^{-1}(AB)A$ y aplica [Proposición 3.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-semejanza).

**Solución.** $A^{-1}(AB)A=BA$, así que $BA$ y $AB$ son semejantes y por [Proposición 3.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html#c03-semejanza) tienen el mismo polinomio característico. (Con $A$ invertible alcanza la semejanza; sin esa hipótesis hace falta otro argumento, que se pregunta abajo.)

**Ejercicio 3.8** ★★★. Con $N=\begin{pmatrix}0&-1\\5&4\end{pmatrix}$, halla sus autovalores, un autovector complejo y una base $(\mathbf y,\mathbf x)$ en la que $N$ sea $\begin{pmatrix}a&-b\\b&a\end{pmatrix}$.

**Pista.** Traza $4$, determinante $5$. Resuelve $(N-\lambda I)\mathbf v=\mathbf 0$ con $\lambda=2+i$; la primera fila da $v_1$ en función de $v_2$.

**Solución.** $p_N(\lambda)=\lambda^2-4\lambda+5$, autovalores $2\pm i$. Para $\lambda=2+i$ la primera fila de $N-\lambda I$ es $(-2-i,\,-1)$, así que $(-2-i)v_1-v_2=0$ y un autovector es $\mathbf v=(1,\,-2-i)=\mathbf x+i\mathbf y$ con $\mathbf x=(1,-2)$ y $\mathbf y=(0,-1)$. Con $P=\begin{pmatrix}0&1\\-1&-2\end{pmatrix}$ (columnas $\mathbf y$ y $\mathbf x$) sale $P^{-1}NP=\begin{pmatrix}2&-1\\1&2\end{pmatrix}$.

## Con la IA

### Prompt para la IA: Revisar mi criterio de diagonalización

```
Te paso una matriz de $3\times3$ y mi cálculo de su polinomio característico, los autovalores con $m_a$ y $m_g$ y mi conclusión sobre si es diagonalizable. No me des la respuesta: dime en qué paso del criterio (factorización, $m_g=m_a$ en cada autovalor) estoy fallando, si es que fallo, y pídeme que calcule el rango de $A-\lambda I$ si falta justificar algún $m_g$.
```

### Prompt para la IA: Matrices con el mismo polinomio y distinto operador

```
Dame cinco parejas de matrices $3\times3$ con el mismo polinomio característico. Para cada una, yo te digo si son semejantes y por qué (comparando $m_g$ y diagonalizabilidad); tú me corriges y me preguntas qué invariante habría usado para distinguirlas.
```

## La idea clave

Un operador es diagonalizable cuando sus autovectores alcanzan para formar una base: cuando la suma de las dimensiones de los subespacios propios llega a $n$, o, dicho con el polinomio, cuando se factoriza y cada multiplicidad geométrica iguala a la algebraica. Los autovectores de autovalores distintos nunca se estorban, el polinomio característico es el mismo en toda base, y los complejos completan los autovalores que faltan, siempre en pares conjugados.

## Pruébate

### Pruébate

- **¿Qué es un autovalor de un operador $T$?**
  Respuesta: Un escalar $\lambda$ para el que existe $\mathbf v\neq\mathbf 0$ con $T\mathbf v=\lambda\mathbf v$; equivale a que $T-\lambda I$ no sea invertible.
- **¿Qué relación hay entre $m_a$ y $m_g$?**
  Respuesta: $1\le m_g(\lambda)\le m_a(\lambda)$; en un autovalor simple, las dos valen 1.
- **Si $A$ tiene $n$ autovalores distintos, ¿es diagonalizable? ¿Y al revés?**
  Respuesta: Sí, porque hay $n$ autovectores independientes; al revés no: $\operatorname{diag}(2,2,3)$ es diagonal con solo dos autovalores.
- **¿Qué dice el criterio de diagonalización?**
  Respuesta: $T$ es diagonalizable si y solo si $\sum m_g=n$, equivalentemente si $p_T$ se factoriza en $\mathbb K$ y $m_g=m_a$ para todo autovalor.
- **¿Qué se conserva si $B=P^{-1}AP$?**
  Respuesta: El polinomio característico (y con él autovalores, traza y determinante), las multiplicidades y el ser diagonalizable; no las entradas ni los autovectores como columnas.
- **¿Qué pasa con los autovalores complejos de una matriz real?**
  Respuesta: Vienen en pares conjugados $a\pm bi$, y sobre el plano real de $\operatorname{Re}\mathbf v,\operatorname{Im}\mathbf v$ la matriz actúa como un giro de ángulo $\arg\lambda$ con estiramiento $\lvert\lambda\rvert$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se demuestra que $AB$ y $BA$ tienen el mismo polinomio característico cuando ni $A$ ni $B$ son invertibles, y qué se puede decir de sus autovalores no nulos?
   Pista: busca «characteristic polynomial of AB and BA».
2. ¿Por qué los algoritmos numéricos no calculan los autovalores con el polinomio característico, y qué hacen en su lugar?
   Pista: busca «QR algorithm eigenvalues» (el algoritmo de la factorización $A=QR$, con $Q$ ortogonal y $R$ triangular superior) y «Wilkinson polynomial».
3. ¿Qué es el radio espectral de una matriz y qué dice sobre si las potencias $A^k$ tienden a cero?
   Pista: busca «spectral radius matrix powers convergence».
4. ¿Qué dice el teorema de los discos de Gershgorin sobre dónde pueden estar los autovalores sin calcularlos?
   Pista: busca «Gershgorin circle theorem».
5. ¿Cuándo dos matrices con el mismo polinomio característico sí son semejantes?
   Pista: busca «similarity classes Jordan form characteristic polynomial».

## Para saber más

### Para saber más

- [Diagonalizable matrix](https://en.wikipedia.org/wiki/Diagonalizable_matrix) · el criterio y sus variantes, en inglés
- [Characteristic polynomial](https://en.wikipedia.org/wiki/Characteristic_polynomial) · coeficientes, traza y determinante, en inglés
- [Eigenvalues and eigenvectors](https://en.wikipedia.org/wiki/Eigenvalues_and_eigenvectors) · historia, definiciones y aplicaciones, en inglés
- [Eigenvectors and eigenvalues, de 3Blue1Brown](https://www.3blue1brown.com/lessons/eigenvalues) · la idea geométrica, con animaciones, en inglés
- [Linear Algebra Done Right](https://linear.axler.net/) · el libro de Sheldon Axler, de acceso abierto, con los autovalores sin determinantes, en inglés
- [scipy.sparse.linalg.eigs](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.linalg.eigs.html) · el uso de ARPACK en SciPy, en inglés
