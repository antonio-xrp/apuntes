## Introducción

En esta lectura, aprenderemos más sobre los errores de previsión, que son un concepto importante que deben comprender los analistas de la cadena de suministro. Identificar los errores de previsión es necesario para demostrar el grado de precisión de las predicciones, necesario para el buen funcionamiento de las cadenas de suministro.

Los errores de previsión son discrepancias entre los valores previstos y los reales. Estos errores pueden deberse a diversos factores, como la volatilidad de la demanda, la inexactitud de los datos o la insuficiencia de las técnicas de previsión.

Al conocer los errores de previsión, los analistas de la cadena de suministro pueden evaluar la eficacia de sus métodos de previsión y realizar los ajustes necesarios para mejorar el rendimiento de la cadena de suministro. Además, minimizar los errores de previsión puede conducir a una mejor gestión del inventario, una reducción de los costes y una mayor satisfacción del cliente.

## Previsiones frente a errores de previsión

Antes de adentrarnos en los entresijos de los errores de previsión, entendamos primero los conceptos básicos de la previsión. La previsión consiste en predecir la demanda futura de productos o servicios basándose en datos históricos, tendencias del mercado y otros factores relevantes. Estas predicciones sirven de guía para orientar las decisiones de la cadena de suministro e influyen en todos los aspectos, desde la producción hasta las técnicas de gestión de inventarios.

El concepto de errores de previsión pasa a primer plano cuando comparamos los valores previstos con los resultados reales. En términos más sencillos, los errores de previsión revelan hasta qué punto nuestras predicciones no han dado en el blanco.

Es fundamental recordar que los errores son inevitables debido a las incertidumbres inherentes a la dinámica de la cadena de suministro. Sin embargo, nuestro objetivo no es eliminar los errores por completo, sino minimizarlos hasta un nivel aceptable.

## Medición de los errores de previsión: Resumen de técnicas

### Previsión cualitativa: Aprender de la opinión

Este método se basa principalmente en datos sobre la experiencia del usuario, lo que incluye diversas formas de investigación de mercado como encuestas, sondeos, entrevistas y otros métodos de recopilación de datos sobre las experiencias y opiniones de los usuarios.

Los datos cualitativos también pueden incluir el método Delphi, que toma opiniones y puntos de vista recogidos de expertos en un campo determinado para llegar a una predicción.

### Predicción cuantitativa: Aprender del pasado

Este método se basa en datos históricos para predecir el futuro. Se basa en el supuesto de que el futuro se parecerá mucho al pasado.

Esta técnica consiste en utilizar fórmulas para calcular previsiones, lo que nos permite predecir las ventas y tendencias futuras.

### Suavizado exponencial: Tendencias

Un método, conocido como "alisamiento exponencial", adopta un enfoque de media ponderada, asumiendo que las tendencias pasadas persistirán en el futuro.

En comparación con otros métodos cuantitativos, el alisamiento exponencial simplifica las predicciones basadas en datos, eliminando la necesidad de un análisis exhaustivo de los mismos. Es especialmente adecuado para las previsiones a corto plazo.

### Suavizado adaptativo: Aceptar el cambio

El alisamiento adaptativo, por su parte, aprovecha diversas variables para hacer predicciones. Este método proporciona una visión más profunda de los cambios a lo largo de diferentes periodos de tiempo, ayudando a identificar patrones específicos.

Permite a las empresas centrarse en variables concretas para tomar decisiones con mayor conocimiento de causa. El uso de herramientas de automatización para registrar, recopilar y agregar datos en tiempo real aumenta la precisión de las predicciones en una amplia gama de productos.

### Media móvil: Simplicidad en acción

Otra técnica, la media móvil, es uno de los métodos más sencillos de previsión de la cadena de suministro. Consiste en examinar puntos de datos creando subconjuntos de medias a partir de todo el conjunto de datos.

La media calculada se utiliza entonces para predecir el periodo de tiempo siguiente, con recálculos realizados periódicamente, como mensual, trimestral o anualmente.

Sin embargo, cabe señalar que el método de la media móvil no tiene en cuenta la importancia potencial de los datos recientes, ni tampoco las tendencias o la estacionalidad. Como resultado, este método es más adecuado para la gestión de inventarios con bajos volúmenes de pedidos.

### Análisis de regresión: Descubrir conexiones

El análisis de regresión es otra herramienta que consiste en explorar las relaciones entre variables específicas. Es un método sencillo para medir varias determinaciones utilizando supuestos existentes, como la estacionalidad.

En comparación con otras técnicas, el análisis de regresión ofrece una forma rápida y directa de hacer predicciones.

## Ejemplo: Ventas de helados

Pongamos ahora estos conceptos en contexto con un ejemplo del mundo real. Este ejemplo muestra una media móvil y suavizado exponencial.

**Tenga en cuenta que no es necesario que memorice o ejecute ninguna de las fórmulas presentadas aquí, pero como analista de la cadena de suministro, debería reconocerlas. Puede guardar esto como referencia para futuros trabajos.**

Imagine que trabaja para una empresa que produce y distribuye helados. Su función como analista de la cadena de suministro consiste en predecir la demanda de distintos sabores para optimizar la producción y la distribución. Veamos cómo se producen los errores de previsión en este escenario.

Es verano y su empresa se prepara para un aumento de las ventas de helados. Basándose en datos históricos y en las tendencias del mercado, usted predice las siguientes demandas para tres sabores populares:

- Vainilla: 500 unidades.
    
- Chocolate: 700 unidades.
    
- Fresa: 400 unidades.
    

La realidad golpea. A medida que avanza el verano, empiezan a llegar los datos reales de ventas:

- Vainilla: 480 unidades vendidas.
    
- Chocolate: 720 unidades vendidas.
    
- Fresa: 380 unidades vendidas.
    

Sigamos con nuestro ejemplo de ventas de helados y apliquemos las técnicas que hemos comentado antes para medir los errores de previsión. Empecemos por las técnicas de previsión cuantitativas.

### Suavización exponencial

Utilizando la técnica de suavización exponencial, que da más peso a los datos recientes, podemos calcular la previsión para cada sabor:

**Fórmula general:**

$$  
F_{t+1} = (1-\alpha)F_t + \alpha A_t  
$$

Donde:

- (F_{t+1}) = Previsión del siguiente periodo.
    
- (F_t) = Previsión del periodo anterior.
    
- (A_t) = Demanda real del periodo anterior.
    
- (\alpha) = Constante de suavización.
    

**Previsión de vainilla:**

$$  
F_{t+1} = (1-0.2)\times 500 + 0.2\times 480  
$$

$$  
F_{t+1} = 0.8\times 500 + 96  
$$

$$  
F_{t+1} = 400 + 96  
$$

$$  
F_{t+1} = 496  
$$

**Previsión de chocolate:**

$$  
F_{t+1} = (1-0.2)\times 700 + 0.2\times 720  
$$

$$  
F_{t+1} = 0.8\times 700 + 144  
$$

$$  
F_{t+1} = 560 + 144  
$$

$$  
F_{t+1} = 704  
$$

**Previsión de fresa:**

$$  
F_{t+1} = (1-0.2)\times 400 + 0.2\times 380  
$$

$$  
F_{t+1} = 0.8\times 400 + 76  
$$

$$  
F_{t+1} = 320 + 76  
$$

$$  
F_{t+1} = 396  
$$

### Media móvil

Empleando el método de la media móvil con un subconjunto de los datos de los tres últimos meses, podemos calcular la previsión para cada sabor:

**Fórmula general:**

$$  
F_{t+1} = \frac{A_t + A_{t-1} + \cdots + A_{t-n+1}}{n}  
$$

Donde:

- (F_{t+1}) = Previsión del siguiente periodo.
    
- (A_t) = Demanda real del periodo actual.
    
- (n) = Número de periodos utilizados para calcular la media.
    

**Previsión de vainilla:**

$$  
F_{t+1} = \frac{500+480+470}{3}  
$$

$$  
F_{t+1} = \frac{1450}{3}  
$$

$$  
F_{t+1} = 483.33  
$$

**Previsión de chocolate:**

$$  
F_{t+1} = \frac{700+720+710}{3}  
$$

$$  
F_{t+1} = \frac{2130}{3}  
$$

$$  
F_{t+1} = 710  
$$

**Previsión de fresa:**

$$  
F_{t+1} = \frac{400+380+390}{3}  
$$

$$  
F_{t+1} = \frac{1170}{3}  
$$

$$  
F_{t+1} = 390  
$$

Veamos qué revelan los datos si en su lugar aplicamos técnicas de previsión cualitativas.

### Investigación de mercado

En el caso de la investigación de mercado, recopilamos encuestas y realizamos entrevistas para recabar información.

Supongamos que la investigación de mercado indica las siguientes previsiones:

- Previsión de vainilla: 490 unidades.
    
- Previsión de chocolate: 700 unidades.
    
- Previsión de fresa: 410 unidades.
    

### Método Delphi

Aplicando el método Delphi, recogemos las opiniones de un grupo de expertos:

- Previsión de vainilla: 495 unidades.
    
- Previsión de chocolate: 725 unidades.
    
- Previsión de fresa: 405 unidades.
    

Ahora que hemos reunido los datos de nuestras previsiones, veamos algunos ejemplos para ver cómo utilizamos esos datos al calcular los errores de previsión.

## Cálculo de los errores de previsión

Empecemos calculando los errores de previsión utilizando los datos de ventas reales:

- Vainilla real: 480 unidades.
    
- Chocolate real: 720 unidades.
    
- Fresa real: 380 unidades.
    

La fórmula para calcular el error de previsión absoluto es:

$$  
E = |A-F|  
$$

Donde:

- (E) = Error absoluto de previsión.
    
- (A) = Demanda real.
    
- (F) = Demanda prevista.
    

### Métodos cuantitativos

#### 1. Alisamiento exponencial

**Error de previsión de vainilla:**

$$  
E = |480-496|  
$$

$$  
E = 16  
$$

**Error de previsión de chocolate:**

$$  
E = |720-704|  
$$

$$  
E = 16  
$$

**Error de previsión de fresa:**

$$  
E = |380-396|  
$$

$$  
E = 16  
$$

#### 2. Media móvil

**Error de previsión de vainilla:**

$$  
E = |480-483.33|  
$$

$$  
E = 3.33  
$$

**Error de previsión de chocolate:**

$$  
E = |720-710|  
$$

$$  
E = 10  
$$

**Error de previsión de fresa:**

$$  
E = |380-390|  
$$

$$  
E = 10  
$$

### Interpretar los resultados y tomar decisiones con conocimiento de causa

A partir de los errores de previsión calculados con las distintas técnicas, podemos observar que cada método da lugar a un nivel de precisión diferente.

Algunos métodos son más sensibles a los datos recientes (suavizado exponencial), mientras que otros se ven influidos por un historial más largo (media móvil).

Los métodos cualitativos (investigación de mercado y Delphi) aportan información de expertos y consumidores, pero no siempre captan con precisión la dinámica real del mercado.

Como analista de la cadena de suministro, estos errores de previsión guían sus decisiones. Si observa errores sistemáticamente elevados en un método concreto, es posible que deba ajustar su enfoque.

Si conoce los puntos fuertes y las limitaciones de cada método, podrá elegir el más adecuado para cada situación y mejorar la precisión de sus decisiones sobre la cadena de suministro.

## Conclusión

En nuestro ejemplo de ventas de helados, hemos aplicado técnicas de previsión cuantitativas y cualitativas para predecir las ventas de distintos sabores. Al comparar estas predicciones con los datos de ventas reales, calculamos los errores de previsión.

Estos errores ofrecen información valiosa sobre la eficacia de los distintos métodos de previsión.

A medida que avanza en el proceso de utilización de las previsiones como parte del análisis de la cadena de suministro, recuerde que los errores de previsión no son meros números: los errores mejoran las previsiones y optimizan las operaciones de la cadena de suministro.