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

- Valores y vectores propios de un operador
- El polinomio característico
- Subespacios propios: multiplicidad algebraica y geométrica
- Vectores propios de valores distintos son independientes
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

- Con SymPy, `charpoly`, `eigenvects` y `diagonalize` sobre una matriz con valor propio repetido. Qué observar: diagonalizar falla cuando la multiplicidad geométrica es menor que la algebraica.

**La idea clave:** Un operador es diagonalizable cuando sus vectores propios alcanzan para formar una base.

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
