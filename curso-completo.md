# Álgebra lineal avanzada

> La estructura de los operadores lineales y la geometría del producto interno: espacio dual, la función determinante, valores propios, Cayley-Hamilton y forma de Jordan, Gram-Schmidt y proyecciones, teorema espectral, formas bilineales y cuadráticas, valores singulares, pseudoinversas, mínimos cuadrados y una primera mirada a los espacios de Hilbert.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-algebra-lineal-avanzada/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Dualidad y determinantes

Los funcionales lineales y la definición del determinante que no depende de una fórmula.

### 01. El espacio dual

Los funcionales lineales forman un espacio: base dual, anulador, doble dual y la transpuesta de una transformación.

- Funcionales lineales: medir un vector con un número
- El espacio dual y la base dual
- El anulador de un subespacio y su dimensión
- El doble dual y el isomorfismo canónico
- La transpuesta de una transformación lineal
- Hiperplanos como núcleos de funcionales

**Laboratorios**

- Funcionales como rectas de nivel: elige un funcional en R² y mira la familia de rectas donde vale 0, 1, 2…
- La base dual: arrastra una base de R² y mira los dos funcionales duales, cada uno vale 1 en su vector y 0 en el otro
- Evaluar en v: elige un vector y mira la función que evalúa cada funcional en él; cambia la base y mira que la correspondencia no cambia
- El anulador: elige un subespacio de R³ y mira los funcionales que lo anulan como planos de nivel cero que lo contienen
- La transpuesta en acción: mide T(v) con φ y mide v con Tᵀφ y mira que dan el mismo número

**Prácticas**

- Con NumPy, calcula la base dual como las filas de la inversa de la matriz de la base. Qué observar: cada funcional dual vale 1 en su vector y 0 en los demás.

**La idea clave:** Un funcional lineal es un hiperplano con una escala, y la transpuesta es la transformación vista desde el dual.

### 02. La función determinante

El determinante como la única forma multilineal alternada que vale 1 en la identidad, y el determinante de un operador.

- Formas multilineales y alternadas
- Permutaciones y su signo
- Existencia y unicidad de la función determinante, con demostración
- La fórmula de Leibniz
- det(AB) = det(A)·det(B) desde la unicidad
- El determinante de un operador lineal no depende de la base
- Adjunta y regla de Cramer como consecuencias (su cálculo está en Álgebra lineal)

**Laboratorios**

- Los n! términos: para una matriz 3×3, enciende cada permutación y mira su término y su signo en la suma
- Multilineal y alternada: mueve una columna y mira el volumen cambiar en forma lineal; iguala dos columnas y mira el volumen caer a cero
- El signo por cruces: dibuja una permutación como flechas entre dos filas, cuenta los cruces y mira que la paridad no depende de cómo la desenredes
- Unicidad por construcción: a partir de las tres propiedades, reduce cualquier matriz a la identidad y mira el valor que queda obligado
- Independiente de la base: elige un operador y dos bases y mira que las matrices difieren y el determinante es el mismo

**Prácticas**

- Con `itertools.permutations` programa la fórmula de Leibniz y compárala con `np.linalg.det`. Qué observar: coinciden, y el tiempo crece como n!, por eso se calcula con eliminación.

**La idea clave:** Tres propiedades (multilineal, alternada y normalizada) bastan para definir el determinante.

## Parte 2 · La estructura de un operador

Buscar la base en que un operador se ve más simple: diagonal si se puede, de Jordan si no.

### 03. Valores propios y diagonalización

Polinomio característico, multiplicidades y el criterio para que un operador sea diagonalizable.

- Autovalores y autovectores de un operador
- El polinomio característico
- Subespacios propios: multiplicidad algebraica y geométrica
- Autovectores de autovalores distintos son independientes
- Criterio de diagonalización
- Semejanza de matrices y lo que se conserva
- Autovalores complejos de matrices reales

**Laboratorios**

- Diagonalizable o no: mueve una entrada de una matriz 2×2 y mira cómo dos autovectores se juntan hasta ser uno
- La base propia: la nube de puntos transformada, vista en la base canónica y en la base de autovectores
- Multiplicidades: mueve las entradas de una 3×3 triangular hasta repetir un autovalor y compara la multiplicidad algebraica con la geométrica
- Autovectores independientes, demostrado: mira cómo una combinación nula de autovectores se acorta al aplicar A − λI hasta llegar al absurdo
- Autovalores complejos: pasa una matriz 2×2 real de estirar a girar y mira los autovalores salir del eje real como par conjugado

**Prácticas**

- Con SymPy, `charpoly`, `eigenvects` y `diagonalize` sobre una matriz con autovalor repetido. Qué observar: diagonalizar falla cuando la multiplicidad geométrica es menor que la algebraica.

**La idea clave:** Un operador es diagonalizable cuando sus autovectores alcanzan para formar una base.

### 04. Cayley-Hamilton, polinomio minimal y subespacios invariantes

Todo operador anula su polinomio característico; el polinomio minimal decide la diagonalización y la triangulación.

- Polinomios evaluados en un operador
- El teorema de Cayley-Hamilton, con demostración
- El polinomio minimal y sus raíces
- Subespacios invariantes
- Operadores triangulables y el lema de Schur
- Diagonalizable si y solo si el minimal tiene raíces simples

**Laboratorios**

- Cayley-Hamilton a la vista: evalúa p(A) término a término y mira la matriz nula aparecer
- Polinomios de un operador: escribe p(x) y mira p(A) aplicado a una figura del plano
- Minimal frente a característico: elige matrices 3×3 con un autovalor repetido y compara el grado del minimal según la matriz sea diagonal o no
- Planos invariantes: gira un plano en R³ y mira cuándo A lo deja en sí mismo, también cuando dentro no hay autovectores reales
- Triangular con Schur: toma un autovector, completa la base y mira aparecer la primera columna triangular; repite en el bloque que queda

**Prácticas**

- Con SymPy, calcula el polinomio característico, evalúalo en la matriz y halla el minimal probando divisores. Qué observar: el minimal divide al característico y tiene las mismas raíces.

**La idea clave:** Todo operador es raíz de su polinomio característico; el minimal guarda lo esencial.

### 05. El teorema de la descomposición prima y los operadores nilpotentes

Partir el espacio en subespacios invariantes, uno por cada factor del minimal, y estudiar lo que queda: lo nilpotente.

- Sumas directas de subespacios invariantes y matrices por bloques
- El teorema de la descomposición prima, con demostración
- Parte diagonalizable más parte nilpotente
- Operadores nilpotentes y su índice
- Cadenas de vectores bajo un nilpotente

**Laboratorios**

- Bloques: elige una matriz y mira cómo, en la base adecuada, se parte en bloques que no se mezclan
- Núcleos de los factores: factoriza el polinomio minimal y mira el núcleo de cada factor como un subespacio que A respeta
- Diagonal más nilpotente: separa A = D + N y mira que D y N conmutan y que las potencias de N se apagan
- Índice de nilpotencia: aplica N una y otra vez a vectores de R⁴ y mira cuántos pasos tarda cada uno en llegar a cero
- Cadenas como escaleras: elige un vector y mira la cadena v, Nv, N²v… hasta 0, dibujada peldaño a peldaño

**La idea clave:** El polinomio minimal parte el espacio en piezas invariantes, y en cada pieza el operador es un escalar más un nilpotente.

### 06. La forma canónica de Jordan

La forma más simple de cualquier operador sobre los complejos, cómo calcularla y para qué sirve.

- Forma de Jordan de un operador nilpotente
- Bloques de Jordan y la forma canónica general
- Unicidad: los tamaños de los bloques se leen en los rangos de (A − λI)ᵏ
- Calcular la forma de Jordan y la base que la produce
- Potencias y exponencial de una matriz (su uso en sistemas lineales está en Ecuaciones diferenciales ordinarias)
- Clasificar matrices por semejanza

**Laboratorios**

- El diagrama de Jordan: mueve los rangos de (A − λI)ᵏ y mira cómo se arman los bloques
- Potencias de un bloque de Jordan: sube k y mira crecer el término polinomial junto a λᵏ
- Jordan en tres pasos: calcula los núcleos de (A − λI)ᵏ, elige las cabezas de cadena y mira armarse la base de Jordan
- La exponencial de un bloque: mueve t y mira la órbita de un punto bajo e^(tJ), torcida por el término t·e^(λt)
- ¿Semejantes? Propón dos matrices con el mismo polinomio característico y mira si sus formas de Jordan coinciden

**Prácticas**

- Con `sympy.Matrix.jordan_form()` obtén P y J y verifica A = PJP⁻¹. Qué observar: con una pequeña perturbación numérica la forma de Jordan cambia de golpe; por eso no se calcula en punto flotante.

**La idea clave:** Sobre los complejos, todo operador es semejante a una matriz de bloques de Jordan, única salvo el orden.

## Parte 3 · La geometría del producto interno

Longitudes, ángulos y perpendicularidad en cualquier espacio, hasta el teorema espectral.

### 07. Espacios con producto interno

Producto interno real y hermítico, norma, ángulo, desigualdad de Cauchy-Schwarz y ortogonalidad.

- El producto interno en Rⁿ y sus axiomas
- Ejemplos: ponderado, de matrices y de funciones continuas
- Norma, distancia y ángulo
- La desigualdad de Cauchy-Schwarz, con demostración, y la triangular
- Ortogonalidad y el teorema de Pitágoras
- Producto interno hermítico en Cⁿ
- La correlación como coseno de un ángulo

**Laboratorios**

- Cambia el producto interno: con una matriz de pesos, mira cómo el círculo unidad se vuelve elipse y cambian los ángulos rectos
- Correlación y ángulo: arrastra puntos de la nube y mira el coseno entre las dos columnas centradas
- Cauchy-Schwarz: arrastra u y v y compara |⟨u, v⟩| con ‖u‖·‖v‖; mira que solo se igualan cuando están alineados
- Pitágoras con normas: arrastra u y v y mira cuándo ‖u + v‖² = ‖u‖² + ‖v‖²
- Funciones perpendiculares: elige dos funciones en [−π, π] y mira el área bajo su producto; sen x y cos x dan cero

**Prácticas**

- Con NumPy, calcula el coseno entre dos columnas centradas y compáralo con `np.corrcoef`. Qué observar: la correlación es exactamente ese coseno.

**La idea clave:** Un producto interno da longitudes y ángulos; la desigualdad de Cauchy-Schwarz dice que el coseno no pasa de 1.

### 08. Gram-Schmidt, proyecciones y mejor aproximación

Construir bases ortonormales, proyectar sobre un subespacio y demostrar que la proyección es el punto más cercano.

- Bases ortonormales y coordenadas con productos internos
- El proceso de Gram-Schmidt
- La factorización QR
- Complemento ortogonal
- Proyección ortogonal sobre un subespacio y su matriz
- El teorema de la mejor aproximación
- Matrices de proyección: simétricas e idempotentes

**Laboratorios**

- Gram-Schmidt paso a paso: arrastra tres vectores en R³ y mira cada resta de proyecciones dejarlos perpendiculares
- El punto más cercano: mueve un punto y mira su proyección sobre un plano y la distancia mínima
- Coordenadas gratis: en una base ortonormal, mira cada coordenada como un producto interno y compáralo con resolver un sistema en una base cualquiera
- El orden importa: ortogonaliza los mismos vectores en dos órdenes y compara las bases que salen
- QR a la vista: aplica Gram-Schmidt a las columnas de A y mira los coeficientes guardarse en R, triangular superior
- Complemento ortogonal: gira un plano en R³ y mira la recta perpendicular seguirlo

**Prácticas**

- Con `np.linalg.qr` y la fórmula P = A(AᵀA)⁻¹Aᵀ, verifica P² = P y Pᵀ = P. Qué observar: Q de la factorización da la misma proyección con QQᵀ.

**La idea clave:** La mejor aproximación desde un subespacio es la proyección ortogonal: el error queda perpendicular.

### 09. Operadores adjuntos y el teorema espectral

Adjunto, operadores autoadjuntos, ortogonales y unitarios, y la diagonalización en una base ortonormal.

- El adjunto de un operador
- Operadores autoadjuntos: matrices simétricas y hermíticas
- Operadores ortogonales y unitarios: los que conservan longitudes
- Operadores normales
- El teorema espectral, con demostración
- La descomposición espectral A = Σ λᵢPᵢ
- El teorema de los ejes principales y la clasificación de las cuádricas (su estudio geométrico está en Geometría)

**Laboratorios**

- Ejes principales: arrastra una matriz simétrica 2×2 y mira la elipse que define, con sus autovectores perpendiculares
- Una cuádrica que se endereza: rota los ejes de una superficie en R³ hasta que su ecuación queda sin términos cruzados
- Lo que conserva longitudes: aplica una matriz ortogonal y una cualquiera al mismo polígono y compara lados y ángulos
- ¿Normal? Mueve una entrada y mira AAᵀ y AᵀA; cuando coinciden aparecen autovectores ortogonales
- A = Σ λᵢPᵢ: descompón una matriz simétrica 2×2 en dos proyecciones, aplícalas por separado a un vector y mira la suma reconstruir Av

**Prácticas**

- Con `np.linalg.eigh`, descompone una matriz de covarianza y reconstrúyela como suma de λᵢ·vᵢvᵢᵀ. Qué observar: los autovectores son ortonormales y cada término es una proyección escalada.

**La idea clave:** Toda matriz simétrica real se diagonaliza en una base ortonormal: una rotación y estiramientos sobre ejes perpendiculares.

## Parte 4 · Formas bilineales y cuadráticas

Las funciones de dos vectores y las de segundo grado, su clasificación y su optimización.

### 10. Formas bilineales y la ley de inercia de Sylvester

Formas bilineales y su matriz, congruencia, diagonalización de formas simétricas y el invariante de Sylvester.

- Formas bilineales y su matriz en una base
- Cambio de base: matrices congruentes PᵀAP
- Formas simétricas y su diagonalización
- La ley de inercia de Sylvester, con demostración
- Rango y signatura
- Formas hermíticas y su diagonalización

**Laboratorios**

- Congruencia frente a semejanza: aplica el mismo cambio de base de las dos maneras y mira qué se conserva en cada caso
- La matriz de una forma: elige B(u, v) y mira los valores en los pares de la base llenar la matriz
- Completar cuadrados: diagonaliza una forma de dos o tres variables paso a paso y mira la matriz quedar diagonal por congruencia
- Sylvester: diagonaliza la misma forma con dos bases distintas y mira que los números cambian pero no la cantidad de positivos, negativos y ceros
- Rango y signatura al instante: escribe una matriz simétrica y mira los pivotes de la eliminación simétrica dar su rango y su signatura

**La idea clave:** Por mucho que se cambie de base, el número de signos positivos, negativos y nulos de una forma cuadrática no cambia.

### 11. Formas cuadráticas: clasificación y optimización

Formas definidas e indefinidas, criterios para reconocerlas, derivadas matriciales y máximos y mínimos con y sin restricciones.

- Forma cuadrática y su matriz simétrica
- Representación normal y canónica
- Clasificación: definida, semidefinida e indefinida
- Criterios: autovalores y menores principales
- Matrices de Gram y de proyección: siempre semidefinidas positivas
- Derivadas de formas lineales y cuadráticas respecto de un vector
- Máximos y mínimos de formas cuadráticas, libres y sobre la esfera: el cociente de Rayleigh
- Los multiplicadores de Lagrange en general están en Cálculo en varias variables

**Laboratorios**

- La superficie z = xᵀAx: mueve las entradas de A y mira pasar de un cuenco a una silla de montar
- Rayleigh sobre el círculo: recorre los vectores unitarios y mira el máximo y el mínimo de xᵀAx caer en los autovectores
- Menores principales: mueve las entradas de una 3×3 simétrica y mira los signos de los tres menores clasificarla, junto a sus autovalores
- Gram siempre semidefinida: arrastra las columnas de X y mira que xᵀXᵀXx nunca baja de cero
- El gradiente de xᵀAx: mira el campo 2Ax sobre las curvas de nivel, siempre perpendicular a ellas

**Prácticas**

- Con SymPy, deriva xᵀAx respecto de x y comprueba que da (A + Aᵀ)x. Con NumPy, maximiza xᵀAx sobre vectores unitarios al azar. Qué observar: el máximo se acerca al mayor autovalor.

**La idea clave:** El signo de una forma cuadrática lo deciden los autovalores, y sus extremos sobre la esfera son autovectores.

## Parte 5 · Descomposiciones y mínimos cuadrados

Resolver lo que no tiene solución exacta y llevar la geometría del producto interno a dimensión infinita.

### 12. La descomposición en valores singulares

Toda matriz, incluso rectangular, es una rotación, un estiramiento y otra rotación: A = UΣVᵀ.

- Del teorema espectral de AᵀA a la descomposición en valores singulares
- La geometría: el círculo unidad se vuelve elipse
- Rango, imagen y núcleo leídos en la descomposición
- Aproximación de rango bajo: el teorema de Eckart-Young
- Número de condición
- Componentes principales como aplicación (su estudio estadístico está en Análisis multivariante)

**Laboratorios**

- Círculo a elipse: arrastra una matriz 2×2 y mira las dos rotaciones y el estiramiento por separado
- Comprimir una imagen: quédate con k valores singulares y mira la calidad y el tamaño
- AᵀA por dentro: mira los autovalores de AᵀA y sus raíces aparecer como los semiejes de la elipse
- Eckart-Young: compara la mejor aproximación de rango 1 con otras matrices de rango 1 que tú propones y mira el error de cada una
- Número de condición: aplasta la elipse y mira cómo un cambio pequeño en b mueve mucho la solución de Ax = b

**Prácticas**

- Con `np.linalg.svd`, comprime una imagen en escala de grises con los k mayores valores singulares. Qué observar: el error de la aproximación es el primer valor singular descartado.

**La idea clave:** Toda matriz rota, estira por ejes y vuelve a rotar; quedarse con los mayores estiramientos es la mejor aproximación de rango bajo.

### 13. Pseudoinversas y sistemas sin solución exacta

Existencia y número de soluciones, inversas generalizadas y la solución por mínimos cuadrados de un sistema incompatible.

- Existencia y número de soluciones, revisados con el rango
- La inversa generalizada y la inversa condicional
- La solución mínimo-cuadrática: ecuaciones normales
- La inversa mínimo-cuadrática y la de Moore-Penrose
- Calcular la pseudoinversa con valores singulares
- Aplicación: la recta de regresión (la regresión como modelo estadístico está en Modelos lineales)

**Laboratorios**

- Mínimos cuadrados: arrastra los puntos de la nube y mira la recta de ajuste y los residuos perpendiculares al espacio columna
- Infinitas soluciones, una elegida: en un sistema indeterminado, mira cómo Moore-Penrose escoge la de menor norma
- Inversas generalizadas: para una matriz singular, elige distintas G con AGA = A y mira las distintas soluciones que entregan
- Ecuaciones normales paso a paso: forma AᵀA y Aᵀb y mira resolverse el sistema que sale
- La pseudoinversa por valores singulares: invierte los valores singulares no nulos, deja los ceros y mira A⁺ armarse

**Prácticas**

- Con `np.linalg.lstsq` y `np.linalg.pinv` resuelve un sistema sobredeterminado, y en R compara con `lm`. Qué observar: los tres coinciden, y el vector de residuos es ortogonal a las columnas de X.

**La idea clave:** Cuando Ax = b no tiene solución, se resuelve Ax = proyección de b: el residuo queda perpendicular.

### 14. Hacia dimensión infinita: espacios de Hilbert

Producto interno con completitud: el teorema de la proyección en dimensión infinita y la esperanza condicional como la mejor predicción.

- Del producto escalar de Rⁿ a sucesiones y funciones
- Espacios de Hilbert: ℓ² y L² como ejemplos (la integral de Lebesgue está en Teoría de la medida)
- Conjuntos ortogonales y ortonormales
- El teorema de la proyección ortogonal
- Convergencia en media cuadrática
- La mejor predicción lineal y la esperanza condicional como proyecciones en L²
- Operadores y la teoría general están en Análisis funcional

**Laboratorios**

- Proyectar una función: aproxima una función con polinomios ortogonales y mira cómo baja el error en media cuadrática
- La mejor predicción: mueve la correlación entre dos variables y mira la recta de predicción como proyección
- ¿Está en ℓ²? Elige una sucesión y mira las sumas parciales de sus cuadrados; 1/n entra y 1/√n no
- Bessel en vivo: proyecta un vector sobre más y más vectores ortonormales y mira la suma de cuadrados acercarse a la norma
- Media cuadrática frente a puntual: mira una sucesión de picos cada vez más estrechos cuya integral se apaga aunque en algunos puntos no converja

**Prácticas**

- Con NumPy, proyecta una función muestreada sobre los primeros polinomios de Legendre (`numpy.polynomial.legendre`). Qué observar: cada término nuevo reduce el error sin cambiar los coeficientes anteriores.

**La idea clave:** La geometría de las proyecciones sigue valiendo en dimensión infinita: predecir es proyectar.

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

---

# La función determinante

*Para medir el volumen de una caja no hace falta una fórmula: basta saber tres cosas. Si se alarga una arista al doble, el volumen se duplica; si una arista es suma de dos, el volumen se reparte; y si dos aristas coinciden, la caja se aplasta y no tiene volumen. Este capítulo toma esas tres propiedades como definición del determinante y demuestra que solo una función las cumple. De ahí salen la fórmula de Leibniz, el determinante del producto y el determinante de un operador lineal (*linear operator*), que no depende de la base.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Formas multilineales y alternadas

En [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html) el determinante se calculó con cofactores y se usó. Aquí se pregunta qué es: qué propiedades lo caracterizan, de modo que no haga falta ninguna fórmula para definirlo. La guía es el volumen de una caja de aristas $\mathbf a_1,\mathbf a_2,\mathbf a_3$. Si una arista se alarga al doble, el volumen se duplica; si una arista es una suma $\mathbf u+\mathbf u'$, la caja se parte en dos cuyos volúmenes suman; si dos aristas coinciden, la caja es plana y su volumen es cero.

Una matriz $A\in M_n(\mathbb K)$ se lee como la lista de sus $n$ columnas $\mathbf a_1,\dots,\mathbf a_n\in\mathbb K^n$, y se escribe $D(\mathbf a_1,\dots,\mathbf a_n)$ para una función $D\colon M_n(\mathbb K)\to\mathbb K$.

**Definición 2.1** (forma multilineal). Una función $D\colon M_n(\mathbb K)\to\mathbb K$ es una **forma multilineal** (*multilinear form*, aquí $n$-lineal en las columnas) si es lineal en cada columna cuando las demás se mantienen fijas:

$$
D(\dots,\mathbf u+c\mathbf v,\dots)=D(\dots,\mathbf u,\dots)+c\,D(\dots,\mathbf v,\dots).
$$

Dos ejemplos en $2\times2$: $D(A)=a_{11}a_{22}$ es multilineal (lineal en cada columna), y la traza no lo es, porque $\operatorname{tr}$ no cambia como $c\cdot\operatorname{tr}$ al escalar una sola columna. «Multilineal» no es «lineal»: una forma multilineal cumple $D(cA)=c^nD(A)$, no $cD(A)$.

**Definición 2.2** (forma alternada). Una forma multilineal $D$ es **alternada** (*alternating*) si vale $0$ siempre que dos columnas son iguales: $D(\dots,\mathbf u,\dots,\mathbf u,\dots)=0$.

La forma $a_{11}a_{22}$ no es alternada (en $\begin{pmatrix}1&1\\1&1\end{pmatrix}$ vale $1$), pero $D(A)=a_{11}a_{22}-a_{12}a_{21}$ sí: es lineal en cada columna y, con columnas iguales, $a_{11}=a_{12}$ y $a_{21}=a_{22}$ la hacen cero. Es el área con signo del paralelogramo de las columnas.

**Proposición 2.3** (consecuencias de ser alternada). Sea $D$ multilineal alternada. (a) Intercambiar dos columnas cambia el signo de $D$. (b) Sumar a una columna un múltiplo de otra no cambia $D$. (c) Si las columnas son linealmente dependientes, $D=0$.

La idea: con columnas iguales se anula, y de ahí, por linealidad, salen las tres reglas de eliminación.

**Demostración · [Proposición 2.3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-propiedades).** (a) Con las demás columnas fijas, $0=D(\mathbf u+\mathbf v,\mathbf u+\mathbf v)=D(\mathbf u,\mathbf u)+D(\mathbf u,\mathbf v)+D(\mathbf v,\mathbf u)+D(\mathbf v,\mathbf v)=D(\mathbf u,\mathbf v)+D(\mathbf v,\mathbf u)$. (b) $D(\dots,\mathbf a_j+c\mathbf a_k,\dots,\mathbf a_k,\dots)=D(\dots,\mathbf a_j,\dots,\mathbf a_k,\dots)+c\,D(\dots,\mathbf a_k,\dots,\mathbf a_k,\dots)$, y el último término es cero. (c) Si $\mathbf a_k=\sum_{j\ne k}c_j\mathbf a_j$, la linealidad en la columna $k$ da $D=\sum_{j\ne k}c_j\,D(\dots,\mathbf a_j,\dots,\mathbf a_j,\dots)=0$. $\blacksquare$

∎

*Diagrama: **Las tres propiedades en un paralelogramo.** Con columnas $\mathbf u$ y $\mathbf v$: alargar $\mathbf u$ al doble duplica el área; deslizar $\mathbf u$ en la dirección de $\mathbf v$ (sumarle un múltiplo de $\mathbf v$) no la cambia; y con $\mathbf u=\mathbf v$ el paralelogramo se aplasta en un segmento de área cero.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-1))

*Diagrama: **Tres operaciones con columnas, tres efectos.** Intercambiar dos columnas multiplica $D$ por $-1$; multiplicar una columna por $c$ multiplica $D$ por $c$; sumarle a una columna un múltiplo de otra no cambia $D$. Con ellas se calculará el determinante de cualquier matriz.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-2))

> **Laboratorio interactivo: Multilineal y alternada: mueve una columna y mira el volumen cambiar en forma lineal; iguala dos columnas y mira el volumen caer a cero**
>
> Dos columnas $\mathbf u$ (arrastrable) y $\mathbf v$ de $2\times2$ y un segundo vector $\mathbf u'$. El laboratorio (la ventana se ensancha si los vectores son grandes) dibuja los paralelogramos de $(\mathbf u,\mathbf v)$, $(\mathbf u',\mathbf v)$ y $(\mathbf u+\mathbf u',\mathbf v)$ y sus áreas con signo: la tercera es la suma de las otras dos. El deslizador $c$ escala $\mathbf u$ y el área escala igual; «igualar» pone $\mathbf u=\mathbf v$ y el área cae a cero.
>
> Arrastra u, u′ y v (coordenadas enteras) o escribe sus coordenadas; la ventana se ensancha si el dibujo no cabe. El área con signo es D(a, b) = a₁b₂ − a₂b₁: positiva si b queda a la izquierda de a. «Igualar u a v» aplasta el paralelogramo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-lab-2

## Permutaciones y su signo

Si $D$ es multilineal, calcular $D(A)$ obliga a mirar las columnas una por una, y en cada una a elegir una fila: aparecen funciones de $\{1,\dots,n\}$ en sí mismo. Las que importan son las que no repiten filas.

**Definición 2.4** (permutación y signo). Una **permutación** (*permutation*) de $\{1,\dots,n\}$ es una biyección $\sigma$ de ese conjunto en sí mismo; el conjunto de las $n!$ permutaciones es $S_n$. Una **inversión** (*inversion*) de $\sigma$ es un par $i<j$ con $\sigma(i)>\sigma(j)$. El **signo** (*sign*) de $\sigma$ es $\operatorname{sgn}\sigma=(-1)^{\text{número de inversiones}}\in\{1,-1\}$; es **par** si vale $1$ e **impar** si vale $-1$.

**Convención del capítulo.** Una permutación se escribe «en una línea», como la lista de sus imágenes: $\sigma=(\sigma(1)\ \sigma(2)\ \cdots\ \sigma(n))$. Así se rotulan también las figuras y los laboratorios; no se usa la notación de ciclos, y la transposición que intercambia solo $k$ y $\ell$ se escribe $\tau_{k\ell}$. Se dibuja con flechas: una fila superior $1,\dots,n$, una inferior con las mismas posiciones y una flecha de $i$ a $\sigma(i)$. Cada inversión es un cruce de flechas. La permutación $\sigma=(2\ 3\ 1)$ (es decir, $\sigma(1)=2$, $\sigma(2)=3$, $\sigma(3)=1$) tiene las inversiones $(1,3)$ y $(2,3)$: signo $+1$.

**Teorema 2.5** (el signo es multiplicativo). Para $\sigma,\tau\in S_n$, $\operatorname{sgn}(\sigma\tau)=\operatorname{sgn}\sigma\,\operatorname{sgn}\tau$. En particular, una **transposición** (*transposition*), $\tau_{k\ell}$, que intercambia $k$ y $\ell$ y deja fijos los demás, tiene signo $-1$ y $\operatorname{sgn}\sigma^{-1}=\operatorname{sgn}\sigma$.

La idea: el signo se puede calcular como un producto sobre todos los pares, que se reordena al componer.

**Demostración · [Teorema 2.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-signo-producto).** Sea $s(\sigma)=\prod_{i<j}\dfrac{\sigma(j)-\sigma(i)}{j-i}$. Cada par $\{a,b\}$ aparece una vez en el numerador, con signo según su orden, y en el denominador está el producto de todas las diferencias positivas, así que $s(\sigma)=\pm1$, y el signo es $-1$ elevado al número de pares invertidos: $s(\sigma)=\operatorname{sgn}\sigma$. Ahora, $s(\sigma\tau)=\prod_{i<j}\dfrac{\sigma(\tau j)-\sigma(\tau i)}{\tau j-\tau i}\cdot\prod_{i<j}\dfrac{\tau j-\tau i}{j-i}$. El segundo factor es $s(\tau)$. El primero recorre cada par $\{\tau i,\tau j\}$ una vez, y el cociente no cambia si se intercambian los dos elementos del par, de modo que vale $s(\sigma)$. Una transposición $\tau_{k\ell}$ con $k<\ell$ tiene $2(\ell-k)-1$ inversiones, que son impares. Y $\operatorname{sgn}\sigma\operatorname{sgn}\sigma^{-1}=\operatorname{sgn}(\mathrm{id})=1$. $\blacksquare$

∎

*Diagrama: **Las seis permutaciones de tres elementos.** Cada una con sus flechas, sus cruces y su signo: la identidad y los dos giros de tres elementos son pares, y las tres transposiciones son impares. Tres y tres: la mitad de las $n!$ permutaciones son pares.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-3))

> **Laboratorio interactivo: El signo por cruces: dibuja una permutación como flechas entre dos filas, cuenta los cruces y mira que la paridad no depende de cómo la desenredes**
>
> Elige una permutación de $5$ elementos (al azar con semilla; se rotula en una línea, $\sigma=(\sigma(1)\ \dots\ \sigma(5))$). Cada clic intercambia dos elementos vecinos de la fila inferior y cambia el número de cruces en $\pm1$, de modo que el signo se invierte en cada paso. El botón «desenredar» la devuelve a la identidad de dos maneras distintas (con intercambios de vecinos y con intercambios cualesquiera): el número de pasos difiere, la paridad no.
>
> Cada intercambio de dos vecinos cambia el número de cruces en 1, así que cambia el signo. La permutación se rotula en una línea: σ = (σ(1) … σ(5)). Pulsa los botones ⇄ de debajo de la fila inferior para desenredar a tu manera, o deja que lo hagan los botones automáticos.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-lab-3

## Existencia y unicidad de la función determinante, con demostración

Ahora el resultado central. Las tres propiedades (multilineal, alternada y $D(I)=1$) parecen pocas, y sin embargo lo deciden todo: hay una función que las cumple y no hay más.

**Teorema 2.6** (existencia y unicidad del determinante). (a) Existe una función $\det\colon M_n(\mathbb K)\to\mathbb K$ multilineal en las columnas, alternada y con $\det I=1$. (b) Toda forma $D$ multilineal alternada cumple $D(A)=D(I)\cdot\det A$. En particular $\det$ es la única con las tres propiedades, y vale

$$
\det A=\sum_{\sigma\in S_n}\operatorname{sgn}\sigma\;a_{\sigma(1)1}\,a_{\sigma(2)2}\cdots a_{\sigma(n)n}.
$$

La idea: al escribir cada columna en la base canónica, $D$ se vuelve una suma de términos $D(\mathbf e_{f(1)},\dots,\mathbf e_{f(n)})$; la alternancia mata los que repiten un vector, y los que quedan son permutaciones de $I$, que valen $\pm D(I)$.

**Demostración · [Teorema 2.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-unicidad).** (b) Sea $D$ multilineal alternada. La columna $j$ es $\mathbf a_j=\sum_{i}a_{ij}\mathbf e_i$. Desarrollando con la multilinealidad, columna por columna,

$$
D(A)=\sum_{f}a_{f(1)1}\cdots a_{f(n)n}\,D(\mathbf e_{f(1)},\dots,\mathbf e_{f(n)}),
$$

donde $f$ recorre todas las funciones de $\{1,\dots,n\}$ en sí mismo. Si $f$ repite un valor, dos columnas son iguales y $D(\dots)=0$. Quedan las $f=\sigma$ biyectivas. Toda permutación $\sigma$ es un producto de $k$ transposiciones (basta ordenar la lista $\sigma(1),\dots,\sigma(n)$ intercambiando dos entradas a la vez, como al ordenar una baraja: esos intercambios, en orden inverso, arman a $\sigma$ desde la identidad), y $\operatorname{sgn}\sigma=(-1)^k$ por el [Teorema 2.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-signo-producto); para pasar de $I$ a la matriz de columnas $\mathbf e_{\sigma(1)},\dots,\mathbf e_{\sigma(n)}$ se intercambian $k$ veces dos columnas, y cada intercambio cambia el signo ([Proposición 2.3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-propiedades)): $D(\mathbf e_{\sigma(1)},\dots,\mathbf e_{\sigma(n)})=\operatorname{sgn}\sigma\,D(I)$. Esto es la fórmula con $D(I)$ como factor, y prueba (b) y la unicidad cuando $D(I)=1$.

(a) Se toma esa fórmula como definición. Es multilineal: cada término es lineal en cada columna, porque la columna $j$ aparece una sola vez, como $a_{\sigma(j)j}$. Es alternada: si las columnas $k$ y $\ell$ son iguales, sea $\tau=\tau_{k\ell}$. La función $\sigma\mapsto\sigma\tau$ intercambia las permutaciones pares con las impares. En el término de $\sigma\tau$ las columnas $k$ y $\ell$ aportan $a_{\sigma(\ell)k}\,a_{\sigma(k)\ell}$, que por ser iguales esas columnas es $a_{\sigma(\ell)\ell}\,a_{\sigma(k)k}$, lo mismo que aportan en el de $\sigma$. Los dos términos tienen los mismos factores y signos opuestos: se cancelan por pares. Y en $I$ solo sobrevive $\sigma=\mathrm{id}$, con valor $1$. $\blacksquare$

∎

*Diagrama: **Cómo se construye la prueba de unicidad.** De las tres propiedades a la fórmula, en cuatro pasos: desarrollar por multilinealidad, descartar las funciones que repiten un vector (alternada), reconocer las permutaciones, e intercambiar columnas hasta llegar a $I$ (el signo). Lo que queda no deja libertad: solo el valor $D(I)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-4))

La unicidad tiene una consecuencia práctica: el valor está forzado, y se puede calcular reduciendo la matriz con las tres operaciones de columna, cuyo efecto se conoce, hasta llegar a la identidad o a una columna nula. Para $A=\begin{pmatrix}0&2\\3&1\end{pmatrix}$: intercambiar las columnas cambia el signo y da $\begin{pmatrix}2&0\\1&3\end{pmatrix}$; sacar el factor $2$ de la primera columna y $3$ de la segunda multiplica por $2\cdot3$ y deja $\begin{pmatrix}1&0\\\tfrac12&1\end{pmatrix}$; y restar a la primera columna $\tfrac12$ de la segunda deja $I$. Luego $\det A=-(2\cdot3)\cdot1=-6$, que coincide con $0\cdot1-2\cdot3$.

> **Laboratorio interactivo: Unicidad por construcción: a partir de las tres propiedades, reduce cualquier matriz a la identidad y mira el valor que queda obligado**
>
> Elige una matriz $3\times3$ de enteros (por defecto, la matriz de referencia, de determinante $7$). Cada paso aplica una operación de columna (intercambiar, dividir por un escalar o restar un múltiplo) y la lectura anota el factor que $\det$ queda obligado a llevar; el paralelepípedo de las columnas se va convirtiendo en el cubo unidad. Si aparece una columna nula, $\det=0$.
>
> Cada paso aplica una operación de columna. Las tres propiedades dicen qué le pasa al determinante: intercambiar cambia el signo, escalar una columna escala el determinante y sumar un múltiplo de otra columna no lo cambia. Arrastra en vacío para girar la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-lab-4

## La fórmula de Leibniz

La fórmula de la demostración es la de Leibniz, y suele escribirse por filas.

**Teorema 2.7** (fórmula de Leibniz)

$$
\det A=\sum_{\sigma\in S_n}\operatorname{sgn}\sigma\;a_{1\sigma(1)}\,a_{2\sigma(2)}\cdots a_{n\sigma(n)}.
$$

Además $\det A^{\mathsf T}=\det A$, y el determinante de una matriz triangular es el producto de su diagonal.

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-leibniz).** En la fórmula del [Teorema 2.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-unicidad) se cambia $\sigma$ por $\sigma^{-1}$: los factores $a_{\sigma(j)j}$ son los $a_{i\sigma^{-1}(i)}$ reordenados, y $\operatorname{sgn}\sigma^{-1}=\operatorname{sgn}\sigma$ ([Teorema 2.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-signo-producto)). Esa es la forma por filas, y es la fórmula de $A^{\mathsf T}$ por columnas, así que $\det A^{\mathsf T}=\det A$. En una triangular superior, un término no nulo exige $\sigma(i)\ge i$ para todo $i$, y como $\sigma$ es biyectiva (la suma de los $\sigma(i)$ es la de los $i$) eso obliga a $\sigma=\mathrm{id}$; la inferior es igual con $\le$. $\blacksquare$

∎

Como $\det A^{\mathsf T}=\det A$, el determinante también es multilineal y alternado en las **filas**, y las operaciones de fila tienen los mismos efectos que las de columna. Con $n=2$ son dos términos, $a_{11}a_{22}-a_{12}a_{21}$; con $n=3$, seis, que es la regla de Sarrus.

**Ejemplo 2.8** (la matriz de referencia). Con $A_0=\begin{pmatrix}1&1&1\\2&-1&1\\1&2&-1\end{pmatrix}$, los seis términos, con cada $\sigma$ en una línea, son: la identidad $(1\,2\,3)$, $+(1)(-1)(-1)=+1$; $(2\,1\,3)$, $-(1)(2)(-1)=+2$; $(1\,3\,2)$, $-(1)(1)(2)=-2$; $(2\,3\,1)$, $+(1)(1)(1)=+1$; $(3\,1\,2)$, $+(1)(2)(2)=+4$; y $(3\,2\,1)$, $-(1)(-1)(1)=+1$. Suman $1+2-2+1+4+1=7=\det A_0$. Cada término toma una casilla por fila y por columna, como torres de ajedrez que no se atacan.

*Diagrama: **Los seis términos de $A_0$.** Cada recuadro marca con un círculo las tres casillas que elige una permutación, con su signo y el valor del producto. Se suman: el determinante es $7$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-5))

> **Laboratorio interactivo: Los n! términos: para una matriz 3×3, enciende cada permutación y mira su término y su signo en la suma**
>
> Escribe una matriz $3\times3$ o elige una. Enciende cada una de las seis permutaciones (o todas) y mira qué casillas elige, el signo y el valor del término, y cómo la suma acumulada va hacia el determinante. Con una matriz triangular solo un término es distinto de cero.
>
> Cada permutación elige una casilla por fila y por columna (como torres que no se atacan), con el signo de la permutación. Enciende o apaga cada una y mira cómo la suma se acerca al determinante.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-lab-1

La fórmula tiene un precio. El número de términos es $n!$: $6$ para $n=3$, $3\,628\,800$ para $n=10$ y unos $2{,}4\cdot10^{18}$ para $n=20$. La eliminación con las operaciones de columna o de fila usa del orden de $n^3$ operaciones. Leibniz sirve para demostrar, no para calcular.

*Diagrama: **Factorial contra cubo.** Los logaritmos decimales de $n!$ y de $n^3$ para $n=2,\dots,12$: el número de términos de Leibniz crece mucho más rápido que el trabajo de la eliminación.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-6))

### Práctica (en la terminal): Leibniz frente a la eliminación

Vas a programar la fórmula de Leibniz con `itertools.permutations`, a compararla con `np.linalg.det` y a medir cuánto tarda cada una al crecer $n$. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `leibniz.py` dentro de `algebra-lineal-avanzada`.

```
"""La formula de Leibniz con itertools.permutations, frente a np.linalg.det.

Uso: python leibniz.py
"""
import time
from itertools import permutations
from math import factorial

import numpy as np

def signo(p):
    """Signo de la permutacion p (tupla de 0..n-1): (-1)^(numero de inversiones)."""
    inv = sum(1 for i in range(len(p)) for j in range(i + 1, len(p)) if p[i] > p[j])
    return -1 if inv % 2 else 1

def leibniz(A):
    n = len(A)
    total = 0.0
    for p in permutations(range(n)):
        termino = signo(p)
        for i in range(n):
            termino *= A[i][p[i]]
        total += termino
    return total

A0 = [[1, 1, 1], [2, -1, 1], [1, 2, -1]]  # la matriz de referencia: det = 7
print("A0: Leibniz =", leibniz(A0), "  np.linalg.det =", round(np.linalg.det(np.array(A0, dtype=float)), 6))

rng = np.random.default_rng(2026)
print("\n n   n!        Leibniz (s)   np.linalg.det (s)   diferencia")
for n in range(2, 10):
    M = rng.integers(-3, 4, size=(n, n)).astype(float)
    t0 = time.perf_counter()
    d1 = leibniz(M.tolist())
    t1 = time.perf_counter()
    d2 = np.linalg.det(M)
    t2 = time.perf_counter()
    print(f"{n:2d} {factorial(n):8d} {t1 - t0:12.5f} {t2 - t1:16.7f} {abs(d1 - d2):12.2e}")
```

2. Córrelo:

```
# Windows
python leibniz.py

# macOS y Linux
python3 leibniz.py
```

En esta máquina, la salida fue (los tiempos cambian de una máquina a otra):

```
A0: Leibniz = 7.0   np.linalg.det = 7.0

 n   n!        Leibniz (s)   np.linalg.det (s)   diferencia
 2        2      0.00002        0.0000309     8.88e-16
 3        6      0.00002        0.0000120     1.78e-15
 4       24      0.00005        0.0000108     0.00e+00
 5      120      0.00027        0.0000109     0.00e+00
 6      720      0.00200        0.0000113     5.68e-14
 7     5040      0.01677        0.0000320     7.39e-13
 8    40320      0.16622        0.0000743     7.28e-12
 9   362880      1.76608        0.0000471     4.66e-10
```

**Qué observar:** los dos métodos coinciden (la diferencia es de redondeo) y dan $7$ para la matriz de referencia. El tiempo de Leibniz se multiplica por un número parecido a $n$ al pasar de $n-1$ a $n$, como $n!$: de $n=8$ a $n=9$ pasa de $0{,}17$ a $1{,}8$ segundos. La eliminación de `np.linalg.det` sigue en microsegundos. Por eso el determinante se calcula con eliminación y la fórmula de Leibniz se reserva para demostrar.

## det(AB) = det(A)·det(B) desde la unicidad

El producto de matrices parece no tener nada que ver con la definición del determinante. Y sin embargo la unicidad lo resuelve en cuatro líneas, sin cofactores ni matrices elementales.

**Teorema 2.9** (el determinante del producto). Para $A,B\in M_n(\mathbb K)$, $\det(AB)=\det A\cdot\det B$.

La idea: con $A$ fija, $B\mapsto\det(AB)$ cumple las tres propiedades de un determinante, salvo la normalización; la unicidad dice que es $\det(A)\cdot\det B$.

**Demostración · [Teorema 2.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-producto).** Fija $A$ y define $D(B)=\det(AB)$. Las columnas de $AB$ son $A\mathbf b_1,\dots,A\mathbf b_n$. $D$ es multilineal en las columnas de $B$, porque $\mathbf b_j\mapsto A\mathbf b_j$ es lineal y $\det$ es multilineal. Es alternada: si $\mathbf b_k=\mathbf b_\ell$, entonces $A\mathbf b_k=A\mathbf b_\ell$ y $\det(AB)=0$. Por la parte (b) del [Teorema 2.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-unicidad), $D(B)=D(I)\det B=\det(AI)\det B=\det A\,\det B$. $\blacksquare$

∎

**Corolario 2.10** (determinante e invertibilidad). $A$ es invertible si y solo si $\det A\ne0$, y entonces $\det A^{-1}=1/\det A$. Además $\det(A^k)=(\det A)^k$ y $\det(cA)=c^n\det A$.

**Demostración · [Corolario 2.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-invertible).** Si $A$ es invertible, $\det A\det A^{-1}=\det I=1$, luego $\det A\ne0$. Si no lo es, sus columnas son dependientes y $\det A=0$ por la [Proposición 2.3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-propiedades). Las otras son consecuencias del producto y de la multilinealidad en $n$ columnas. $\blacksquare$

∎

**Ejemplo 2.11** (las matrices de referencia). Con $A_1=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ ($\det3$) y la cizalla $S_h=\begin{pmatrix}1&1\\0&1\end{pmatrix}$ ($\det1$), el producto es $A_1S_h=\begin{pmatrix}2&3\\1&3\end{pmatrix}$ con $\det=6-3=3=3\cdot1$. La casita, de área $5$, pasa por $A_1$ a un área de $15=5\cdot3$, y la cizalla (que preserva áreas) la deja en $15$.

*Diagrama: **Componer multiplica los factores de área.** La casita, de área $5$, bajo $A_1$ (factor $3$) y luego $S_h$ (factor $1$): el área final es $5\cdot3\cdot1=15$, que es $5\cdot\det(S_hA_1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-7))

Hay una trampa clásica: $\det(A+B)\ne\det A+\det B$ en general. Con $B=-A$ y $A=I_2$ se tiene $\det(A+B)=0$ y $\det A+\det B=2$. El determinante respeta productos y no sumas.

## El determinante de un operador lineal no depende de la base

Sea $T\colon V\to V$ un operador lineal (*linear operator*: una transformación lineal de un espacio en sí mismo) sobre un espacio de dimensión finita. Un determinante «de $T$» debería ser un número de $T$ y no de la tabla de números que lo representa en una base.

**Definición 2.12** (determinante de un operador). El **determinante** de $T\colon V\to V$ es $\det T=\det[T]_{\mathcal B}$ para cualquier base $\mathcal B$ de $V$.

**Proposición 2.13** (no depende de la base). Si $\mathcal B$ y $\mathcal B'$ son bases de $V$, $\det[T]_{\mathcal B}=\det[T]_{\mathcal B'}$. Además $\det(S\circ T)=\det S\det T$, $\det T\ne0$ si y solo si $T$ es un isomorfismo, y $\det(cT)=c^n\det T$.

**Demostración · [Proposición 2.13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-bien-definido).** Por el [cambio de base](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html), $[T]_{\mathcal B'}=P^{-1}[T]_{\mathcal B}P$, y por el [Teorema 2.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-producto), $\det(P^{-1}AP)=\det P^{-1}\det A\det P=\det A$. Las otras salen de que $[S\circ T]=[S][T]$ y del [Corolario 2.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-invertible). $\blacksquare$

∎

Geométricamente, $\det T$ es el factor por el que $T$ multiplica los volúmenes (con signo: el negativo indica que invierte la orientación), y ese factor no puede depender de qué base se use para medirlos.

**Ejemplo 2.14** (operadores de espacios de matrices y de polinomios). (a) En $M_2(\mathbb R)$ con la base $E_{11},E_{21},E_{12},E_{22}$, el operador $X\mapsto A_1X$ actúa sobre cada columna de $X$ con $A_1$: su matriz es $\begin{pmatrix}A_1&O\\O&A_1\end{pmatrix}$ y su determinante es $3\cdot3=9$. (b) $X\mapsto X^{\mathsf T}$ deja fijos $E_{11}$ y $E_{22}$ e intercambia $E_{12}$ con $E_{21}$: es una transposición, de determinante $-1$. (c) La derivada $D$ en $\mathcal P_3$ tiene una columna nula: $\det D=0$ y no es isomorfismo, y el desplazamiento $p(x)\mapsto p(x+1)$ en $\mathcal P_2$ tiene matriz triangular con unos en la diagonal: $\det=1$.

*Diagrama: **Un número, tres matrices.** El mismo operador $A_1$ en tres bases: la canónica, $\{(2,1),(1,1)\}$ y la de autovectores $\{(1,1),(1,-1)\}$. Las matrices son distintas y el determinante es $3$ en las tres.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-8))

> **Laboratorio interactivo: Independiente de la base: elige un operador y dos bases y mira que las matrices difieren y el determinante es el mismo**
>
> Elige un operador de $\mathbb R^2$ (su matriz en la base canónica) y dos bases (la segunda, también con sus cuatro entradas). El laboratorio calcula las dos matrices con fracciones exactas, compara los dos determinantes y dibuja el paralelogramo de cada base y su imagen: la razón entre sus áreas es la misma, $\lvert\det T\rvert$, con cualquier base.
>
> Cada base define una unidad de área (su paralelogramo). El operador multiplica esas áreas por el mismo número, |det T|, pero escribe distinto su matriz. Arrastra los dos puntos naranja, o escribe las entradas de la base 2: son sus vectores (coordenadas enteras).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-lab-5

## Adjunta y regla de Cramer como consecuencias

Dos de los resultados clásicos de los determinantes salen de las propiedades de este capítulo sin más cuentas. Su cálculo práctico, con cofactores y menores, está en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html).

**Teorema 2.15** (regla de Cramer). Si $\det A\ne0$, la solución de $A\mathbf x=\mathbf b$ es $x_j=\dfrac{\det A_j}{\det A}$, donde $A_j$ es $A$ con la columna $j$ sustituida por $\mathbf b$.

**Demostración · [Teorema 2.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-cramer).** Como $\mathbf b=\sum_kx_k\mathbf a_k$, la linealidad en la columna $j$ da $\det A_j=\sum_kx_k\det(\mathbf a_1,\dots,\mathbf a_k,\dots,\mathbf a_n)$, con $\mathbf a_k$ en la posición $j$. Para $k\ne j$ ese determinante tiene dos columnas iguales y vale $0$; para $k=j$ vale $\det A$. Luego $\det A_j=x_j\det A$. $\blacksquare$

∎

Con $A_0$ y $\mathbf b=(3,2,2)$, los tres determinantes $\det A_j$ valen $7$ y la solución es $(1,1,1)$. El mismo argumento, con $\mathbf b=\mathbf e_k$, calcula la inversa: la columna $k$ de $A^{-1}$ tiene como entrada $i$ al número $\det A_i(\mathbf e_k)/\det A$, donde $A_i(\mathbf e_k)$ es $A$ con la columna $i$ sustituida por $\mathbf e_k$. Ese determinante es el cofactor $C_{ki}$ de $A$, y se obtiene el siguiente resultado.

**Corolario 2.16** (la adjunta). Si $\det A\ne0$, $A^{-1}=\dfrac1{\det A}\operatorname{adj}A$, donde $\operatorname{adj}A$ (la **adjunta**, *adjugate*) tiene como entrada $(i,k)$ el cofactor $C_{ki}$. La igualdad $A\operatorname{adj}A=\det A\cdot I$ vale también si $\det A=0$.

La demostración del último caso (con $\det A=0$) se hace por cofactores y está en Álgebra lineal; para $A_0$, $\operatorname{adj}A_0=\begin{pmatrix}-1&3&2\\3&-2&1\\5&-1&-3\end{pmatrix}$ y $A_0^{-1}=\tfrac17\operatorname{adj}A_0$.

*Diagrama: **Una línea de tiempo.** El determinante nació antes que las matrices: Seki en Japón (1683) y Leibniz (1693) lo hallaron resolviendo sistemas; Cramer publicó su regla en 1750; Vandermonde (1771) lo estudió como función; Gauss (1801) puso el nombre; y en 1812 Binet y Cauchy probaron que el determinante del producto es el producto.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#02-diagrama-9))

> **En la práctica.** **El log-determinante en estadística.** La densidad de una normal multivariante con covarianza $\Sigma$ contiene $\det\Sigma$ en el denominador, y su logaritmo es $-\tfrac12\bigl(k\log2\pi+\log\det\Sigma+(\mathbf x-\boldsymbol\mu)^{\mathsf T}\Sigma^{-1}(\mathbf x-\boldsymbol\mu)\bigr)$. Calcular $\det\Sigma$ y luego su logaritmo falla en la práctica: el determinante es un producto de muchos factores y sale del rango de los números de coma flotante. Con $0{,}1\,I_{400}$, `np.linalg.det` devuelve `0.0` (el valor real es $10^{-400}$) y con $10\,I_{400}$ devuelve `inf`. `numpy.linalg.slogdet` devuelve el signo y el logaritmo del valor absoluto, calculados a partir de una factorización (la eliminación del [capítulo 3 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html)) sin salir del rango: en el ejemplo, $-921{,}03$ y $921{,}03$, que son $\pm400\ln10$. Por eso las bibliotecas de estadística trabajan siempre con el logaritmo del determinante (con `slogdet`, una factorización de Cholesky o los autovalores) y, por la misma razón, nadie calcula un determinante con la fórmula de Leibniz.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Decide si $D(A)=a_{11}a_{22}$ y $D(A)=a_{11}a_{22}-a_{12}a_{21}$ son multilineales y alternadas en las columnas de una matriz $2\times2$.

**Pista.** Para la alternancia, prueba con dos columnas iguales, como $\begin{pmatrix}1&1\\1&1\end{pmatrix}$.

**Solución.** Las dos son multilineales (cada término tiene un factor de cada columna). La primera no es alternada: vale $1$ en $\begin{pmatrix}1&1\\1&1\end{pmatrix}$. La segunda sí: con $\mathbf a_1=\mathbf a_2$ resulta $a_{11}a_{21}-a_{11}a_{21}=0$.

**Ejercicio 2.2** ★☆☆. Calcula el signo de la permutación $\sigma=(3\ 1\ 4\ 2)$ (en una línea; es decir, $\sigma(1)=3$, $\sigma(2)=1$, $\sigma(3)=4$, $\sigma(4)=2$) contando inversiones.

**Pista.** Cuenta los pares $i<j$ con $\sigma(i)>\sigma(j)$.

**Solución.** Las inversiones son $(1,2)$ (3>1), $(1,4)$ (3>2) y $(3,4)$ (4>2): son $3$, impar, y $\operatorname{sgn}\sigma=-1$.

**Ejercicio 2.3** ★★☆. Con la fórmula de Leibniz, calcula $\det\begin{pmatrix}2&0&1\\1&3&2\\0&1&1\end{pmatrix}$ y di cuáles de los seis términos son cero.

**Pista.** Un término es cero si elige una casilla nula; las casillas nulas son $(1,2)$ y $(3,1)$.

**Solución.** Con cada $\sigma$ en una línea: la identidad $(1\,2\,3)$ da $+2\cdot3\cdot1=6$; $(1\,3\,2)$, la transposición de $2$ y $3$, da $-2\cdot2\cdot1=-4$; $(3\,1\,2)$ (que elige $a_{13},a_{21},a_{32}$) da $+1\cdot1\cdot1=1$. Suma: $6-4+1=3$. Los otros tres, $(2\,1\,3)$, $(2\,3\,1)$ y $(3\,2\,1)$, eligen $a_{12}=0$ o $a_{31}=0$ y valen cero.

**Ejercicio 2.4** ★★☆. Calcula $\det\begin{pmatrix}0&2\\3&1\end{pmatrix}$ usando solo las tres operaciones con columnas, anotando el efecto de cada una.

**Pista.** Intercambia las columnas, saca factores y resta para llegar a la identidad.

**Solución.** Intercambiar: factor $-1$ y matriz $\begin{pmatrix}2&0\\1&3\end{pmatrix}$. Dividir la columna 1 entre $2$ y la 2 entre $3$: $\det=-1\cdot2\cdot3\cdot\det\begin{pmatrix}1&0\\\tfrac12&1\end{pmatrix}$. Restar $\tfrac12$ de la segunda columna a la primera: $I$, de determinante $1$. Resultado: $-6$.

**Ejercicio 2.5** ★★☆. Sea $D$ una forma $3$-lineal alternada sobre $\mathbb R^3$ con $D(I)=5$. Calcula $D(A_0)$ y $D(2A_0)$.

**Pista.** Usa la parte (b) del [Teorema 2.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-unicidad) y $\det A_0=7$.

**Solución.** $D(A_0)=D(I)\det A_0=5\cdot7=35$ y $D(2A_0)=5\det(2A_0)=5\cdot2^3\cdot7=280$.

**Ejercicio 2.6** ★★☆. Si $A$ es $3\times3$ con $\det A=7$, calcula $\det(2A)$, $\det(A^{-1})$, $\det(A^3)$ y $\det(A^{\mathsf T}A)$.

**Pista.** Usa el [Corolario 2.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-invertible), $\det A^{\mathsf T}=\det A$ y el producto.

**Solución.** $\det(2A)=8\cdot7=56$, $\det A^{-1}=\tfrac17$, $\det A^3=343$ y $\det(A^{\mathsf T}A)=49$.

**Ejercicio 2.7** ★★★. Demuestra que $\det(P^{-1}AP)=\det A$ y que si $A$ es una matriz ortogonal ($A^{\mathsf T}A=I$), entonces $\det A=\pm1$.

**Pista.** En la segunda parte, $\det A^{\mathsf T}=\det A$ y el determinante del producto.

**Solución.** $\det(P^{-1}AP)=\det P^{-1}\det A\det P=\det A$. Y $1=\det I=\det(A^{\mathsf T}A)=(\det A)^2$, luego $\det A=\pm1$.

**Ejercicio 2.8** ★★★. Halla el determinante de los operadores $X\mapsto A_1X$ y $X\mapsto X^{\mathsf T}$ de $M_2(\mathbb R)$ y explica por qué el primero es $(\det A_1)^2$.

**Pista.** En la base $E_{11},E_{21},E_{12},E_{22}$, $A_1X$ actúa por separado sobre cada columna de $X$.

**Solución.** Para $X\mapsto A_1X$, la matriz es diagonal por bloques $\operatorname{diag}(A_1,A_1)$ y $\det=3\cdot3=9$. Para $X\mapsto X^{\mathsf T}$, la matriz es la identidad con las filas $2$ y $3$ intercambiadas: $\det=-1$.

## Con la IA

### Prompt para la IA: Revisar mi uso de las propiedades

```
Te paso una matriz $3\times3$ y mi cálculo de su determinante con operaciones de columna, anotando en cada paso qué propiedad usé (intercambiar, escalar, sumar un múltiplo). No me des el resultado: dime en cuál paso el factor está mal, y si algún paso cambia el determinante sin que yo lo haya anotado.
```

### Prompt para la IA: Permutaciones y signos

```
Dame diez permutaciones de $\{1,\dots,6\}$ y yo calculo su signo de dos maneras: contando inversiones y factorizando en ciclos. Corrígeme y, cuando las dos no coincidan, ayúdame a encontrar el error. Después pídeme que explique por qué la fórmula de Leibniz tiene $n!$ términos.
```

## La idea clave

Tres propiedades bastan para definir el determinante: ser lineal en cada columna, anularse cuando dos columnas coinciden y valer $1$ en la identidad. Existe una sola función así, y sale la fórmula de Leibniz con sus $n!$ términos. Como toda forma multilineal alternada es un múltiplo del determinante, el determinante del producto es el producto de los determinantes, y el determinante de un operador no depende de la base.

## Pruébate

### Pruébate

- **¿Qué tres propiedades definen el determinante?**
  Respuesta: Multilineal en las columnas, alternada (se anula con dos columnas iguales) y $\det I=1$.
- **¿Qué pasa con $D$ al intercambiar dos columnas?**
  Respuesta: Cambia de signo.
- **¿Cuántos términos tiene la fórmula de Leibniz y qué tienen en común?**
  Respuesta: $n!$; cada uno toma una casilla por fila y por columna, con el signo de la permutación.
- **¿Cuál es la clave para demostrar $\det(AB)=\det A\det B$?**
  Respuesta: Que $B\mapsto\det(AB)$ es multilineal alternada, y esas formas son múltiplos de $\det$.
- **¿Por qué $\det T$ está bien definido?**
  Respuesta: Porque las matrices de $T$ en dos bases son semejantes y $\det(P^{-1}AP)=\det A$.
- **¿Por qué no se calcula el determinante con la fórmula de Leibniz?**
  Respuesta: Porque cuesta $n!$ términos y la eliminación solo del orden de $n^3$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el álgebra exterior y por qué el determinante es la forma de volumen de $\Lambda^n V$?
   Pista: busca «exterior algebra determinant top exterior power».
2. ¿Qué es el determinante de Vandermonde y por qué su valor distinto de cero garantiza la interpolación polinomial?
   Pista: busca «Vandermonde determinant polynomial interpolation».
3. ¿Qué es el permanente de una matriz y por qué es tan difícil de calcular, si solo difiere del determinante en los signos?
   Pista: busca «permanent of a matrix computational complexity».
4. ¿Qué dice la fórmula de Cauchy-Binet para el determinante de un producto de matrices que no son cuadradas, y qué la hace una generalización de $\det(AB)=\det A\det B$?
   Pista: busca «Cauchy-Binet formula minors».
5. ¿Qué es el jacobiano de un cambio de variables y cómo aparece el determinante al integrar?
   Pista: busca «Jacobian determinant change of variables integral».

## Para saber más

### Para saber más

- [Determinant](https://en.wikipedia.org/wiki/Determinant) · definición axiomática, propiedades e historia, en inglés
- [Leibniz formula for determinants](https://en.wikipedia.org/wiki/Leibniz_formula_for_determinants) · la fórmula y su costo, en inglés
- [Parity of a permutation](https://en.wikipedia.org/wiki/Parity_of_a_permutation) · signo, inversiones y ciclos, en inglés
- [Alternating multilinear map](https://en.wikipedia.org/wiki/Alternating_multilinear_map) · formas alternadas y su relación con el determinante, en inglés
- [The determinant, de 3Blue1Brown](https://www.3blue1brown.com/lessons/determinant) · el determinante como factor de volumen, con animaciones, en inglés
- [numpy.linalg.slogdet](https://numpy.org/doc/stable/reference/generated/numpy.linalg.slogdet.html) · signo y logaritmo del determinante, en inglés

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

---

# El teorema de la descomposición prima y los operadores nilpotentes

*Una empresa con áreas que no se hablan entre sí se estudia por separado: cada área, con sus reglas. Un operador también puede partir el espacio en piezas que no se mezclan, una por cada factor de su polinomio minimal. En cada pieza el operador es más simple: un escalar por la identidad más un nilpotente (*nilpotent*), algo que se apaga después de unos pasos. Este capítulo parte el espacio, separa lo diagonalizable de lo nilpotente y ordena lo nilpotente en cadenas; el siguiente termina el trabajo con la forma de Jordan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Sumas directas de subespacios invariantes y matrices por bloques

Una empresa grande tiene áreas que casi no se hablan: lo que pasa en ventas se queda en ventas, y lo de finanzas se queda en finanzas. Para entenderla no hace falta mirarla entera, basta estudiar cada área con sus propias reglas. Un operador lineal puede comportarse así: si el espacio se parte en subespacios $W_1,\dots,W_k$ y el operador manda cada $W_i$ dentro de sí mismo, entonces se estudia pieza por pieza. Recuerda del [capítulo 4](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html) que un subespacio $W$ es **invariante** (*invariant subspace*) por $T$ si $T(W)\subseteq W$ ([Definición 4.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-invariante)).

**Teorema 5.1** (suma directa invariante y matriz por bloques). Sea $T\colon V\to V$ un operador en un espacio de dimensión finita y $V=W_1\oplus\cdots\oplus W_k$ con cada $W_i$ invariante por $T$. Si $\mathcal B_i$ es una base de $W_i$ y $\mathcal B$ es la unión ordenada de las $\mathcal B_i$, entonces $\mathcal B$ es base de $V$ y

$$
[T]_{\mathcal B}=\begin{pmatrix}B_1&&\\&\ddots&\\&&B_k\end{pmatrix},\qquad B_i=[T|_{W_i}]_{\mathcal B_i},
$$

una matriz **diagonal por bloques** (*block diagonal*). Además $p_T=p_{T|_{W_1}}\cdots p_{T|_{W_k}}$ y $m_T$ es el mínimo común múltiplo de los minimales $m_{T|_{W_i}}$. Recíprocamente, si en una base la matriz de $T$ es diagonal por bloques, los vectores de cada bloque generan subespacios invariantes cuya suma es directa y es todo $V$.

La idea: la columna de un vector de $W_i$ es la imagen de ese vector, que sigue en $W_i$, y por eso solo usa las coordenadas de $\mathcal B_i$; el resto de la columna es cero.

**Demostración · [Teorema 5.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-bloques).** La unión de bases de una suma directa es base de la suma ([capítulo 5 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html)). Si $\mathbf v\in\mathcal B_i$, entonces $T\mathbf v\in W_i$ es combinación de $\mathcal B_i$, y la columna de $\mathbf v$ en $[T]_{\mathcal B}$ tiene ceros fuera de las filas de $\mathcal B_i$: eso es la forma por bloques. El determinante de una matriz diagonal por bloques es el producto de los de sus bloques (en la fórmula de Leibniz, [Teorema 2.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html#c02-leibniz), cualquier permutación que mezcle bloques toma una entrada nula), y lo mismo vale para $\det(A-\lambda I)$: de ahí $p_T$. Para el minimal, $q(T)=O$ si y solo si $q(T|_{W_i})=O$ para todo $i$, es decir, si y solo si cada $m_{T|_{W_i}}$ divide a $q$ ([Definición 4.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-minimal)); y un polinomio que todos dividen es múltiplo del mínimo común múltiplo. El recíproco es la misma lectura de las columnas. $\blacksquare$

∎

**Ejemplo 5.2** (A₂ ya viene por bloques). Con $A_2=\begin{pmatrix}2&1&0\\0&2&0\\0&0&3\end{pmatrix}$, el espacio es $\mathbb R^3=\operatorname{gen}\{\mathbf e_1,\mathbf e_2\}\oplus\operatorname{gen}\{\mathbf e_3\}$ y los bloques son $\begin{pmatrix}2&1\\0&2\end{pmatrix}$ y $(3)$. El primero tiene minimal $(x-2)^2$ (no es $2I$) y el segundo $x-3$: el mínimo común múltiplo es $(x-2)^2(x-3)$, el minimal de $A_2$ del capítulo anterior.

Otras matrices esconden sus bloques. En la base canónica, $A_J=\begin{pmatrix}2&1&-1&1\\0&2&0&0\\0&0&2&1\\0&0&0&3\end{pmatrix}$ no parece por bloques: la última columna mezcla las dos partes. Pero $W_1=\operatorname{gen}\{\mathbf e_1,\mathbf e_2,\mathbf e_3\}$ y $W_2=\operatorname{gen}\{(0,0,1,1)\}$ son invariantes y suman $\mathbb R^4$; en la base $\mathbf e_1,\mathbf e_2,\mathbf e_3,(0,0,1,1)$ la matriz queda con un bloque de $3\times3$ y otro de $1\times1$. En cambio $\operatorname{gen}\{\mathbf e_4\}$ no es invariante: $A_J\mathbf e_4=(1,0,1,3)$ no es múltiplo de $\mathbf e_4$.

La forma por bloques sirve para calcular. Como el producto de matrices diagonales por bloques se hace bloque a bloque, $[T]_{\mathcal B}^k$ es la diagonal por bloques de las potencias $B_i^k$, y lo mismo pasa con cualquier polinomio en $T$: un problema de tamaño $n$ se parte en varios más chicos, cada uno con su propio autovalor.

*Diagrama: **Una matriz por bloques.** A la izquierda, $A_J$ en la base canónica, con dos entradas que mezclan las piezas; a la derecha, la misma transformación en una base adaptada: los ceros fuera de los bloques dicen que $A$ manda cada pieza en sí misma.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-1))

> **Laboratorio interactivo: Bloques: elige una matriz y mira cómo, en la base adecuada, se parte en bloques que no se mezclan**
>
> Elige una de las tres matrices y cambia las columnas de $P$ (o usa las bases propuestas). Se muestra $B=P^{-1}AP$ con los bloques pintados y, debajo, los subespacios que se separan. Prueba la base de núcleos de $A_J$ y la base torcida.
>
> Cambia las entradas de P, o prueba las bases propuestas. Los bloques de la diagonal se pintan de dos colores; una entrada distinta de cero fuera de los bloques se pinta de rojo: ahí los subespacios todavía se mezclan.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-lab-1

Queda una pregunta: ¿dónde están los $W_i$? La respuesta la da el polinomio minimal.

## El teorema de la descomposición prima, con demostración

Los números enteros se parten en factores primos: $12=2^2\cdot3$. Los polinomios también, en factores **irreducibles** (los que no se descomponen en polinomios de menor grado), y por eso el teorema se llama **de la descomposición prima** (*primary decomposition theorem*). Sobre $\mathbb C$ los irreducibles son los $x-\lambda$. Por [Teorema 4.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-minimal-raices), el minimal $m_T$ tiene las mismas raíces que el característico, así que sus factores dicen cuáles son los autovalores y con qué exponente. El teorema parte el espacio con esos factores.

**Teorema 5.3** (descomposición prima). Sea $T\colon V\to V$ un operador en un espacio de dimensión finita sobre $\mathbb K$, con minimal $m_T=p_1^{e_1}\cdots p_k^{e_k}$, donde los $p_i$ son polinomios mónicos irreducibles distintos. Sea $W_i=\ker p_i(T)^{e_i}$. Entonces:

(a) $V=W_1\oplus\cdots\oplus W_k$;

(b) cada $W_i$ es invariante por $T$;

(c) el minimal de $T|_{W_i}$ es $p_i^{e_i}$.

La idea: el cociente $f_i=m_T/p_i^{e_i}$ anula a todos los $W_j$ con $j\ne i$, y como los $f_i$ no tienen factor común se pueden combinar para dar la identidad; así cada vector se reparte entre las piezas.

**Demostración · [Teorema 5.3](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-prima).** Sea $f_i=m_T/p_i^{e_i}$. Cada $p_i$ divide a todos los $f_j$ con $j\neq i$ pero no a $f_i$, luego los $f_i$ no tienen factor irreducible común y su máximo común divisor es $1$. Por la identidad de Bézout para polinomios (se demuestra en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/temario.html)), existen polinomios $g_i$ con $g_1f_1+\cdots+g_kf_k=1$. Sea $E_i=g_i(T)f_i(T)$. Como $p\mapsto p(T)$ conserva sumas y productos ([Proposición 4.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-evaluar)), se tiene $E_1+\cdots+E_k=I$. Si $i\ne j$, $m_T$ divide a $f_if_j$ (cada $p_l^{e_l}$ divide a $f_i$ o a $f_j$), así que $E_iE_j=O$; luego $E_i=E_i\sum_jE_j=E_i^2$.

Primero, $\operatorname{Im}E_i\subseteq W_i$, porque $p_i(T)^{e_i}E_i=g_i(T)\,m_T(T)=O$. Segundo, si $\mathbf v\in W_i$ y $j\ne i$, entonces $p_i^{e_i}$ divide a $f_j$ y $E_j\mathbf v=\mathbf 0$; así $\mathbf v=\sum_jE_j\mathbf v=E_i\mathbf v$. Por eso $W_i=\operatorname{Im}E_i$.

(a) Todo $\mathbf v=\sum_iE_i\mathbf v$ con $E_i\mathbf v\in W_i$. Si $\sum_i\mathbf w_i=\mathbf 0$ con $\mathbf w_i\in W_i$, se aplica $E_j$: como $\mathbf w_i=E_i\mathbf w_i$ y $E_jE_i=O$ para $i\neq j$, queda $\mathbf w_j=\mathbf 0$. La suma es directa.

(b) $T$ conmuta con todo polinomio en $T$, así que $p_i(T)^{e_i}(T\mathbf v)=T\,p_i(T)^{e_i}\mathbf v=\mathbf 0$ si $\mathbf v\in W_i$.

(c) $p_i^{e_i}$ anula a $W_i$, luego el minimal de $T|_{W_i}$ es $p_i^{d}$ con $d\le e_i$. Si fuera $d<e_i$, el polinomio $p_i^{d}\prod_{j\ne i}p_j^{e_j}$ anularía a $V$ (en cada $W_j$ actúa un factor que lo anula), y tendría grado menor que $m_T$: absurdo. $\blacksquare$

∎

**Ejemplo 5.4** (la descomposición de A_J). El minimal de $A_J$ es $(x-2)^2(x-3)$, así que $W_1=\ker(A_J-2I)^2$ y $W_2=\ker(A_J-3I)$. Con $f_1=x-3$, $f_2=(x-2)^2$, $g_1=-(x-1)$ y $g_2=1$ se verifica $-(x-1)(x-3)+(x-2)^2=1$. Las proyecciones son $E_2=(A_J-2I)^2=\begin{pmatrix}0&0&0&0\\0&0&0&0\\0&0&0&1\\0&0&0&1\end{pmatrix}$ y $E_1=I-E_2$: la imagen de $E_2$ es $\operatorname{gen}\{(0,0,1,1)\}$ y su núcleo es $\{x_4=0\}=\operatorname{gen}\{\mathbf e_1,\mathbf e_2,\mathbf e_3\}$. Las dimensiones son $3$ y $1$, y suman $4$.

*Diagrama: **Un factor, una pieza.** Cada factor del minimal de $A_J$ da un subespacio; sus dimensiones (3 y 1) son las multiplicidades en el polinomio característico.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-2))

*Diagrama: **La demostración en cuatro pasos.** Factorizar, combinar los cocientes con Bézout, construir las proyecciones $E_i$ y leer la suma directa. Abajo, los números del ejemplo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-3))

Un caso extremo muestra qué no hace el teorema: si el minimal tiene un solo factor, la descomposición no parte nada. Con $A_3=\begin{pmatrix}1&1&0\\-1&3&0\\0&0&2\end{pmatrix}$, el característico es $(2-\lambda)^3$ y el minimal $(x-2)^2$ (porque $N=A_3-2I$ cumple $N\ne O$ y $N^2=O$): hay una sola pieza, $W=\ker(A_3-2I)^2=\mathbb R^3$. Todo el trabajo queda en entender el nilpotente $N$, y eso es lo que hacen las dos últimas secciones.

Los $W_i$ llevan un nombre propio cuando el factor es lineal. Un vector de $\ker(A-\lambda I)^k$ que no es autovector es «casi» un autovector: $A_J\mathbf e_2$ no es múltiplo de $\mathbf e_2$, pero $(A_J-2I)\mathbf e_2=\mathbf e_1$ y $(A_J-2I)\mathbf e_1=\mathbf 0$.

**Corolario 5.5** (dimensión de las piezas). Si $m_T=\prod(x-\lambda_i)^{e_i}$, el subespacio $W_i=\ker(T-\lambda_iI)^{e_i}$, llamado **subespacio propio generalizado** (*generalized eigenspace*), tiene dimensión $m_a(\lambda_i)$ y contiene al subespacio propio $E_{\lambda_i}$. Además $\ker(T-\lambda_iI)^k=W_i$ para todo $k\ge e_i$.

**Demostración · [Corolario 5.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-dim-prima).** En $W_i$ el minimal de $T|_{W_i}$ es $(x-\lambda_i)^{e_i}$ y solo tiene la raíz $\lambda_i$; por [Teorema 4.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-minimal-raices), también el característico: $p_{T|_{W_i}}=(\lambda_i-\lambda)^{\dim W_i}$. Por [Teorema 5.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-bloques), el exponente de $(\lambda_i-\lambda)$ en $p_T$ es $\dim W_i$, es decir, $m_a(\lambda_i)$. Si $T\mathbf v=\lambda_i\mathbf v$, entonces $(T-\lambda_i)^{e_i}\mathbf v=\mathbf 0$: $E_{\lambda_i}\subseteq W_i$. Y para $k\ge e_i$, $(T-\lambda_i)^k$ anula a $W_i$ y es inyectivo en los demás $W_j$ (allí $T-\lambda_i$ es invertible), así que su núcleo es $W_i$. $\blacksquare$

∎

Sobre $\mathbb R$ puede haber factores irreducibles de grado $2$: la rotación $R_{\pi/2}$ tiene minimal $x^2+1$, y su única pieza es todo $\mathbb R^2$. Por eso la forma de Jordan del siguiente capítulo se enuncia sobre $\mathbb C$.

> **Laboratorio interactivo: Núcleos de los factores: factoriza el polinomio minimal y mira el núcleo de cada factor como un subespacio que A respeta**
>
> Elige una matriz (o escribe la tuya) y sube $k$. La gráfica muestra $\dim\ker(A-\lambda I)^k$ para cada autovalor: sube y se aplana en la multiplicidad algebraica. La barra de abajo suma las piezas, y la lectura da una base de cada $W$ y comprueba que $A$ no la saca de $W$.
>
> La gráfica muestra dim ker(A − λI)ᵏ contra k, una línea por autovalor: sube mientras el núcleo crece y se aplana cuando llega a la pieza completa. La barra de abajo suma esas piezas finales: llenan todo el espacio.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-lab-2

## Parte diagonalizable más parte nilpotente

Cada pieza es un escalar más algo que se apaga. En $W_i$, el operador $T-\lambda_i I$ elevado a $e_i$ da cero: una matriz con esa propiedad se llama **nilpotente** (*nilpotent*), y la sección siguiente la estudia con calma. Juntas, las piezas escriben $A$ como una suma de dos partes que no se estorban.

**Teorema 5.6** (A = D + N). Sea $A\in M_n(\mathbb K)$ con polinomio característico producto de factores lineales (siempre ocurre sobre $\mathbb C$). Existen matrices $D$ y $N$ con $A=D+N$, $D$ diagonalizable, $N$ nilpotente y $DN=ND$. Son únicas, y las dos son polinomios en $A$.

La idea: $D$ multiplica cada pieza $W_i$ por su autovalor $\lambda_i$, y $N=A-D$ es lo que sobra.

**Demostración · [Teorema 5.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-d-mas-n).** Con las $E_i$ de la demostración anterior, sea $D=\sum_i\lambda_iE_i$. En $W_i$ se tiene $E_i=I$ y $E_j=O$ ($j\ne i$), así que $D$ multiplica por $\lambda_i$ en $W_i$: una base adaptada a la suma directa la diagonaliza. Sea $N=A-D$; en $W_i$ actúa como $A-\lambda_iI$, y $(A-\lambda_iI)^{e_i}=O$ allí. Con $e=\max e_i$ y $\mathbf v=\sum E_i\mathbf v$, $N^e\mathbf v=\sum N^eE_i\mathbf v=\mathbf 0$. Como $D$ y $N$ son polinomios en $A$ (las $E_i$ lo son), conmutan.

Unicidad. Si $A=D'+N'$ es otra descomposición, $D'$ y $N'$ conmutan con $A$ (por ejemplo, $D'A=D'D'+D'N'=AD'$), luego con todo polinomio en $A$, en particular con $D$ y $N$. Entonces $D-D'=N'-N$. El lado derecho es nilpotente: si $N^e=N'^{e}=O$, en el binomio de $(N'-N)^{2e}$ cada término tiene $N'$ o $N$ elevado a un exponente $\ge e$. El lado izquierdo es diagonalizable: los autoespacios de $D$ son invariantes por $D'$ (conmutan), y $D'$ restringida a cada uno es diagonalizable, porque su minimal divide al de $D'$, de raíces simples ([Teorema 4.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-diag-minimal)); eligiendo bases propias de $D'$ en cada autoespacio de $D$ se obtiene una base que diagonaliza a las dos. Una matriz diagonalizable y nilpotente es $O$ (sus autovalores son $0$), de modo que $D=D'$ y $N=N'$. $\blacksquare$

∎

**Ejemplo 5.7** (la descomposición de A₂ y de A_J). Para $A_2$: $D=\operatorname{diag}(2,2,3)$ y $N$ con un solo $1$ en la posición $(1,2)$; $DN=ND=2N$. Para $A_J$, con $D=2E_1+3E_2=2I+(A_J-2I)^2$:

$$
D=\begin{pmatrix}2&0&0&0\\0&2&0&0\\0&0&2&1\\0&0&0&3\end{pmatrix},\qquad N=A_J-D=\begin{pmatrix}0&1&-1&1\\0&0&0&0\\0&0&0&0\\0&0&0&0\end{pmatrix},
$$

con $N^2=O$ y $DN=ND=2N$.

*Diagrama: **Dos partes.** $A_J$ es la suma de una parte que se diagonaliza y una parte que se apaga; las dos conmutan.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-4))

Como conmutan, vale el binomio: $A^k=\sum_{j}\binom kjD^{k-j}N^j$, y solo sobreviven los términos con $j<q$, donde $q$ es el índice de $N$. Con $A_2$: $A_2^k$ tiene $2^k$ en la diagonal, $k\,2^{k-1}$ en la posición $(1,2)$ y $3^k$ abajo; para $k=10$, $\begin{pmatrix}1024&5120&0\\0&1024&0\\0&0&59049\end{pmatrix}$. Esto adelanta lo que el [capítulo 6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html) hace en general ([Proposición 6.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-exponencial)).

> **Laboratorio interactivo: Diagonal más nilpotente: separa A = D + N y mira que D y N conmutan y que las potencias de N se apagan**
>
> Elige una matriz (o escribe una de autovalores enteros). El laboratorio calcula $D$ y $N$ con la descomposición prima y comprueba $A=D+N$ y $DN=ND$. Sube $k$ y mira $N^k$: las barras dan su rango, que baja hasta $0$.
>
> A = D + N se calcula con la descomposición prima: D multiplica por λ en cada pieza y N = A − D es lo que sobra. Sube k y mira cómo se va vaciando Nᵏ; las barras dan su rango.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-lab-3

### Práctica (en la terminal): Descomposición prima con SymPy

Vas a calcular con SymPy los núcleos $\ker(A_J-2I)^2$ y $\ker(A_J-3I)$, las proyecciones $E_1$ y $E_2$, y la separación $A_J=D+N$. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `prima.py` dentro de `algebra-lineal-avanzada`.

```
"""Descomposición prima de A_J con SymPy: núcleos, proyecciones, D y N.

Uso: python prima.py
"""
import sympy as sp

A = sp.Matrix([[2, 1, -1, 1], [0, 2, 0, 0], [0, 0, 2, 1], [0, 0, 0, 3]])
I = sp.eye(4)
x = sp.symbols("x")

print("característico:", sp.factor(A.charpoly(x).as_expr()))
W1 = ((A - 2 * I) ** 2).nullspace()
W2 = (A - 3 * I).nullspace()
print("dim ker (A-2I)^2 =", len(W1), "   dim ker (A-3I) =", len(W2))

E2 = (A - 2 * I) ** 2  # proyección sobre ker (A-3I)
E1 = I - E2            # proyección sobre ker (A-2I)^2
Z = sp.zeros(4, 4)
print("E1 + E2 = I:", E1 + E2 == I, "  E1*E2 = 0:", E1 * E2 == Z, "  E2*E2 = E2:", E2 * E2 == E2)

D = 2 * E1 + 3 * E2    # multiplica por 2 en W1 y por 3 en W2
N = A - D
print("D =", D.tolist())
print("N =", N.tolist())
print("D*N == N*D:", D * N == N * D, "   N**2 == 0:", N ** 2 == Z, "   N == 0:", N == Z)
print("D es diagonalizable:", D.is_diagonalizable())
```

2. Córrelo:

```
# Windows
python prima.py

# macOS y Linux
python3 prima.py
```

En esta máquina, la salida fue:

```
característico: (x - 3)*(x - 2)**3
dim ker (A-2I)^2 = 3    dim ker (A-3I) = 1
E1 + E2 = I: True   E1*E2 = 0: True   E2*E2 = E2: True
D = [[2, 0, 0, 0], [0, 2, 0, 0], [0, 0, 2, 1], [0, 0, 0, 3]]
N = [[0, 1, -1, 1], [0, 0, 0, 0], [0, 0, 0, 0], [0, 0, 0, 0]]
D*N == N*D: True    N**2 == 0: True    N == 0: False
D es diagonalizable: True
```

**Qué observar:** las dimensiones $3$ y $1$ suman $4$ y coinciden con las multiplicidades de $2$ y de $3$ en el característico. Las $E_i$ son proyecciones que suman $I$ y se anulan entre sí. $D$ es diagonalizable aunque no sea diagonal, $N\neq O$ pero $N^2=O$, y $DN=ND$. Cambia `A` por `sp.diag(2, 2, 3)` y los tamaños de `I` y `Z` a $3$: $N$ sale $O$, porque una matriz diagonalizable no tiene parte nilpotente.

## Operadores nilpotentes y su índice

**Definición 5.8** (nilpotente e índice). Un operador $N\colon V\to V$ (o una matriz cuadrada) es **nilpotente** (*nilpotent*) si $N^q=O$ para algún $q\ge1$. El menor $q$ con $N^q=O$ es su **índice** (*index of nilpotency*): $N^q=O$ y $N^{q-1}\ne O$.

**Ejemplo 5.9** (tres nilpotentes). La derivada $D$ en $\mathcal P_3$ lo es: derivar cuatro veces un polinomio de grado $\le3$ da $0$, pero $D^3(x^3)=6\ne0$; el índice es $4$. La matriz $N=\begin{pmatrix}0&1&0&0\\0&0&1&-1\\0&0&0&0\\0&0&0&0\end{pmatrix}$ tiene rangos $4,2,1,0$ para $N^0,N,N^2,N^3$: su índice es $3$. Y toda matriz triangular superior con ceros en la diagonal lo es. Contraejemplos: $I$ y cualquier matriz con un autovalor distinto de $0$.

Los ejemplos más a mano son las matrices triangulares con ceros en la diagonal, y se pueden reconocer sin calcular potencias.

**Proposición 5.10** (triangular estricta implica nilpotente). Si $N\in M_n(\mathbb K)$ es triangular superior con ceros en la diagonal, entonces $N^n=O$.

**Demostración · [Proposición 5.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-triangular-estricta).** Sea $V_j=\operatorname{gen}\{\mathbf e_1,\dots,\mathbf e_j\}$, con $V_0=\{\mathbf 0\}$. La columna $j$ de $N$ solo tiene entradas en las filas $1,\dots,j-1$, así que $N\mathbf e_j\in V_{j-1}$ y $N(V_j)\subseteq V_{j-1}$. Aplicando $N$ $n$ veces, $N^n(V_n)\subseteq V_0=\{\mathbf 0\}$. $\blacksquare$

∎

El índice no puede ser enorme: las potencias de $N$ vacían el espacio capa por capa.

**Proposición 5.11** (las capas de núcleos). Si $N$ es nilpotente de índice $q$ en un espacio $V$ de dimensión $n$, entonces

$$
\{\mathbf 0\}=\ker N^0\subsetneq\ker N\subsetneq\ker N^2\subsetneq\cdots\subsetneq\ker N^q=V.
$$

En particular $q\le n$ y $N^n=O$.

**Demostración · [Proposición 5.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-capas).** Siempre $\ker N^k\subseteq\ker N^{k+1}$. Si $\ker N^k=\ker N^{k+1}$ y $\mathbf v\in\ker N^{k+2}$, entonces $N\mathbf v\in\ker N^{k+1}=\ker N^k$, luego $\mathbf v\in\ker N^{k+1}$: la cadena de núcleos, una vez que se repite, se queda quieta. Como termina en $\ker N^q=V$ y no antes (porque $N^{q-1}\ne O$), todas las inclusiones hasta $q$ son estrictas, y cada una sube la dimensión al menos $1$. Así $q\le n$. $\blacksquare$

∎

*Diagrama: **Las capas.** Para la $N$ del curso: $\ker N$ (dimensión 2) dentro de $\ker N^2$ (3) dentro de $\ker N^3=\mathbb R^4$. A la derecha, los rangos de las potencias y el índice.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-5))

**Teorema 5.12** (cuándo una matriz es nilpotente). Para $N\in M_n(\mathbb C)$ son equivalentes: (a) $N$ es nilpotente; (b) $0$ es su único autovalor; (c) $p_N(\lambda)=(-\lambda)^n$; (d) $N^n=O$.

**Demostración · [Teorema 5.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-nilp-equiv).** (a)$\Rightarrow$(b): si $N\mathbf v=\lambda\mathbf v$ con $\mathbf v\ne\mathbf 0$, entonces $\mathbf 0=N^q\mathbf v=\lambda^q\mathbf v$ y $\lambda=0$. (b)$\Rightarrow$(c): sobre $\mathbb C$ el característico es producto de factores $\lambda-\lambda_i$ con $\lambda_i$ autovalores. (c)$\Rightarrow$(d): Cayley–Hamilton ([Teorema 4.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/04-polinomio-minimal.html#c04-cayley-hamilton)) da $(-N)^n=O$. (d)$\Rightarrow$(a): es la definición. $\blacksquare$

∎

*Diagrama: **Cuatro caras de lo mismo.** El ciclo de implicaciones del teorema, con la razón de cada flecha.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-6))

> **Laboratorio interactivo: Índice de nilpotencia: aplica N una y otra vez a vectores de R⁴ y mira cuántos pasos tarda cada uno en llegar a cero**
>
> Elige una matriz y un vector $\mathbf v$ (o uno al azar). Las barras cuentan los pasos hasta $\mathbf 0$ de $\mathbf e_1,\dots,\mathbf e_4$ y de $\mathbf v$; la más alta de la base canónica es el índice. Prueba la matriz que no es nilpotente.
>
> Cada barra cuenta cuántas veces hay que aplicar N a ese vector hasta llegar a 0. La barra más alta de e₁, …, e₄ es el índice de N: aplicar N tantas veces apaga todo el espacio.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-lab-4

> **En la práctica.** **Grafos acíclicos y matrices nilpotentes.** Un orquestador de tareas (Make, los flujos de datos de Airflow o de dbt) guarda las dependencias como un grafo dirigido sin ciclos. Su matriz de adyacencia $M$, con $M_{ij}=1$ si la tarea $j$ depende de la $i$, es nilpotente: $(M^k)_{ij}$ cuenta los caminos de $k$ pasos de $i$ a $j$, y sin ciclos no hay caminos arbitrariamente largos. Si se ordenan las tareas de modo que cada una venga después de sus dependencias (un orden topológico, *topological order*), $M$ es triangular superior estricta. El índice de $M$ es el número de tareas del camino más largo: con las cinco tareas de la figura, $M^3\ne O$ y $M^4=O$. Tiene una consecuencia práctica: $I+M+\cdots+M^{q-1}=(I-M)^{-1}$ cuenta todos los caminos, y un ciclo en el grafo haría que $M$ dejara de ser nilpotente.

*Diagrama: **Un grafo sin ciclos.** Cinco tareas, su matriz de adyacencia y las potencias que la apagan: el índice es el número de tareas del camino más largo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-7))

## Cadenas de vectores bajo un nilpotente

Para ordenar un nilpotente basta seguir el destino de un vector: se le aplica $N$ una y otra vez hasta que desaparece.

**Definición 5.13** (cadena). Sea $N$ nilpotente y $\mathbf v\ne\mathbf 0$. Si $N^k\mathbf v=\mathbf 0$ y $N^{k-1}\mathbf v\neq\mathbf 0$, la lista $\mathbf v,\,N\mathbf v,\dots,N^{k-1}\mathbf v$ es una **cadena** (*Jordan chain*) de longitud $k$, con **cabeza** $\mathbf v$ y **cola** $N^{k-1}\mathbf v$. La cola está en $\ker N$.

**Ejemplo 5.14** (dos cadenas para la N del curso). Con la $N$ de $4\times4$ de antes: $N\mathbf e_3=\mathbf e_2$, $N\mathbf e_2=\mathbf e_1$ y $N\mathbf e_1=\mathbf 0$: la cadena $\mathbf e_3,\mathbf e_2,\mathbf e_1$ tiene longitud $3$. Además $N(\mathbf e_3+\mathbf e_4)=\mathbf e_2-\mathbf e_2=\mathbf 0$: el vector $\mathbf e_3+\mathbf e_4$ es una cadena de longitud $1$. Los cuatro vectores $\mathbf e_1,\mathbf e_2,\mathbf e_3,\mathbf e_3+\mathbf e_4$ son una base.

**Proposición 5.15** (las cadenas no se estorban). Una cadena es linealmente independiente. Más en general, si varias cadenas, de longitudes $k_1,\dots,k_r$ y cabezas $\mathbf v_1,\dots,\mathbf v_r$, tienen colas $N^{k_i-1}\mathbf v_i$ linealmente independientes, todos los vectores de todas las cadenas, juntos, son linealmente independientes.

La idea: se aplica $N$ las veces justas para que solo sobrevivan las colas.

**Demostración · [Proposición 5.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-cadenas-independientes).** Supón una relación $\sum_{i,j}c_{ij}N^j\mathbf v_i=\mathbf 0$ ($0\le j<k_i$) con algún coeficiente no nulo, y sea $t$ el máximo de $k_i-1-j$ sobre los $c_{ij}\ne0$. Se aplica $N^t$: el término $N^{t+j}\mathbf v_i$ es $\mathbf 0$ cuando $t+j\ge k_i$, es decir, cuando $k_i-1-j<t$. Quedan solo los términos con $k_i-1-j=t$, que valen $c_{ij}N^{k_i-1}\mathbf v_i$, uno por cada cadena como máximo. Como las colas son independientes, esos $c_{ij}$ son $0$: contradicción. Una sola cadena es el caso $r=1$, con cola $\ne\mathbf 0$. $\blacksquare$

∎

Una cadena tiene una matriz muy simple. Con la base ordenada de la cola a la cabeza, $\mathbf w_1=N^{k-1}\mathbf v,\dots,\mathbf w_k=\mathbf v$, se cumple $N\mathbf w_1=\mathbf 0$ y $N\mathbf w_j=\mathbf w_{j-1}$: la matriz de $N$ en $\operatorname{gen}\{\mathbf w_1,\dots,\mathbf w_k\}$ (un subespacio invariante) tiene unos justo encima de la diagonal y ceros en el resto. En el ejemplo, la base $\mathbf e_1,\mathbf e_2,\mathbf e_3,\mathbf e_3+\mathbf e_4$ da el bloque de $3\times3$ y un bloque $(0)$ de $1\times1$. Son los bloques de Jordan de autovalor $0$ que el [capítulo 6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html) bautiza.

Un ejemplo completo con el $N=A_3-2I=\begin{pmatrix}-1&1&0\\-1&1&0\\0&0&0\end{pmatrix}$ de antes: $\ker N=\operatorname{gen}\{(1,1,0),(0,0,1)\}$ y $N^2=O$. Se elige una cabeza fuera del núcleo, $\mathbf v=\mathbf e_1$; entonces $N\mathbf v=(-1,-1,0)\neq\mathbf 0$ y $N^2\mathbf v=\mathbf 0$: cadena de longitud $2$, cuya cola está en $\ker N$. Se completa con un vector de $\ker N$ que no esté en la recta de la cola, $\mathbf e_3$, como cadena de longitud $1$. En la base $(-1,-1,0),\ \mathbf e_1,\ \mathbf e_3$ la matriz de $N$ es $\begin{pmatrix}0&1&0\\0&0&0\\0&0&0\end{pmatrix}$ y la de $A_3=2I+N$ tiene $2$ en la diagonal y un $1$ encima del primer par: dos bloques, de tamaños $2$ y $1$. Queda una pregunta: ¿todo nilpotente tiene una base formada por cadenas? Sí, y se demuestra allí ([Teorema 6.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html#c06-jordan-nilpotente)).

*Diagrama: **Cadenas bajo $N$.** Una escalera de longitud 3 y otra de longitud 1; en la base de cadenas, $N$ es una matriz de unos justo encima de la diagonal.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-8))

> **Laboratorio interactivo: Cadenas como escaleras: elige un vector y mira la cadena v, Nv, N²v… hasta 0, dibujada peldaño a peldaño**
>
> Elige una matriz nilpotente y un vector $\mathbf v$. Cada barra es un vector de la cadena, tan alta como los pasos que le faltan para llegar a $\mathbf 0$. Debajo, la matriz de $N$ en la base de la cadena y cuántas dimensiones quedan por cubrir.
>
> Cada peldaño es un vector de la cadena v, Nv, N²v, …: la altura es cuántos pasos le faltan para llegar a 0. Cambia v o elige uno de los botones.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-lab-5

*Diagrama: **El capítulo en un mapa.** Del minimal a las piezas, de las piezas a $D+N$, y de los nilpotentes a las cadenas que el capítulo 6 convierte en bloques.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#05-diagrama-9))

## Ejercicios

**Ejercicio 5.1** ★☆☆. Sea $A=\begin{pmatrix}1&2&0&0\\0&1&0&0\\0&0&4&1\\0&0&0&4\end{pmatrix}$. Halla $p_A$, $m_A$ y los subespacios $W_i$ de la descomposición prima.

**Pista.** $A$ ya es diagonal por bloques de $2\times2$. El minimal de cada bloque es $(x-\lambda)^2$ si el bloque no es $\lambda I$.

**Solución.** $p_A=(1-\lambda)^2(4-\lambda)^2$. El minimal es el mínimo común múltiplo de $(x-1)^2$ y $(x-4)^2$: $m_A=(x-1)^2(x-4)^2$. Las piezas son $W_1=\ker(A-I)^2=\operatorname{gen}\{\mathbf e_1,\mathbf e_2\}$ y $W_2=\ker(A-4I)^2=\operatorname{gen}\{\mathbf e_3,\mathbf e_4\}$, de dimensión $2$ cada una, como $m_a(1)$ y $m_a(4)$.

**Ejercicio 5.2** ★☆☆. Demuestra que $N=\begin{pmatrix}0&2&5\\0&0&3\\0&0&0\end{pmatrix}$ es nilpotente y halla su índice y los rangos de sus potencias.

**Pista.** Calcula $N^2$ y $N^3$.

**Solución.** $N^2=\begin{pmatrix}0&0&6\\0&0&0\\0&0&0\end{pmatrix}\neq O$ y $N^3=O$: índice $3$. Los rangos de $N^0,N,N^2,N^3$ son $3,2,1,0$, cada uno una unidad menos, como dice [Proposición 5.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-capas) para el índice máximo $q=n$.

**Ejercicio 5.3** ★★☆. Para $A=\begin{pmatrix}1&1&1\\0&1&0\\0&0&2\end{pmatrix}$ halla el minimal, la descomposición prima y la separación $A=D+N$.

**Pista.** El minimal es $(x-1)^2(x-2)$. Usa $f_2=(x-1)^2$, $g_2=1$: $E_2=(A-I)^2$ proyecta sobre $\ker(A-2I)$.

**Solución.** $(A-I)^2=\begin{pmatrix}0&0&1\\0&0&0\\0&0&1\end{pmatrix}=E_2$, $\ker(A-I)^2=\{z=0\}=\operatorname{gen}\{\mathbf e_1,\mathbf e_2\}$ y $\ker(A-2I)=\operatorname{gen}\{(1,0,1)\}$. Luego $D=I+E_2=\begin{pmatrix}1&0&1\\0&1&0\\0&0&2\end{pmatrix}$ y $N=A-D=\begin{pmatrix}0&1&0\\0&0&0\\0&0&0\end{pmatrix}$, con $N^2=O$ y $DN=ND=N$.

**Ejercicio 5.4** ★★☆. Si $N$ es nilpotente de índice $q$, demuestra que $I+N$ es invertible y da su inversa.

**Pista.** Piensa en la serie geométrica $1/(1+x)=1-x+x^2-\cdots$, que aquí termina.

**Solución.** Sea $S=I-N+N^2-\cdots+(-1)^{q-1}N^{q-1}$. Los productos se telescopan: $(I+N)S=I+(-1)^{q-1}N^q=I$, y $S(I+N)=I$ igual. Así $(I+N)^{-1}=S$. Con la $N$ de $4\times4$ del capítulo ($q=3$) es $I-N+N^2$.

**Ejercicio 5.5** ★★☆. La derivada $D$ en $\mathcal P_3$ es nilpotente. Halla la cadena de cabeza $x^3$ y la matriz de $D$ en la base ordenada de la cola a la cabeza.

**Pista.** La cadena es $x^3,\ D(x^3),\ D^2(x^3),\dots$ hasta $0$.

**Solución.** $x^3\mapsto3x^2\mapsto6x\mapsto6\mapsto0$: cadena de longitud $4$, que llena todo $\mathcal P_3$ (independiente por [Proposición 5.15](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-cadenas-independientes)). En la base $(6,\,6x,\,3x^2,\,x^3)$ se tiene $D(6)=0$, $D(6x)=6$, $D(3x^2)=6x$, $D(x^3)=3x^2$: la matriz tiene un $1$ en las posiciones $(1,2)$, $(2,3)$ y $(3,4)$ y ceros en el resto, el bloque de tamaño $4$ de autovalor $0$.

**Ejercicio 5.6** ★★☆. Un nilpotente $N$ de $4\times4$ cumple $\operatorname{rg}N=2$, $\operatorname{rg}N^2=1$, $N^3=O$. ¿Cuántas cadenas tiene una base de cadenas y de qué longitudes?

**Pista.** Cada cadena termina en un vector de $\ker N$; cuenta $\dim\ker N$. La longitud mayor es el índice.

**Solución.** $\dim\ker N=4-2=2$, así que son dos cadenas. El índice es $3$, luego una mide $3$, y las longitudes suman $4$: la otra mide $1$. Es la situación del ejemplo $\mathbf e_3\to\mathbf e_2\to\mathbf e_1$ y $\mathbf e_3+\mathbf e_4$.

**Ejercicio 5.7** ★★☆. Demuestra que $A$ es diagonalizable si y solo si, en la descomposición $A=D+N$, se tiene $N=O$.

**Pista.** Usa la unicidad de [Teorema 5.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-d-mas-n).

**Solución.** Si $N=O$, $A=D$ es diagonalizable. Si $A$ lo es, $A=A+O$ es una descomposición con parte diagonalizable $A$ y parte nilpotente $O$ que conmutan; por la unicidad es la única, y $N=O$.

**Ejercicio 5.8** ★★★. Si $D$ es diagonalizable, $N$ es nilpotente y $DN=ND$, demuestra que $D+N$ tiene el mismo polinomio característico que $D$.

**Pista.** Parte $\mathbb C^n$ en los autoespacios de $D$. Cada uno es invariante por $N$; usa [Teorema 5.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-nilp-equiv) en cada uno.

**Solución.** Como $DN=ND$, cada autoespacio $E_\mu$ de $D$ es $N$-invariante. Allí $D+N$ actúa como $\mu I+N|_{E_\mu}$, con $N|_{E_\mu}$ nilpotente, cuyo característico es $(-\lambda)^d$ por [Teorema 5.12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-nilp-equiv) ($d=\dim E_\mu$); así el de $\mu I+N|_{E_\mu}$ es $(\mu-\lambda)^d$. Los $E_\mu$ suman $\mathbb C^n$ ([Teorema 5.1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/05-descomposicion-prima.html#c05-bloques)) y el característico es el producto: $\prod_\mu(\mu-\lambda)^{\dim E_\mu}=p_D$.

## Con la IA

### Prompt para la IA: Repartir un vector entre las piezas

```
Te paso una matriz de $3\times3$ o $4\times4$ con autovalores enteros. Pídeme que halle su minimal y los núcleos $\ker(A-\lambda_iI)^{e_i}$; después dame un vector $\mathbf v$ y pídeme que lo escriba como suma de un vector de cada pieza, usando las proyecciones $E_i=g_i(A)f_i(A)$. Comprueba cada paso con SymPy y dime dónde me equivoqué sin darme la respuesta antes.
```

### Prompt para la IA: Revisar mi demostración

```
Voy a escribir la demostración de que, si $N$ es nilpotente de índice $q$ y $N^{q-1}\mathbf v\neq\mathbf 0$, entonces $\mathbf v,N\mathbf v,\dots,N^{q-1}\mathbf v$ son linealmente independientes. Léela como un profesor estricto: dime si algún paso no está justificado, sin reescribirla, y dame un ejemplo en $\mathbb R^3$ donde falle la conclusión si quito la hipótesis $N^{q-1}\mathbf v\ne\mathbf 0$.
```

## La idea clave

El polinomio minimal parte el espacio en piezas invariantes, y en cada pieza el operador es un escalar más un nilpotente.

## Pruébate

### Pruébate

- **¿Qué es la descomposición prima de $T$?**
  Respuesta: $V=\ker p_1(T)^{e_1}\oplus\cdots\oplus\ker p_k(T)^{e_k}$, un subespacio invariante por cada factor $p_i^{e_i}$ del minimal.
- **¿Qué dimensión tiene $\ker(T-\lambda I)^{e}$, con $e$ el exponente de $(x-\lambda)$ en el minimal?**
  Respuesta: La multiplicidad algebraica de $\lambda$.
- **¿Qué dos propiedades tienen $D$ y $N$ en $A=D+N$?**
  Respuesta: $D$ es diagonalizable, $N$ es nilpotente, y conmutan.
- **¿Cuántos pasos puede tardar un nilpotente de $\mathbb R^n$ en apagar un vector?**
  Respuesta: A lo más $n$: el índice nunca pasa de la dimensión.
- **¿Qué es una cadena de longitud $k$?**
  Respuesta: $\mathbf v,N\mathbf v,\dots,N^{k-1}\mathbf v$ con $N^k\mathbf v=\mathbf 0$ y $N^{k-1}\mathbf v\ne\mathbf 0$; es independiente y su matriz tiene unos encima de la diagonal.
- **¿Cuándo es $N=O$ en $A=D+N$?**
  Respuesta: Exactamente cuando $A$ es diagonalizable.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuál es la descomposición de Jordan–Chevalley y por qué en cuerpos no perfectos la parte «semisimple» necesita más cuidado?
   Pista: busca «Jordan–Chevalley decomposition perfect field».
2. ¿Qué es un módulo sobre $\mathbb K[x]$ y cómo se lee la descomposición prima como un teorema de estructura?
   Pista: busca «primary decomposition module over principal ideal domain».
3. ¿Qué es un operador localmente nilpotente y por qué, en dimensión infinita, ya no basta con una sola potencia?
   Pista: busca «locally nilpotent operator».
4. ¿Cómo se calcula una función de matriz $f(A)$ (por ejemplo $e^A$) a partir de $A=D+N$, y por qué basta un polinomio de Taylor corto en $N$?
   Pista: busca «matrix function Jordan–Chevalley Taylor nilpotent part».

## Para saber más

### Para saber más

- [Nilpotent matrix](https://en.wikipedia.org/wiki/Nilpotent_matrix) · definición, ejemplos y caracterizaciones, en inglés
- [Generalized eigenvector](https://en.wikipedia.org/wiki/Generalized_eigenvector) · los vectores de \ker(A-\lambda I)^k y las cadenas, en inglés
- [Jordan–Chevalley decomposition](https://en.wikipedia.org/wiki/Jordan%E2%80%93Chevalley_decomposition) · la descomposición A=D+N en general, en inglés
- [Directed acyclic graph](https://en.wikipedia.org/wiki/Directed_acyclic_graph) · los grafos acíclicos de la sección sobre tecnología, en inglés
- [Linear Algebra Done Right, de Sheldon Axler](https://linear.axler.net/) · el libro de texto, de acceso abierto, con la descomposición en subespacios propios generalizados, en inglés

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

---

# Espacios con producto interno

*Un espacio vectorial, por sí solo, no sabe medir: no dice cuánto mide un vector ni qué ángulo forman dos. Es un mapa sin escala ni transportador. El producto interno añade las dos cosas, y con ellas aparecen la longitud, la distancia, el ángulo y la perpendicularidad. Este capítulo fija sus axiomas, los comprueba en ejemplos que no son flechas (matrices y funciones), demuestra la desigualdad de Cauchy-Schwarz, que hace posible hablar de ángulos, y termina con una sorpresa: el coeficiente de correlación de la estadística es el coseno de un ángulo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html.

El material de Matemática está en proceso de curado: puede tener errores.

## El producto interno en Rⁿ y sus axiomas

En [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html) el producto $\mathbf x^{\mathsf T}\mathbf y$ de dos columnas era solo una cuenta: la suma de los productos entrada por entrada. Aquí esa cuenta se vuelve una herramienta: con ella se mide. Piensa en una ciudad dibujada sin escala. Sabes qué calles se cruzan, pero no cuántos metros hay entre dos esquinas ni si una esquina es recta. El producto interno es la escala y el transportador. Se define por lo que debe cumplir, no por una fórmula, y por eso sirve en espacios muy distintos.

**Definición 7.1** (producto interno real). Sea $V$ un espacio vectorial sobre $\mathbb R$. Un **producto interno** (*inner product*) es una función $\langle\cdot,\cdot\rangle\colon V\times V\to\mathbb R$ que cumple, para todo $\mathbf u,\mathbf v,\mathbf w\in V$ y $a,b\in\mathbb R$:

(i) **simetría**: $\langle\mathbf u,\mathbf v\rangle=\langle\mathbf v,\mathbf u\rangle$;

(ii) **linealidad en el primer argumento**: $\langle a\mathbf u+b\mathbf w,\mathbf v\rangle=a\langle\mathbf u,\mathbf v\rangle+b\langle\mathbf w,\mathbf v\rangle$;

(iii) **positividad**: $\langle\mathbf v,\mathbf v\rangle>0$ si $\mathbf v\neq\mathbf 0$.

Un espacio con producto interno se llama *inner product space* (si tiene dimensión finita y es real, también espacio euclídeo).

De (i) y (ii) sale que también es lineal en el segundo argumento, y de la linealidad, que $\langle\mathbf 0,\mathbf v\rangle=0$; por tanto $\langle\mathbf v,\mathbf v\rangle=0$ solo para $\mathbf v=\mathbf 0$. El ejemplo de siempre es $V=\mathbb R^n$ con $\langle\mathbf x,\mathbf y\rangle=\sum_k x_ky_k=\mathbf x^{\mathsf T}\mathbf y$: simétrico y lineal porque la suma lo es, y positivo porque $\langle\mathbf x,\mathbf x\rangle=\sum_k x_k^2$ solo se anula si todas las entradas son cero.

Dos contraejemplos muestran que cada axioma pesa. La función $\langle\mathbf u,\mathbf v\rangle=u_1v_1-u_2v_2$ es simétrica y bilineal, pero $\langle(0,1),(0,1)\rangle=-1$: no cumple (iii). Es la métrica de la relatividad especial, que se estudia en el [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html). Y $\langle\mathbf u,\mathbf v\rangle=u_1v_1$ en $\mathbb R^2$ cumple (i) y (ii), pero $\langle(0,1),(0,1)\rangle=0$ con $(0,1)\neq\mathbf 0$: no distingue el vector nulo.

*Diagrama: **Qué da un producto interno.** De una sola función $\langle\mathbf u,\mathbf v\rangle$ salen la norma, la distancia, el ángulo y la perpendicularidad. Los números son los de $\mathbf u=(3,1)$ y $\mathbf v=(1,2)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-1))

*Diagrama: **Los axiomas, real frente a hermítico.** Lo único que cambia al pasar a los complejos (sección 6) es la simetría y el segundo argumento, que se conjugan.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-2))

## Ejemplos: ponderado, de matrices y de funciones continuas

El producto usual no es el único sobre $\mathbb R^n$. Si $G$ es una matriz simétrica, $\langle\mathbf u,\mathbf v\rangle_G=\mathbf u^{\mathsf T}G\mathbf v$ cumple (i) y (ii) siempre. Falta (iii), y ahí manda $G$. Con $G=\operatorname{diag}(w_1,\dots,w_n)$ queda el producto **ponderado** $\sum_k w_ku_kv_k$, que es producto interno exactamente cuando todos los pesos son positivos. En general (todo producto interno de $\mathbb R^n$ es de esta forma, con $G=(\langle\mathbf e_i,\mathbf e_j\rangle)$) la condición es que $G$ sea definida positiva (*positive definite*), tema del [capítulo 11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html). Para $2\times2$ se puede probar a mano.

**Proposición 7.2** (producto interno de una matriz 2×2). Sea $G=\begin{pmatrix}a&b\\b&c\end{pmatrix}$ simétrica. Entonces $\mathbf u^{\mathsf T}G\mathbf v$ es un producto interno si y solo si $a>0$ y $ac-b^2>0$.

**Demostración · [Proposición 7.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-matriz-g).** Completar el cuadrado da, para $a\neq0$, $\;\mathbf x^{\mathsf T}G\mathbf x=ax^2+2bxy+cy^2=a\bigl(x+\tfrac bay\bigr)^2+\tfrac{ac-b^2}{a}y^2$. Si $a>0$ y $ac-b^2>0$, es una suma de dos términos no negativos que solo se anula con $y=0$ y luego $x=0$: vale (iii). Recíprocamente, (iii) con $\mathbf x=(1,0)$ da $a>0$, y con $\mathbf x=(-b,a)$ da $a(ac-b^2)>0$, o sea $ac-b^2>0$. $\blacksquare$

∎

**Ejemplo 7.3** (la matriz simétrica del curso). Con $G=A_1=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ se tiene $a=2>0$ y $ac-b^2=3>0$: es un producto interno, $\langle\mathbf u,\mathbf v\rangle=2u_1v_1+u_1v_2+u_2v_1+2u_2v_2$. Aquí $\langle\mathbf e_1,\mathbf e_1\rangle=2$ y $\langle\mathbf e_1,\mathbf e_2\rangle=1$: los vectores canónicos ya no miden 1 ni son perpendiculares. En cambio $(1,1)$ y $(1,-1)$ sí lo son: $\langle(1,1),(1,-1)\rangle=(1,1)\cdot A_1(1,-1)=(1,1)\cdot(1,-1)=0$. La silla $\begin{pmatrix}1&2\\2&1\end{pmatrix}$ tiene $ac-b^2=-3$: no es producto interno.

*Diagrama: **La forma del «círculo» depende del producto.** Los vectores de norma 1 forman un círculo con el producto usual y una elipse con $G=A_1$; los ejes de la elipse son las direcciones perpendiculares para ese producto.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-3))

> **Laboratorio interactivo: Cambia el producto interno: con una matriz de pesos, mira cómo el círculo unidad se vuelve elipse y cambian los ángulos rectos**
>
> Elige la matriz simétrica $G$ y arrastra $\mathbf u$ y $\mathbf v$. El conjunto de vectores de norma 1 para $\langle\cdot,\cdot\rangle_G$ aparece en azul, el círculo usual en guiones, y la lectura compara el ángulo usual con el ángulo para $G$. Con una $G$ que no cumple $a>0$ y $ac-b^2>0$ el laboratorio avisa que no es un producto interno.
>
> Arrastra los puntos naranjas (u y v, con coordenadas enteras) o cambia a, b, c. La recta verde es la de los vectores perpendiculares a u para el producto de G; la de guiones, la de los perpendiculares usuales.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-lab-1

Hay una manera de ver todos los productos internos de un espacio de dimensión finita con una sola tabla. Si $\mathcal B=\{\mathbf b_1,\dots,\mathbf b_n\}$ es una base y $G=(\langle\mathbf b_i,\mathbf b_j\rangle)$ es la **matriz de Gram** (*Gram matrix*) de esa base, entonces, por la bilinealidad, $\langle\mathbf u,\mathbf v\rangle=[\mathbf u]_{\mathcal B}^{\mathsf T}\,G\,[\mathbf v]_{\mathcal B}$: basta conocer los $n^2$ productos entre los vectores de la base. Para $\mathbb R^n$ con el producto usual y la base canónica, $G=I_n$; para el producto $\langle\cdot,\cdot\rangle_G$ de arriba y la canónica, es la propia $G$. Cambiar de base cambia la matriz de Gram, y cómo cambia (por congruencia $P^{\mathsf T}GP$) es el asunto del [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html).

El segundo ejemplo ya no usa flechas. En el espacio $M_{m\times n}(\mathbb R)$ se define $\langle A,B\rangle=\operatorname{tr}(A^{\mathsf T}B)=\sum_{i,j}a_{ij}b_{ij}$ (la [traza](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html) de $A^{\mathsf T}B$ suma justo los productos de entradas del mismo lugar). Es el producto usual de $\mathbb R^{mn}$ con las entradas escritas en tabla, así que cumple los axiomas. Por ejemplo, $\|I_2\|^2=1+1=2$ y $\bigl\langle\begin{pmatrix}1&2\\3&4\end{pmatrix},I_2\bigr\rangle=1+4=5$. Su norma, $\sqrt{\sum a_{ij}^2}$, es la de Frobenius, que reaparece en el [capítulo 12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html).

El tercero cambia la suma por una integral. En $C[a,b]$, las funciones continuas, se define $\langle f,g\rangle=\int_a^b f(x)g(x)\,dx$. Es simétrico y lineal porque la integral lo es. La positividad usa la continuidad: si $f$ no es la función cero, hay un intervalo donde $|f|>\delta>0$, y entonces $\int f^2>0$. Sin continuidad falla (una función que vale 0 salvo en un punto tiene integral cero); arreglarlo da los espacios $L^2$ del [capítulo 14](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html). Con $[a,b]=[-1,1]$, $\langle1,x\rangle=0$ y $\langle1,x^2\rangle=\tfrac23$; con $[-\pi,\pi]$, $\langle\operatorname{sen},\cos\rangle=0$ y $\|\operatorname{sen}\|^2=\pi$.

*Diagrama: **Cuatro espacios, cuatro productos.** En todos vale lo mismo que en $\mathbb R^n$: lo que sigue (normas, ángulos, desigualdades) solo usa los axiomas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-4))

## Norma, distancia y ángulo

Con los axiomas ya se puede medir. La longitud de un vector es la raíz de su producto consigo mismo, que existe porque $\langle\mathbf v,\mathbf v\rangle\ge0$.

**Definición 7.4** (norma, distancia y ángulo). En un espacio con producto interno real, la **norma** (*norm*) de $\mathbf v$ es $\lVert\mathbf v\rVert=\sqrt{\langle\mathbf v,\mathbf v\rangle}$; la **distancia** entre $\mathbf u$ y $\mathbf v$ es $d(\mathbf u,\mathbf v)=\lVert\mathbf u-\mathbf v\rVert$; y el **ángulo** entre $\mathbf u,\mathbf v\neq\mathbf 0$ es el único $\theta\in[0,\pi]$ con

$$
\cos\theta=\frac{\langle\mathbf u,\mathbf v\rangle}{\lVert\mathbf u\rVert\,\lVert\mathbf v\rVert}.
$$

La fórmula del ángulo solo tiene sentido si el cociente cae en $[-1,1]$: eso lo garantiza la siguiente sección. De la definición salen $\lVert c\mathbf v\rVert=|c|\lVert\mathbf v\rVert$ y que $\mathbf v/\lVert\mathbf v\rVert$ tiene norma 1 (es **unitario**). Un ejemplo: para $\mathbf u=(1,1,0)$ y $\mathbf v=(1,0,1)$, $\langle\mathbf u,\mathbf v\rangle=1$ y $\lVert\mathbf u\rVert=\lVert\mathbf v\rVert=\sqrt2$, así que $\cos\theta=\tfrac12$ y $\theta=60^\circ$.

*Diagrama: **El ángulo.** Para $\mathbf u=(3,1)$ y $\mathbf v=(1,2)$: $\cos\theta=5/(\sqrt{10}\sqrt5)=\sqrt2/2$, así que $\theta=45^\circ$. A la derecha, la lectura del coseno.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-5))

También se mide con funciones. En $C[-\pi,\pi]$, $\lVert\operatorname{sen}\rVert=\sqrt\pi$, y la distancia entre $\operatorname{sen}$ y $\cos$ es $\lVert\operatorname{sen}-\cos\rVert=\sqrt{\pi+\pi-0}=\sqrt{2\pi}\approx2{,}507$. Esa distancia no mide cuánto se separan las gráficas en un punto: mide el **error cuadrático medio** acumulado en todo el intervalo, que es la distancia que usa la aproximación por mínimos cuadrados.

Dos identidades muestran que la norma y el producto interno se determinan uno al otro. Desarrollando $\lVert\mathbf u\pm\mathbf v\rVert^2=\lVert\mathbf u\rVert^2\pm2\langle\mathbf u,\mathbf v\rangle+\lVert\mathbf v\rVert^2$ se obtienen la ley del paralelogramo y la polarización (*polarization identity*):

$$
\lVert\mathbf u+\mathbf v\rVert^2+\lVert\mathbf u-\mathbf v\rVert^2=2\lVert\mathbf u\rVert^2+2\lVert\mathbf v\rVert^2,\qquad\langle\mathbf u,\mathbf v\rangle=\tfrac14\bigl(\lVert\mathbf u+\mathbf v\rVert^2-\lVert\mathbf u-\mathbf v\rVert^2\bigr).
$$

La primera dice que en un paralelogramo la suma de los cuadrados de las diagonales es la de los cuadrados de los cuatro lados. Sirve para descartar normas: $\lVert\mathbf x\rVert_1=\sum|x_k|$ no viene de ningún producto interno, porque con $\mathbf e_1,\mathbf e_2$ da $4+4\neq2+2$.

## La desigualdad de Cauchy-Schwarz, con demostración, y la triangular

Hay que probar que el coseno no se sale de $[-1,1]$. La idea es descomponer $\mathbf u$ en una parte sobre la recta de $\mathbf v$ y un resto perpendicular, y usar que una longitud al cuadrado no es negativa.

**Teorema 7.5** (desigualdad de Cauchy-Schwarz). Para todo $\mathbf u,\mathbf v$ de un espacio con producto interno real, $\;|\langle\mathbf u,\mathbf v\rangle|\le\lVert\mathbf u\rVert\,\lVert\mathbf v\rVert$, y la igualdad ocurre si y solo si $\mathbf u,\mathbf v$ son linealmente dependientes.

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-cauchy-schwarz).** Si $\mathbf v=\mathbf 0$ ambos lados valen 0 y los vectores son dependientes. Sea $\mathbf v\neq\mathbf 0$, $c=\langle\mathbf u,\mathbf v\rangle/\langle\mathbf v,\mathbf v\rangle$ y $\mathbf w=\mathbf u-c\mathbf v$. Entonces $\langle\mathbf w,\mathbf v\rangle=\langle\mathbf u,\mathbf v\rangle-c\langle\mathbf v,\mathbf v\rangle=0$, y por tanto

$$
0\le\langle\mathbf w,\mathbf w\rangle=\langle\mathbf w,\mathbf u\rangle-c\langle\mathbf w,\mathbf v\rangle=\langle\mathbf u,\mathbf u\rangle-c\langle\mathbf v,\mathbf u\rangle=\lVert\mathbf u\rVert^2-\frac{\langle\mathbf u,\mathbf v\rangle^2}{\lVert\mathbf v\rVert^2}.
$$

Multiplicando por $\lVert\mathbf v\rVert^2$ queda $\langle\mathbf u,\mathbf v\rangle^2\le\lVert\mathbf u\rVert^2\lVert\mathbf v\rVert^2$. La igualdad vale exactamente cuando $\langle\mathbf w,\mathbf w\rangle=0$, es decir $\mathbf w=\mathbf 0$, es decir $\mathbf u=c\mathbf v$; y si $\mathbf u=a\mathbf v$ para algún $a$, entonces $c=a$ y $\mathbf w=\mathbf 0$. $\blacksquare$

∎

*Diagrama: **La demostración en una figura.** $\mathbf u=c\mathbf v+\mathbf w$ con $\mathbf w\perp\mathbf v$ forma un triángulo rectángulo; la hipotenusa $\lVert\mathbf u\rVert$ no es menor que el cateto $|c|\lVert\mathbf v\rVert$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-6))

Un caso numérico: para $\mathbf u=(1,2,3)$ y $\mathbf v=(4,5,6)$, $\langle\mathbf u,\mathbf v\rangle^2=32^2=1024\le14\cdot77=1078$, y no hay igualdad porque no son paralelos. Con el teorema, el ángulo de la sección anterior queda bien definido. La desigualdad apareció para sumas con Cauchy en 1821, para integrales con Bunyakovski en 1859 y para productos internos generales con Schwarz a fines del siglo XIX, y hoy es la misma frase en cuatro lenguajes.

*Diagrama: **Un enunciado, cuatro lenguajes.** Sumas, integrales, estadística y geometría son el mismo teorema aplicado a cuatro productos internos.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-7))

> **Laboratorio interactivo: Cauchy-Schwarz: arrastra u y v y compara |⟨u, v⟩| con ‖u‖·‖v‖; mira que solo se igualan cuando están alineados**
>
> Arrastra $\mathbf u$ y $\mathbf v$ en el plano (con coordenadas enteras) y elige el producto interno. Dos barras comparan $|\langle\mathbf u,\mathbf v\rangle|$ con $\lVert\mathbf u\rVert\lVert\mathbf v\rVert$, y la lectura muestra, con fracciones exactas, que la diferencia de cuadrados vale $\det(G)\cdot\det[\mathbf u\ \mathbf v]^2$: cero solo si están alineados.
>
> Arrastra los puntos naranjas (u y v, coordenadas enteras). La barra de arriba es |⟨u, v⟩|; la de abajo, ‖u‖‖v‖. Solo miden lo mismo cuando u y v están sobre una misma recta por el origen.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-lab-3

Una lectura útil: entre todos los vectores unitarios $\mathbf x$, el valor $\langle\mathbf a,\mathbf x\rangle$ nunca pasa de $\lVert\mathbf a\rVert$, y lo alcanza $\mathbf x=\mathbf a/\lVert\mathbf a\rVert$. Es decir, el funcional $\mathbf x\mapsto\langle\mathbf a,\mathbf x\rangle$ del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html) crece más rápido en la dirección de $\mathbf a$, y su tasa de crecimiento máxima es la norma. Esa es la razón de que el gradiente apunte hacia donde una función sube más.

La segunda desigualdad es la que justifica que $d$ sea una distancia.

**Proposición 7.6** (desigualdad triangular). $\lVert\mathbf u+\mathbf v\rVert\le\lVert\mathbf u\rVert+\lVert\mathbf v\rVert$, con igualdad si y solo si uno de los vectores es un múltiplo no negativo del otro.

**Demostración · [Proposición 7.6](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-triangular).** Por la expansión de la sección anterior y Cauchy-Schwarz, $\lVert\mathbf u+\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+2\langle\mathbf u,\mathbf v\rangle+\lVert\mathbf v\rVert^2\le\lVert\mathbf u\rVert^2+2\lVert\mathbf u\rVert\lVert\mathbf v\rVert+\lVert\mathbf v\rVert^2=(\lVert\mathbf u\rVert+\lVert\mathbf v\rVert)^2$; se toma raíz cuadrada. Hay igualdad exactamente si $\langle\mathbf u,\mathbf v\rangle=\lVert\mathbf u\rVert\lVert\mathbf v\rVert$, que por la igualdad de Cauchy-Schwarz significa $\mathbf u=c\mathbf v$ (o $\mathbf v=\mathbf 0$) con $c\ge0$. $\blacksquare$

∎

Aplicada a $\mathbf u-\mathbf v$ y $\mathbf v-\mathbf w$ da $d(\mathbf u,\mathbf w)\le d(\mathbf u,\mathbf v)+d(\mathbf v,\mathbf w)$: ir directo nunca es más largo que dar un rodeo.

## Ortogonalidad y el teorema de Pitágoras

Cuando el coseno vale 0, el ángulo es recto. Esa es la definición, y no necesita dibujos: sirve también para matrices y funciones.

**Definición 7.7** (ortogonalidad). Dos vectores son **ortogonales** (*orthogonal*), $\mathbf u\perp\mathbf v$, si $\langle\mathbf u,\mathbf v\rangle=0$. Un conjunto es ortogonal si lo son sus elementos de dos en dos.

El vector $\mathbf 0$ es ortogonal a todo, y es el único ortogonal a sí mismo. Con una pequeña cuenta se obtiene que la ortogonalidad implica independencia.

**Proposición 7.8** (ortogonales implica independientes). Un conjunto ortogonal de vectores no nulos es linealmente independiente.

**Demostración · [Proposición 7.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-independientes).** Si $\sum_ic_i\mathbf v_i=\mathbf 0$, se toma el producto interno con $\mathbf v_j$: todos los términos con $i\neq j$ se anulan y queda $c_j\lVert\mathbf v_j\rVert^2=0$; como $\mathbf v_j\neq\mathbf 0$, $c_j=0$. $\blacksquare$

∎

**Teorema 7.9** (Pitágoras). Si $\mathbf u\perp\mathbf v$, entonces $\lVert\mathbf u+\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+\lVert\mathbf v\rVert^2$. En un espacio real vale también el recíproco.

**Demostración · [Teorema 7.9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-pitagoras).** Por la expansión, $\lVert\mathbf u+\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+2\langle\mathbf u,\mathbf v\rangle+\lVert\mathbf v\rVert^2$. El término del medio es $0$ exactamente cuando $\mathbf u\perp\mathbf v$. $\blacksquare$

∎

Por inducción, $\lVert\mathbf v_1+\cdots+\mathbf v_k\rVert^2=\sum\lVert\mathbf v_i\rVert^2$ para un conjunto ortogonal. La expansión es también la ley de los cosenos: el signo de $\langle\mathbf u,\mathbf v\rangle$ dice si la diagonal es más larga (ángulo agudo), igual (recto) o más corta (obtuso) que la hipotenusa «pitagórica».

*Diagrama: **Tres ángulos, tres resultados.** Con $\mathbf u=(3,0)$ y tres elecciones de $\mathbf v$, la norma de la suma queda por encima, igual o por debajo de la de Pitágoras según el signo de $\langle\mathbf u,\mathbf v\rangle$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-8))

> **Laboratorio interactivo: Pitágoras con normas: arrastra u y v y mira cuándo ‖u + v‖² = ‖u‖² + ‖v‖²**
>
> Arrastra $\mathbf u$ y $\mathbf v$ (coordenadas enteras); $\mathbf v$ se dibuja en la punta de $\mathbf u$ y la diagonal es $\mathbf u+\mathbf v$. La lectura compara los dos lados con enteros exactos y muestra que la diferencia es $2\langle\mathbf u,\mathbf v\rangle$. El botón «Hacer v perpendicular» gira $\mathbf v$ a $(-u_2,u_1)$.
>
> Arrastra los puntos naranjas: el de u (la punta de u) y el de v (la punta de la suma u + v). Coordenadas enteras.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-lab-4

Pitágoras es lo que hace que muchas sumas de cuadrados se separen en partes. Si un vector se escribe como suma de piezas ortogonales, su norma al cuadrado es la suma de las normas de las piezas, sin términos cruzados: se pierde el $2\langle\mathbf u,\mathbf v\rangle$ y todo se simplifica. Esta propiedad, con las piezas elegidas con cuidado, será la descomposición de la variabilidad de los datos en una parte explicada y un residuo ([capítulo 13](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html)).

En $C[-\pi,\pi]$, $\operatorname{sen}$ y $\cos$ son perpendiculares, así que $\lVert\operatorname{sen}+\cos\rVert^2=\pi+\pi=2\pi$: se puede aplicar Pitágoras a funciones. También hay ángulos entre funciones: en $C[-1,1]$, $\cos\theta=\langle1,x^2\rangle/(\lVert1\rVert\lVert x^2\rVert)=\tfrac23\big/\sqrt{2\cdot\tfrac25}=\tfrac{\sqrt5}3$, unos $41{,}8^\circ$.

> **Laboratorio interactivo: Funciones perpendiculares: elige dos funciones en [−π, π] y mira el área bajo su producto; sen x y cos x dan cero**
>
> Elige $f$ y $g$ entre ocho funciones. Se dibujan las dos y su producto, con el área positiva y la negativa en colores distintos. La lectura da $\langle f,g\rangle$ exacto (de una tabla calculada con álgebra simbólica), las normas, el coseno del ángulo y una comprobación numérica con la regla de Simpson.
>
> El producto interno ⟨f, g⟩ es el área con signo bajo f·g entre −π y π: lo que queda por encima del eje suma, lo que queda por debajo resta. Si se compensan, f y g son perpendiculares.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-lab-5

## Producto interno hermítico en Cⁿ

En $\mathbb C$ la definición real falla: para $z=i$, $z\cdot z=-1<0$, y no habría longitudes. La salida es conjugar. Se pide que $\langle\mathbf v,\mathbf v\rangle$ sea un número real positivo, y eso se logra con $\sum v_k\bar v_k=\sum|v_k|^2$.

**Definición 7.10** (producto interno hermítico). Sea $V$ un espacio vectorial sobre $\mathbb C$. Un **producto interno hermítico** (*Hermitian inner product*) es una función $\langle\cdot,\cdot\rangle\colon V\times V\to\mathbb C$ con: (i) $\langle\mathbf u,\mathbf v\rangle=\overline{\langle\mathbf v,\mathbf u\rangle}$; (ii) lineal en el primer argumento; (iii) $\langle\mathbf v,\mathbf v\rangle>0$ si $\mathbf v\neq\mathbf 0$ (es real por (i)). De (i) y (ii) sale que es **conjugado-lineal** en el segundo: $\langle\mathbf u,a\mathbf v\rangle=\bar a\langle\mathbf u,\mathbf v\rangle$.

La convención de este curso es la de los matemáticos: lineal en el primer argumento. La física (la notación $\langle\psi|\varphi\rangle$ de la mecánica cuántica) usa la opuesta, conjugado-lineal en el primero; los resultados son los mismos con el orden cambiado. En $\mathbb C^n$ el estándar es $\langle\mathbf x,\mathbf y\rangle=\sum_kx_k\bar y_k=\mathbf y^*\mathbf x$, con $A^*=\overline A^{\mathsf T}$ la conjugada transpuesta; en $\mathbb R^n$ la conjugación no hace nada y se recupera el real. Ejemplo: con $\mathbf u=(1,i)$ y $\mathbf v=(i,1)$, $\langle\mathbf u,\mathbf v\rangle=1\cdot\bar i+i\cdot\bar1=-i+i=0$ y $\lVert\mathbf u\rVert^2=|1|^2+|i|^2=2$. Las matrices complejas también forman un espacio con producto: $\langle A,B\rangle=\operatorname{tr}(B^*A)$.

Se puede ver $\mathbb C^n$ como $\mathbb R^{2n}$ (cada $z_k=a_k+ib_k$ aporta dos coordenadas) y entonces $\lVert\mathbf z\rVert^2=\sum(a_k^2+b_k^2)$ es la norma usual de $\mathbb R^{2n}$: la norma hermítica no inventa longitudes nuevas. Lo que añade es el producto con parte imaginaria, que registra a la vez el ángulo y el giro relativo.

La norma y la distancia se definen igual. Lo que cambia es el ángulo: $\langle\mathbf u,\mathbf v\rangle$ es un número complejo y no hay un $\theta$ natural; se conserva la ortogonalidad. Las dos desigualdades siguen valiendo, con el módulo.

**Teorema 7.11** (Cauchy-Schwarz y triangular en ℂⁿ). En un espacio con producto interno hermítico, $|\langle\mathbf u,\mathbf v\rangle|\le\lVert\mathbf u\rVert\lVert\mathbf v\rVert$ y $\lVert\mathbf u+\mathbf v\rVert\le\lVert\mathbf u\rVert+\lVert\mathbf v\rVert$.

**Demostración · [Teorema 7.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-cs-hermitico).** Se repite la prueba del [Teorema 7.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-cauchy-schwarz) con $\mathbf v\neq\mathbf 0$, $c=\langle\mathbf u,\mathbf v\rangle/\langle\mathbf v,\mathbf v\rangle$ y $\mathbf w=\mathbf u-c\mathbf v$, que sigue cumpliendo $\langle\mathbf w,\mathbf v\rangle=0$. Como $\langle\mathbf w,c\mathbf v\rangle=\bar c\langle\mathbf w,\mathbf v\rangle=0$, $0\le\langle\mathbf w,\mathbf w\rangle=\langle\mathbf w,\mathbf u\rangle=\lVert\mathbf u\rVert^2-c\langle\mathbf v,\mathbf u\rangle$, y $c\langle\mathbf v,\mathbf u\rangle=|\langle\mathbf u,\mathbf v\rangle|^2/\lVert\mathbf v\rVert^2$. Eso da la primera. Para la segunda, $\lVert\mathbf u+\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+2\operatorname{Re}\langle\mathbf u,\mathbf v\rangle+\lVert\mathbf v\rVert^2$ y $\operatorname{Re}z\le|z|\le\lVert\mathbf u\rVert\lVert\mathbf v\rVert$. $\blacksquare$

∎

Un cuidado con Pitágoras: en $\mathbb C$ la suma es $\lVert\mathbf u+\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+2\operatorname{Re}\langle\mathbf u,\mathbf v\rangle+\lVert\mathbf v\rVert^2$. Ortogonal implica la igualdad pitagórica, pero el recíproco falla: en $\mathbb C$ con $\langle z,w\rangle=z\bar w$, $\mathbf u=1$ y $\mathbf v=i$ cumplen $\lVert1+i\rVert^2=2=1+1$ y no son ortogonales ($\langle1,i\rangle=-i$).

## La correlación como coseno de un ángulo

Esta es la primera vez que la nube de datos del curso, las cinco personas de Álgebra lineal, se mira como geometría. Cada columna (horas de estudio, de sueño, nota) es un vector de $\mathbb R^5$. Al restar a cada una su media se obtienen las **columnas centradas**, $\mathbf x_c=\mathbf x-\bar x\mathbf 1$, que miden cuánto se aparta cada persona del promedio. Y el coeficiente de correlación de Pearson, que se enseña como una fórmula con sumas y raíces, resulta ser un coseno.

**Definición 7.12** (correlación). Sean $\mathbf x,\mathbf y\in\mathbb R^n$ no constantes. Su **correlación** (*correlation coefficient*) es

$$
r=\frac{\langle\mathbf x_c,\mathbf y_c\rangle}{\lVert\mathbf x_c\rVert\,\lVert\mathbf y_c\rVert}=\frac{\sum_i(x_i-\bar x)(y_i-\bar y)}{\sqrt{\sum_i(x_i-\bar x)^2}\sqrt{\sum_i(y_i-\bar y)^2}}=\cos\theta,
$$

el coseno del ángulo $\theta$ entre las dos columnas centradas.

Por Cauchy-Schwarz $|r|\le1$, y $r=\pm1$ exactamente cuando $\mathbf y_c=a\mathbf x_c$, es decir, cuando los puntos $(x_i,y_i)$ están sobre una recta (de pendiente positiva si $r=1$ y negativa si $r=-1$). Si $r=0$, las columnas centradas son ortogonales. Además $r$ no cambia al pasar de $x$ a $ax+b$ con $a>0$: el vector centrado se multiplica por $a$, y el coseno no ve la escala.

**Ejemplo 7.13** (estudio, sueño y nota). Con Ana, Bruno, Carla, Darío y Eva, $\mathbf x_c=(4,-2,2,-4,0)$ y $\mathbf y_c=(4,-1,2,-3,-2)$ (estudio y nota). Entonces $\langle\mathbf x_c,\mathbf y_c\rangle=34$, $\lVert\mathbf x_c\rVert^2=40$ y $\lVert\mathbf y_c\rVert^2=34$, así que $r=34/\sqrt{40\cdot34}=\sqrt{85}/10\approx0{,}922$ y $\theta\approx22{,}8^\circ$: dos vectores casi paralelos. Dividir $\langle\mathbf x_c,\mathbf y_c\rangle$ por $n-1=4$ da la covarianza $\tfrac{17}2$. Con el sueño centrado, $\mathbf s_c=(0,1,-1,2,-2)$, estudio y sueño dan $r=-12/\sqrt{40\cdot10}=-\tfrac35$ (quien más estudia duerme menos en esta nube), y sueño y nota, $r=-5/\sqrt{340}\approx-0{,}271$.

*Diagrama: **De la nube al ángulo.** Las dos columnas se centran, se miran como vectores de $\mathbb R^5$ y su coseno es la correlación.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-diagrama-9))

Y el cero engaña. Con $\mathbf x=(-2,-1,0,1,2)$ y $\mathbf y=\mathbf x^2=(4,1,0,1,4)$, la media de $\mathbf y$ es 2 y $\mathbf y_c=(2,-1,-2,-1,2)$, así que $\langle\mathbf x_c,\mathbf y_c\rangle=-4+1+0-1+4=0$: la correlación es nula aunque $\mathbf y$ sea función exacta de $\mathbf x$. La correlación mide solo la dependencia **lineal**: el ángulo es recto, pero la relación existe, solo que es una parábola y no una recta.

Una correlación alta dice que las dos columnas apuntan en la misma dirección, no que una cause la otra. Y centrar importa: sin restar la media, el coseno de las columnas originales de estudio y nota sería $0{,}967$, no $0{,}922$. Restar la media será una proyección ortogonal en el [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html), y las covarianzas de todas las columnas juntas formarán la matriz que el [capítulo 9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html) diagonaliza.

> **Laboratorio interactivo: Correlación y ángulo: arrastra puntos de la nube y mira el coseno entre las dos columnas centradas**
>
> A la izquierda, los cinco puntos (estudio, nota); arrástralos (coordenadas enteras). A la derecha, las dos columnas centradas como flechas de longitud 1 con el ángulo $\theta$ que forman. La lectura da $\mathbf x_c$, $\mathbf y_c$, $\langle\mathbf x_c,\mathbf y_c\rangle$ y $r^2$ con fracciones exactas, y $r=\cos\theta$. También puedes cambiar a una nube más grande del mismo tipo.
>
> Arrastra un punto naranja (horas de estudio en el eje horizontal, nota en el vertical; coordenadas enteras). A la derecha, las columnas centradas como flechas de longitud 1: el coseno del ángulo entre ellas es la correlación.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#07-lab-2

### Práctica (en la terminal): El coeficiente de correlación es un coseno

Vas a centrar las columnas de la nube, calcular el coseno entre ellas con `@` y `np.linalg.norm`, y compararlo con `np.corrcoef`. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `correlacion_coseno.py` dentro de `algebra-lineal-avanzada`.

```
"""El coeficiente de correlación es el coseno del ángulo entre las columnas centradas.

Uso: python correlacion_coseno.py
"""
import numpy as np

estudio = np.array([10, 4, 8, 2, 6], dtype=float)
nota = np.array([16, 11, 14, 9, 10], dtype=float)
sueno = np.array([7, 8, 6, 9, 5], dtype=float)

def centrar(x):
    return x - x.mean()

def coseno(a, b):
    return (a @ b) / (np.linalg.norm(a) * np.linalg.norm(b))

xc, yc = centrar(estudio), centrar(nota)
c = coseno(xc, yc)
print("columnas centradas:", xc, yc)
print("producto interno:", xc @ yc, " normas al cuadrado:", xc @ xc, yc @ yc)
print("coseno:", round(c, 6), " ángulo en grados:", round(np.degrees(np.arccos(c)), 2))
print("np.corrcoef:", round(np.corrcoef(estudio, nota)[0, 1], 6))
print("diferencia:", abs(c - np.corrcoef(estudio, nota)[0, 1]))
print("sin centrar:", round(coseno(estudio, nota), 6))
print("estudio y sueño:", round(coseno(centrar(estudio), centrar(sueno)), 6), round(np.corrcoef(estudio, sueno)[0, 1], 6))
```

2. Córrelo:

```
# Windows
python correlacion_coseno.py

# macOS y Linux
python3 correlacion_coseno.py
```

En esta máquina, la salida fue:

```
columnas centradas: [ 4. -2.  2. -4.  0.] [ 4. -1.  2. -3. -2.]
producto interno: 34.0  normas al cuadrado: 40.0 34.0
coseno: 0.921954  ángulo en grados: 22.79
np.corrcoef: 0.921954
diferencia: 0.0
sin centrar: 0.967385
estudio y sueño: -0.6 -0.6
```

**Qué observar:** el coseno entre las columnas centradas y `np.corrcoef` dan el mismo número, 0,921954, con una diferencia de cero o de un redondeo del orden de $10^{-16}$: la correlación es exactamente ese coseno. Sin centrar sale 0,967, otro número, porque ya no mide el apartamiento del promedio. Y el producto 34 y las normas al cuadrado 40 y 34 son los del ejemplo.

> **En la práctica.** **Similitud coseno en buscadores y bases de datos vectoriales.** Para buscar documentos, canciones o imágenes parecidos, los sistemas convierten cada objeto en un vector (un conteo ponderado de palabras, o un vector que produce una red neuronal) y miden el parecido con el coseno del ángulo entre vectores, no con la distancia: dos textos sobre el mismo tema, uno largo y otro corto, apuntan en la misma dirección aunque sus longitudes difieran, y el coseno no ve la longitud. Si los vectores se normalizan a norma 1, el coseno es simplemente el producto interno, y por eso muchos índices vectoriales solo implementan productos internos (FAISS, por ejemplo, tiene índices de producto interno que equivalen a la similitud coseno con vectores normalizados). Hay bases de datos con el coseno como operación propia: la extensión pgvector de PostgreSQL tiene el operador `<=>` para la distancia coseno, que es $1-\cos\theta$, y Elasticsearch ofrece la similitud `cosine` en sus campos `dense_vector`. Detrás de cada «resultados parecidos» hay una desigualdad de Cauchy-Schwarz que asegura que el puntaje cae siempre entre $-1$ y $1$.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Comprueba que $\langle\mathbf u,\mathbf v\rangle=2u_1v_1+3u_2v_2$ es un producto interno en $\mathbb R^2$. Calcula $\langle(1,2),(3,-1)\rangle$ y $\lVert(1,2)\rVert$ con este producto.

**Pista.** Es $\mathbf u^{\mathsf T}G\mathbf v$ con $G=\operatorname{diag}(2,3)$: usa la [Proposición 7.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-matriz-g).

**Solución.** $a=2>0$ y $ac-b^2=6>0$, así que lo es. $\langle(1,2),(3,-1)\rangle=2\cdot3+3\cdot2\cdot(-1)=0$ (son ortogonales para este producto) y $\lVert(1,2)\rVert=\sqrt{2+12}=\sqrt{14}$.

**Ejercicio 7.2** ★☆☆. Halla el coseno del ángulo entre $(1,2,2)$ y $(3,0,4)$ con el producto usual.

**Pista.** Calcula $\langle\mathbf u,\mathbf v\rangle$ y las dos normas.

**Solución.** $\langle\mathbf u,\mathbf v\rangle=3+0+8=11$, $\lVert\mathbf u\rVert=3$, $\lVert\mathbf v\rVert=5$, y $\cos\theta=\tfrac{11}{15}$, unos $42{,}8^\circ$.

**Ejercicio 7.3** ★★☆. ¿Para qué valores de $k$ es $G=\begin{pmatrix}1&k\\k&4\end{pmatrix}$ la matriz de un producto interno?

**Pista.** Usa la [Proposición 7.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-matriz-g): $a>0$ y $ac-b^2>0$.

**Solución.** $a=1>0$ siempre, y $ac-b^2=4-k^2>0$ si y solo si $|k|<2$.

**Ejercicio 7.4** ★★☆. En $M_2(\mathbb R)$ con $\langle A,B\rangle=\operatorname{tr}(A^{\mathsf T}B)$, calcula el ángulo entre $I_2$ y $J=\begin{pmatrix}1&1\\1&1\end{pmatrix}$.

**Pista.** $\langle A,B\rangle$ es la suma de los productos entrada por entrada.

**Solución.** $\langle I,J\rangle=1+1=2$, $\lVert I\rVert=\sqrt2$, $\lVert J\rVert=2$, así que $\cos\theta=\tfrac2{2\sqrt2}=\tfrac{\sqrt2}2$ y $\theta=45^\circ$.

**Ejercicio 7.5** ★★☆. En $C[0,1]$ con $\langle f,g\rangle=\int_0^1fg$, halla el ángulo entre $1$ y $x$, y la constante $a$ para la que $x-a$ es ortogonal a $1$.

**Pista.** $\int_0^1x\,dx=\tfrac12$ y $\int_0^1x^2dx=\tfrac13$. Para $a$, plantea $\langle x-a,1\rangle=0$.

**Solución.** $\cos\theta=\tfrac12\big/(1\cdot\tfrac1{\sqrt3})=\tfrac{\sqrt3}2$, es decir $30^\circ$. Y $\langle x-a,1\rangle=\tfrac12-a=0$ da $a=\tfrac12$ (restar la media).

**Ejercicio 7.6** ★★☆. Usa Cauchy-Schwarz para probar que $(a+b+c)^2\le3(a^2+b^2+c^2)$ para todo real, y di cuándo hay igualdad.

**Pista.** Toma $\mathbf u=(a,b,c)$ y $\mathbf v=(1,1,1)$.

**Solución.** $\langle\mathbf u,\mathbf v\rangle=a+b+c$, $\lVert\mathbf v\rVert^2=3$, y el [Teorema 7.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-cauchy-schwarz) da la desigualdad. Hay igualdad si y solo si $\mathbf u$ es múltiplo de $(1,1,1)$, es decir, $a=b=c$.

**Ejercicio 7.7** ★★★. Demuestra la ley del paralelogramo en un espacio con producto interno real y úsala para probar que $\lVert\mathbf x\rVert_\infty=\max_k|x_k|$ no viene de ningún producto interno en $\mathbb R^2$.

**Pista.** Suma las expansiones de $\lVert\mathbf u+\mathbf v\rVert^2$ y $\lVert\mathbf u-\mathbf v\rVert^2$. Para la norma del máximo, prueba con $\mathbf e_1$ y $\mathbf e_2$.

**Solución.** Sumando, el término $2\langle\mathbf u,\mathbf v\rangle$ se cancela y queda $2\lVert\mathbf u\rVert^2+2\lVert\mathbf v\rVert^2$. Con $\mathbf e_1,\mathbf e_2$: $\lVert\mathbf e_1+\mathbf e_2\rVert_\infty=\lVert\mathbf e_1-\mathbf e_2\rVert_\infty=1$, de modo que el lado izquierdo vale $2$, y el derecho $2+2=4$. Como $2\neq4$, la norma del máximo no cumple la ley del paralelogramo.

**Ejercicio 7.8** ★★★. En $\mathbb C^2$ con el producto hermítico estándar, sean $\mathbf u=(1+i,2)$ y $\mathbf v=(i,1-i)$. Calcula $\langle\mathbf u,\mathbf v\rangle$, las normas, y verifica Cauchy-Schwarz.

**Pista.** $\langle\mathbf u,\mathbf v\rangle=u_1\bar v_1+u_2\bar v_2$; recuerda $\bar i=-i$ y $\overline{1-i}=1+i$.

**Solución.** $\langle\mathbf u,\mathbf v\rangle=(1+i)(-i)+2(1+i)=(1-i)+(2+2i)=3+i$. $\lVert\mathbf u\rVert^2=2+4=6$ y $\lVert\mathbf v\rVert^2=1+2=3$. Entonces $|3+i|^2=10\le6\cdot3=18$. No hay igualdad: no son dependientes.

## Con la IA

### Prompt para la IA: Verificar un producto interno

```
Quiero decidir si una función $\langle\mathbf u,\mathbf v\rangle$ que invento es un producto interno (por ejemplo $u_1v_1+2u_1v_2+2u_2v_1+3u_2v_2$ en $\mathbb R^2$). No me des la respuesta: pídeme que compruebe uno a uno los tres axiomas, y si falla alguno, ayúdame a encontrar un vector concreto que lo rompa. Después pídeme que explique cómo se ve el círculo unidad de ese producto.
```

### Prompt para la IA: Correlación como ángulo

```
Te paso dos listas de cinco números. Guíame para calcular su correlación como el coseno entre las columnas centradas, a mano, paso a paso: media, centrado, producto interno, normas. Luego dime qué ángulo es y qué diría la desigualdad de Cauchy-Schwarz si me saliera una correlación de 1,2.
```

## La idea clave

Un producto interno (simétrico, lineal y definido positivo; hermítico en $\mathbb C$) da longitudes, distancias, ángulos y perpendicularidad en cualquier espacio, de flechas, matrices o funciones. La desigualdad de Cauchy-Schwarz, $|\langle\mathbf u,\mathbf v\rangle|\le\lVert\mathbf u\rVert\lVert\mathbf v\rVert$, dice que el coseno no pasa de 1, y de ella salen la desigualdad triangular y el sentido de la correlación: el coseno entre dos columnas centradas.

## Pruébate

### Pruébate

- **¿Qué tres axiomas definen un producto interno real?**
  Respuesta: Simetría, linealidad en el primer argumento y positividad ($\langle\mathbf v,\mathbf v\rangle>0$ si $\mathbf v\neq\mathbf 0$).
- **¿Qué cambia en el caso complejo?**
  Respuesta: La simetría se conjuga, $\langle\mathbf u,\mathbf v\rangle=\overline{\langle\mathbf v,\mathbf u\rangle}$, y el producto es conjugado-lineal en el segundo argumento.
- **¿Cuándo se da la igualdad en Cauchy-Schwarz?**
  Respuesta: Cuando $\mathbf u$ y $\mathbf v$ son linealmente dependientes.
- **¿Qué dice $\lVert\mathbf u+\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+\lVert\mathbf v\rVert^2$?**
  Respuesta: Que $\mathbf u\perp\mathbf v$ (en un espacio real).
- **¿Cuánto vale $r$ para dos columnas centradas ortogonales?**
  Respuesta: Cero, porque su coseno es cero.
- **¿Por qué se centra antes de calcular la correlación?**
  Respuesta: Porque la correlación mide cómo se mueven las columnas respecto de su promedio; sin centrar es otro número.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la distancia de Mahalanobis y cómo usa una matriz $G=\Sigma^{-1}$ para medir distancias entre datos correlacionados?
   Pista: busca «Mahalanobis distance inverse covariance matrix».
2. ¿Qué es la desigualdad de Hölder y cómo generaliza Cauchy-Schwarz a las normas $\ell^p$?
   Pista: busca «Hölder inequality p q conjugate exponents».
3. ¿Por qué una matriz de Gram es semidefinida positiva?
   Pista: busca «Gram matrix positive semidefinite inner products».
4. ¿Cuándo una norma viene de un producto interno?
   Pista: busca «Jordan von Neumann theorem parallelogram law».
5. ¿Qué es un espacio de Hilbert y qué se le exige a un espacio con producto interno para que lo sea?
   Pista: busca «Hilbert space complete inner product space».

## Para saber más

### Para saber más

- [Dot products and duality, de 3Blue1Brown](https://www.3blue1brown.com/lessons/dot-products) · el producto punto como proyección y como transformación, con animaciones, en inglés
- [Inner product space](https://en.wikipedia.org/wiki/Inner_product_space) · axiomas, ejemplos y propiedades, en inglés
- [Cauchy–Schwarz inequality](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Schwarz_inequality) · demostraciones, historia y casos particulares, en inglés
- [numpy.corrcoef](https://numpy.org/doc/stable/reference/generated/numpy.corrcoef.html) · la función de la práctica, en inglés
- [pgvector](https://github.com/pgvector/pgvector) · búsqueda por similitud coseno dentro de PostgreSQL, en inglés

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

---

# Formas bilineales y la ley de inercia de Sylvester

*El producto punto toma dos vectores y devuelve un número, y es lineal en cada uno. Hay muchas más máquinas así: el trabajo de una fuerza, la energía de un sistema, la distancia en el espacio-tiempo. Este capítulo estudia todas, las llamadas formas bilineales, y pregunta qué pasa con su matriz al cambiar de base. La respuesta no es la semejanza sino otra operación, la congruencia, y su invariante es una sorpresa: por mucho que se cambie de base, la cantidad de signos positivos, negativos y nulos no cambia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Formas bilineales y su matriz en una base

Un operador lineal toma un vector y devuelve otro. Una **forma** toma dos vectores y devuelve un número; el ejemplo conocido es el producto punto $\mathbf u\cdot\mathbf v$, y se pide lo mismo que a él: ser lineal si se fija uno de los dos. Aparecen formas por todas partes: el trabajo de una fuerza sobre un desplazamiento, la energía de un resorte con dos coordenadas, la covarianza entre dos variables. Y una pregunta natural las acompaña: si el mismo fenómeno se describe con otra base, ¿qué números cambian y cuáles son propios de la forma y no de la descripción? Lo mismo se preguntó con los operadores en el [capítulo 11 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html), donde la respuesta fue la semejanza; aquí va a ser distinta.

**Definición 10.1** (forma bilineal y su matriz). Sea $V$ un espacio vectorial sobre $\mathbb K$. Una **forma bilineal** (*bilinear form*) es una función $B\colon V\times V\to\mathbb K$ lineal en cada argumento: $B(a\mathbf u+b\mathbf u',\mathbf v)=aB(\mathbf u,\mathbf v)+bB(\mathbf u',\mathbf v)$ y lo mismo en el segundo. Si $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$ es una base, la **matriz de $B$ en $\mathcal B$** es $[B]_{\mathcal B}=(B(\mathbf v_i,\mathbf v_j))_{ij}$.

**Proposición 10.2** (valor de una forma con su matriz). Para todo $\mathbf u,\mathbf v\in V$, $\;B(\mathbf u,\mathbf v)=[\mathbf u]_{\mathcal B}^{\mathsf T}\,[B]_{\mathcal B}\,[\mathbf v]_{\mathcal B}$. Por tanto $B\mapsto[B]_{\mathcal B}$ es una biyección entre las formas bilineales sobre $V$ y $M_n(\mathbb K)$ (en particular, forman un espacio de dimensión $n^2$).

**Demostración · [Proposición 10.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-valor).** Si $\mathbf u=\sum x_i\mathbf v_i$ y $\mathbf v=\sum y_j\mathbf v_j$, la bilinealidad da $B(\mathbf u,\mathbf v)=\sum_{i,j}x_iy_jB(\mathbf v_i,\mathbf v_j)=\mathbf x^{\mathsf T}[B]\mathbf y$. Una matriz $G$ cualquiera define la forma $(\mathbf x,\mathbf y)\mapsto\mathbf x^{\mathsf T}G\mathbf y$, cuya matriz es $G$; y una forma queda fijada por sus valores en los pares de la base. $\blacksquare$

∎

**Ejemplo 10.3** (la matriz de una forma). En $\mathbb R^2$, $B(\mathbf u,\mathbf v)=u_1v_1+2u_1v_2+2u_2v_1+u_2v_2$ tiene en la base canónica la matriz $G=\begin{pmatrix}1&2\\2&1\end{pmatrix}$ (la «silla» del curso). En la base $\mathcal B=\{(2,1),(1,1)\}$ de Álgebra lineal se calcula $B((2,1),(2,1))=4+4+4+1=13$, $B((2,1),(1,1))=2+4+2+1=9$ y $B((1,1),(1,1))=6$: la matriz es $\begin{pmatrix}13&9\\9&6\end{pmatrix}$. Otros ejemplos: el determinante $B(\mathbf u,\mathbf v)=u_1v_2-u_2v_1$, de matriz $\begin{pmatrix}0&1\\-1&0\end{pmatrix}$ (la alternada del [capítulo 2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/02-funcion-determinante.html), vista con dos vectores); y en $C[a,b]$, $B(f,g)=\int_a^b fg$. Un contraejemplo: $B(\mathbf u,\mathbf v)=u_1v_1+1$ no es bilineal, porque no se anula cuando $\mathbf u=\mathbf 0$.

*Diagrama: **Una máquina de dos entradas.** Una forma bilineal recibe dos vectores y devuelve un escalar; si se fija uno de ellos queda un funcional lineal (un elemento del dual, [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html)) en el otro. Se muestra $B$ con la matriz $G$ del ejemplo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-1))

*Diagrama: **La matriz se llena con los pares de la base.** La entrada $(i,j)$ es $B(\mathbf v_i,\mathbf v_j)$; con la matriz, $B(\mathbf u,\mathbf v)$ es el producto fila por matriz por columna de las coordenadas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-2))

> **Laboratorio interactivo: La matriz de una forma: elige B(u, v) y mira los valores en los pares de la base llenar la matriz**
>
> Escribe la matriz de la forma en la base canónica y elige una base de $\mathbb R^2$. El laboratorio calcula $B(\mathbf v_i,\mathbf v_j)$ un par a la vez y llena la matriz $[B]_{\mathcal B}$; con dos vectores de coordenadas comprueba que $B(\mathbf u,\mathbf v)=[\mathbf u]^{\mathsf T}[B][\mathbf v]$ da lo mismo que evaluar directamente.
>
> Pulsa «Llenar la siguiente celda»: se calcula B(vᵢ, vⱼ) y se escribe en la matriz. Con la matriz completa, la lectura compara B(u, v) calculado de dos maneras.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-lab-2

Una forma es **simétrica** si $B(\mathbf u,\mathbf v)=B(\mathbf v,\mathbf u)$, y **antisimétrica** (*skew-symmetric*) si $B(\mathbf u,\mathbf v)=-B(\mathbf v,\mathbf u)$. Se ve en la matriz: $B$ es simétrica si y solo si $[B]=[B]^{\mathsf T}$, y antisimétrica si $[B]=-[B]^{\mathsf T}$. Toda forma es suma de las dos, $B=\tfrac12(B+B^{\mathsf T})+\tfrac12(B-B^{\mathsf T})$ con $B^{\mathsf T}(\mathbf u,\mathbf v)=B(\mathbf v,\mathbf u)$ (la forma traspuesta), y la parte simétrica es la única que importa para $B(\mathbf v,\mathbf v)$, porque la antisimétrica da $0$ ahí. Por eso de aquí en adelante, casi todo es simétrico.

**Observación 10.4** (de la forma a su cuadrado y de vuelta). Para una forma simétrica $B$, la función $q(\mathbf v)=B(\mathbf v,\mathbf v)$ (su **forma cuadrática**, *quadratic form*, tema del [capítulo 11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html)) conserva toda la información: $B(\mathbf u,\mathbf v)=\tfrac12\bigl(q(\mathbf u+\mathbf v)-q(\mathbf u)-q(\mathbf v)\bigr)$. Con $G=\begin{pmatrix}1&2\\2&1\end{pmatrix}$, $q(x,y)=x^2+4xy+y^2$: el coeficiente $4$ del término cruzado es el doble de la entrada $2$. Esta identidad se usa para la diagonalización de abajo.

## Cambio de base: matrices congruentes $P^{\mathsf T}AP$

¿Qué le pasa a $[B]$ si cambiamos de base? La matriz de un operador cambia por $P^{-1}AP$ ([capítulo 11 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html)). Una forma tiene dos entradas, así que $P$ actúa dos veces.

**Teorema 10.5** (cambio de base de una forma). Sean $\mathcal B$ y $\mathcal B'$ dos bases de $V$ y $P$ la matriz cuyas columnas son las coordenadas de los vectores de $\mathcal B'$ en $\mathcal B$ (de modo que $[\mathbf v]_{\mathcal B}=P[\mathbf v]_{\mathcal B'}$). Entonces

$$
[B]_{\mathcal B'}=P^{\mathsf T}\,[B]_{\mathcal B}\,P.
$$

**Demostración · [Teorema 10.5](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-congruencia).** Con $A=[B]_{\mathcal B}$: $B(\mathbf u,\mathbf v)=[\mathbf u]_{\mathcal B}^{\mathsf T}A[\mathbf v]_{\mathcal B}=(P[\mathbf u]_{\mathcal B'})^{\mathsf T}A\,P[\mathbf v]_{\mathcal B'}=[\mathbf u]_{\mathcal B'}^{\mathsf T}(P^{\mathsf T}AP)[\mathbf v]_{\mathcal B'}$. Por la unicidad de [Proposición 10.2](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-valor), $P^{\mathsf T}AP=[B]_{\mathcal B'}$. $\blacksquare$

∎

**Definición 10.6** (matrices congruentes). Dos matrices $A,B\in M_n(\mathbb K)$ son **congruentes** (*congruent*) si $B=P^{\mathsf T}AP$ con $P$ invertible. Es una relación de equivalencia; sus clases son las matrices de una misma forma en distintas bases.

Se ve en el ejemplo anterior: con $P=\begin{pmatrix}2&1\\1&1\end{pmatrix}$, $P^{\mathsf T}GP=\begin{pmatrix}13&9\\9&6\end{pmatrix}$. La congruencia **no** es la semejanza: $P^{\mathsf T}$ en vez de $P^{-1}$. Para una $A$ cualquiera, las dos coinciden (en general, solo) cuando $P^{\mathsf T}P=I$, es decir, cuando $P$ es ortogonal: por eso el teorema espectral ([capítulo 9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html)) diagonaliza una simétrica de las dos maneras a la vez. Qué se conserva:

**Proposición 10.7** (lo que conserva la congruencia). Si $B=P^{\mathsf T}AP$ con $P$ invertible, entonces $\operatorname{rg}B=\operatorname{rg}A$; $B$ es simétrica si y solo si lo es $A$; y $\det B=(\det P)^2\det A$, así que el **signo** del determinante se conserva pero no su valor. No se conservan los autovalores ni la traza.

**Demostración · [Proposición 10.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-invariantes).** Multiplicar por invertibles no cambia el rango ([capítulo 8 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html)). $B^{\mathsf T}=P^{\mathsf T}A^{\mathsf T}P$, que es $B$ exactamente cuando $A^{\mathsf T}=A$. El determinante sale de $\det(P^{\mathsf T})=\det P$ ([capítulo 4 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html)). Para la traza, con $A=I$ y $P=\operatorname{diag}(1,2)$ se tiene $P^{\mathsf T}AP=\operatorname{diag}(1,4)$: la traza pasa de $2$ a $5$. $\blacksquare$

∎

*Diagrama: **Dos descripciones del mismo punto.** Las coordenadas $\mathbf x$ (base canónica) y $\mathbf y$ (base nueva) se relacionan por $\mathbf x=P\mathbf y$; la forma vale lo mismo en las dos, $\mathbf x^{\mathsf T}A\mathbf x=\mathbf y^{\mathsf T}(P^{\mathsf T}AP)\mathbf y$, pero con distinta matriz.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-3))

*Diagrama: **Semejanza frente a congruencia.** Con los mismos $A$ y $P$: $P^{-1}AP$ conserva autovalores, traza y determinante; $P^{\mathsf T}AP$ conserva el rango y los signos (lo que se demuestra en este capítulo) y cambia los autovalores.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-4))

> **Laboratorio interactivo: Congruencia frente a semejanza: aplica el mismo cambio de base de las dos maneras y mira qué se conserva en cada caso**
>
> Elige una simétrica $A$ y una base (las columnas de $P$). El laboratorio calcula $P^{-1}AP$ y $P^{\mathsf T}AP$ con fracciones exactas y compara traza, determinante, autovalores y signos. Con una $P$ ortogonal los dos resultados coinciden.
>
> A la izquierda, la forma en las coordenadas de siempre y la base nueva; a la derecha, la misma forma en las coordenadas nuevas, con matriz PᵀAP. Compara la tabla de abajo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-lab-1

## Formas simétricas y su diagonalización

La mejor base para una forma es la que deja la matriz diagonal, porque entonces $B(\mathbf u,\mathbf v)=\sum d_ix_iy_i$. Que existe lo asegura el teorema siguiente, y su demostración es un algoritmo.

**Teorema 10.8** (diagonalización de formas simétricas). Sea $B$ una forma bilineal simétrica sobre un espacio real o complejo $V$ de dimensión $n$. Existe una base $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$ de $V$ con $B(\mathbf v_i,\mathbf v_j)=0$ si $i\ne j$; es decir, $[B]_{\mathcal B}$ es diagonal. Con matrices: toda simétrica $A$ es congruente a una diagonal, $P^{\mathsf T}AP=D$.

La idea: se busca un vector con $B(\mathbf v,\mathbf v)\ne0$, se separa su recta y se continúa con lo que es $B$-perpendicular a él.

**Demostración · [Teorema 10.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-diagonalizar).** Inducción sobre $n$; con $n=1$ cualquier base sirve. Si $B(\mathbf v,\mathbf v)=0$ para todo $\mathbf v$, la identidad $B(\mathbf u,\mathbf v)=\tfrac12\bigl(B(\mathbf u+\mathbf v,\mathbf u+\mathbf v)-B(\mathbf u,\mathbf u)-B(\mathbf v,\mathbf v)\bigr)$ (que usa la simetría) da $B=0$, y toda base es buena. Si no, hay $\mathbf v_1$ con $B(\mathbf v_1,\mathbf v_1)\ne0$. Sea $W=\{\mathbf w:B(\mathbf v_1,\mathbf w)=0\}$, el núcleo de un funcional no nulo ($\mathbf w\mapsto B(\mathbf v_1,\mathbf w)$), de dimensión $n-1$ ([Definición 1.20](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html#c01-hiperplano)). Como $\mathbf v_1\notin W$, $V=\operatorname{gen}\{\mathbf v_1\}\oplus W$. La restricción de $B$ a $W$ es simétrica; por hipótesis de inducción $W$ tiene una base $\mathbf v_2,\dots,\mathbf v_n$ de vectores dos a dos $B$-perpendiculares; y cada uno lo es de $\mathbf v_1$ por estar en $W$. $\blacksquare$

∎

En la práctica se hace con **completar cuadrados** (*completing the square*), el método de Lagrange (*Lagrange's method*): se escoge una variable con coeficiente cuadrático no nulo, se agrupan todos los términos donde aparece en un cuadrado perfecto y se sigue con lo que queda. Es la eliminación gaussiana, aplicada igual a filas y a columnas.

**Ejemplo 10.9** (completar cuadrados con la forma de referencia). Con $q(x,y,z)=x^2+4xy+y^2-z^2$: $x^2+4xy=(x+2y)^2-4y^2$, así que $q=(x+2y)^2-3y^2-z^2$. Con $y_1=x+2y$, $y_2=y$, $y_3=z$ (o sea $x=y_1-2y_2$) la forma es $y_1^2-3y_2^2-y_3^2$, y la base es $P=\begin{pmatrix}1&-2&0\\0&1&0\\0&0&1\end{pmatrix}$: $P^{\mathsf T}AP=\operatorname{diag}(1,-3,-1)$ para $A=\begin{pmatrix}1&2&0\\2&1&0\\0&0&-1\end{pmatrix}$. Si no hay ningún término cuadrático, como en $2xy$, se sustituye $x=u+v$, $y=u-v$ para obtener $2u^2-2v^2$.

**Ejemplo 10.10** (el algoritmo sobre una matriz de 3×3). Con $H=\begin{pmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{pmatrix}$: el pivote es $2$; la fila 2 más $\tfrac12$ de la fila 1 (y lo mismo en las columnas) deja $\begin{pmatrix}2&0&0\\0&\tfrac32&-1\\0&-1&2\end{pmatrix}$. El nuevo pivote es $\tfrac32$; la fila 3 más $\tfrac23$ de la fila 2 deja $\operatorname{diag}\bigl(2,\tfrac32,\tfrac43\bigr)$. Son los pivotes de siempre, y todos positivos.

*Diagrama: **El algoritmo de Lagrange.** Si el pivote es no nulo: se elimina por filas y columnas a la vez. Si es nulo y otro elemento diagonal no: se intercambia. Si toda la diagonal es nula pero hay una entrada $a_{ij}\neq0$: se suma la variable $j$ a la $i$ y aparece un cuadrado. Al terminar, la matriz es diagonal.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-5))

Una observación que anuncia lo que sigue. Los autovalores de la misma $A$ son $3,-1,-1$ (el teorema espectral), mientras que la diagonal de arriba es $1,-3,-1$. Los números son distintos, porque la base no es la misma, pero en los dos casos hay **un positivo y dos negativos**.

> **Laboratorio interactivo: Completar cuadrados: diagonaliza una forma de dos o tres variables paso a paso y mira la matriz quedar diagonal por congruencia**
>
> Elige o escribe una forma simétrica y avanza un paso a la vez. En cada paso se aplica una operación a filas y columnas, se muestra la matriz como un mapa de colores y se acumula la matriz $P$ del cambio de base. Al final comprueba $P^{\mathsf T}AP=D$ y escribe la forma como suma de cuadrados.
>
> Cada paso resta un múltiplo de una fila de otra y hace lo mismo con las columnas (o intercambia variables). Mira cómo se apagan las entradas fuera de la diagonal.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-lab-3

## La ley de inercia de Sylvester, con demostración

Dos bases distintas dan dos diagonales distintas. ¿Hay algo de ellas que no cambie? Sí: la **ley de inercia de Sylvester** (*Sylvester's law of inertia*), lo más importante del capítulo.

**Teorema 10.11** (ley de inercia de Sylvester). Sea $B$ una forma bilineal simétrica real. Si en una base $B$ tiene matriz diagonal con $p$ entradas positivas, $q$ negativas y $z$ nulas, y en otra con $p'$, $q'$, $z'$, entonces $p=p'$, $q=q'$ y $z=z'$.

La idea: si hubiera más positivos en una base que en otra, el subespacio de los positivos de la primera y el de los no positivos de la segunda se cortarían en un vector que sería a la vez estrictamente positivo y no positivo.

**Demostración · [Teorema 10.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-sylvester).** Sean $\mathbf v_1,\dots,\mathbf v_n$ y $\mathbf w_1,\dots,\mathbf w_n$ las dos bases ($B$-perpendiculares), cada una ordenada con los positivos primero, luego los negativos y al final los nulos. Supón $p>p'$ y sea $V_+=\operatorname{gen}\{\mathbf v_1,\dots,\mathbf v_p\}$ (los vectores con $B(\mathbf v_i,\mathbf v_i)>0$) y $W_{\le}=\operatorname{gen}\{\mathbf w_{p'+1},\dots,\mathbf w_n\}$ (los $\mathbf w_j$ con $B(\mathbf w_j,\mathbf w_j)\le0$). Si $\mathbf v=\sum_{i\le p}c_i\mathbf v_i\ne\mathbf 0$ en $V_+$, entonces $B(\mathbf v,\mathbf v)=\sum c_i^2B(\mathbf v_i,\mathbf v_i)>0$. Si $\mathbf w=\sum_{j>p'}d_j\mathbf w_j\in W_\le$, $B(\mathbf w,\mathbf w)=\sum d_j^2B(\mathbf w_j,\mathbf w_j)\le0$. Por la fórmula de Grassmann ([capítulo 7 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html)), $\dim(V_+\cap W_\le)\ge p+(n-p')-n=p-p'>0$: existe $\mathbf u\ne\mathbf 0$ en la intersección, con $B(\mathbf u,\mathbf u)>0$ y $\le0$ a la vez. Contradicción, así que $p\le p'$; por simetría, $p=p'$. Aplicando esto a $-B$ (que intercambia positivos y negativos) se obtiene $q=q'$, y $z=n-p-q=z'$. $\blacksquare$

∎

**Ejemplo 10.12** (la misma forma con dos bases). Con $q=x^2+4xy+y^2-z^2$: la base de completar cuadrados da $\operatorname{diag}(1,-3,-1)$ y la de autovectores ortonormales da $\operatorname{diag}(3,-1,-1)$. Los números cambian ($1$ y $3$, $-3$ y $-1$), pero los signos son $(+,-,-)$ en ambas. Cualquier otra base diagonal tendrá exactamente un positivo y dos negativos.

*Diagrama: **Dos bases, los mismos signos.** A la izquierda, la diagonal por completar cuadrados; a la derecha, la de autovalores. Los valores difieren, y las barras hacia arriba (positivas) y hacia abajo (negativas) se cuentan igual: uno y dos.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-6))

> **Laboratorio interactivo: Sylvester: diagonaliza la misma forma con dos bases distintas y mira que los números cambian pero no la cantidad de positivos, negativos y ceros**
>
> Elige una forma de tres variables. El laboratorio la diagonaliza de tres maneras (completar cuadrados empezando por $x$, empezando por $z$, y con autovalores) y muestra las tres diagonales y el recuento de signos, que coincide.
>
> La misma forma, tres bases distintas: las alturas (los números) cambian; cuántas barras hay hacia arriba, hacia abajo y en cero, no.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-lab-4

## Rango y signatura

**Definición 10.13** (inercia, rango y signatura). La **inercia** (*inertia*) de una forma simétrica real es la terna $(p,q,z)$ de Sylvester: cantidad de entradas positivas, negativas y nulas de cualquier diagonalización. El **rango** es $r=p+q$ y la **signatura** (*signature*) es $s=p-q$. Algunos libros llaman «signatura» al par $(p,q)$; aquí es la diferencia.

**Proposición 10.14** (rango y clasificación). $r=p+q$ es el rango de cualquier matriz de $B$, y $z=n-r$ es la dimensión de su núcleo (los $\mathbf v$ con $B(\mathbf v,\mathbf w)=0$ para todo $\mathbf w$). Dos simétricas reales son congruentes si y solo si tienen el mismo rango y la misma signatura, es decir, la misma inercia. Para formas bilineales simétricas complejas solo importa el rango.

**Demostración · [Proposición 10.14](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-rango).** En una base diagonalizante, la matriz es $\operatorname{diag}(d_1,\dots,d_n)$ con $p+q$ entradas no nulas, y el rango de una congruencia no cambia ([Proposición 10.7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-invariantes)). Si dos simétricas tienen la misma inercia, cada una es congruente a $D=\operatorname{diag}(\pm d_i)$ y reescalando la base ($\mathbf v_i\mapsto\mathbf v_i/\sqrt{\lvert d_i\rvert}$) a $\operatorname{diag}(1,\dots,1,-1,\dots,-1,0,\dots,0)$, la misma para las dos; luego son congruentes entre sí. El recíproco es [Teorema 10.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-sylvester). Sobre $\mathbb C$ se reescala con $1/\sqrt{d_i}$ complejo y todos los signos se vuelven $+1$. $\blacksquare$

∎

Hay un atajo para contar: la eliminación gaussiana simétrica, la de la factorización LU (*lower-upper*, triangular inferior por superior) del [capítulo 3 de Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html). Si no hace falta intercambiar nada, $A=LDL^{\mathsf T}$ con $L$ triangular de unos, que es una congruencia ($P=L^{-\mathsf T}$), y los signos de los pivotes dan la inercia.

**Ejemplo 10.15** (los pivotes cuentan los signos). La silla $\begin{pmatrix}1&2\\2&1\end{pmatrix}$ tiene pivotes $1$ y $1-4=-3$: inercia $(1,1,0)$, rango $2$, signatura $0$ (indefinida, *indefinite*). La matriz $H=\begin{pmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{pmatrix}$ tiene pivotes $2$, $\tfrac32$, $\tfrac43$: inercia $(3,0,0)$, rango $3$, signatura $3$ (definida positiva, *positive definite*). Y la forma $x^2+4xy+y^2-z^2$ da $(1,2,0)$, rango $3$ y signatura $-1$.

*Diagrama: **Signos, rango y signatura.** De la inercia $(p,q,z)$ salen $r=p+q$ y $s=p-q$. Con $z=0$ y $q=0$ la forma es definida positiva; con $z>0$ y $q=0$, semidefinida; con $p>0$ y $q>0$, indefinida. El criterio de los menores y la clasificación completa están en el [capítulo 11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-7))

> **Laboratorio interactivo: Rango y signatura al instante: escribe una matriz simétrica y mira los pivotes de la eliminación simétrica dar su rango y su signatura**
>
> Escribe una simétrica de hasta $4\times4$. El laboratorio aplica la eliminación por congruencia y muestra los pivotes, la inercia $(p,q,z)$, el rango y la signatura, y los compara con los signos de los autovalores calculados aparte.
>
> Escribe una matriz simétrica. Cada pivote de la eliminación simétrica es una ficha: verde si es positivo, anaranjada si es negativo y gris si es cero; el rango es la cantidad de fichas de color.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-lab-5

## Formas hermíticas y su diagonalización

En $\mathbb C^n$ la bilinealidad fracasa para medir longitudes: $B(i\mathbf v,i\mathbf v)=-B(\mathbf v,\mathbf v)$ y la «longitud al cuadrado» saldría negativa. Se arregla conjugando el segundo argumento, como en el producto interno ([Definición 7.10](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html#c07-hermitico)).

**Definición 10.16** (forma hermítica). Una **forma hermítica** (*Hermitian form*) sobre un espacio complejo es una función $H\colon V\times V\to\mathbb C$ lineal en el primer argumento, conjugado-lineal en el segundo (*sesquilineal*) y con $H(\mathbf v,\mathbf u)=\overline{H(\mathbf u,\mathbf v)}$. Su matriz se escribe $A=(H(\mathbf v_j,\mathbf v_i))_{ij}$ (los índices van invertidos a propósito: así $H(\mathbf u,\mathbf v)=[\mathbf v]^*A[\mathbf u]$ coincide con la convención $\langle\mathbf x,\mathbf y\rangle=\mathbf y^*\mathbf x$ del [capítulo 7](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html), con el segundo argumento conjugado); cumple $A=A^*$ (es hermítica) y $H(\mathbf v,\mathbf v)=[\mathbf v]^*A[\mathbf v]$ es siempre un número real. Al cambiar de base, $A\mapsto P^*AP$, y las matrices relacionadas así se llaman **congruentes** también en el caso complejo.

El argumento de diagonalización sirve igual: la identidad de polarización, ahora con cuatro términos, muestra que si $H(\mathbf v,\mathbf v)=0$ para todo $\mathbf v$ entonces $H=0$, y el resto de la demostración de [Teorema 10.8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-diagonalizar) no cambia. El resultado es que **toda forma hermítica tiene una base en que su matriz es diagonal y real**, y la ley de Sylvester vale con la misma demostración (los coeficientes son $\lvert c_i\rvert^2d_i$). La inercia $(p,q,z)$ de una hermítica se define y se conserva igual.

**Ejemplo 10.17** (una hermítica semidefinida). $A=\begin{pmatrix}1&i\\-i&1\end{pmatrix}$ es hermítica, con $H(\mathbf x,\mathbf x)=\mathbf x^*A\mathbf x=\lvert x_1\rvert^2+\lvert x_2\rvert^2+i\,\overline{x_1}x_2-i\,\overline{x_2}x_1=\lvert x_1+i\,x_2\rvert^2\ge0$. Con $y_1=x_1+ix_2$ y $y_2=x_2$ queda $\lvert y_1\rvert^2+0\cdot\lvert y_2\rvert^2$: inercia $(1,0,1)$, rango $1$. Sus autovalores son $2$ y $0$; con una $P$ no unitaria los números cambiarían, pero no la inercia.

*Diagrama: **Real y compleja lado a lado.** Bilineal simétrica y hermítica: cómo se escribe la forma, cómo es su matriz, cómo cambia con la base y qué se conserva (rango e inercia en ambas).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-8))

*Diagrama: **Quién fue quién.** De Lagrange (1759) a la relatividad: completar cuadrados, la ley de Sylvester (1852), las formas de Hermite (1855) y la métrica de Minkowski (1908).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#10-diagrama-9))

> **En la práctica.** **El espacio-tiempo de la relatividad especial.** La distancia que conservan los observadores en la relatividad especial no es la euclidiana sino la forma $\eta(\mathbf x,\mathbf x)=c^2t^2-x^2-y^2-z^2$, la métrica de Minkowski (1908), que en $\mathbb R^4$ tiene inercia $(1,3,0)$ y signatura $-2$. Por la ley de Sylvester ningún cambio de base la convierte en la suma de cuatro cuadrados, y la diferencia entre intervalos de tipo tiempo y de tipo espacio es la que da el signo de $\eta(\mathbf x,\mathbf x)$ para cualquier observador. Las transformaciones de Lorentz son las matrices $\Lambda$ con $\Lambda^{\mathsf T}\eta\Lambda=\eta$, es decir, los cambios de base que conservan $\eta$.

### Práctica (en la terminal): La inercia no cambia con la base

Vas a comprobar con NumPy que, al cambiar de base con matrices $P$ al azar, los autovalores de $P^{\mathsf T}AP$ cambian pero la cantidad de positivos y negativos no, y que con $P^{-1}AP$ pasa lo contrario. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan la carpeta `algebra-lineal-avanzada`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal-avanzada
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal-avanzada
source .venv/bin/activate
```

1. Guarda este programa como `inercia.py` dentro de la carpeta.

```
"""Ley de inercia de Sylvester con NumPy.

Uso: python inercia.py
"""
import numpy as np

np.set_printoptions(precision=3, suppress=True)
rng = np.random.default_rng(2026)

A = np.array([[1, 2, 0], [2, 1, 0], [0, 0, -1]], dtype=float)  # x^2 + 4xy + y^2 - z^2

def inercia(M, tol=1e-9):
    """(positivos, negativos, nulos) según los autovalores de la simétrica M."""
    w = np.linalg.eigvalsh(M)
    return int((w > tol).sum()), int((w < -tol).sum()), int((abs(w) <= tol).sum())

print("A: autovalores", np.linalg.eigvalsh(A), "inercia", inercia(A))
for k in range(4):
    P = rng.integers(-3, 4, size=(3, 3)).astype(float)
    while abs(np.linalg.det(P)) < 0.5:  # que P sea invertible
        P = rng.integers(-3, 4, size=(3, 3)).astype(float)
    C = P.T @ A @ P  # congruencia
    S = np.linalg.inv(P) @ A @ P  # semejanza
    print(f"\nP{k + 1}: det = {np.linalg.det(P):.0f}")
    print("  P^T A P: autovalores", np.linalg.eigvalsh(C), "inercia", inercia(C))
    print("  P^-1 A P: autovalores", np.sort(np.linalg.eigvals(S).real))
```

2. Córrelo:

```
# Windows
python inercia.py

# macOS y Linux
python3 inercia.py
```

En esta máquina, la salida fue (los números de $P$ salen del generador aleatorio con semilla `2026`, así que en otra versión de NumPy pueden cambiar):

```
A: autovalores [-1. -1.  3.] inercia (1, 2, 0)

P1: det = 12
  P^T A P: autovalores [-8.583 -1.478 34.061] inercia (1, 2, 0)
  P^-1 A P: autovalores [-1. -1.  3.]

P2: det = 11
  P^T A P: autovalores [-7.08  -0.967 53.047] inercia (1, 2, 0)
  P^-1 A P: autovalores [-1. -1.  3.]

P3: det = -2
  P^T A P: autovalores [-34.088  -4.      0.088] inercia (1, 2, 0)
  P^-1 A P: autovalores [-1. -1.  3.]

P4: det = -7
  P^T A P: autovalores [-12.306  -0.791  15.097] inercia (1, 2, 0)
  P^-1 A P: autovalores [-1. -1.  3.]
```

**Qué observar:** los autovalores de $P^{\mathsf T}AP$ cambian con cada $P$ (de $-8{,}583$ a $-34{,}088$), pero siempre hay un positivo y dos negativos, la inercia $(1,2,0)$ de $A$: es la ley de Sylvester. En cambio los autovalores de $P^{-1}AP$ son siempre $3,-1,-1$, los de $A$: la semejanza conserva los autovalores y la congruencia, los signos. Con $P_3$ aparece un autovalor casi nulo ($0{,}088$), pero sigue siendo positivo: como $P_3$ es invertible, el rango no baja.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Escribe la matriz en la base canónica de $B(\mathbf u,\mathbf v)=u_1v_1+2u_1v_2-u_2v_1+3u_2v_2$ y su parte simétrica y su parte antisimétrica.

**Pista.** La entrada $(i,j)$ es el coeficiente de $u_iv_j$. La parte simétrica es $\tfrac12(G+G^{\mathsf T})$.

**Solución.** $G=\begin{pmatrix}1&2\\-1&3\end{pmatrix}$. Parte simétrica: $\begin{pmatrix}1&\tfrac12\\\tfrac12&3\end{pmatrix}$; antisimétrica: $\begin{pmatrix}0&\tfrac32\\-\tfrac32&0\end{pmatrix}$. La suma devuelve $G$.

**Ejercicio 10.2** ★☆☆. Halla la matriz del producto punto de $\mathbb R^2$ en la base $\{(1,1),(1,-1)\}$.

**Pista.** Calcula $\mathbf v_i\cdot\mathbf v_j$ para los cuatro pares, o $P^{\mathsf T}IP$.

**Solución.** $(1,1)\cdot(1,1)=2$, $(1,1)\cdot(1,-1)=0$, $(1,-1)\cdot(1,-1)=2$: la matriz es $\begin{pmatrix}2&0\\0&2\end{pmatrix}$. La base es ortogonal, pero no ortonormal.

**Ejercicio 10.3** ★★☆. Completa cuadrados en $q=x^2+2xy+3y^2+2yz+z^2$, da la base $P$ y la inercia.

**Pista.** Agrupa los términos con $x$, luego los que quedan con $y$.

**Solución.** $q=(x+y)^2+2y^2+2yz+z^2=(x+y)^2+2\bigl(y+\tfrac z2\bigr)^2+\tfrac12z^2$. Con $y_1=x+y$, $y_2=y+\tfrac z2$, $y_3=z$ queda $y_1^2+2y_2^2+\tfrac12y_3^2$: inercia $(3,0,0)$, definida positiva, rango $3$.

**Ejercicio 10.4** ★★☆. Diagonaliza $q=xy+yz$ en $\mathbb R^3$ y da su inercia.

**Pista.** Ninguna variable tiene cuadrado. Escribe $q=y(x+z)$ y usa $ab=\tfrac14\bigl((a+b)^2-(a-b)^2\bigr)$.

**Solución.** Con $a=y$ y $b=x+z$: $q=\tfrac14(y+x+z)^2-\tfrac14(y-x-z)^2$. Hay dos cuadrados independientes (uno positivo, uno negativo) y la tercera variable no aparece: inercia $(1,1,1)$, rango $2$, signatura $0$. Los autovalores de su matriz son $\tfrac{\sqrt2}2,\ -\tfrac{\sqrt2}2,\ 0$.

**Ejercicio 10.5** ★★☆. Prueba que $I_2$ y $\operatorname{diag}(1,4)$ son congruentes pero no semejantes.

**Pista.** Busca una $P$ diagonal. Para la semejanza, compara los autovalores.

**Solución.** Con $P=\operatorname{diag}(1,2)$: $P^{\mathsf T}IP=\operatorname{diag}(1,4)$. No son semejantes: los autovalores de $I_2$ son $1,1$ y los de $\operatorname{diag}(1,4)$ son $1,4$ (y $P^{-1}I_2P=I_2$ para todo $P$, así que $I_2$ solo es semejante a sí misma).

**Ejercicio 10.6** ★★☆. ¿Son congruentes $\begin{pmatrix}1&0\\0&-1\end{pmatrix}$ y $\begin{pmatrix}0&1\\1&0\end{pmatrix}$? ¿Y la primera con $I_2$?

**Pista.** Compara la inercia. Para la primera pareja, busca $\mathbf p_1,\mathbf p_2$ con $B(\mathbf p_i,\mathbf p_i)=0$ y $B(\mathbf p_1,\mathbf p_2)=1$.

**Solución.** La segunda tiene autovalores $1$ y $-1$: inercia $(1,1,0)$, igual que la primera; son congruentes. Con $\mathbf p_1=(1,1)$ y $\mathbf p_2=(\tfrac12,-\tfrac12)$: $B(\mathbf p_1,\mathbf p_1)=1-1=0$, $B(\mathbf p_2,\mathbf p_2)=\tfrac14-\tfrac14=0$, $B(\mathbf p_1,\mathbf p_2)=\tfrac12+\tfrac12=1$, es decir, $P=\begin{pmatrix}1&\tfrac12\\1&-\tfrac12\end{pmatrix}$. Con $I_2$ (inercia $(2,0,0)$) no son congruentes, por [Teorema 10.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-sylvester).

**Ejercicio 10.7** ★★★. Sea $B$ simétrica real con $p$ positivos en una diagonalización. Prueba que si $W$ es un subespacio con $B(\mathbf w,\mathbf w)>0$ para todo $\mathbf w\neq\mathbf 0$ de $W$, entonces $\dim W\le p$.

**Pista.** Si $\dim W>p$, corta $W$ con el subespacio generado por los vectores no positivos de una base diagonalizante, de dimensión $n-p$.

**Solución.** Sea $N=\operatorname{gen}\{\mathbf w_{p+1},\dots,\mathbf w_n\}$ con $B(\mathbf w,\mathbf w)\le0$ para todo $\mathbf w\in N$ (como en la demostración de [Teorema 10.11](https://aaramirez.github.io/mate-algebra-lineal-avanzada/10-formas-bilineales.html#c10-sylvester)). Si $\dim W>p$, entonces $\dim(W\cap N)\ge\dim W+(n-p)-n>0$ y hay $\mathbf u\ne\mathbf 0$ en $W\cap N$ con $B(\mathbf u,\mathbf u)>0$ y $\le0$: absurdo. Luego $\dim W\le p$.

**Ejercicio 10.8** ★★★. Diagonaliza por congruencia la matriz hermítica $A=\begin{pmatrix}1&i\\-i&0\end{pmatrix}$ y da su inercia.

**Pista.** $H(\mathbf x,\mathbf x)=\mathbf x^*A\mathbf x=\lvert x_1\rvert^2+i\,\overline{x_1}x_2-i\,\overline{x_2}x_1$. Completa el módulo al cuadrado de $x_1+ix_2$.

**Solución.** $\lvert x_1+ix_2\rvert^2=\lvert x_1\rvert^2+\lvert x_2\rvert^2+i\,\overline{x_1}x_2-i\,\overline{x_2}x_1$, así que $H(\mathbf x,\mathbf x)=\lvert x_1+ix_2\rvert^2-\lvert x_2\rvert^2$. Con $y_1=x_1+ix_2$, $y_2=x_2$ (o sea $x_1=y_1-iy_2$, $P=\begin{pmatrix}1&-i\\0&1\end{pmatrix}$) se obtiene $P^*AP=\operatorname{diag}(1,-1)$: inercia $(1,1,0)$. Se confirma con el determinante: $0\cdot1-i\cdot(-i)=-1<0$, un positivo y un negativo.

## Con la IA

### Prompt para la IA: Revisar mi diagonalización

```
Te paso una matriz simétrica de $3\times3$ y la diagonal que obtuve completando cuadrados, junto con la $P$. No me des la respuesta: comprueba que $P^{\mathsf T}AP$ da mi diagonal, dime qué inercia sale y si mi $P$ es invertible, y dime en qué paso del método de Lagrange se rompería si un pivote fuera cero.
```

### Prompt para la IA: Congruente o semejante

```
Dame seis parejas de matrices simétricas $2\times2$. Para cada una te digo si son congruentes, semejantes, las dos cosas o ninguna, y tú me pides que justifique con la inercia y los autovalores antes de corregirme.
```

## La idea clave

Una forma bilineal tiene una matriz en cada base, y al cambiar de base esa matriz cambia por congruencia, $P^{\mathsf T}AP$, no por semejanza. Se puede diagonalizar completando cuadrados, y aunque la diagonal depende de la base, el número de positivos, negativos y ceros no depende: es la inercia de Sylvester, y con ella el rango y la signatura clasifican las formas simétricas reales.

## Pruébate

### Pruébate

- **¿Cómo se calcula $B(\mathbf u,\mathbf v)$ con la matriz de $B$ en una base?**
  Respuesta: Como $[\mathbf u]^{\mathsf T}[B][\mathbf v]$: coordenadas de $\mathbf u$ en fila, matriz y coordenadas de $\mathbf v$ en columna.
- **Si $[B]_{\mathcal B}=A$, ¿cuál es la matriz en una base nueva con matriz de cambio $P$?**
  Respuesta: $P^{\mathsf T}AP$ (congruencia); en cambio, la de un operador es $P^{-1}AP$ (semejanza).
- **¿Cuándo coinciden congruencia y semejanza?**
  Respuesta: Cuando $P$ es ortogonal, porque entonces $P^{\mathsf T}=P^{-1}$.
- **¿Qué afirma la ley de inercia de Sylvester?**
  Respuesta: Que el número de entradas positivas, negativas y nulas de una diagonalización de una forma simétrica real no depende de la base escogida.
- **¿Qué son el rango y la signatura?**
  Respuesta: $r=p+q$ y $s=p-q$, con $p$ y $q$ las cantidades de positivos y negativos; con $z=n-r$ clasifican las formas simétricas reales salvo congruencia.
- **¿Qué cambia en una forma hermítica respecto de una bilineal?**
  Respuesta: Se conjuga el segundo argumento, la matriz es hermítica y su diagonal es real; la ley de Sylvester sigue valiendo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una forma bilineal no degenerada y qué relación tiene con el isomorfismo $V\to V^*$?
   Pista: busca «nondegenerate bilinear form musical isomorphism».
2. ¿Qué es un grupo ortogonal $O(p,q)$ y cómo se relaciona con las transformaciones de Lorentz?
   Pista: busca «indefinite orthogonal group O(p,q) Lorentz group».
3. ¿Por qué la identidad de polarización divide entre $2$ y qué pasa con las formas simétricas en un cuerpo de característica $2$?
   Pista: busca «symmetric bilinear form characteristic 2 polarization».
4. El texto factoriza $A=LDL^{\mathsf T}$ «si no hace falta intercambiar nada»: ¿qué pasa con $\begin{pmatrix}0&1\\1&0\end{pmatrix}$, y qué son los pivotes de bloque $2\times2$ de la factorización de Bunch-Kaufman?
   Pista: busca «Bunch-Kaufman pivoting symmetric indefinite factorization».
5. ¿Qué son las formas simplécticas (antisimétricas no degenerables) y dónde se usan?
   Pista: busca «symplectic form Hamiltonian mechanics».

## Para saber más

### Para saber más

- [Bilinear form](https://en.wikipedia.org/wiki/Bilinear_form) · definición, matriz y cambio de base, en inglés
- [Sylvester's law of inertia](https://en.wikipedia.org/wiki/Sylvester%27s_law_of_inertia) · enunciado y demostración, en inglés
- [Congruence (matrices)](https://en.wikipedia.org/wiki/Matrix_congruence) · la relación de congruencia, en inglés
- [Minkowski space](https://en.wikipedia.org/wiki/Minkowski_space) · la forma de signatura no definida de la relatividad, en inglés
- [scipy.linalg.ldl](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.ldl.html) · la factorización LDL^{\mathsf T} de matrices simétricas, en inglés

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
