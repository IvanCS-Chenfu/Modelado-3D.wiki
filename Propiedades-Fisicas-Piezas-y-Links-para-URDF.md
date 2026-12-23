# ⚖️ Propiedades físicas de piezas y links para URDF e impresión 3D

Este tema plantea un árbol de componentes trazable que conecta geometría CAD, laminado, material, medidas reales y componentes comerciales. A partir de esas entradas se estiman propiedades físicas por pieza y se agregan por link para obtener una descripción URDF mejor sustentada.

La palabra **estimación** importa: el volumen exterior de una pieza FDM no revela dónde queda cada perímetro, capa, hueco o región de relleno. Un dato total de masa tampoco determina el centro de masas ni el tensor de inercia. El método concreto de distribución de material se investigará y validará antes de programar.

> [!IMPORTANT]
> No se presupone que QIDI Studio exponga una distribución espacial completa ni que cada proyecto contenga las mismas propiedades. Se inspeccionarán los formatos y salidas de la versión elegida. Los datos se etiquetarán como nominales, de laminado, medidos, de fabricante o estimados.

## 📌 Ficha rápida

| Campo | Descripción |
|---|---|
| Público | Lectores que conocen geometría y estructura básica de links/joints y desean vincular piezas reales con un URDF. |
| Resultado | Inventario jerárquico por ensamblaje, link y pieza; cálculo trazable de masa, centro de masas e inercia; salida revisable para URDF/Xacro. |
| Prerrequisitos | [RobotCAD y URDF](RobotCAD-URDF-y-Trabajo-Final#apartado-5-modelo-robotico-robotcad-y-gazebo), CAD básico y unidades/marcos cartesianos. |
| Supuesto central | La geometría CAD, el laminador y la pieza fabricada son representaciones relacionadas, pero no idénticas. |
| Fase | Primera versión teórica; código, datos de prueba y figuras quedan en TODO. |

## 📑 Índice maestro

- [1. Modelo CAD, laminado y pieza impresa](#apartado-1-modelo-cad-laminado-y-pieza-impresa)

  - [1.1. Geometría nominal y material depositado](#subapartado-1-1-geometria-nominal-y-material-depositado)

  - [1.2. Datos disponibles en el laminador](#subapartado-1-2-datos-disponibles-en-el-laminador)

- [2. Fundamentos matemáticos de las propiedades físicas](#apartado-2-fundamentos-matematicos-de-las-propiedades-fisicas)

  - [2.1. Masa y centro de masas de una distribución impresa](#subapartado-2-1-masa-y-centro-de-masas-de-una-distribucion-impresa)

  - [2.2. Tensor de inercia y marcos de referencia](#subapartado-2-2-tensor-de-inercia-y-marcos-de-referencia)

- [3. Componentes, piezas y links](#apartado-3-componentes-piezas-y-links)

  - [3.1. Propiedades de piezas impresas y comerciales](#subapartado-3-1-propiedades-de-piezas-impresas-y-comerciales)

  - [3.2. Agregación por link y robot](#subapartado-3-2-agregacion-por-link-y-robot)

- [4. Programa de cálculo](Calculo-y-validacion-de-propiedades-fisicas-URDF#apartado-4-programa-de-calculo)

  - [4.1. Diseño del flujo y lectura de entradas](Calculo-y-validacion-de-propiedades-fisicas-URDF#subapartado-4-1-diseno-del-flujo-y-lectura-de-entradas)

  - [4.2. Cálculo, agregación e informe](Calculo-y-validacion-de-propiedades-fisicas-URDF#subapartado-4-2-calculo-agregacion-e-informe)

  - [4.3. Integración con URDF y validación](Calculo-y-validacion-de-propiedades-fisicas-URDF#subapartado-4-3-integracion-con-urdf-y-validacion)

- [5. Comparación y límites de la estimación](Calculo-y-validacion-de-propiedades-fisicas-URDF#apartado-5-comparacion-y-limites-de-la-estimacion)

  - [5.1. Contraste con laminador y piezas reales](Calculo-y-validacion-de-propiedades-fisicas-URDF#subapartado-5-1-contraste-con-laminador-y-piezas-reales)

- [Trabajo Final](Calculo-y-validacion-de-propiedades-fisicas-URDF#trabajo-final)

## 🧠 Mapa del tema

```mermaid
flowchart LR
    A["CAD y dimensiones nominales"] --> B["Geometría fabricada y laminador"]
    B --> C["Modelo de distribución de material"]
    D["Inventario de componentes"] --> E["Propiedades por pieza"]
    C --> E
    E --> F["Transformar y agregar por link"]
    F --> G["Propiedades del robot"]
    G --> H["URDF y validación"]
    H --> I["Comparar con datos y piezas reales"]
    click A "#apartado-1-modelo-cad-laminado-y-pieza-impresa" "Ir a entradas geométricas"
    click B "#subapartado-1-2-datos-disponibles-en-el-laminador" "Ir a datos de laminador"
    click C "#apartado-2-fundamentos-matematicos-de-las-propiedades-fisicas" "Ir a fundamentos"
    click D "#apartado-3-componentes-piezas-y-links" "Ir a inventario"
    click E "#subapartado-3-1-propiedades-de-piezas-impresas-y-comerciales" "Ir a piezas"
    click F "#subapartado-3-2-agregacion-por-link-y-robot" "Ir a agregación"
    click H "Calculo-y-validacion-de-propiedades-fisicas-URDF#apartado-4-programa-de-calculo" "Ir al programa"
    click I "Calculo-y-validacion-de-propiedades-fisicas-URDF#apartado-5-comparacion-y-limites-de-la-estimacion" "Ir a comparación"
```

<a id="apartado-1-modelo-cad-laminado-y-pieza-impresa"></a>

## 1. Modelo CAD, laminado y pieza impresa

Antes de calcular, hay que aclarar qué representa cada archivo y qué dato aporta. El CAD describe la geometría nominal; el laminador prepara un proceso y puede estimar ciertos consumos; la pieza física tiene dimensiones y masa que se comprueban con mediciones.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["1.1 Geometría y fabricación"] --> B["Qué diferencia el sólido CAD del material depositado"]
    B --> C["1.2 Inspeccionar el laminador"]
    C --> D["Separar dato disponible de dato inferido"]
    click A "#subapartado-1-1-geometria-nominal-y-material-depositado" "Ir a 1.1"
    click C "#subapartado-1-2-datos-disponibles-en-el-laminador" "Ir a 1.2"
```

<a id="subapartado-1-1-geometria-nominal-y-material-depositado"></a>

### 1.1. Geometría nominal y material depositado

#### Volumen de contorno y volumen ocupado

Un sólido CAD suele describir el contorno nominal como si delimitara una pieza continua. En una pieza FDM, la estrategia de fabricación puede combinar perímetros, capas superiores e inferiores, relleno, huecos y zonas de soporte. La pieza final no es, en general, ese volumen exterior macizo con una única densidad uniforme.

Una primera aproximación puede asignar densidades efectivas a regiones de la pieza. Por ejemplo, se separan paredes y núcleo, o se discretiza el volumen en regiones más pequeñas. Esto solo es justificable cuando la representación reproduce las decisiones relevantes del proceso o se contrasta con datos medidos. Usar “porcentaje de relleno” como si fuera directamente una fracción uniforme de masa del volumen completo ignora las paredes, capas y geometría local.

#### Datos y magnitudes que no se deben mezclar

| Magnitud | Qué representa | Qué no demuestra por sí sola |
|---|---|---|
| Volumen CAD nominal | Envolvente geométrica diseñada. | Volumen de polímero efectivamente depositado. |
| Densidad de filamento | Masa por volumen del material base declarado o medido. | Densidad efectiva de una pieza con huecos y proceso variable. |
| Masa estimada por laminador | Predicción calculada según su modelo/configuración. | Masa real, centro de masas o tensor de la pieza fabricada. |
| Dimensión nominal | Cota del diseño. | Dimensión as-built tras impresión y medición. |
| Masa medida | Resultado de una medición de masa de una pieza. | Posición del centro de masas ni reparto espacial de masa. |

Si se usa densidad uniforme, la hipótesis se declara. Si se usa un modelo espacial, se explica cómo se construyó y qué datos lo respaldan. En ambos casos, se conserva una estimación con incertidumbre o limitación visible.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Multiplicar todo el volumen exterior por densidad del filamento. | Declarar el supuesto de pieza maciza o construir una distribución efectiva de material. |
| Interpretar el porcentaje de relleno como fracción total de masa. | Separar paredes, capas, relleno y otras regiones si el método lo permite. |
| Llamar “medido” a un valor producido por el laminador. | Etiquetar procedencia y método como estimación de software. |

> [!NOTE]
> **TODO — Diagrama en corte y ejercicio de masa:** mostrar una carcasa maciza, otra con perímetros y relleno y una hueca; comparar qué datos serían necesarios para estimar cada una. El ejercicio enseñará por qué el volumen CAD no basta.

#### Resumen

La geometría exterior no determina la distribución interna del material FDM. Todo cálculo debe hacer explícito si usa un sólido homogéneo, una distribución aproximada o una medición.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.2. Datos disponibles en el laminador](#subapartado-1-2-datos-disponibles-en-el-laminador) | Investiga qué entradas existen para la aproximación. |
| [2.1. Masa y centro de masas](#subapartado-2-1-masa-y-centro-de-masas-de-una-distribucion-impresa) | Formula los cálculos para una distribución declarada. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [3MF Core Specification](https://3mf.io/spec/core-v1-3-0/) | Define estructuras de modelo, malla, unidades, recursos y construcción en 3MF; no prescribe un único perfil espacial de extrusión. |
| [NIST: Additive Manufacturing Part Qualification](https://www.nist.gov/programs-projects/additive-manufacturing-part-qualification) | La caracterización de piezas de fabricación aditiva requiere evidencia y mediciones. |

<a id="subapartado-1-2-datos-disponibles-en-el-laminador"></a>

### 1.2. Datos disponibles en el laminador

#### Inspeccionar, no asumir

La pregunta práctica es qué datos puede entregar el flujo real de QIDI Studio y con qué granularidad. Un proyecto 3MF puede contener geometría y estructura de objetos conforme a su especificación; las extensiones y metadatos de proceso dependen de qué escriba el productor. Un G-code describe instrucciones de máquina en una salida concreta, pero no se debe tratar automáticamente como una tabla completa de centros de masa o tensor de inercia.

Para cada campo requerido, registra dónde se obtiene, unidad, nivel (proyecto, objeto, región o capa), si es dato de entrada o resultado calculado, y cómo se verificó. Si el laminador ofrece masa total estimada, conserva versión, perfil y configuración y compárala con el pesaje. Si no guarda una distribución espacial, el programa no debe inventarla a partir de esa cifra: tendrá que implementar un método estimativo separado y rotulado como tal.

#### Matriz de extracción

| Campo investigado | Fuente posible | Verificación necesaria |
|---|---|---|
| Identidad y posición de objeto | Proyecto de laminado / 3MF | Comparar número, nombre, transformación y disposición con el proyecto abierto. |
| Dimensiones de entrada | Geometría del modelo / medidas del laminador | Comparar con una cota nominal conocida y unidad. |
| Material o perfil seleccionado | Configuración del proyecto | Registrar nombre exacto, versión y ajustes relevantes. |
| Consumo o masa estimada | Resumen del laminador o salida | Comparar estimación con medición física y dejar explícito que son magnitudes distintas. |
| Trayectorias o regiones | G-code u otra salida, si está disponible | Interpretar con la especificación del formato y verificar unidades/semántica. |
| Centro de masas e inercia | No asumir que exista como salida | Calcular desde una distribución espacial verificable o marcar como desconocido. |

#### Protocolo reproducible

1. Escoge una pieza pequeña de geometría simple y guarda una copia del proyecto.
2. Registra versión del laminador, impresora, boquilla/material y ajustes que condicionen la salida.
3. Abre o inspecciona el proyecto exportado y separa datos estándar de metadatos propios del fabricante.
4. Comprueba qué campos pertenecen a cada objeto y si sobreviven al guardar y volver a abrir.
5. Cambia un ajuste de forma controlada y observa qué datos cambian; no infieras causalidad de una diferencia sin controlar los demás.
6. Contrasta al menos una salida de masa con una pieza real cuando sea posible.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Afirmar que “el 3MF contiene la inercia” por ser un formato de fabricación. | Inspeccionar campos concretos y distinguir especificación base de extensiones del productor. |
| Tratar todo G-code como si tuviera el mismo dialecto. | Identificar firmware, versión y sintaxis de la salida utilizada. |
| Confundir objeto del laminador con una pieza física ya medida. | Mantener por separado identificador digital, número de ejemplar y mediciones. |

> [!NOTE]
> **TODO — Matriz de extracción QIDI Studio:** capturar un proyecto de prueba y documentar, campo por campo, qué se puede recuperar por objeto, en qué unidad y desde qué archivo/pantalla; añadir pruebas de guardar/reabrir y una comparación de masa. Esto decidirá la arquitectura de las entradas del programa.

#### Resumen

QIDI Studio se investiga con una versión y proyecto reproducibles. Ningún dato se atribuye al laminador hasta localizarlo, interpretar su unidad y comprobar su granularidad.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.1. Geometría y material depositado](#subapartado-1-1-geometria-nominal-y-material-depositado) | Aclara por qué ciertos datos de proceso podrían ser necesarios. |
| [4.1. Lectura de entradas](Calculo-y-validacion-de-propiedades-fisicas-URDF#subapartado-4-1-diseno-del-flujo-y-lectura-de-entradas) | Convierte los campos confirmados en un esquema de programa. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [3MF Consortium: especificación](https://3mf.io/spec/) | Describe la especificación 3MF y sus extensiones publicadas; sirve para separar contenido del núcleo de datos específicos. |
| [Library of Congress: 3MF](https://www.loc.gov/preservation/digital/formats/fdd/fdd000557.shtml) | Resume estructura, unidades y requisitos geométricos del formato 3MF. |
| [QIDI Studio: guía oficial de inicio rápido](https://wiki.qidi3d.com/en/software/qidi-studio/quick-guide) | Punto de partida para identificar el producto y el flujo de abrir/configurar proyecto; los campos que usará el programa quedan pendientes de inspección práctica. |

<a id="apartado-2-fundamentos-matematicos-de-las-propiedades-fisicas"></a>

## 2. Fundamentos matemáticos de las propiedades físicas

Las fórmulas parten de una distribución de masa definida. El programa solo puede ser tan fiable como sus entradas espaciales, propiedades de material y transformaciones. Se calcularán primero las magnitudes de cada pieza y después se llevarán al marco común.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["2.1 Distribución y densidad"] --> B["Masa y centro de masas"]
    B --> C["2.2 Tensor en marco local"]
    C --> D["Rotar y trasladar al marco común"]
    click A "#subapartado-2-1-masa-y-centro-de-masas-de-una-distribucion-impresa" "Ir a 2.1"
    click C "#subapartado-2-2-tensor-de-inercia-y-marcos-de-referencia" "Ir a 2.2"
```

<a id="subapartado-2-1-masa-y-centro-de-masas-de-una-distribucion-impresa"></a>

### 2.1. Masa y centro de masas de una distribución impresa

#### De regiones a magnitudes

Para regiones discretas (i) con densidad efectiva ρ_i y volumen V_i, una estimación básica de masa es:

\[m_i = \rho_i V_i, \qquad M = \sum_i m_i.\]

Si cada región tiene un centro \(\mathbf r_i\) expresado en el mismo marco, el centro de masas se obtiene como:

\[\mathbf r_{CM} = \frac{\sum_i m_i \mathbf r_i}{\sum_i m_i}.\]

En una descripción continua, las sumas se reemplazan por integrales sobre el dominio material, con densidad espacial \(\rho(\mathbf r)\). La dificultad del FDM no está en la fórmula, sino en representar el dominio donde hay material. Celdas, segmentos, trayectorias o zonas homogéneas pueden ser modelos computables, pero el método elegido debe contrastarse y describirse en vez de llamarse exacto sin evidencia.

Un solo valor \(M\) no basta para calcular \(\mathbf r_{CM}\): dos piezas pueden tener la misma masa y distribuciones opuestas. Si se usa masa total del laminador para corregir el total de una discretización, no se debe desplazar el centro de masa arbitrariamente; se conserva el centro estimado por el modelo espacial y se señala que el ajuste total no valida la distribución.

#### Ejemplo conceptual de dos regiones

Considera dos zonas con masas \(m_1\), \(m_2\) y centros \(\mathbf r_1\), \(\mathbf r_2\). El centro combinado se acerca a la región de mayor masa. Si duplicas el peso de una zona dejando la otra fija, el centro se mueve hacia ella. Esta observación permite revisar errores de signo y de marco en el cálculo sin afirmar que una pieza FDM concreta tenga esa distribución.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar volumen exterior como volumen de material sin declarar una hipótesis. | Separar el dominio sólido del dominio material modelado. |
| Promediar coordenadas sin ponderarlas por masa. | Aplicar ponderación de masa y comprobar unidades. |
| Ajustar masa total y presentar como validado el centro de masa. | Etiquetar la corrección total y mantener la incertidumbre espacial. |

> [!NOTE]
> **TODO — Ejercicio numérico y discretización:** resolver a mano dos regiones de densidades y posiciones conocidas, después mostrar la misma forma discretizada con material y vacío. Enseñará masa, centro de masas y sensibilidad a la distribución.

#### Resumen

La masa es una suma de contribuciones; el centro de masas necesita saber dónde se encuentran. La estimación debe conservar qué distribución y densidades se supusieron.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [2.2. Tensor y marcos](#subapartado-2-2-tensor-de-inercia-y-marcos-de-referencia) | Usa la distribución de masa para calcular la resistencia rotacional. |
| [3.1. Entradas por pieza](#subapartado-3-1-propiedades-de-piezas-impresas-y-comerciales) | Registra fuentes y propiedades usadas en cada región. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Engineering LibreTexts: momento de inercia](https://eng.libretexts.org/Bookshelves/Mechanical_Engineering/Introductory_Dynamics%3A_2D_Kinematics_and_Kinetics_of_Point_Masses_and_Rigid_Bodies_%28Steeneken%29/03%3A_Rigid_Body_Dynamics/10%3A_Kinetics_of_Rigid_Bodies/10.05%3A_Moment_of_inertia) | Formulación de propiedades de cuerpos rígidos como suma o integral sobre masa distribuida. |
| [3MF Core Specification](https://3mf.io/spec/core-v1-3-0/) | Modelo geométrico y estructura de malla; no sustituye al modelo de distribución material necesario para estas integrales. |

<a id="subapartado-2-2-tensor-de-inercia-y-marcos-de-referencia"></a>

### 2.2. Tensor de inercia y marcos de referencia

#### Inercia respecto a un centro

El tensor de inercia describe cómo se distribuye la masa respecto a tres ejes. Para una partícula de masa \(m_k\) en \((x_k,y_k,z_k)\) respecto al punto elegido, las componentes diagonales suman distancias cuadráticas perpendiculares; los términos fuera de la diagonal representan productos de coordenadas con el signo de convención de la definición. Una forma habitual es:

\[
\mathbf I = \sum_k m_k\left((\mathbf r_k^T\mathbf r_k)\mathbf 1 - \mathbf r_k\mathbf r_k^T\right).
\]

Para una distribución continua, se integra el mismo término sobre la masa. El resultado depende del punto de referencia y la orientación de los ejes. Si el marco no coincide con los ejes principales, aparecen productos de inercia; no deben ponerse a cero solo para simplificar el archivo.

#### Rotación y traslado

Si \(\mathbf I_C\) está expresado en ejes ligados a la pieza y \(R\) lleva esos ejes a otros ejes con la misma orientación de rotación, la transformación de componentes es \(\mathbf I' = R\mathbf I_C R^T\). Para trasladar desde el centro de masas a un punto \(O\) en ejes paralelos se aplica:

\[\mathbf I_O = \mathbf I_C + M\left((\mathbf d^T\mathbf d)\mathbf 1 - \mathbf d\mathbf d^T\right),\]

donde \(\mathbf d\) va desde el centro de masas al nuevo origen, expresado en esos ejes. El orden de rotación y traslación se documenta; primero se transforma al sistema de ejes deseado y después se aplica el desplazamiento usando ese mismo sistema.

El `<inertial>` de un link reúne masa e inercia, y su `<origin>` especifica pose del marco inercial respecto al marco del link. El tensor debe expresarse en los ejes del marco inercial indicado. Antes de escribir XML, revisa la convención del parser/URDF y la orientación elegida. Un eje principal bien alineado puede simplificar términos, pero esa simplificación tiene que venir de la geometría o del cálculo.

#### Comprobaciones de consistencia

- Simetría: \(I_{xy}=I_{yx}\), \(I_{xz}=I_{zx}\), \(I_{yz}=I_{zy}\).
- Unidades SI coherentes: masa en kg, distancia en m e inercia en kg·m².
- Masa positiva y finita para un cuerpo físico modelado.
- Inercia físicamente admisible para la distribución usada; un tensor con valores negativos incompatibles suele indicar signos, unidades, ejes o puntos mal manejados.
- Marcos y transforms anotados, con pruebas sobre un cuerpo simple calculable a mano.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Introducir mm en una ecuación cuya salida se interpreta en metros. | Convertir unidades al entrar y probar dimensiones/orden de magnitud. |
| Trasladar el tensor con una distancia en otro marco. | Expresar centro, vector y tensor en ejes compatibles antes de sumar. |
| Usar solo los tres momentos diagonales sin justificar ejes principales. | Mantener productos de inercia o demostrar la alineación con ejes principales. |

> [!NOTE]
> **TODO — Derivación y diagrama de marcos:** construir dos cuerpos simples, rotar y trasladar sus tensores hasta un marco de link y comparar con un cálculo de referencia. El diagrama identificará marco CAD, centro de masas, origen inercial y origen de link.

#### Resumen

El tensor depende del origen y la orientación. Las operaciones de rotación y traslado se hacen en marcos explícitos y se validan con casos simples antes de usarlas en el robot.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [3.2. Agregación por link](#subapartado-3-2-agregacion-por-link-y-robot) | Aplica cambios de marco y suma propiedades de varias piezas. |
| [4.3. Integración URDF](Calculo-y-validacion-de-propiedades-fisicas-URDF#subapartado-4-3-integracion-con-urdf-y-validacion) | Escribe los resultados en el elemento inercial. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Engineering LibreTexts: momento de inercia](https://eng.libretexts.org/Bookshelves/Mechanical_Engineering/Introductory_Dynamics%3A_2D_Kinematics_and_Kinetics_of_Point_Masses_and_Rigid_Bodies_%28Steeneken%29/03%3A_Rigid_Body_Dynamics/10%3A_Kinetics_of_Rigid_Bodies/10.05%3A_Moment_of_inertia) | Tensor de inercia de cuerpos rígidos y suma de contribuciones. |
| [ROS 2: propiedades físicas URDF](https://github.com/ros/urdf_tutorial/blob/ros2/urdf/07-physics.urdf) | Ejemplo de masa, tensor y `<inertial>` dentro de un link URDF. |

<a id="apartado-3-componentes-piezas-y-links"></a>

## 3. Componentes, piezas y links

Un link es un cuerpo rígido del modelo robótico; puede contener varias piezas físicas. El árbol de datos tiene que reflejar esa composición y conservar para cada objeto su procedencia, propiedades, pose y relación con el link.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["3.1 Inventariar piezas impresas y comerciales"] --> B["Asignar identificadores, fuentes y marcos"]
    B --> C["3.2 Transformar propiedades a un marco común"]
    C --> D["Agregar cada link y revisar doble conteo"]
    D --> E["Agregar robot solo como informe global"]
    click A "#subapartado-3-1-propiedades-de-piezas-impresas-y-comerciales" "Ir a 3.1"
    click C "#subapartado-3-2-agregacion-por-link-y-robot" "Ir a 3.2"
```

<a id="subapartado-3-1-propiedades-de-piezas-impresas-y-comerciales"></a>

### 3.1. Propiedades de piezas impresas y comerciales

#### Registro de cada componente

Asigna un identificador estable a cada instancia física: `link_hombro/carcasa_01`, `link_hombro/rodamiento_02` o `link_hombro/RS03_01`. Separa modelo de pieza (el diseño repetible) de instancia (el ejemplar colocado en un ensamblaje). El registro debe relacionar geometría fuente, material, dimensiones nominales, medidas disponibles, pose respecto al link, número de unidades, propiedades utilizadas y su fuente.

Para una pieza impresa, registra filamento/material, configuración de fabricación y datos de laminado que se hayan comprobado. Para el hardware comercial, usa la ficha del fabricante o una medición identificada; un CAD simplificado puede servir para posición y forma, pero no prueba masa ni propiedades internas si el proveedor no las declara. Las piezas no modeladas se anotan como masa omitida o componente pendiente, nunca se pierden silenciosamente.

| Campo del árbol | Ejemplo de contenido | Procedencia que debe conservarse |
|---|---|---|
| `id_instancia` | `tornillo_m3_08` | Identificador único en el ensamblaje. |
| `link` | `hombro_link` | Asignación al URDF y regla de agrupación. |
| `geometria` | Ruta CAD, STEP, STL o simplificada | Archivo y versión fuente. |
| `material` | Material de fabricante o filamento/mezcla declarada | Ficha, lote o configuración asociada. |
| `dimensiones` | Cotas nominales y medidas reales | Unidad, método, fecha/instrumento si aplica. |
| `pose` | Traslación y rotación respecto al marco link | CAD, medición o supuesto documentado. |
| `propiedades` | Masa/CoM/inercia medidos, declarados o calculados | Tipo de dato, fuente, marco y método. |
| `confianza` | conocida, medida, estimada, pendiente | Criterio explícito, no una cifra decorativa. |

#### Tratar datos incompletos o repetidos

Un componente repetido puede reutilizar definición de geometría, pero cada instancia tiene pose propia. No multipliques una masa y olvides las posiciones individuales: la agregación de inercia depende de dónde está cada copia. Revisa unidades y que ningún tornillo o motor aparezca tanto dentro de un conjunto agregado como otra vez en el nivel superior.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar masa de un CAD simplificado como si fuera dato de fabricante. | Etiquetar método y comparar con ficha o pesaje cuando se disponga. |
| Registrar un modelo, pero no las instancias que contiene. | Separar definición reusable e identidad/pose por instancia. |
| Omitir tornillería porque parece pequeña. | Declarar el criterio de inclusión y cuantificar omisiones relevantes. |

> [!NOTE]
> **TODO — Inventario de un link:** crear el árbol editable de un link con pieza impresa, tornillería, rodamiento y actuador; incorporar fuentes y poses. Permitirá revisar material, unidades, instancias y datos pendientes.

#### Resumen

La calidad del árbol depende de identificar instancias y fuentes. Las propiedades dudosas se marcan como estimadas o pendientes y las omisiones se documentan.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [3.2. Agregación por link](#subapartado-3-2-agregacion-por-link-y-robot) | Consume el inventario y los marcos por componente. |
| [1.2. Datos del laminador](#subapartado-1-2-datos-disponibles-en-el-laminador) | Aporta datos de fabricación comprobados para piezas impresas. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| Fichas oficiales del hardware que se seleccione | Masa, dimensiones y datos declarados para cada componente; se añadirán productos y revisiones exactos en la aplicación práctica. |
| [ROS REP-103](https://www.ros.org/reps/rep-0103.html) | Convenciones de unidades y ejes en el ecosistema ROS. |

<a id="subapartado-3-2-agregacion-por-link-y-robot"></a>

### 3.2. Agregación por link y robot

#### Unificar marcos antes de sumar

Las propiedades calculadas para cada pieza se expresan inicialmente en un marco propio. Antes de agregar, transforma sus posiciones y orientaciones al marco del link que la contiene. Para sumar centros de masas, pondera por masa. Para sumar tensores, expresa cada tensor en ejes comunes y trasládalo al centro combinado o al origen inercial elegido usando el teorema de ejes paralelos.

El procedimiento por link es:

1. Enumerar instancias asignadas al link y resolver sus poses.
2. Convertir unidades y transformar cada centro de masas al marco elegido.
3. Calcular masa total y centro combinado.
4. Rotar cada tensor a ejes comunes y trasladarlo al centro combinado.
5. Sumar contribuciones y registrar los componentes omitidos o modelados con aproximaciones.
6. Revisar masa y tensor contra una referencia independiente o prueba sintética.

La suma global de todas las piezas sirve para el informe del conjunto. No reemplaza las propiedades separadas de cada link del URDF, porque el robot se articula y cada cuerpo tiene su masa e inercia propias en su marco. La definición de si un tornillo pertenece a un link u otro depende de la estructura rígida del ensamblaje.

#### Distancias, centros y doble conteo

La distancia entre componentes no es un dato aislado: se obtiene de poses en un marco común y debe conservar orientación cuando se transforma un tensor. Revisar visualmente el árbol contra el CAD ayuda a detectar una pieza flotante, un giro invertido o un componente asignado al link incorrecto. Añade una comprobación de suma de masas y un inventario de IDs únicos.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Sumar tensores locales sin rotarlos ni trasladarlos. | Expresar todos los tensores en ejes y origen compartidos. |
| Agregar todas las piezas al robot y reutilizar el resultado en cada link. | Calcular cada link por separado y reservar la suma completa para resumen. |
| Incluir un componente en un subensamblaje y volverlo a sumar como hermano. | Validar IDs únicos y una jerarquía sin solapamientos de propiedad. |

> [!NOTE]
> **TODO — Ejemplo resuelto y diagrama de marcos:** calcular un link formado por carcasa, tornillo y motor con posiciones distintas; rotar/trasladar sus tensores y mostrar el inventario. Enseñará a agregar sin perder distancias ni duplicar masa.

#### Resumen

Las piezas se agregan después de transformar sus propiedades al mismo marco. Cada link mantiene un resultado propio; la agregación del robot es una vista total adicional.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [2.2. Tensor y marcos](#subapartado-2-2-tensor-de-inercia-y-marcos-de-referencia) | Proporciona las operaciones matemáticas de transformación. |
| [4.2. Cálculo e informe](Calculo-y-validacion-de-propiedades-fisicas-URDF#subapartado-4-2-calculo-agregacion-e-informe) | Lleva la agregación al programa y produce reportes. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Engineering LibreTexts: momento de inercia](https://eng.libretexts.org/Bookshelves/Mechanical_Engineering/Introductory_Dynamics%3A_2D_Kinematics_and_Kinetics_of_Point_Masses_and_Rigid_Bodies_%28Steeneken%29/03%3A_Rigid_Body_Dynamics/10%3A_Kinetics_of_Rigid_Bodies/10.05%3A_Moment_of_inertia) | Suma de la contribución de partes respecto a un eje/marco común. |
| [ROS 2: propiedades físicas URDF](https://github.com/ros/urdf_tutorial/blob/ros2/urdf/07-physics.urdf) | Estructura de propiedades inerciales dentro del link URDF. |

## ➡️ Continuación

La [hoja de cálculo y validación](Calculo-y-validacion-de-propiedades-fisicas-URDF) desarrolla cómo pasar de este inventario a una aplicación, integrar los resultados en URDF y compararlos con piezas impresas.

## 🧭 Navegación

- 🏠 [Home del repositorio](Home)
- ⬅️ [Tema anterior: preparación con Blender](Preparacion-de-modelos-roboticos-con-Blender)
- ➡️ [Cálculo y validación](Calculo-y-validacion-de-propiedades-fisicas-URDF)
- 🌐 [Wiki principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
