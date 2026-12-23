# 🧮 Cálculo y validación de propiedades físicas

Esta hoja continúa el [inventario de piezas y fundamentos](Propiedades-Fisicas-Piezas-y-Links-para-URDF). Convierte los datos trazables en un programa por etapas, exporta masa y tensor a los links URDF y contrasta las estimaciones con las fuentes disponibles y con piezas físicas.

> [!IMPORTANT]
> El método de distribución de material FDM, la interfaz concreta con QIDI Studio y el lenguaje/bibliotecas del programa se decidirán después de inspeccionar archivos reales y validar casos sencillos. Ningún ejemplo numérico de esta hoja se presenta como resultado de la impresora.

## 📌 Contexto y prerrequisitos

- [Hoja principal: propiedades físicas de piezas y links](Propiedades-Fisicas-Piezas-y-Links-para-URDF), especialmente inventario, masa/centro de masas, tensor y transformaciones.
- [Modelo robótico y URDF](RobotCAD-URDF-y-Trabajo-Final#apartado-5-modelo-robotico-robotcad-y-gazebo).
- Unidades SI, lectura de archivos tabulares/estructurados y fundamentos del lenguaje que se elija para la aplicación.

## 📑 Índice de esta hoja

- [4. Programa de cálculo](#apartado-4-programa-de-calculo)

  - [4.1. Diseño del flujo y lectura de entradas](#subapartado-4-1-diseno-del-flujo-y-lectura-de-entradas)

  - [4.2. Cálculo, agregación e informe](#subapartado-4-2-calculo-agregacion-e-informe)

  - [4.3. Integración con URDF y validación](#subapartado-4-3-integracion-con-urdf-y-validacion)

- [5. Comparación y límites de la estimación](#apartado-5-comparacion-y-limites-de-la-estimacion)

  - [5.1. Contraste con laminador y piezas reales](#subapartado-5-1-contraste-con-laminador-y-piezas-reales)

- [Trabajo Final](#trabajo-final)

<a id="apartado-4-programa-de-calculo"></a>

## 4. Programa de cálculo

El programa no debería empezar como un gran importador monolítico. Se diseña con entradas explícitas, funciones matemáticas separadas, verificaciones y salidas que indiquen de dónde salió cada valor. Así se puede reemplazar el método de lectura QIDI o la discretización de material sin confundirlos con las ecuaciones de agregación.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["4.1 Definir el árbol de datos"] --> B["Leer y normalizar entradas"]
    B --> C["4.2 Calcular propiedades por pieza"]
    C --> D["Agregar por link y generar informe"]
    D --> E["4.3 Escribir URDF y validar"]
    click A "#subapartado-4-1-diseno-del-flujo-y-lectura-de-entradas" "Ir a 4.1"
    click C "#subapartado-4-2-calculo-agregacion-e-informe" "Ir a 4.2"
    click E "#subapartado-4-3-integracion-con-urdf-y-validacion" "Ir a 4.3"
```

<a id="subapartado-4-1-diseno-del-flujo-y-lectura-de-entradas"></a>

### 4.1. Diseño del flujo y lectura de entradas

#### Árbol de proyecto y registro de procedencia

La entrada representa una instancia montada, no solo un archivo de geometría. Una forma conceptual de organizarla es:

```text
robot
└── links
    └── hombro_link
        ├── carcasa_impresa_01
        │   ├── geometry_source
        │   ├── material_and_process
        │   ├── nominal_dimensions
        │   ├── measured_dimensions
        │   ├── pose_in_link
        │   └── property_sources
        └── motor_01
            ├── catalog_or_measurement
            └── pose_in_link
```

Cada campo numérico lleva unidad, marco, procedencia y tipo: nominal, leído del proyecto, estimado, medido o declarado por fabricante. La misma pieza puede tener una geometría nominal y una dimensión medida; se guardan ambas, con método y fecha/instrumento si se conoce, en vez de sobreescribir el diseño.

#### Separar adaptadores y cálculos

La arquitectura puede dividirse en adaptadores de entrada (CAD, proyecto de laminador, inventario), un esquema normalizado, funciones de propiedades, agregadores, escritor URDF y validador. Así, si QIDI Studio cambia el formato o si se elige otro método para aproximar regiones de material, el cálculo de masas y transformaciones sigue aislado y testeable.

Antes de elegir biblioteca, comprueba los formatos reales y el entorno de ejecución. No conviene comprometer la aplicación a una dependencia CAD pesada si basta con leer un intercambio; tampoco conviene reconstruir geometría desde un formato incompleto sin identificar esa limitación. Para cada objeto, el lector debería poder informar “no disponible” y una causa clara.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Guardar solo un número sin unidad ni fuente. | Estructurar valor, unidad, marco, procedencia y estado. |
| Acoplar parser del laminador y ecuaciones en una sola función. | Normalizar entradas en un esquema intermedio y probar etapas por separado. |
| Sustituir una medida real por una nominal al importar el CAD. | Mantener ambos datos y declarar cuál usa cada cálculo. |

> [!NOTE]
> **TODO — Esquema comentado y proyecto mínimo:** crear una configuración para un link con una pieza impresa y un actuador, incluyendo fuentes, unidades, marcos, medidas y estado de cada propiedad. Enseñará a representar datos sin fingir que todos están disponibles.

#### Resumen

Un buen programa empieza por un árbol de datos con procedencia y marcos. Los adaptadores de formatos deben quedar separados de las ecuaciones y del escritor URDF.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.2. Datos disponibles en el laminador](Propiedades-Fisicas-Piezas-y-Links-para-URDF#subapartado-1-2-datos-disponibles-en-el-laminador) | Define qué campos puede leer el adaptador QIDI. |
| [3.1. Propiedades por componente](Propiedades-Fisicas-Piezas-y-Links-para-URDF#subapartado-3-1-propiedades-de-piezas-impresas-y-comerciales) | Define la jerarquía e inventario que consume el esquema. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [3MF Consortium: especificación](https://3mf.io/spec/) | Contenido que el estándar puede representar y extensiones que amplían el núcleo. |
| [QIDI Studio: software oficial](https://qidi3d.com/pages/software) | Identificación del producto; la lectura específica queda pendiente de prueba con la versión elegida. |

<a id="subapartado-4-2-calculo-agregacion-e-informe"></a>

### 4.2. Cálculo, agregación e informe

#### Implementar de forma incremental

Construye primero funciones pequeñas para unidades, volumen de región, masa, centro de masas, rotación de tensor y traslado entre marcos. Después agrega piezas en un link y, como informe, suma links. Cada función debe recibir valores explícitos y devolver valor más advertencias o metadatos de procedencia; no debe inferir silenciosamente dimensiones, densidades o poses ausentes.

El modelo material se puede representar por regiones uniformes, celdas, segmentos u otra discretización. Se seleccionará al investigar los datos exportables y la precisión necesaria. Cada elemento de discretización necesita masa, posición, marco y método. Una aproximación por regiones debe publicar el tamaño/resolución de discretización y un análisis de sensibilidad: si duplicar resolución cambia mucho el centro o la inercia, la estimación aún no es estable.

#### Pruebas de referencia y controles

Antes de usar piezas impresas, compara con cuerpos simples homogéneos cuyas propiedades se calculen analíticamente (por ejemplo, caja o cilindro ideal). Comprueba masa, centro, simetría y cambio de marco. Añade pruebas de conservación: rotar la geometría no debe cambiar la masa; trasladar un conjunto no debe alterar su masa ni su inercia alrededor de su propio centro de masas; cambiar el marco sí debe transformar las componentes según corresponda.

El informe debería presentar por instancia, link y conjunto: masa, centro de masas, tensor, unidad y marco. Junto al resultado incluye fuentes, hipótesis, componentes omitidos, datos corregidos, comparación con salida de laminador y estado de validación. Evita un número único sin calificativo si mezcla varias fuentes y métodos.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Programar primero con una pieza real y sin referencia exacta. | Validar unidades y fórmulas con formas analíticas sencillas. |
| Cambiar el tamaño de voxel sin medir sensibilidad. | Registrar resultados en varias resoluciones y justificar la escogida. |
| Exportar un tensor sin decir el marco o el método. | Incluir metadatos y procedencia por campo en el informe. |

> [!NOTE]
> **TODO — Programa incremental y pruebas:** implementar funciones de masa, centro de masas, tensor, cambio de marco y agregación; añadir cajas/cilindros calculables a mano y comparar errores con una tabla. Servirá para validar la matemática antes de conectar QIDI.

#### Resumen

Cada cálculo se valida por capas con referencias independientes. Una salida auditable conserva el estado de cada dato, sus hipótesis y el marco de referencia.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [2.1. Masa y centro de masas](Propiedades-Fisicas-Piezas-y-Links-para-URDF#subapartado-2-1-masa-y-centro-de-masas-de-una-distribucion-impresa) | Define la estimación de distribución material. |
| [3.2. Agregación por link](Propiedades-Fisicas-Piezas-y-Links-para-URDF#subapartado-3-2-agregacion-por-link-y-robot) | Define el orden de transformación y suma. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Engineering LibreTexts: momento de inercia](https://eng.libretexts.org/Bookshelves/Mechanical_Engineering/Introductory_Dynamics%3A_2D_Kinematics_and_Kinetics_of_Point_Masses_and_Rigid_Bodies_%28Steeneken%29/03%3A_Rigid_Body_Dynamics/10%3A_Kinetics_of_Rigid_Bodies/10.05%3A_Moment_of_inertia) | Tensor e integración/suma de contribuciones de masa. |
| [ROS 2 URDF physics example](https://github.com/ros/urdf_tutorial/blob/ros2/urdf/07-physics.urdf) | Estructura usada para representar masa y tensor en un link URDF. |

<a id="subapartado-4-3-integracion-con-urdf-y-validacion"></a>

### 4.3. Integración con URDF y validación

#### Escribir propiedades inerciales por link

Para cada link, el bloque `<inertial>` contiene un marco inercial, masa e inercia. El centro de masas se expresa mediante el origen de ese marco respecto al link; la orientación de ese marco fija los ejes en que se expresan los componentes del tensor. Por tanto, posición del centro y orientación de ejes no son una sola corrección. La aplicación debe usar el esquema y parser URDF elegido para comprobar que la salida se interpreta como se espera.

Ejemplo mínimo de forma (los números no describen un robot real):

```xml
<link name="link_prueba">
  <inertial>
    <origin xyz="0.01 0 0.02" rpy="0 0 0"/>
    <mass value="0.25"/>
    <inertia ixx="0.0004" ixy="0" ixz="0"
             iyy="0.0005" iyz="0" izz="0.0003"/>
  </inertial>
</link>
```

El fragmento es solo ilustrativo: antes de guardarlo, se confirma que valores, ejes y unidades provienen de un cálculo válido. El programa debe preservar los elementos cinemáticos y visuales no relacionados, producir una diferencia legible y no destruir comentarios/estructura sin necesidad. Es preferible generar un archivo nuevo o editar campos de forma controlada y guardar copia del original.

#### Validar la salida

Combina comprobaciones automáticas con inspección: XML bien formado, nombres de links esperados, campos presentes donde el flujo físico los requiere, unidades convertidas a la convención acordada, masa positiva, tensor simétrico, rutas que existen y resultados finitos. Revisa que el centro y tensor estén referidos a marcos compatibles. Una malla válida o un URDF que carga no garantiza que la distribución de masa sea correcta.

Carga el resultado en el validador o simulador de la versión elegida y compara una selección de propiedades con el informe. Si el simulador rechaza o estabiliza una inercia, investiga el origen; no silencies el mensaje rellenando valores arbitrarios.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Escribir la posición del CoM como si fuera el centro geométrico. | Calcular el CoM con la distribución y ponerlo en el origen inercial respecto al link. |
| Exportar un tensor en ejes locales sin reflejar su orientación. | Rotarlo o declarar un marco inercial que represente esos ejes. |
| Considerar válida la física porque el XML parsea. | Añadir controles matemáticos y comparación con evidencia física disponible. |

> [!NOTE]
> **TODO — Ejemplo URDF antes/después:** actualizar un robot pequeño sin alterar sus joints, generar el informe correspondiente y validar estructura/unidades/propiedades. Añadir capturas del resultado en el visor o Gazebo con las limitaciones anotadas.

#### Resumen

La integración asocia CoM, tensor y masa con el marco de cada link. La validación incluye estructura, unidades, matemáticas y procedencia; el parser cubre solo parte de esas comprobaciones.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [2.2. Tensor y marcos](Propiedades-Fisicas-Piezas-y-Links-para-URDF#subapartado-2-2-tensor-de-inercia-y-marcos-de-referencia) | Justifica transformación y orientación del tensor. |
| [RobotCAD y Gazebo](RobotCAD-URDF-y-Trabajo-Final#subapartado-5-3-comprobacion-del-modelo-en-gazebo) | Aporta el flujo de exportación e inspección del robot. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ROS 2: propiedades físicas URDF](https://github.com/ros/urdf_tutorial/blob/ros2/urdf/07-physics.urdf) | Forma del bloque `<inertial>`, masa, origen y componentes del tensor. |
| [ROS REP-103](https://www.ros.org/reps/rep-0103.html) | Convenciones SI y de marcos comunes en ROS. |

<a id="apartado-5-comparacion-y-limites-de-la-estimacion"></a>

## 5. Comparación y límites de la estimación

La validación contrasta entradas y resultados que no siempre miden la misma cosa. El objetivo es descubrir diferencias y caracterizar sus fuentes, no forzar concordancia ni atribuir exactitud a una sola herramienta.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["5.1 Resultado del programa"] --> B["Comparar con laminador"]
    A --> C["Medir pieza real"]
    B --> D["Explicar diferencias y límites"]
    C --> D
    click A "#subapartado-5-1-contraste-con-laminador-y-piezas-reales" "Ir a 5.1"
```

<a id="subapartado-5-1-contraste-con-laminador-y-piezas-reales"></a>

### 5.1. Contraste con laminador y piezas reales

#### Comparar sin mezclar procedencias

Para una misma pieza registra masa calculada, masa estimada por el laminador y masa medida, si existe. Registra el perfil, versión, material, número de ejemplar, instrumento de medida y resolución disponible. La diferencia entre valores es una observación; antes de concluir cuál es más preciso se revisa si estiman el mismo estado y si hubo soportes, brim, purga, humedad u otros elementos añadidos o retirados.

El pesaje comprueba masa total, pero no identifica centro de masas ni tensor. Para validar distribución espacial hacen falta datos geométricos/materiales más ricos, mediciones apropiadas o ensayos diseñados para esa propiedad. Un buen informe describe incertidumbre, repetibilidad y piezas ausentes. Si solo se dispone de una estimación, el URDF debe reflejar su naturaleza y no presentarse como gemelo digital validado.

#### Tabla de resultados y diagnóstico

| Campo | Resultado calculado | Laminador | Pieza real | Interpretación |
|---|---:|---:|---:|---|
| Masa | Propiedad del modelo elegido | Predicción según perfil | Medida con instrumento | Diferencia no localiza por sí sola el error. |
| Dimensión de referencia | Nominal o geometría importada | Cota en preparación | Medición física | Revisar datum, orientación y método. |
| Centro de masas | Sale del modelo espacial | No asumir disponibilidad | Requiere medida/ensayo específico | No se deriva de la masa total. |
| Tensor | Sale de distribución espacial y marcos | No asumir disponibilidad | Requiere método adecuado | Validar marco, unidades y plausibilidad. |

#### Límites del modelo

La calidad de la estimación depende de geometría, densidad, orientación, parámetros de fabricación, variaciones de máquina/material y método de discretización. El programa puede dar una cifra con muchos decimales y aun así tener gran error. Es preferible reportar resolución, análisis de sensibilidad y supuestos que confundir precisión numérica con exactitud física.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tomar la masa de laminador como verdad de referencia. | Comparar su salida con medidas y registrar método/configuración. |
| Usar el peso para afirmar que el centro coincide. | Limitar el pesaje a masa total salvo que haya ensayo espacial adicional. |
| Dar decimales arbitrarios sin incertidumbre. | Redondear según resolución y calidad de datos, y explicar el método. |

> [!NOTE]
> **TODO — Registro de comparación:** medir una pieza y comparar masa/medidas nominales, laminador y cálculo; hacer una segunda impresión o configuración cuando sea viable. El informe separará observación, hipótesis y conclusión.

#### Resumen

La comparación revisa la masa total, las dimensiones y la procedencia por separado. El acuerdo en masa no valida centro de masas ni tensor de inercia.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.2. Datos disponibles en el laminador](Propiedades-Fisicas-Piezas-y-Links-para-URDF#subapartado-1-2-datos-disponibles-en-el-laminador) | Establece qué estimaciones de software se pueden comparar. |
| [4.2. Cálculo e informe](#subapartado-4-2-calculo-agregacion-e-informe) | Produce propiedades y supuestos que se someten a contraste. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [NIST: Additive Manufacturing Part Qualification](https://www.nist.gov/programs-projects/additive-manufacturing-part-qualification) | Cualificación y medición de piezas de fabricación aditiva. |
| [Engineering LibreTexts: momento de inercia](https://eng.libretexts.org/Bookshelves/Mechanical_Engineering/Introductory_Dynamics%3A_2D_Kinematics_and_Kinetics_of_Point_Masses_and_Rigid_Bodies_%28Steeneken%29/03%3A_Rigid_Body_Dynamics/10%3A_Kinetics_of_Rigid_Bodies/10.05%3A_Moment_of_inertia) | Dependencia de la inercia respecto a la distribución y el eje. |

<a id="trabajo-final"></a>

## Trabajo Final

### Árbol de propiedades del brazo robótico

Aplicar el flujo al brazo que se diseña en el tema de FreeCAD/RobotCAD. El entregable será un árbol que, desde el ensamblaje, enumera links y componentes físicos; para cada objeto enlaza geometría, material, datos de laminado, dimensiones nominales y medidas reales disponibles, posición, fuente y estado. El programa calcula o registra masa, centro de masas y tensor por pieza, agrupa componentes por link y produce un informe y URDF/Xacro revisables.

#### Fases y criterio de evaluación

1. **Fijar un caso pequeño.** Escoge un link con una pieza impresa y un componente comercial identificable.
2. **Investigar las entradas.** Inspecciona un proyecto real de QIDI Studio/3MF/salida y registra únicamente campos comprobados.
3. **Elegir y justificar la aproximación.** Define distribución material, resolución, datos de densidad y límites.
4. **Validar matemáticas.** Compara funciones con casos analíticos antes de aplicar al brazo.
5. **Construir el árbol.** Asigna instancias, marcos, piezas y componentes a links sin doble conteo.
6. **Generar propiedades.** Calcula masa, CoM y tensor con unidades y procedencia en cada nivel.
7. **Integrar y contrastar.** Escribe el URDF sin alterar cinemática; compara masa estimada, laminador y mediciones disponibles.
8. **Documentar incertidumbre.** Registra lo omitido, lo medido, lo estimado y el alcance de cada comprobación.

El trabajo no se considerará un gemelo digital validado solo porque exporte un URDF o cargue en Gazebo. Para usar esa expresión como conclusión se necesita evidencia sobre el nivel de correspondencia alcanzado, las mediciones y los límites restantes.

> [!NOTE]
> **TODO — Programa, paquete y visualización:** crear el código completo tras acordar lenguaje y método; incluir pruebas, configuración del brazo, salida por pieza/link/robot, URDF y registro de comparación. Añadir un diagrama del árbol y capturas del informe. Los vídeos que requieran grabación los realizará el usuario.

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [3MF Consortium: especificación](https://3mf.io/spec/) | Estructura e interoperabilidad del formato, con extensiones identificadas. |
| [ROS 2: propiedades físicas URDF](https://github.com/ros/urdf_tutorial/blob/ros2/urdf/07-physics.urdf) | Representación inercial asociada a un link. |
| [NIST: Additive Manufacturing Part Qualification](https://www.nist.gov/programs-projects/additive-manufacturing-part-qualification) | Contraste mediante caracterización de piezas fabricadas. |

## 🧭 Navegación

- 🏠 [Home del repositorio](Home)
- ⬅️ [Hoja anterior: piezas y links](Propiedades-Fisicas-Piezas-y-Links-para-URDF)
- 🌐 [Wiki principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
