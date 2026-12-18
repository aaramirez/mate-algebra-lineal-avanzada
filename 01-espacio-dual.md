---
titulo: "El espacio dual"
curso: "Álgebra lineal avanzada"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El espacio dual

*Un termómetro, una balanza y un velocímetro hacen lo mismo: reciben algo complicado y devuelven un solo número, y lo hacen de forma lineal. Los instrumentos de medida de un espacio vectorial se llaman funcionales, y juntos forman otro espacio, el dual, con su propia base. Este capítulo muestra cómo se construye, qué es el anulador de un subespacio, por qué un vector también es un instrumento (el doble dual) y qué le pasa a una transformación vista desde el lado de los instrumentos: su transpuesta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Funcionales lineales: medir un vector con un número

Una persona de la nube de datos del curso es un vector: Ana es $(10,7,16)$, sus horas de estudio por semana, sus horas de sueño por noche y su nota. Para hablar de ella no hace falta el vector entero: a veces basta un número, como el total de horas que registra, $10+7=17$. Ese «instrumento» recibe un vector y entrega un número, y lo hace con una regla simple: si se duplica el vector, se duplica la lectura; si se suman dos personas, se suman sus lecturas.

**Definición 1.1** (funcional lineal). Sea $V$ un espacio vectorial sobre $\mathbb K$. Un **funcional lineal** (*linear functional*, o *linear form*) sobre $V$ es una función $\varphi\colon V\to\mathbb K$ que cumple $\varphi(\mathbf u+\mathbf v)=\varphi(\mathbf u)+\varphi(\mathbf v)$ y $\varphi(c\mathbf v)=c\,\varphi(\mathbf v)$ para todos $\mathbf u,\mathbf v\in V$ y $c\in\mathbb K$. Es una transformación lineal ([capítulo 10 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html)) cuyo espacio de llegada es el propio cuerpo.

**Ejemplo 1.2** (instrumentos de medida). (a) En $\mathbb K^n$, la $i$-ésima coordenada $\mathbf x\mapsto x_i$. (b) En la nube, $\varphi(x,y,z)=x+y$ da el total de horas: 17 para Ana, 12 para Bruno, 14 para Carla, 11 para Darío y 11 para Eva. (c) En $M_n(\mathbb K)$, la traza. (d) En $\mathcal P_n$, la evaluación $p\mapsto p(a)$ y también $p\mapsto p'(0)$. (e) En $C[0,1]$, la integral $f\mapsto\int_0^1 f$.

No son funcionales: $x\mapsto x+1$ en $\mathbb R$ (manda $0$ a $1$), $\mathbf v\mapsto\lVert\mathbf v\rVert$ (no es aditiva: $\lVert(1,0)+(-1,0)\rVert=0\ne2$) ni el determinante en $M_2(\mathbb K)$, porque $\det(2I)=4\ne2\det I$.

*Diagrama: **Un funcional es un instrumento.** Entra un vector, sale un número. Con la nube: el total de horas $x+y$ y la nota $z$ miden a Ana, y dan $17$ y $16$. Los instrumentos se pueden sumar y escalar, y eso es lo que hará del conjunto de todos ellos un espacio.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#01-diagrama-1))

En $\mathbb K^n$ no hay más funcionales que los de la forma «combinación de coordenadas».

**Proposición 1.3** (los funcionales de K^n son filas). Un $\varphi\colon\mathbb K^n\to\mathbb K$ es lineal si y solo si existen $a_1,\dots,a_n\in\mathbb K$ con $\varphi(\mathbf x)=a_1x_1+\cdots+a_nx_n$. Los $a_i$ son $\varphi(\mathbf e_i)$, y se escriben como una fila: $\varphi(\mathbf x)=(a_1\ \cdots\ a_n)\,\mathbf x$.

**Demostración · [Proposición 1.3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-fila).** Si $\varphi$ es lineal, $\mathbf x=\sum_i x_i\mathbf e_i$ da $\varphi(\mathbf x)=\sum_i x_i\varphi(\mathbf e_i)$, y se toma $a_i=\varphi(\mathbf e_i)$. Recíprocamente, $\mathbf x\mapsto\mathbf a^{\mathsf T}\mathbf x$ es lineal por las propiedades del producto de matrices. $\blacksquare$

∎

Los vectores son columnas y los funcionales son filas: por eso $\varphi(\mathbf x)$ es un producto de una fila por una columna. Para ver qué hace un funcional conviene mirar dónde vale lo mismo. En $\mathbb R^2$, $\varphi(x,y)=ax+by$ vale $0$ en una recta por el origen y $c$ en una recta paralela a ella: un funcional es una familia de rectas paralelas, igualmente espaciadas y numeradas $\dots,-1,0,1,2,\dots$. Un funcional «grande» tiene las rectas apretadas.

> **Laboratorio interactivo: Funcionales como rectas de nivel: elige un funcional en R² y mira la familia de rectas donde vale 0, 1, 2…**
>
> Elige $a$ y $b$ de $\varphi(x,y)=ax+by$. El laboratorio dibuja las rectas $\varphi=c$ para valores enteros de $c$. Arrastra el vector $\mathbf v$ o escribe sus coordenadas: la lectura da $\varphi(\mathbf v)$ y dice entre qué dos rectas cae. Con $\varphi=0$ no hay rectas que numerar, y con $\varphi$ grande las rectas se aprietan.
>
> Arrastra el punto naranja (el vector v, en pasos de 0,5) o escribe sus coordenadas, o cambia a y b. Las rectas son paralelas y están numeradas: la lectura dice entre qué dos rectas cae v.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#01-lab-1

## El espacio dual y la base dual

Los instrumentos de un espacio se pueden combinar: la suma de dos termómetros es un instrumento, y el doble de uno también. Es la suma de funciones de siempre.

**Definición 1.4** (espacio dual). El **espacio dual** (*dual space*) de $V$ es el conjunto $V^*$ de todos los funcionales lineales sobre $V$, con $(\varphi+\psi)(\mathbf v)=\varphi(\mathbf v)+\psi(\mathbf v)$ y $(c\varphi)(\mathbf v)=c\,\varphi(\mathbf v)$. Es el espacio de las transformaciones lineales $V\to\mathbb K$, y por tanto un espacio vectorial; su cero es el funcional nulo.

La [Proposición 1.3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-fila) dice que $(\mathbb K^n)^*$ es el espacio de las filas de longitud $n$. ¿Qué dimensión tiene $V^*$ en general? Para contestar hace falta una base, y hay una natural.

**Definición 1.5** (base dual). Sea $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$ una base de $V$. Su **base dual** (*dual basis*) es $\mathcal B^*=\{\varphi_1,\dots,\varphi_n\}\subseteq V^*$, donde $\varphi_i$ es el único funcional con $\varphi_i(\mathbf v_j)=\delta_{ij}$ (vale $1$ si $i=j$ y $0$ si no). Existe y es único porque una transformación lineal queda determinada por lo que hace con una base. En palabras: $\varphi_i(\mathbf v)$ es la $i$-ésima coordenada de $\mathbf v$ en $\mathcal B$.

**Teorema 1.6** (la base dual es una base). Si $\dim V=n$, entonces $\mathcal B^*$ es una base de $V^*$ y $\dim V^*=n$. Además, todo $\varphi\in V^*$ cumple $\varphi=\sum_{i}\varphi(\mathbf v_i)\,\varphi_i$, y todo $\mathbf v\in V$ cumple $\mathbf v=\sum_i\varphi_i(\mathbf v)\,\mathbf v_i$.

La idea: un funcional queda determinado por sus valores en la base, y esos valores son justo los coeficientes en $\mathcal B^*$.

**Demostración · [Teorema 1.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-dim-dual).** Sea $\varphi\in V^*$ y $\psi=\sum_i\varphi(\mathbf v_i)\varphi_i$. Entonces $\psi(\mathbf v_j)=\sum_i\varphi(\mathbf v_i)\delta_{ij}=\varphi(\mathbf v_j)$ para todo $j$; como dos transformaciones lineales que coinciden en una base son iguales, $\psi=\varphi$. Así $\mathcal B^*$ genera $V^*$. Si $\sum_i c_i\varphi_i=0$, evaluar en $\mathbf v_j$ da $c_j=0$, de modo que es independiente. La última igualdad es la definición de coordenadas. $\blacksquare$

∎

**Ejemplo 1.7** (la base de referencia). Sea $\mathcal B=\{(2,1),(1,1)\}$. Se busca $\varphi_1(x,y)=ax+by$ con $\varphi_1(2,1)=1$ y $\varphi_1(1,1)=0$: $2a+b=1$ y $a+b=0$ dan $a=1$, $b=-1$, y $\varphi_1(x,y)=x-y$. Igual, $\varphi_2(x,y)=-x+2y$. Para $(3,4)$ resulta $\varphi_1(3,4)=-1$ y $\varphi_2(3,4)=5$, que son sus coordenadas en $\mathcal B$: $(3,4)=-(2,1)+5(1,1)$.

Hay una forma de hacerlo sin resolver sistemas.

**Proposición 1.8** (la base dual como filas de P⁻¹). Si $\mathcal B$ es una base de $\mathbb K^n$ y $P$ es la matriz cuyas columnas son sus vectores, los funcionales de la base dual son las filas de $P^{-1}$.

**Demostración · [Proposición 1.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-filas-inversa).** El producto de la fila $i$ de $P^{-1}$ por la columna $j$ de $P$ es la entrada $(i,j)$ de $P^{-1}P=I$, es decir, $\delta_{ij}$. Eso es la definición de $\varphi_i$. $\blacksquare$

∎

En el ejemplo, $P=\begin{pmatrix}2&1\\1&1\end{pmatrix}$ y $P^{-1}=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}$: sus filas son $\varphi_1$ y $\varphi_2$. Y hay una trampa: $\varphi_1$ no depende solo de $\mathbf v_1$, sino de toda la base. Si se cambia $\mathbf v_2$ por $(1,0)$, el vector $\mathbf v_1=(2,1)$ sigue igual, pero la base dual pasa a ser $\varphi_1=y$ y $\varphi_2=x-2y$.

Falta ver cómo cambian las coordenadas. Un vector $\mathbf v$ tiene coordenadas $[\mathbf v]_{\mathcal B}=P^{-1}\mathbf v$. Un funcional $\varphi$, escrito como fila en la base canónica, tiene como coordenadas en $\mathcal B^*$ sus valores en la base, $(\varphi(\mathbf v_1),\dots,\varphi(\mathbf v_n))=\varphi P$, por el [Teorema 1.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-dim-dual): se multiplica por $P$, mientras que al vector se lo multiplica por $P^{-1}$. Las dos transformaciones van en sentidos contrarios y se compensan, de modo que el número $\varphi(\mathbf v)=(\varphi P)(P^{-1}\mathbf v)$ no depende de la base. Con $\varphi=(5,7)$ y $\mathbf v=(3,4)$: las coordenadas son $(17,12)$ y $(-1,5)$, y $17\cdot(-1)+12\cdot5=43=5\cdot3+7\cdot4$. Los físicos llaman a estas dos maneras de cambiar **contravariante** (*contravariant*: los vectores) y **covariante** (*covariant*: los funcionales).

*Diagrama: **Cada funcional dual, dos rectas.** Para $\mathcal B=\{(2,1),(1,1)\}$, la recta $\varphi_1=0$ pasa por $\mathbf b_2$ y la recta $\varphi_1=1$ pasa por $\mathbf b_1$, paralela a la anterior. Con $\varphi_2$ es al revés. Por eso $\varphi_i(\mathbf b_j)=\delta_{ij}$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#01-diagrama-2))

*Diagrama: **Una base y su dual, lado a lado.** Los vectores de $\mathcal B$ son las columnas de $P$ y los funcionales de $\mathcal B^*$ son las filas de $P^{-1}$; unos se aplican a vectores y los otros los miden, y al encontrarse dan la identidad.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#01-diagrama-3))

> **Laboratorio interactivo: La base dual: arrastra una base de R² y mira los dos funcionales duales, cada uno vale 1 en su vector y 0 en el otro**
>
> Arrastra $\mathbf b_1$ y $\mathbf b_2$ (coordenadas enteras). Se dibujan las rectas $\varphi_1=0,1$ y $\varphi_2=0,1$ y la lectura da $\varphi_1,\varphi_2$ con fracciones exactas, como filas de $P^{-1}$. Arrastra (o escribe) además un vector $\mathbf v$: sus coordenadas son $(\varphi_1(\mathbf v),\varphi_2(\mathbf v))$. Mueve solo $\mathbf b_2$ y mira cambiar $\varphi_1$.
>
> Arrastra b₁, b₂ y v (coordenadas enteras), o escribe P y v. La recta φ₁ = 1 pasa por b₁ y es paralela a b₂ (que está en φ₁ = 0); con φ₂ es al revés. Mueve solo b₂ y mira cambiar φ₁.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#01-lab-2

El mismo mecanismo funciona en espacios que no son $\mathbb K^n$. En $\mathcal P_2$, con la base $\{1,x,x^2\}$, el dual es $\varphi_k(p)=p^{(k)}(0)/k!$: los coeficientes de Taylor en $0$.

### Práctica (en la terminal): La base dual con NumPy

Vas a calcular la base dual de la base de referencia como las filas de la inversa de la matriz de la base, y a comprobar que cada funcional vale 1 en su vector y 0 en los demás. Necesitas Python 3.10 o más reciente. Los comandos crean la carpeta `algebra-lineal-avanzada`, con un entorno virtual, que usan también las prácticas de los demás capítulos.

```
# Windows
mkdir $HOME\algebra-lineal-avanzada
cd $HOME\algebra-lineal-avanzada
python -m venv .venv
.venv\Scripts\activate
pip install numpy sympy scipy matplotlib

# macOS y Linux
mkdir ~/algebra-lineal-avanzada
cd ~/algebra-lineal-avanzada
python3 -m venv .venv
source .venv/bin/activate
pip install numpy sympy scipy matplotlib
```

1. Guarda este programa como `base_dual.py` dentro de `algebra-lineal-avanzada`.

```
"""La base dual de R^2 como las filas de la inversa de la matriz de la base.

Uso: python base_dual.py
"""
import numpy as np

np.set_printoptions(precision=3, suppress=True)

P = np.array([[2, 1],
              [1, 1]], dtype=float)  # las columnas de P son los vectores de la base B
D = np.linalg.inv(P)                 # las filas de D son los funcionales de la base dual

print("P (columnas = base B):\n", P)
print("inv(P) (filas = base dual):\n", D)

print("\nphi_i(v_j), con phi_i la fila i de inv(P) y v_j la columna j de P:")
for i in range(2):
    for j in range(2):
        print(f"  phi_{i+1}(v_{j+1}) = {D[i] @ P[:, j]:.3f}")
print("En una sola cuenta, inv(P) @ P =\n", D @ P)

v = np.array([3, 4], dtype=float)
print("\nphi_1(3,4), phi_2(3,4) =", D @ v, "  (son las coordenadas de (3,4) en B)")

phi = np.array([5, 7], dtype=float)           # un funcional cualquiera: phi(x,y) = 5x + 7y
coef = phi @ P                                # sus valores en la base: phi(v_1), phi(v_2)
print("\nphi = (5,7) vale", coef, "en v_1 y v_2")
print("coef[0]*phi_1 + coef[1]*phi_2 =", coef @ D, " (otra vez (5,7))")

P2 = np.array([[2, 1],
               [1, 0]], dtype=float)          # misma v_1 = (2,1), otro v_2
print("\nCon v_2 = (1,0) la base dual es:\n", np.linalg.inv(P2))
print("phi_1 cambio aunque v_1 sigue siendo (2,1).")
```

2. Córrelo:

```
# Windows
python base_dual.py

# macOS y Linux
python3 base_dual.py
```

En esta máquina, la salida fue:

```
P (columnas = base B):
 [[2. 1.]
 [1. 1.]]
inv(P) (filas = base dual):
 [[ 1. -1.]
 [-1.  2.]]

phi_i(v_j), con phi_i la fila i de inv(P) y v_j la columna j de P:
  phi_1(v_1) = 1.000
  phi_1(v_2) = 0.000
  phi_2(v_1) = 0.000
  phi_2(v_2) = 1.000
En una sola cuenta, inv(P) @ P =
 [[1. 0.]
 [0. 1.]]

phi_1(3,4), phi_2(3,4) = [-1.  5.]   (son las coordenadas de (3,4) en B)

phi = (5,7) vale [17. 12.] en v_1 y v_2
coef[0]*phi_1 + coef[1]*phi_2 = [5. 7.]  (otra vez (5,7))

Con v_2 = (1,0) la base dual es:
 [[ 0.  1.]
 [ 1. -2.]]
phi_1 cambio aunque v_1 sigue siendo (2,1).
```

**Qué observar:** las filas de $P^{-1}$ valen $1$ en su vector y $0$ en el otro: la tabla de $\varphi_i(\mathbf v_j)$ es la identidad. Aplicar la base dual a $(3,4)$ da sus coordenadas $(-1,5)$, y un funcional cualquiera se reconstruye con sus valores en la base. Y al cambiar solo $\mathbf v_2$ cambia $\varphi_1$.

## El anulador de un subespacio y su dimensión

Un subespacio de $\mathbb R^3$ se describe con ecuaciones: el plano $x+y+z=0$ es el conjunto donde se anula el funcional $x+y+z$. Pero un mismo plano cumple muchas ecuaciones equivalentes ($2x+2y+2z=0$, por ejemplo), y una recta cumple varias distintas a la vez. El conjunto de todos los funcionales que se anulan sobre un subespacio es lo que hace falta estudiar.

**Definición 1.9** (anulador). Sea $W\subseteq V$ un subespacio. Su **anulador** (*annihilator*) es $W^0=\{\varphi\in V^*:\varphi(\mathbf w)=0\ \text{para todo }\mathbf w\in W\}$. Es un subespacio de $V^*$. Si $\mathbf w_1,\dots,\mathbf w_k$ generan $W$, basta pedir $\varphi(\mathbf w_i)=0$ para cada $i$.

**Ejemplo 1.10** (una recta y dos planos en R³). Sea $W=\operatorname{gen}\{(1,1,0),(0,1,1)\}$. Un funcional $(a,b,c)$ está en $W^0$ si $a+b=0$ y $b+c=0$, es decir, $(a,b,c)=t(1,-1,1)$: $W^0=\operatorname{gen}\{x-y+z\}$. Con el plano $W=\{x+y+z=0\}$ resulta $W^0=\operatorname{gen}\{x+y+z\}$. Y la recta $W=\operatorname{gen}\{(1,1,1)\}$ tiene $W^0=\{(a,b,c):a+b+c=0\}$, de dimensión 2: una recta se cumple con dos ecuaciones independientes.

**Teorema 1.11** (dimensión del anulador). Si $\dim V=n$ y $W\subseteq V$ es un subespacio, $\dim W+\dim W^0=\dim V$.

La idea: se completa una base de $W$ a una de $V$, y los funcionales de la base dual que corresponden a los vectores nuevos son los que anulan $W$.

**Demostración · [Teorema 1.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-anulador-dim).** Sea $\{\mathbf v_1,\dots,\mathbf v_k\}$ una base de $W$, completada a una base $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$ de $V$, con base dual $\{\varphi_1,\dots,\varphi_n\}$. Para $j>k$, $\varphi_j(\mathbf v_i)=0$ si $i\le k$, así que $\varphi_{k+1},\dots,\varphi_n\in W^0$. Recíprocamente, si $\varphi\in W^0$, entonces $\varphi(\mathbf v_i)=0$ para $i\le k$, y la fórmula del [Teorema 1.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-dim-dual) queda $\varphi=\sum_{i>k}\varphi(\mathbf v_i)\varphi_i$. Luego $\varphi_{k+1},\dots,\varphi_n$ forman una base de $W^0$, que tiene $n-k$ elementos. $\blacksquare$

∎

De la demostración sale algo más: $W=\ker\varphi_{k+1}\cap\dots\cap\ker\varphi_n$. Una base de $W^0$ es entonces un sistema de ecuaciones de $W$: pasar de las ecuaciones paramétricas a las implícitas es calcular un anulador.

**Proposición 1.12** (el anulador del espacio nulo). Para $A\in M_{m\times n}(\mathbb K)$, el anulador de $\operatorname{Nu}(A)$ en $(\mathbb K^n)^*$ es $\operatorname{Fil}(A)$: los funcionales que se anulan en todas las soluciones de $A\mathbf x=\mathbf 0$ son exactamente las combinaciones de las filas de $A$.

**Demostración · [Proposición 1.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-anulador-fil).** Cada fila de $A$ se anula en $\operatorname{Nu}(A)$, luego $\operatorname{Fil}(A)\subseteq\operatorname{Nu}(A)^0$. Las dimensiones son $\dim\operatorname{Fil}(A)=\operatorname{rg}A$, que es el [teorema de Álgebra lineal (capítulo 8)](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-fila-columna) según el cual el rango por filas y el rango por columnas coinciden (aquí no se usa nada de este capítulo, y al final se obtendrá otra prueba), y $n-\operatorname{nul}A=\operatorname{rg}A$, por el teorema anterior y el [teorema de la dimensión](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html). Un subespacio contenido en otro de igual dimensión finita es igual. $\blacksquare$

∎

Esto responde una pregunta práctica: una consecuencia lineal de un sistema homogéneo es siempre una combinación de sus ecuaciones. Cuando el [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html) proyecte sobre el plano $x+y+z=0$, usará que su anulador está generado por $(1,1,1)$.

*Diagrama: **Dos espacios, dos dimensiones que suman 3.** A la izquierda, $V=\mathbb R^3$ con el plano $W$ generado por $(1,1,0)$ y $(0,1,1)$. A la derecha, $V^*$ con su anulador $W^0$, la recta generada por $x-y+z$. $\dim W+\dim W^0=2+1=3$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#01-diagrama-4))

> **Laboratorio interactivo: El anulador: elige un subespacio de R³ y mira los funcionales que lo anulan como planos de nivel cero que lo contienen**
>
> Elige una recta o un plano de $\mathbb R^3$ con uno o dos generadores enteros. La lectura calcula, con fracciones, una base de $W^0$ y comprueba $\dim W+\dim W^0=3$. El deslizador recorre los funcionales de $W^0$ y muestra el plano $\varphi=0$ que contiene a $W$: con una recta hay un plano para cada ángulo, con un plano solo uno. Arrastra en vacío para girar la vista.
>
> Escribe uno o dos generadores enteros (una fila de ceros deja una recta). Con una recta, el deslizador gira el plano φ = 0 alrededor de ella. Arrastra en vacío para girar la vista, o usa «Girar la vista».
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#01-lab-4

## El doble dual y el isomorfismo canónico

Un funcional mide vectores. Pero también se puede mirar al revés: un vector fijo $\mathbf v$ mide funcionales, porque a cada $\varphi$ le asigna el número $\varphi(\mathbf v)$. Instrumentos y objetos intercambian papeles.

**Definición 1.13** (doble dual y evaluación). El **doble dual** (*double dual*, *bidual*) es $V^{**}=(V^*)^*$. Para cada $\mathbf v\in V$, la **evaluación** en $\mathbf v$ es $\operatorname{ev}_{\mathbf v}\colon V^*\to\mathbb K$, $\operatorname{ev}_{\mathbf v}(\varphi)=\varphi(\mathbf v)$. Es lineal en $\varphi$, así que $\operatorname{ev}_{\mathbf v}\in V^{**}$.

**Teorema 1.14** (isomorfismo canónico con el doble dual). Si $\dim V<\infty$, la función $\Phi\colon V\to V^{**}$, $\Phi(\mathbf v)=\operatorname{ev}_{\mathbf v}$, es un isomorfismo. No depende de ninguna base.

La idea: es lineal por construcción; es inyectiva porque, si $\mathbf v\neq\mathbf 0$, algún funcional lo mide distinto de cero; y las dimensiones coinciden.

**Demostración · [Teorema 1.14](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-iso-canonico).** $\Phi$ es lineal: $\operatorname{ev}_{\mathbf u+c\mathbf v}(\varphi)=\varphi(\mathbf u)+c\varphi(\mathbf v)$. Si $\mathbf v\ne\mathbf 0$, se completa $\{\mathbf v\}$ a una base y se toma su primer funcional dual $\varphi_1$: $\operatorname{ev}_{\mathbf v}(\varphi_1)=1\ne0$, luego $\Phi(\mathbf v)\ne0$ y $\ker\Phi=\{\mathbf 0\}$. Por el [Teorema 1.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-dim-dual), $\dim V^{**}=\dim V^*=\dim V$, y una lineal inyectiva entre espacios de la misma dimensión finita es sobreyectiva. La definición de $\Phi$ no usó bases. $\blacksquare$

∎

Eso es lo que significa «canónico»: sin elegir nada. Compáralo con el isomorfismo $V\to V^*$ que lleva $\mathbf v_i$ a $\varphi_i$: existe, pero cambia con la base. Con $\mathcal B=\{(2,1),(1,1)\}$ lleva $(2,1)$ a $x-y$; con $\{(2,1),(1,0)\}$ lleva el mismo $(2,1)$ a $y$. Elegir un isomorfismo $V\cong V^*$ exige algo más, como un producto interno, y de eso trata el [capítulo 7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html). En cambio $V\cong V^{**}$ viene gratis.

**Corolario 1.15** (el doble anulador). Toda base de $V^*$ es la base dual de una única base de $V$, y para un subespacio $W$, identificando $V$ con $V^{**}$, $(W^0)^0=W$.

**Demostración · [Corolario 1.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-bidual-anulador).** Si $\{\varphi_i\}$ es base de $V^*$, su base dual en $V^{**}$ es $\{\operatorname{ev}_{\mathbf v_i}\}$ para ciertos $\mathbf v_i$, y $\varphi_i(\mathbf v_j)=\operatorname{ev}_{\mathbf v_j}(\varphi_i)=\delta_{ij}$. Para el doble anulador, $W\subseteq(W^0)^0$ por definición y, por el [Teorema 1.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-anulador-dim) aplicado dos veces, $\dim(W^0)^0=n-(n-\dim W)=\dim W$. $\blacksquare$

∎

*Diagrama: **Tres espacios, dos caminos.** De $V$ a $V^{**}$ hay un isomorfismo sin elección (línea continua). De $V$ a $V^*$ hay uno por cada base (líneas punteadas), y no coinciden entre sí.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#01-diagrama-5))

En dimensión infinita, $\Phi$ sigue siendo inyectiva pero ya no sobreyectiva en general; los espacios donde sí lo es se llaman **reflexivos** (*reflexive*) y se estudian en [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/temario.html).

> **Laboratorio interactivo: Evaluar en v: elige un vector y mira la función que evalúa cada funcional en él; cambia la base y mira que la correspondencia no cambia**
>
> A la izquierda, el espacio $V=\mathbb R^2$ con el vector $\mathbf v$ y una base $\mathcal B$ a elección. A la derecha, el espacio $V^*$, donde cada punto $(a,b)$ es el funcional $ax+by$: las rectas $\operatorname{ev}_{\mathbf v}=c$ y los funcionales de la base dual. Arrastra $\mathbf v$ y un funcional $\varphi$ (o escribe sus coordenadas y coeficientes) y mira que $\operatorname{ev}_{\mathbf v}(\varphi)=\varphi(\mathbf v)$. Al cambiar de base, la evaluación no se mueve, pero el isomorfismo $V\to V^*$ de esa base sí.
>
> Arrastra v a la izquierda y φ a la derecha (en pasos de 0,5), o escribe sus entradas: la evaluación ev_v(φ) = φ(v) es la misma en las dos figuras. Cambia la base B: las flechas φ₁, φ₂ y el punto φ_v se mueven, pero las rectas de ev_v no.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#01-lab-3

## La transpuesta de una transformación lineal

Una transformación $T\colon V\to W$ lleva vectores de $V$ a vectores de $W$. Los instrumentos viajan al revés: un instrumento $\psi$ sobre $W$ se convierte en un instrumento sobre $V$ si primero se aplica $T$ y después se mide con $\psi$.

**Definición 1.16** (transpuesta). La **transpuesta** (*transpose*, también *dual map*) de una transformación lineal $T\colon V\to W$ es $T^{\mathsf T}\colon W^*\to V^*$, $T^{\mathsf T}(\psi)=\psi\circ T$. Es decir, $(T^{\mathsf T}\psi)(\mathbf v)=\psi(T\mathbf v)$.

Es lineal, cumple $(S\circ T)^{\mathsf T}=T^{\mathsf T}\circ S^{\mathsf T}$ (el orden se invierte, porque $\psi\circ S\circ T$ se arma de afuera hacia adentro) y $\operatorname{id}^{\mathsf T}=\operatorname{id}$. Y se llama transpuesta con razón.

**Teorema 1.17** (la matriz de la transpuesta). Sean $\mathcal B$ y $\mathcal C$ bases de $V$ y $W$ con bases duales $\mathcal B^*$ y $\mathcal C^*$, y $A=[T]_{\mathcal B}^{\mathcal C}$. Entonces $[T^{\mathsf T}]_{\mathcal C^*}^{\mathcal B^*}=A^{\mathsf T}$.

La idea: cada columna de $A$ dice cómo $T$ expresa $T(\mathbf v_j)$ en $\mathcal C$; cada fila dice cómo $T^{\mathsf T}$ expresa $T^{\mathsf T}\psi_i$ en $\mathcal B^*$.

**Demostración · [Teorema 1.17](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-matriz-transpuesta).** Sean $\mathcal B=\{\mathbf v_j\}$, $\mathcal C=\{\mathbf w_i\}$, $\mathcal C^*=\{\psi_i\}$, $\mathcal B^*=\{\varphi_j\}$. Por el [Teorema 1.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-dim-dual), $T^{\mathsf T}\psi_i=\sum_j(T^{\mathsf T}\psi_i)(\mathbf v_j)\,\varphi_j$ y $(T^{\mathsf T}\psi_i)(\mathbf v_j)=\psi_i(T\mathbf v_j)=\psi_i\bigl(\sum_k a_{kj}\mathbf w_k\bigr)=a_{ij}$. Entonces $T^{\mathsf T}\psi_i=\sum_ja_{ij}\varphi_j$: la columna $i$ de $[T^{\mathsf T}]$ es la fila $i$ de $A$. $\blacksquare$

∎

**Ejemplo 1.18** (una transformación de R² a R³). Sea $T(x,y)=(x+y,\ x-y,\ 2x)$, de matriz $A=\begin{pmatrix}1&1\\1&-1\\2&0\end{pmatrix}$. Un funcional $\psi=(a,b,c)$ de $\mathbb R^3$ se convierte en $T^{\mathsf T}\psi=\psi\circ T=(a+b+2c)\,x+(a-b)\,y$, es decir, $A^{\mathsf T}(a,b,c)$. Con $\psi=(1,1,1)$ da $(4,0)$, y en $(3,1)$: $\psi(T(3,1))=\psi(4,2,6)=12$ y $(T^{\mathsf T}\psi)(3,1)=4\cdot3+0\cdot1=12$.

*Diagrama: **La transpuesta es componer.** Para medir $T\mathbf v$ con $\psi$ hay dos caminos que dan el mismo número: aplicar $T$ y luego $\psi$, o aplicar $T^{\mathsf T}\psi=\psi\circ T$ directamente a $\mathbf v$. Con $T$ del ejemplo y $\psi=(1,1,1)$, los dos dan $12$ en $(3,1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#01-diagrama-6))

> **Laboratorio interactivo: La transpuesta en acción: mide T(v) con φ y mide v con Tᵀφ y mira que dan el mismo número**
>
> Elige la matriz de $T\colon\mathbb R^2\to\mathbb R^2$ y un funcional $\psi=(p,q)$. A la izquierda, $V$ con $\mathbf v$ y las rectas de nivel de $T^{\mathsf T}\psi$; a la derecha, $W$ con $T\mathbf v$ y las rectas de nivel de $\psi$. Arrastra $\mathbf v$ (o escribe sus coordenadas): las dos lecturas coinciden siempre. Si $T$ es singular, $T^{\mathsf T}\psi$ puede ser nulo aunque $\psi$ no lo sea.
>
> Arrastra v (coordenadas enteras) o escribe sus coordenadas. A la derecha, ψ mide T(v); a la izquierda, Tᵀψ = ψ∘T mide v: el nivel de la recta que pasa por cada punto es el mismo número.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#01-lab-5

Con esto se obtiene sin esfuerzo un resultado que en Álgebra lineal exigió trabajo: el rango por filas y por columnas coincide.

**Teorema 1.19** (núcleo e imagen de la transpuesta). Para $T\colon V\to W$ lineal con $V,W$ de dimensión finita: (a) $\ker T^{\mathsf T}=(\operatorname{Im}T)^0$; (b) $\operatorname{Im}T^{\mathsf T}=(\ker T)^0$; (c) $\operatorname{rg}T^{\mathsf T}=\operatorname{rg}T$, y por tanto $\operatorname{rg}A^{\mathsf T}=\operatorname{rg}A$.

**Demostración · [Teorema 1.19](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-nucleo-imagen).** (a) $\psi\in\ker T^{\mathsf T}\iff\psi\circ T=0\iff\psi$ se anula en toda imagen $T\mathbf v\iff\psi\in(\operatorname{Im}T)^0$. (c) Por (a) y el [Teorema 1.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-anulador-dim), $\operatorname{nul}T^{\mathsf T}=\dim W-\operatorname{rg}T$, y por el teorema de la dimensión aplicado a $T^{\mathsf T}$, $\operatorname{rg}T^{\mathsf T}=\dim W^*-\operatorname{nul}T^{\mathsf T}=\operatorname{rg}T$. (b) Si $\varphi=\psi\circ T$ y $T\mathbf v=\mathbf 0$, entonces $\varphi(\mathbf v)=0$: $\operatorname{Im}T^{\mathsf T}\subseteq(\ker T)^0$. Las dimensiones son $\operatorname{rg}T^{\mathsf T}=\operatorname{rg}T$ y $\dim V-\operatorname{nul}T=\operatorname{rg}T$, y son iguales. $\blacksquare$

∎

*Diagrama: **Los cuatro subespacios y sus anuladores.** Arriba, $V$ con $\ker T$ y $W$ con $\operatorname{Im}T$. Abajo, $W^*$ con $(\operatorname{Im}T)^0=\ker T^{\mathsf T}$ y $V^*$ con $(\ker T)^0=\operatorname{Im}T^{\mathsf T}$. Las flechas de abajo van al revés. Con $T$ del ejemplo, $\ker T^{\mathsf T}$ está generado por $(1,1,-1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#01-diagrama-7))

> **En la práctica.** **Diferenciación automática en modo inverso.** Entrenar una red neuronal es minimizar un número, la pérdida, que depende de millones de parámetros. Su gradiente es un funcional: dice cuánto cambia la pérdida por cada cambio pequeño de los parámetros. Las bibliotecas como PyTorch (`torch.autograd`) y JAX (`jax.vjp`, `jax.grad`) lo calculan con la *retropropagación* (*backpropagation*): para una composición de funciones, el gradiente de la pérdida se obtiene aplicando, de la última capa a la primera, la transpuesta de la derivada (el jacobiano, *Jacobian*) de cada capa. Es exactamente $(S\circ T)^{\mathsf T}=T^{\mathsf T}\circ S^{\mathsf T}$: el orden se invierte, y un funcional de salida viaja hacia atrás por la cadena. Por eso un solo paso hacia atrás cuesta del orden de lo que cuesta uno hacia adelante, aunque haya millones de parámetros.

## Hiperplanos como núcleos de funcionales

El último dibujo del capítulo vuelve al primero. Si $\varphi\ne0$, su conjunto de ceros es una «pared» que divide el espacio, y las paredes paralelas $\varphi=1,2,\dots$ son sus niveles.

**Definición 1.20** (hiperplano). Un **hiperplano** (*hyperplane*) de $V$ es un subespacio de dimensión $\dim V-1$. En $\mathbb R^2$ es una recta por el origen, y en $\mathbb R^3$, un plano por el origen. Los conjuntos $\{\varphi=c\}$ son los **hiperplanos afines** paralelos.

**Teorema 1.21** (hiperplanos y funcionales). Si $\varphi\in V^*$ es no nulo, $\ker\varphi$ es un hiperplano. Recíprocamente, todo hiperplano $H$ es $\ker\varphi$ para algún $\varphi\ne0$, y ese $\varphi$ es único salvo un múltiplo no nulo.

**Demostración · [Teorema 1.21](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-hiperplano-nucleo).** Si $\varphi\ne0$, su imagen es $\mathbb K$ (de dimensión 1) y el teorema de la dimensión da $\dim\ker\varphi=\dim V-1$. Sea $H$ un hiperplano: por el [Teorema 1.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-anulador-dim), $\dim H^0=1$, generado por un $\varphi\ne0$ cuyo núcleo contiene a $H$. Como $\ker\varphi$ tiene dimensión $\dim V-1=\dim H$, son iguales. Otro $\psi$ con $\ker\psi=H$ está en $H^0$, que es de dimensión 1, luego es múltiplo de $\varphi$. $\blacksquare$

∎

**Ejemplo 1.22** (hiperplanos en R⁴). En $\mathbb R^4$, $\varphi=(1,-1,0,2)$ da el hiperplano $H=\{x_1-x_2+2x_4=0\}$, de dimensión $3$; el nivel $\varphi=1$ contiene, por ejemplo, a $(1,0,0,0)$ y a $(0,-1,0,0)$, y es $H$ trasladado. Con $\psi=(0,1,1,0)$, la intersección $H\cap\ker\psi$ tiene dimensión $2$: cada ecuación independiente quita una dimensión.

**Corolario 1.23** (subespacios como intersección de hiperplanos). Todo subespacio $W$ de dimensión $n-k$ en un espacio de dimensión $n$ es la intersección de $k$ hiperplanos.

**Demostración · [Corolario 1.23](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-interseccion).** Es la observación que sigue al [Teorema 1.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-anulador-dim): con una base $\psi_1,\dots,\psi_k$ de $W^0$, $W=\ker\psi_1\cap\dots\cap\ker\psi_k$. $\blacksquare$

∎

*Diagrama: **Una pila de planos.** El funcional $\varphi(x,y,z)=x+y+z$ en $\mathbb R^3$: los planos $\varphi=0,1,2$ son paralelos y equiespaciados. El plano $\varphi=0$ es el hiperplano $\ker\varphi$ (un subespacio); los otros son sus trasladados. $\varphi$ mide en qué piso está cada punto.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#01-diagrama-8))

Esa imagen es la del cierre: un funcional lineal es un hiperplano con una escala. Los clasificadores lineales del aprendizaje automático (*machine learning*) la usan sin disfrazarla: el signo de $\varphi(\mathbf x)$ dice de qué lado del hiperplano cae un punto.

*Diagrama: **El hilo del capítulo.** Funcional, espacio dual, base dual, anulador, doble dual, transpuesta e hiperplano, con lo que cada paso agrega y dónde se usa después: la transpuesta en la regresión (capítulo 13), el producto interno que identifica $V$ con $V^*$ (capítulo 7).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#01-diagrama-9))

## Ejercicios

**Ejercicio 1.1** ★☆☆. ¿Cuáles son funcionales lineales? (a) $\varphi(x,y,z)=2x-z$ en $\mathbb R^3$; (b) $\varphi(x,y)=xy$; (c) $\varphi(x,y)=x+1$; (d) $\varphi(X)=\operatorname{tr}X$ en $M_2(\mathbb R)$.

**Pista.** Una función lineal manda $\mathbf 0$ a $0$ y cumple $\varphi(2\mathbf v)=2\varphi(\mathbf v)$.

**Solución.** (a) Sí. (b) No: $\varphi(2,2)=4\ne2\varphi(1,1)=2$. (c) No: $\varphi(0,0)=1$. (d) Sí: $\operatorname{tr}X=x_{11}+x_{22}$.

**Ejercicio 1.2** ★☆☆. Halla la base dual de $\mathcal B=\{(1,1),(1,-1)\}$ y las coordenadas de $(3,4)$ en $\mathcal B$.

**Pista.** $P=\begin{pmatrix}1&1\\1&-1\end{pmatrix}$; las filas de $P^{-1}$ son la base dual.

**Solución.** $P^{-1}=\tfrac12\begin{pmatrix}1&1\\1&-1\end{pmatrix}$, así que $\varphi_1=\tfrac{x+y}2$ y $\varphi_2=\tfrac{x-y}2$. Las coordenadas de $(3,4)$ son $(\tfrac72,-\tfrac12)$: $\tfrac72(1,1)-\tfrac12(1,-1)=(3,4)$.

**Ejercicio 1.3** ★★☆. Sea $\psi$ el funcional de $\mathbb R^2$ con $\psi(2,1)=3$ y $\psi(1,1)=-2$. Exprésalo como combinación de la base dual de $\mathcal B=\{(2,1),(1,1)\}$ y da su fórmula en $x,y$.

**Pista.** Por el [Teorema 1.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-dim-dual), $\psi=\psi(\mathbf v_1)\varphi_1+\psi(\mathbf v_2)\varphi_2$.

**Solución.** $\psi=3\varphi_1-2\varphi_2=3(x-y)-2(-x+2y)=5x-7y$. Comprobación: $\psi(2,1)=10-7=3$ y $\psi(1,1)=5-7=-2$.

**Ejercicio 1.4** ★★☆. En $\mathcal P_2$, las evaluaciones $\operatorname{ev}_0,\operatorname{ev}_1,\operatorname{ev}_2$ forman una base de $\mathcal P_2^*$. Halla la base de $\mathcal P_2$ de la que son la base dual.

**Pista.** Busca polinomios $L_k$ de grado $\le2$ con $L_k(j)=\delta_{kj}$: el que vale $1$ en un punto y $0$ en los otros dos.

**Solución.** $L_0=\tfrac12(x-1)(x-2)$, $L_1=-x(x-2)$ y $L_2=\tfrac12x(x-1)$ (los polinomios de Lagrange). Cada uno vale $1$ en su nodo y $0$ en los otros dos, y todo $p\in\mathcal P_2$ es $p(0)L_0+p(1)L_1+p(2)L_2$.

**Ejercicio 1.5** ★★☆. Halla una base del anulador de (a) $W=\operatorname{gen}\{(1,2,3)\}$ y (b) $W=\operatorname{gen}\{(1,1,1),(1,0,-1)\}$ en $(\mathbb R^3)^*$, y verifica $\dim W+\dim W^0=3$.

**Pista.** $(a,b,c)\in W^0$ si $(a,b,c)\cdot\mathbf w=0$ para cada generador $\mathbf w$.

**Solución.** (a) $a+2b+3c=0$: base $(-2,1,0)$ y $(-3,0,1)$, dimensión $2$, y $1+2=3$. (b) $a+b+c=0$ y $a-c=0$ dan $(1,-2,1)$: dimensión $1$, y $2+1=3$.

**Ejercicio 1.6** ★★★. Demuestra que $(W_1+W_2)^0=W_1^0\cap W_2^0$ y que $W_1\subseteq W_2$ implica $W_2^0\subseteq W_1^0$.

**Pista.** Un funcional se anula en $W_1+W_2$ si y solo si se anula en $W_1$ y en $W_2$, por linealidad.

**Solución.** Si $\varphi\in(W_1+W_2)^0$, se anula en $W_1\subseteq W_1+W_2$ y en $W_2$, luego está en $W_1^0\cap W_2^0$. Si se anula en ambos, en $\mathbf w_1+\mathbf w_2$ vale $0+0$. Para la segunda parte: lo que anula $W_2$ anula cualquier parte de $W_2$.

**Ejercicio 1.7** ★★★. Con $T(x,y)=(x+y,\ x-y,\ 2x)$, halla una base de $\ker T^{\mathsf T}$ de dos maneras: resolviendo $A^{\mathsf T}\boldsymbol\psi=\mathbf 0$ y calculando $(\operatorname{Im}T)^0$. ¿Cuánto vale $\operatorname{rg}T^{\mathsf T}$?

**Pista.** $\operatorname{Im}T$ está generado por las columnas $(1,1,2)$ y $(1,-1,0)$.

**Solución.** $A^{\mathsf T}\boldsymbol\psi=\mathbf 0$ da $a+b+2c=0$ y $a-b=0$, es decir, $(1,1,-1)$. Con el anulador: $(a,b,c)\cdot(1,1,2)=0$ y $(a,b,c)\cdot(1,-1,0)=0$ dan lo mismo. Como $\dim\ker T^{\mathsf T}=1$ y $\dim\mathbb R^{3*}=3$, $\operatorname{rg}T^{\mathsf T}=2=\operatorname{rg}T$.

**Ejercicio 1.8** ★★★. Demuestra que $T$ es sobreyectiva si y solo si $T^{\mathsf T}$ es inyectiva, y que $T$ es inyectiva si y solo si $T^{\mathsf T}$ es sobreyectiva.

**Pista.** Usa el [Teorema 1.19](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-nucleo-imagen) y que $W^0=\{0\}$ solo si $W=V$.

**Solución.** $T^{\mathsf T}$ es inyectiva $\iff\ker T^{\mathsf T}=(\operatorname{Im}T)^0=\{0\}\iff\operatorname{Im}T=W$ (por el [Teorema 1.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-anulador-dim), $\dim(\operatorname{Im}T)^0=\dim W-\operatorname{rg}T$). Y $T^{\mathsf T}$ es sobreyectiva $\iff\operatorname{Im}T^{\mathsf T}=(\ker T)^0=V^*\iff\dim\ker T=0$.

## Con la IA

### Prompt para la IA: Revisar mi base dual

```
Te paso una base $\mathcal B$ de $\mathbb R^3$ y voy a calcular su base dual de dos maneras: resolviendo $\varphi_i(\mathbf v_j)=\delta_{ij}$ y con las filas de $P^{-1}$. No me des el resultado: dime si mis funcionales cumplen las condiciones, qué verificar con un vector cualquiera y por qué el primer funcional cambia si cambio el segundo vector de la base.
```

### Prompt para la IA: Anuladores en práctica

```
Dame cinco subespacios de $\mathbb R^3$ o $\mathbb R^4$ (dados por generadores o por ecuaciones) y yo calculo su anulador. Corrígeme pidiéndome primero la dimensión que debe salir según $\dim W+\dim W^0=\dim V$, y explícame con una figura mental la diferencia entre el anulador $W^0$, que vive en el dual, y el subespacio $W$.
```

## La idea clave

Un funcional lineal es un hiperplano con una escala: sus rectas o planos de nivel son paralelos y equiespaciados, y numerarlos es medir. Los funcionales forman el espacio dual, de la misma dimensión, con una base dual para cada base; el anulador de un subespacio de dimensión $k$ tiene dimensión $n-k$; el doble dual se identifica con el espacio sin elegir nada; y la transpuesta es la transformación vista desde el lado de los instrumentos: su matriz es la transpuesta.

## Pruébate

### Pruébate

- **¿Cuándo es lineal un $\varphi\colon\mathbb K^n\to\mathbb K$?**
  Respuesta: Cuando es $\mathbf x\mapsto\mathbf a^{\mathsf T}\mathbf x$ para algún $\mathbf a$: una fila.
- **¿Cuánto valen $\varphi_i(\mathbf v_j)$ en la base dual?**
  Respuesta: $\delta_{ij}$: $1$ si $i=j$ y $0$ si no.
- **Si $P$ tiene por columnas la base $\mathcal B$ de $\mathbb K^n$, ¿dónde está su base dual?**
  Respuesta: En las filas de $P^{-1}$.
- **Si $\dim W=k$ en un espacio de dimensión $n$, ¿cuánto vale $\dim W^0$?**
  Respuesta: $n-k$.
- **¿Por qué $V\cong V^{**}$ es canónico y $V\cong V^*$ no?**
  Respuesta: Porque $\mathbf v\mapsto\operatorname{ev}_{\mathbf v}$ no usa bases, y $\mathbf v_i\mapsto\varphi_i$ sí.
- **¿Qué matriz tiene $T^{\mathsf T}$ en las bases duales?**
  Respuesta: La transpuesta de la matriz de $T$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el producto tensorial $V^*\otimes W$ y por qué se identifica con las transformaciones lineales $V\to W$?
   Pista: busca «tensor product Hom(V,W) isomorphism».
2. ¿Qué dice el teorema de representación de Riesz y qué pasa con $V\cong V^*$ cuando hay un producto interno?
   Pista: busca «Riesz representation theorem Hilbert space».
3. ¿Qué es una 1-forma diferencial, como $dx$, y en qué sentido es un elemento del dual del espacio tangente?
   Pista: busca «differential 1-form cotangent space».
4. ¿Qué espacios de dimensión infinita son reflexivos y cuáles no?
   Pista: busca «reflexive Banach space $\ell^1$ dual».
5. ¿Cómo se define la dualidad en la programación lineal y qué relación tiene con el anulador y la transpuesta?
   Pista: busca «linear programming duality transpose».

## Para saber más

### Para saber más

- [Dual space](https://en.wikipedia.org/wiki/Dual_space) · espacio dual, base dual, doble dual y el caso de dimensión infinita, en inglés
- [Transpose of a linear map](https://en.wikipedia.org/wiki/Transpose_of_a_linear_map) · la transpuesta de una transformación, su matriz y sus propiedades, en inglés
- [Linear form](https://en.wikipedia.org/wiki/Linear_form) · funcionales lineales, hiperplanos y sus ejemplos, en inglés
- [Autograd mechanics, de PyTorch](https://pytorch.org/docs/stable/notes/autograd.html) · cómo se calculan los gradientes hacia atrás, en inglés
- [Autodiff cookbook, de JAX](https://jax.readthedocs.io/en/latest/notebooks/autodiff_cookbook.html) · productos vector-jacobiano y jacobiano-vector, en inglés
- [numpy.linalg.inv](https://numpy.org/doc/stable/reference/generated/numpy.linalg.inv.html) · la función que usa la práctica, en inglés
