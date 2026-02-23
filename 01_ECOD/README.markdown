# <center><b> ECOD (Empirical Cumulative Distribution Outlier Detection) </b></center>

---

## <b>¿Qué es?</b>

El **ECOD** (Empirical Cumulative Distribution Outlier Detection) es un modelo de la librería **PyOD** diseñado para la **detección no supervisada de outliers** (valores atípicos) en datos multivariantes.  

A diferencia de otros métodos que requieren supuestos fuertes o entrenamiento complejo, **ECOD se basa en distribuciones empíricas acumuladas (ECDF)** para evaluar qué tan extremo es un punto con respecto a la población observada.

En esencia:
- Calcula, para cada característica, la **distribución acumulada empírica**.  
- Evalúa si un punto se encuentra en las colas de estas distribuciones (lo que indica rareza).  
- Combina estas rarezas de todas las características para asignar una **puntuación de outlier**.  

Es un algoritmo **rápido, interpretable y sin parámetros de ajuste**, lo que lo convierte en una opción eficiente para la detección de valores anómalos en datasets grandes.

### Ventajas clave
- **No paramétrico** → no asume forma de distribución específica.  
- **Escalable** → eficiente en datasets grandes, ya que depende de cálculos de orden estadístico.  
- **Interpretable** → el score refleja qué tan extremo es un punto en cada variable.  
- **Sin hiperparámetros complejos** → fácil de usar y aplicar directamente.  

### Ejemplos de preguntas que responde
- ¿Existen transacciones financieras que se alejen demasiado de los patrones normales de gasto?  
- ¿Qué registros de sensores industriales presentan valores atípicos extremos que podrían indicar fallas?  
- ¿Qué observaciones en un dataset de clientes muestran comportamientos raros comparados con el resto?  

En resumen, **ECOD detecta observaciones extremas** en un dataset de manera rápida y eficiente, proporcionando una primera capa de defensa en la **detección de anomalías y fraudes**.  

---

## <b>Formulación Matemática</b>

### Modelo Básico

El algoritmo **ECOD (Empirical Cumulative Distribution Outlier Detection)** se basa en la idea de que un valor es anómalo si se encuentra en las **colas de la distribución empírica acumulada (ECDF)** de una o varias variables.

Para un conjunto de datos con $N$ observaciones y $p$ variables:

$$
X = \{x_{i1}, x_{i2}, \dots, x_{ip}\}, \quad i = 1, 2, \dots, N
$$

donde:
- $x_{ij}$ representa el valor de la $j$-ésima variable para la $i$-ésima observación.  

### Distribución acumulada empírica

Para cada variable $j$, se construye la **función de distribución acumulada empírica (ECDF)**:

$$
\hat{F}_j(t) = \frac{1}{N} \sum_{i=1}^N \mathbf{1}(x_{ij} \leq t)
$$

donde:
- $\hat{F}_j(t)$ = proporción de valores de la variable $j$ menores o iguales a $t$.  
- $\mathbf{1}(\cdot)$ = función indicadora que vale 1 si la condición es verdadera y 0 en caso contrario.  

### Cálculo de rareza univariada

Para cada observación $i$ y variable $j$, ECOD calcula las probabilidades de cola:

$$
U_{ij} = \hat{F}_j(x_{ij})
$$

$$
V_{ij} = 1 - \hat{F}_j(x_{ij})
$$

Luego aplica transformación logarítmica:

$$
O_{ij}^{(L)} = -\log(U_{ij})
$$

$$
O_{ij}^{(R)} = -\log(V_{ij})
$$

El score univariado final por dimensión es:

$$
O_{ij} = \max(O_{ij}^{(L)}, O_{ij}^{(R)})
$$

ECOD utiliza la cola más extrema de cada variable.


### Combinación multivariada

El score global para la observación $i$ se define como:

$$
S_i = \max_{1 \le j \le d} O_{ij}
$$

Equivalentemente:

$$
S_i = \|O_i\|_\infty
$$

ECOD utiliza una agregación tipo norma infinito: 
la dimensión más extrema determina el score final.

### Interpretación de los símbolos

- $N$ → número total de observaciones en el dataset.  
- $p$ → número de variables (dimensionalidad del espacio).  
- $x_{ij}$ → valor de la observación $i$ en la variable $j$.  
- $\hat{F}_j(t)$ → función de distribución acumulada empírica para la variable $j$.  
- $U_{ij}$ → probabilidad acumulada izquierda.  
- $V_{ij}$ → probabilidad acumulada derecha.  
- $O_{ij}$ → score univariado final (cola más extrema).  
- $S_i$ → score total de outlier de la observación $i$.  

### Interpretación práctica

- Valores con **$S_i$ alto** → observaciones extremas, candidatas a ser outliers.  
- Valores con **$S_i$ bajo** → observaciones comunes, cerca del centro de las distribuciones.  

El algoritmo no hace supuestos paramétricos y depende únicamente de la **posición relativa de los puntos en las distribuciones empíricas**.

---

## <b>Supuestos del Modelo</b>

A diferencia de modelos paramétricos (como regresión lineal o Poisson), el algoritmo **ECOD** no se basa en distribuciones específicas ni en estimación de parámetros tradicionales. Por lo tanto, **no requiere supuestos estadísticos estrictos**.  
Sin embargo, existen **recomendaciones prácticas** para asegurar que el método produzca resultados confiables:

- **Escala de las variables**  
  > ECOD aplica el cálculo de rareza en cada variable por separado. Si las escalas son muy diferentes, conviene **normalizar o estandarizar** las variables antes de aplicar el algoritmo.

- **Independencia de las observaciones**  
  > Se asume que cada observación representa una entidad independiente. En datos con fuerte dependencia temporal o espacial, puede ser necesario aplicar transformaciones previas.

- **Distribución representativa de la muestra**  
  > El método se basa en distribuciones empíricas acumuladas. Si el dataset es demasiado pequeño o no representativo, las colas empíricas pueden estar mal estimadas y dar lugar a falsos outliers.

- **Ausencia de variables irrelevantes o con ruido extremo**  
  > Incluir demasiadas variables sin relación con el fenómeno puede dispersar los scores y hacer menos eficiente la detección. Es recomendable aplicar **selección o reducción de dimensionalidad** si hay muchas variables.

- **Manejo de valores faltantes**  
  > ECOD no puede calcular funciones de distribución acumulada si existen valores `NaN`. Se recomienda imputar o eliminar valores faltantes antes del ajuste.

- **Balance entre variables numéricas y categóricas**  
  > ECOD está diseñado para variables numéricas continuas. Variables categóricas deben transformarse (por ejemplo, mediante codificación ordinal o one-hot) para evitar sesgos en el cálculo de rareza.

**En resumen**:  
ECOD no requiere supuestos teóricos estrictos (como normalidad o linealidad), pero su desempeño depende de un **preprocesamiento adecuado de los datos**: escalado, manejo de faltantes y representatividad de la muestra.

---

## <b>Interpretación</b>

Una vez entrenado un modelo ECOD con PyOD, se obtienen varios valores / atributos clave que ayudan a decidir qué observaciones son outliers y cuán extremo es cada punto. A continuación se explican cada uno de ellos y cómo interpretarlos:

### Principales salidas de ECOD

Después de hacer `model.fit(X)` y luego `model.decision_function(X)` y `model.predict(X)`, los resultados principales son:

- **anomaly_scores** (o “raw outlier score”): puntuaciones que indican qué tan raro es cada punto. Cuanto más alto sea el score, más probable que sea un outlier. :contentReference[oaicite:0]{index=0}  
- **labels_** (o `predict(X)`): etiquetas binarias para cada observación:  
  - 0 → inlier (observación normal)  
  - 1 → outlier (observación atípica) :contentReference[oaicite:1]{index=1}  
- **(Opcional) Outlier threshold**: límite usado para decidir qué puntuaciones de `anomaly_scores` se consideran outliers, según método interno o parámetro externo, si lo hay. Permite controlar la sensibilidad. ECOD es “parameter-free” en cuanto a muchos hiperparámetros, pero el umbral para etiquetar puede ajustarse. :contentReference[oaicite:2]{index=2}  

### ¿Qué significan esos resultados?

- Una **observación con `label_ = 1`** es aquella cuyo puntaje de rareza es lo bastante alto como para estar en las colas de una o varias distribuciones de las variables.  
- El **score de outlier** muestra cuán extrema es la observación:  
  - Si muchas variables tienen valores extremos (colas) → score muy alto.  
  - Si solo una variable es ligeramente extrema → score moderado.  
- Las puntuaciones permiten ordenar las observaciones de más normales a más atípicas, lo cual es útil para examinar pocas observaciones “extremas” primero, o para establecer umbrales según el porcentaje de rechazo deseado.

### Interpretaciones prácticas adicionales

- Si se visualiza un histograma o distribución de `anomaly_scores`, muchas veces los inliers se agrupan en valores bajos, y los outliers “saltan” con scores altos. Esto ayuda a ver si hay separación clara o si los outliers son sutiles.  
- Ver cómo se comportan los valores extremos en cada variable permite entender *por qué* un punto fue marcado como outlier (ECOD es interpretable: devuelve rareza univariada implicada). :contentReference[oaicite:3]{index=3}  
- Sensibilidad: si el porcentaje de outliers marcado es demasiado alto, podrías tener falsos positivos; si es muy bajo, podrías perder casos reales. Ajustar umbral o revisar scores manualmente.

### Limitaciones en la interpretación

- El hecho de que un punto tenga un score alto no garantiza que sea “un error” o algo incorrecto; puede ser simplemente raro (pero válido). Es importante corroborar con contexto o experticia.  
- En datasets con muchas dimensiones (altas variables), como la agregación es tipo máximo, un valor extremadamente raro en una sola dimensión domina el score total, incluso si las demás variables son normales.
 
- Si los datos tienen mucho ruido o errores de medición, los scores pueden capturar ruido como “rareza”, lo que no necesariamente implica valor anómalo.

### Tabla de resumen

| Elemento               | Qué representa                                                                                                |
|------------------------|----------------------------------------------------------------------------------------------------------------|
| `anomaly_scores[i]`    | Qué tan raro es la observación $i$ comparada con el resto (scores más altos → más extremo)                  |
| `labels_[i]`           | Decisión binaria: 0 (inlier) o 1 (outlier) según el umbral definido                                            |
| Umbral de outlier      | Límite de score para clasificar como outlier; puede ser automático interno o ajustado por el usuario         |
| Separación visual      | Verificaciones con histogramas o gráficos ayudan a ver si outliers están claramente separados o mezclados       |
| Interpretación univariada | Saber qué variables contribuyen más al score de rareza, para entender el porqué de cada outlier               |

---

## <b>Implementación en `pyod`</b>

```python
from pyod.models.ecod import ECOD

model = ECOD(
    contamination=0.1,
    n_jobs=1
)

model.fit(X_train)

# Después de entrenar, puedes usar:
scores_train = model.decision_scores_
scores_test = model.decision_function(X_test)
labels_train = model.labels_
labels_test = model.predict(X_test)  
```
---

## <b>Parámetros Cruciales</b>

A continuación, se explican los **hiperparámetros más relevantes de ECOD** que impactan directamente en la detección de outliers.

### **contamination — Proporción de outliers esperada**

Define la fracción de anomalías que el algoritmo **asume que existen en los datos**.

- Valor: `float` en el rango $(0, 0.5]$  
- Default: `0.1` (10% de los datos se consideran outliers)  

**Interpretación:**  
- Si se establece un valor alto (ej. `0.3`), el modelo etiquetará más observaciones como anomalías.  
- Si se establece bajo (ej. `0.01`), será más estricto y reportará menos outliers.  

> Este parámetro **no afecta el cálculo de los puntajes de anomalía**, solo determina el **umbral de corte** entre inliers y outliers.

### **n_jobs — Paralelización**

Controla el número de núcleos de CPU utilizados para ejecutar las operaciones de entrenamiento y predicción.

- Valor: `int`  
  - `1` → ejecución en un solo núcleo (default).  
  - `-1` → usa **todos los núcleos disponibles**.  

**Interpretación:**  
- No cambia los resultados del modelo, pero puede **acelerar** el entrenamiento y predicción en datasets grandes.  
- En datasets pequeños, no tiene un impacto significativo.  

### Resumen gráfico mental

| Parámetro        | Afecta...                           | Cuándo ajustarlo                                    |
|------------------|-------------------------------------|-----------------------------------------------------|
| `contamination`  | El **umbral de corte** para anomalías | Si tienes una idea clara de la proporción real de outliers en tus datos |
| `n_jobs`         | **Velocidad de cómputo**             | Cuando trabajas con grandes volúmenes de datos y deseas paralelización |

### En resumen

- **`contamination`** define la severidad con la que el modelo etiqueta outliers.  
- **`n_jobs`** mejora la eficiencia computacional, sin afectar la calidad de la detección.  
- El corazón de ECOD está en medir **qué tan “extremo” es cada punto respecto a las distribuciones empíricas de las variables**.

---

## Validaciones Numéricas Internas

Cuando llamas al método `.fit()` de **ECOD**, el algoritmo realiza lo siguiente:

1. **Cálculo de funciones de distribución acumulada empírica (ECDF):**  
   - Para cada característica, se calcula su distribución acumulada.  
   - Cada punto se evalúa según cuán extremo es en esa distribución.  

2. **Agregación de puntajes:**  
   - Los puntajes de cada dimensión se combinan para obtener un **puntaje de anomalía global**.  

3. **Determinación del umbral:**  
   - Usando el valor de `contamination`, se fija un punto de corte en los puntajes de anomalía.  
   - Todo lo que queda por encima de ese umbral se etiqueta como outlier.  

---

## <b>Casos de uso</b>

El modelo **ECOD (Empirical Cumulative Distribution Outlier Detection)** es una técnica moderna para la **detección de anomalías no supervisada**, basada en distribuciones empíricas acumuladas. Aunque existen métodos más complejos como Isolation Forest, LOF o Autoencoders, ECOD es especialmente útil en escenarios donde se busca **simplicidad, eficiencia y buena performance sin hiperparámetros complicados**.

### Exploración inicial de datos

- Ideal cuando necesitas **detectar rápidamente valores atípicos** en datasets tabulares.  
- Útil como primer filtro antes de aplicar modelos más sofisticados.  

> Se recomienda en la etapa de **data profiling** en proyectos de ciencia de datos.

### Detección de anomalías multivariadas

- Evalúa los datos en cada dimensión mediante distribuciones acumuladas.  
- Detecta observaciones que sean extremadamente raras en al menos una dimensión (No modela dependencia conjunta entre variables).


> Funciona bien en datasets de **alta dimensionalidad** sin necesidad de ajuste complejo.

### Casos con poca información previa

- No requiere supuestos fuertes ni ajuste de hiperparámetros.  
- Es robusto cuando **no se conoce de antemano la proporción real de anomalías**.  

> Muy útil en **problemas exploratorios** o en dominios poco estudiados.

### Aplicaciones prácticas comunes

- **Fraude en transacciones financieras**: identifica operaciones atípicas respecto al historial.  
- **Control de calidad industrial**: detección de piezas defectuosas por valores fuera de rango.  
- **Seguridad informática**: identificación de patrones inusuales en registros de acceso o tráfico de red.  
- **Salud y biomedicina**: señalamiento de pacientes con resultados clínicos anormales.  

### ¿Cuándo *NO* usar ECOD?

- Cuando se requiere **explicabilidad detallada** sobre *por qué* un punto es anómalo → modelos basados en árboles (Isolation Forest) son más interpretables.  
- Si el dataset es **masivo y en streaming**, donde métodos como **HBOS o modelos online** pueden ser más escalables.  
- Cuando el dominio exige un **umbral de decisión adaptativo dinámico** (ej. entornos de ciberseguridad en tiempo real).  

### Conclusión

> ECOD es una excelente opción para la **detección de outliers rápida, eficiente y sin ajustes complejos**, ideal para análisis exploratorio y escenarios con datos tabulares de múltiples dimensiones. Se recomienda como **baseline sólido** antes de aplicar modelos más sofisticados.

---

## <b>Profundización matemática</b>

En esta sección detallamos el **fundamento matemático detrás del modelo ECOD (Empirical Cumulative Distribution Outlier Detection)**, que va más allá de la explicación básica de percentiles y scores, mostrando cómo se construye su mecanismo de detección de anomalías.

### 1. Idea central del modelo

ECOD se basa en el principio de que, para cada variable $X_j$, se pueden estimar **funciones de distribución acumulada empírica (ECDF)**:

$$
\hat{F}_j(x) = \frac{1}{n} \sum_{i=1}^{n} \mathbf{1}(x_{ij} \leq x)
$$

donde:

- $n$ → número de observaciones  
- $x_{ij}$ → valor de la variable $j$ en la observación $i$  
- $\mathbf{1}(\cdot)$ → función indicadora (vale 1 si la condición se cumple, 0 en caso contrario)  

Esta función mapea cada dato al **percentil acumulado** en su distribución marginal.

### 2. Score univariado por característica

Para cada punto $x_{ij}$ se calculan las probabilidades de cola:

Cola izquierda:

$$
U_{ij} = \hat{F}_j(x_{ij})
$$

Cola derecha:

$$
V_{ij} = 1 - \hat{F}_j(x_{ij})
$$

Luego se aplican transformaciones logarítmicas:

$$
O_{ij}^{(L)} = -\log(U_{ij})
$$

$$
O_{ij}^{(R)} = -\log(V_{ij})
$$

Finalmente, el score univariado por dimensión es:

$$
O_{ij} = \max \left( O_{ij}^{(L)}, O_{ij}^{(R)} \right)
$$

> Este valor representa la extremidad más severa del punto en esa dimensión.

### 3. Agregación final en ECOD

Sea:

Score por dimensión:

$$
O_{ij} = \max(O_{ij}^{(L)}, O_{ij}^{(R)})
$$

Score global:

$$
S_i = \max_{1 \le j \le d} O_{ij}
$$

Por lo tanto, ECOD implementa una agregación tipo norma infinito:

$$
S_i = \|O_i\|_\infty
$$


### 4. Ranking de anomalías

Una vez calculados los scores $S_i$ para cada observación, ECOD genera un **ranking de anomalías**:

- Valores **altos de $S_i$** → puntos altamente anómalos.  
- Valores **bajos de $S_i$** → puntos normales.  

### 5. Complejidad computacional

- Cálculo de ECDF por variable:  
  $$O(n \log n)$$ (ordenar los datos por característica).  
- Evaluación de scores para todas las muestras:  
  $$O(n \cdot d)$$  

Por lo tanto, ECOD escala bien incluso en datasets de alta dimensionalidad.

### 6. Propiedades matemáticas clave

- **No paramétrico** → no asume forma de distribución (normal, exponencial, etc.).  
- **Consistencia** → a medida que $n \to \infty$, $\hat{F}_j(x)$ converge a la verdadera $F_j(x)$ (Teorema de Glivenko–Cantelli).  
- **Invarianza a escala** → trabaja con distribuciones acumuladas, robusto a transformaciones monotónicas crecientes.  
- **Sensibilidad a colas** → detecta anomalías marginales en una o más dimensiones.


### Conclusión

> Matemáticamente, ECOD transforma cada variable en una distribución acumulada empírica, calcula qué tan “extremo” es cada punto en sus colas, y combina esa información en un score global.  
> Su fundamento estadístico lo hace un método **robusto, no paramétrico y eficiente**, ideal para escenarios donde no se conoce la distribución real de los datos.

---

## <b>Recursos para profundizar</b>

**Artículos académicos y papers**  
- Han, S., Hu, X., Liu, H., & Yin, J. (2022). *ECOD: Unsupervised Outlier Detection Using Empirical Cumulative Distribution Functions*.  
- Zimek, A., Schubert, E., & Kriegel, H. P. (2012). *A survey on unsupervised outlier detection in high-dimensional numerical data*. Statistical Analysis and Data Mining.

**Libros**  
- *Outlier Analysis* – Charu C. Aggarwal  
- *Anomaly Detection Principles and Algorithms* – Mehrotra, Moh’d A.  
- *Data Mining: Concepts and Techniques* – Han, Kamber, Pei (capítulos de detección de anomalías)

**Cursos y recursos online**  
- Coursera – *Anomaly Detection in Python* (DataCamp, University of Michigan, etc.)  
- Udemy – *Anomaly Detection with Python*  
- YouTube – *PyOD Tutorials* y *Anomaly Detection Lectures*  
- StatQuest – *Anomaly Detection Explained Clearly*

**Documentación oficial**  
- [PyOD: ECOD](https://pyod.readthedocs.io/en/latest/)  
- [Repositorio oficial de PyOD en GitHub](https://github.com/yzhao062/pyod)  
- [Paper original en arXiv](https://arxiv.org/abs/2201.00382)

---
