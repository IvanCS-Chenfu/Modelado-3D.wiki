# 🛠️ Diseño mecánico y fabricación

> Continuación de [Fundamentos y geometría](Modelado-3D-con-FreeCAD-y-RobotCAD). Esta hoja lleva las piezas paramétricas a componentes, mecanismos y piezas fabricables.

⬅️ [Hoja anterior: fundamentos](Modelado-3D-con-FreeCAD-y-RobotCAD) · ➡️ [Hoja siguiente: integración robótica](RobotCAD-URDF-y-Trabajo-Final)

## 📑 Índice de esta hoja

- [3. Componentes mecánicos y ensamblajes](#apartado-3-componentes-mecanicos-y-ensamblajes)

  - [3.1. Ejes, rodamientos, fijaciones y transmisiones](#subapartado-3-1-ejes-rodamientos-fijaciones-y-transmisiones)

  - [3.2. Ensamblajes, joints e interferencias](#subapartado-3-2-ensamblajes-joints-e-interferencias)

- [4. Tolerancias y fabricación aditiva](#apartado-4-tolerancias-y-fabricacion-aditiva)

  - [4.1. Proceso de impresión y preparación de piezas](#subapartado-4-1-proceso-de-impresion-y-preparacion-de-piezas)

  - [4.2. Tolerancias, ajustes y probetas](#subapartado-4-2-tolerancias-ajustes-y-probetas)

- [5. Criterios de diseño e integración de actuadores](#apartado-5-criterios-de-diseno-e-integracion-de-actuadores)

  - [5.1. Requisitos, componentes reales y envolventes](#subapartado-5-1-requisitos-componentes-reales-y-envolventes)

  - [5.2. Cargas, masas, inercias y comprobaciones mecánicas](#subapartado-5-2-cargas-masas-inercias-y-comprobaciones-mecanicas)

<a id="apartado-3-componentes-mecanicos-y-ensamblajes"></a>

## 3. Componentes mecánicos y ensamblajes

¿Cómo pasa una pieza aislada a ser un mecanismo? Primero se modelan las interfaces que permiten montar ejes, rodamientos, fijaciones y transmisiones. Después se define cómo se relacionan y mueven los componentes.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["3.1 Interfaces mecánicas"] --> B["Modelos de componentes"]
    B --> C["3.2 Ensamblaje y joints"]
    C --> D["Movimiento e interferencias"]
    click A "#subapartado-3-1-ejes-rodamientos-fijaciones-y-transmisiones" "Ir a 3.1"
    click B "#subapartado-3-1-ejes-rodamientos-fijaciones-y-transmisiones" "Ir a 3.1"
    click C "#subapartado-3-2-ensamblajes-joints-e-interferencias" "Ir a 3.2"
    click D "#subapartado-3-2-ensamblajes-joints-e-interferencias" "Ir a 3.2"
```

<a id="subapartado-3-1-ejes-rodamientos-fijaciones-y-transmisiones"></a>

### 3.1. Ejes, rodamientos, fijaciones y transmisiones

El CAD de un componente comercial debe reflejar sus superficies de montaje y dimensiones funcionales. Los detalles internos que no afecten al montaje, movimiento, masa o colisión pueden simplificarse para que el conjunto siga siendo manejable.

#### Modelar un soporte alrededor de un rodamiento

1. Identifica el modelo exacto del rodamiento y consulta su ficha o plano del fabricante. Registra diámetro exterior, ancho, diámetro interior, chaflanes y cualquier hombro o retén que afecte al alojamiento.
2. Modela el volumen envolvente del rodamiento como componente separado. No uses una cota aproximada si el diseño de la carcasa depende de ella.
3. Crea un `Body` para el soporte y fija parámetros para el diámetro de alojamiento, espesor de pared, patrón de tornillos y distancia al borde.
4. Genera la forma exterior con un croquis y `Pad`. Añade el alojamiento con un croquis concéntrico y `Pocket` o `Hole`, según la geometría.
5. Añade patrones de agujeros con cotas controladas. Mantén el acceso a tornillos y herramientas en la orientación real de montaje.
6. Inserta o coloca el rodamiento en un conjunto de revisión. Comprueba que el aro apoya en la cara prevista y que el eje no atraviesa una pared que debería sostenerlo.
7. Selecciona el ajuste con datos del proceso de fabricación y de la función del aro; no asumas que la medida nominal del rodamiento define por sí sola la holgura de la pieza impresa.

Los ejes, rodamientos y fijaciones establecen referencias funcionales. Un modelo de tornillo puede reducirse a su cilindro de paso y cabeza si solo compruebas espacio; para documentación de montaje añade longitud, tipo de cabeza y herramienta requerida. Una correa o engranaje puede representarse mediante geometría simplificada y una relación cinemática si el objetivo es revisar movimiento.

**Práctica del soporte:** [descargar el documento editable](https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Ejercicios/3-Componentes/3.1_Soporte_Rodamiento.FCStd?raw=1). La captura muestra el soporte con el rodamiento y el eje colocados; no se incluye vídeo porque esta práctica reutiliza operaciones explicadas anteriormente.

<div align="center">
  <img src="https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Figuras/3-Componentes/3.1_Soporte_Rodamiento.png?raw=1" alt="Soporte de rodamiento con eje montado en FreeCAD" />
</div>

#### Importar y simplificar un componente STEP

Los actuadores del brazo se han descargado del repositorio de información de [RobStride](https://github.com/RobStride/Product_Information), en la carpeta de modelos **CAN 2.0**. La revisión del STEP debe corresponder al bus y a la variante elegidos; el fabricante también publica modelos CAN FD, que no se deben intercambiar sin comprobar el componente.

| Eje previsto | Modelo | Archivo STEP guardado | Uso en el brazo |
|---|---|---|---|
| J2 — hombro | RobStride RS03 | `RS03-20261030.stp` | Envolvente del actuador del hombro. |
| J3 — codo | RobStride RS02 | `RS02-20261030.stp` | Envolvente del actuador del codo. |
| J1, J4, J5 y J6 | RobStride EduLite 05 (EL05) | `el05.stp` | Un único archivo de la pieza sirve como fuente para las cuatro instancias del mismo modelo. |

Los archivos están en [`repo/Ejercicios/3-Componentes/Descargas/`](https://github.com/IvanCS-Chenfu/Modelado-3D/tree/main/Ejercicios/3-Componentes/Descargas). Se conserva una copia de cada modelo recibido; no se ha alterado su geometría. El archivo EL05 se reutilizará cuatro veces en el ensamblaje, en lugar de mantener cuatro copias idénticas.

##### Flujo de descarga e importación

1. Abre la carpeta oficial del [RS03](https://github.com/RobStride/Product_Information/tree/main/Product%20Literature/CAN2.0/RS03), [RS02](https://github.com/RobStride/Product_Information/tree/main/Product%20Literature/CAN2.0/RS02) o [EL05](https://github.com/RobStride/Product_Information/tree/main/Product%20Literature/CAN2.0/EL05). Comprueba el nombre de la variante y del archivo; no elijas el STEP CAN FD si el diseño usa CAN 2.0.
2. Descarga el archivo `.stp` y guárdalo en `Ejercicios/3-Componentes/Descargas/`. Anota la carpeta fuente y la revisión para poder rastrear el modelo.
3. En FreeCAD, abre el documento del conjunto o crea uno nuevo y usa **Archivo → Importar**. Selecciona el STEP. Importa cada tipo de actuador una vez; las cuatro piezas EL05 se colocarán después como instancias del mismo componente.
4. Comprueba orientación y escala midiendo una dimensión publicada por el fabricante. El STEP sirve como referencia geométrica; la imagen y el vídeo siguientes muestran la importación en FreeCAD.
5. Guarda el documento de trabajo como `.FCStd`, separado de los archivos descargados. Conserva el STEP original y simplifica una copia solo si los detalles ralentizan el ensamblaje. [Descargar el documento de FreeCAD con el RS03 importado](https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Ejercicios/3-Componentes/3.1.Descarga.FCStd?raw=1).
6. Al simplificar, conserva las caras de acoplamiento, el eje de salida, el patrón de tornillos, conectores y el volumen necesario para montaje, cableado y movimiento. Retira detalles internos únicamente cuando no afecten a esas comprobaciones.

Los modelos proceden del repositorio público del fabricante. En la carpeta consultada no se encontró un archivo de licencia; el directorio de descarga registra fuente, fecha e integridad mediante hashes para identificar las copias incluidas en este material didáctico. Para usos fuera de esta práctica, consulta al fabricante las condiciones aplicables.

[3.1.Descarga.webm](https://github.com/user-attachments/assets/ad52bee0-7143-40a0-8c03-1a0af02882a3)

<div align="center">
  <img src="https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Figuras/3-Componentes/3.1.Descarga.png?raw=1" alt="Modelo STEP de un actuador RobStride importado en FreeCAD" />
</div>

| Componente | Dimensiones que suelen ser críticas para integrar | Función de la geometría simplificada |
|---|---|---|
| Rodamiento | diámetros, ancho, caras de apoyo | revisar asiento, eje y colisión |
| Motor/reductora | patrón de montaje, envolvente, eje de salida | reservar espacio y comprobar fijación |
| Tornillo | diámetro, cabeza, longitud útil | verificar paso y acceso de herramienta |
| Correa/polea | diámetros, separación y plano de correa | revisar recorrido y relación geométrica |

> [!NOTE]
> La captura y el vídeo muestran el actuador importado. El STEP original está disponible en `Descargas/` para repetir la práctica; el documento `.FCStd` conserva una instancia del RS03 importado.

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| Diseñar un alojamiento desde una dimensión recordada. | Usa la referencia exacta del fabricante y registra el documento consultado. |
| Importar un STEP muy detallado al ensamblaje. | Simplifica detalles que no cambien montaje, masa o interferencia relevante. |
| No reservar acceso a la tornillería. | Comprueba la herramienta de montaje y su trayectoria, no solo la cabeza del tornillo. |
| Tratar el contacto CAD como prueba de ajuste físico. | Imprime probetas y mide la pieza antes de congelar la tolerancia. |

#### Resumen

El componente comercial fija interfaces que deben medirse en la fuente. La pieza propia debe sostenerlo, permitir montarlo y reservar accesos; la geometría puede simplificarse siempre que conserve lo necesario para revisar la integración.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [4.2. Tolerancias, ajustes y probetas](#subapartado-4-2-tolerancias-ajustes-y-probetas) | Define cómo seleccionar holguras y medir el ajuste impreso. |
| [5.1. Requisitos, componentes reales y envolventes](#subapartado-5-1-requisitos-componentes-reales-y-envolventes) | Integra dimensiones verificadas de actuadores y otros componentes. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [FreeCAD: Import and Export](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Import_Export.md) | Flujos de importación/exportación de formatos CAD. |
| [RobStride: Product Information](https://github.com/RobStride/Product_Information) y carpetas oficiales de [RS03](https://github.com/RobStride/Product_Information/tree/main/Product%20Literature/CAN2.0/RS03), [RS02](https://github.com/RobStride/Product_Information/tree/main/Product%20Literature/CAN2.0/RS02) y [EL05](https://github.com/RobStride/Product_Information/tree/main/Product%20Literature/CAN2.0/EL05) | Procedencia y nombres de los modelos STEP descargados para practicar la integración de actuadores. |
| [Ficha del RS03 CAN 2.0](https://github.com/RobStride/Product_Information/tree/main/Product%20Literature/CAN2.0/RS03) | Referencia de la variante consultada para comprobar dimensiones de integración antes de dimensionar piezas propias. |

<a id="subapartado-3-2-ensamblajes-joints-e-interferencias"></a>

### 3.2. Ensamblajes, joints e interferencias

Un ensamblaje organiza componentes y restringe sus movimientos relativos. Un `joint` describe una relación geométrica entre piezas; no demuestra por sí mismo que el mecanismo soporte cargas ni calcula automáticamente fuerzas. La práctica publicada del soporte, rodamiento y eje sirve como introducción a `Grounded`, `Fixed` y `Revolute`; la actividad siguiente amplía el ejercicio a una cadena cerrada.

#### Crear un ensamblaje revoluto

1. Guarda cada componente como objeto o documento identificable. Comprueba que el eje de rotación y las caras de apoyo están representados correctamente.
2. Crea un nuevo ensamblaje en el banco **Assembly** e inserta la base y el eslabón móvil.
3. Fija (`Ground`) la base para que el solucionador tenga una referencia inmóvil.
4. Selecciona las referencias de conexión de ambas piezas —por ejemplo, caras cilíndricas o datums sobre el eje— y crea un **Revolute Joint**.
5. Revisa la posición y dirección del eje local del joint. Si el componente aparece desplazado o invertido, corrige los datums o la orientación antes de añadir más relaciones.
6. Define límites angulares si el mecanismo tiene topes físicos. Registra de dónde salen esos límites: plano de diseño, ficha de componente o espacio libre.
7. Resuelve el ensamblaje y prueba el movimiento arrastrando el componente o ejecutando una simulación cinemática.
8. Revisa posibles interferencias a lo largo del recorrido. Assembly permite animar el movimiento, pero la documentación del banco no describe un detector continuo de colisiones: inspecciona varias posiciones y verifica geométricamente las zonas dudosas.

Para un movimiento lineal usa un **Slider Joint**; para una unión sin movimiento, un **Fixed Joint**; para rotación y deslizamiento coaxiales, un **Cylindrical Joint**. Las herramientas exactas disponibles dependen de la versión de FreeCAD. La simulación de Assembly puede animar valores de joint; no reemplaza un análisis dinámico ni un solver de contacto físico.

#### Relacionar joint mecánico y joint robótico

Un conjunto mecánico puede tener muchas piezas: rodamientos, poleas, ejes, carcasas y tornillos. El modelo robótico puede abstraerlas en dos `links` y un único joint equivalente si esas piezas no son articulaciones independientes relevantes para el robot. Conserva el ensamblaje detallado para diseño y montaje, y crea una descripción robótica simplificada para cinemática y simulación.

| Joint de Assembly | Movimiento relativo típico | Uso posible |
|---|---|---|
| Fixed | ninguno | carcasa atornillada a una base |
| Revolute | giro alrededor de un eje | articulación de hombro o muñeca |
| Slider | traslación sobre un eje | guía lineal |
| Cylindrical | giro y traslación coaxiales | eje deslizante y giratorio |

#### Práctica introductoria: ensamblaje de un soporte con eje revoluto

El documento de práctica reúne tres componentes: un soporte fijo, un rodamiento unido al soporte y un eje con giro relativo. El árbol muestra un `Grounded Joint`, un `Fixed Joint` y un `Revolute Joint`. La captura deja visible el sistema de referencia local del joint revoluto, cuya orientación determina el eje alrededor del que puede girar el eje.

**Archivos de la práctica:** [abrir el documento editable `.FCStd`](https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Ejercicios/3-Componentes/3.2_Ensamblaje_Revoluto.FCStd?raw=1) · [3.2_Ensamblaje_Revoluto.webm](https://github.com/user-attachments/assets/28616400-9d77-44c2-8fd7-9a337bab6d1d).

<div align="center">
  <img src="https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Figuras/3-Componentes/3.2_Ensamblaje_Revoluto.png?raw=1" alt="Ensamblaje de soporte, rodamiento y eje con los joints Grounded, Fixed y Revolute y el sistema de referencia local del eje visible" />
</div>

Esta práctica introduce la estructura del ensamblaje y la orientación del eje revoluto. La actividad de cuatro barras completa los objetivos de movilidad e inspección del recorrido.

#### Práctica guiada: mecanismo de cuatro barras

El mecanismo tendrá cuatro eslabones y cuatro articulaciones revolutas. Usa estas longitudes entre centros de pivote para obtener una configuración de tipo **manivela-balancín**:

| Eslabón | Distancia entre pivotes | Función |
|---|---:|---|
| Bastidor | 60 mm | Une los dos pivotes fijos y se fija al ensamblaje. |
| Manivela | 20 mm | Eslabón de entrada; es el más corto. |
| Acoplador | 50 mm | Une la manivela con el balancín. |
| Balancín | 40 mm | Eslabón de salida; oscila alrededor del segundo pivote fijo. |

Las longitudes cumplen `20 + 60 < 50 + 40`. Con el bastidor fijo y la manivela corta junto a él, la condición de Grashof predice que la entrada puede dar una vuelta completa, mientras la salida oscila. Es una previsión cinemática ideal: la geometría y las singularidades del mecanismo también afectan al movimiento.

1. Crea cuatro documentos de pieza sencillos: **Bastidor**, **Manivela**, **Acoplador** y **Balancín**. En cada uno, dibuja una barra rectangular con dos agujeros en un mismo croquis y extrúyela con `Pad`. Restringe la distancia entre los centros de los agujeros a la longitud de la tabla. En el bastidor esa distancia separa los pivotes fijos. Usa el mismo diámetro para los cuatro agujeros y un espesor de ejemplo de 4 mm.
2. Para que las barras no se superpongan en sus pivotes, distribúyelas en capas axiales: bastidor a `Z = 0 mm`, manivela y balancín a `Z = 5 mm`, y acoplador a `Z = 10 mm`. Con barras de 4 mm de espesor queda una holgura visual de 1 mm entre capas contiguas. Los ejes de los agujeros deben seguir siendo coaxiales; al crear cada joint, conserva el desfase axial de 5 mm entre las caras de las piezas. Es una simplificación para estudiar el movimiento; no incluye pasadores ni separadores.
3. Crea un documento nuevo, cambia al banco **Assembly** y crea un ensamblaje. Inserta primero el **Bastidor**: al insertar el primer componente, FreeCAD lo fija automáticamente (`Grounded`). Comprueba que aparece un `GroundedJoint` bajo `Joints`. Si ya insertaste otras piezas, selecciónalo en el árbol o en la vista 3D y usa **Assembly → Toggle Grounded** o el botón correspondiente de la barra de herramientas (atajo `G`); no busques esta acción en el menú contextual general de la pieza.
4. Inserta la **Manivela**, el **Acoplador** y el **Balancín**. Antes de unirlos, colócalos aproximadamente en una configuración cerrada y alinea los agujeros. Empieza con una pose que no esté completamente extendida ni plegada: al solver le resulta más fácil resolver una postura alejada de una singularidad.
5. Crea los cuatro `Revolute Joint`, en este orden: Bastidor–Manivela, Manivela–Acoplador, Acoplador–Balancín y Balancín–Bastidor. Para cada uno, selecciona las caras cilíndricas correspondientes de los agujeros (una cara de cada componente) y pulsa **Revolute Joint**. Revisa el marcador del joint: el eje local debe coincidir con el eje de los agujeros. Ajusta el offset axial para mantener la separación entre las capas; no desplaces los centros de los pivotes en X o Y.
6. Resuelve el ensamblaje. El mecanismo plano ideal tiene un grado de libertad: al arrastrar la manivela, el resto debe acompañar el movimiento y el lazo debe permanecer cerrado. Si el solver falla, vuelve a una pose inicial más favorable, comprueba la correspondencia de agujeros y ejes, y revisa si hay una unión duplicada o mal referenciada.
7. En FreeCAD 1.1 o posterior, activa el ensamblaje y usa **Assembly → Create Simulation**. Añade un movimiento al `Revolute Joint` de la manivela, genera la simulación y reprodúcela. La simulación anima la cinemática del joint; no calcula cargas, esfuerzos ni contacto físico.
8. Inspecciona al menos cuatro poses de la vuelta, además de las intermedias. Comprueba que el lazo no se abre y que las barras no se penetran fuera de las zonas previstas de los pivotes. El banco Assembly no documenta una detección continua de colisiones durante la reproducción. Para estudiar una pose dudosa, usa `Part → Boolean → Common` entre dos sólidos y revisa si el volumen común es real o corresponde a la geometría simplificada del apoyo.
9. Guarda el ensamblaje válido. Si el solver falla, revisa las referencias y añade las juntas de una en una; no hace falta conservar una copia con juntas duplicadas para completar esta práctica.

Para una estimación inicial de la movilidad de un mecanismo plano con solo articulaciones revolutas se usa `M = 3(n − 1) − 2j`. Aquí hay `n = 4` eslabones contando el bastidor y `j = 4` articulaciones, por lo que `M = 1`. Es un criterio de movilidad para el modelo plano ideal; las configuraciones singulares y las restricciones geométricas especiales requieren interpretación adicional.

**Recursos de la práctica:** [abrir el ensamblaje editable de cuatro barras `.FCStd`](https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Ejercicios/3-Componentes/3.2_Mecanismo_Cuatro_Barras.FCStd?raw=1) · [ver el vídeo de movimiento y revisión del mecanismo](https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Figuras/3-Componentes/3.2_Mecanismo_Cuatro_Barras.webm).

<div align="center">
  <img src="https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Figuras/3-Componentes/3.2_Mecanismo_Cuatro_Barras.png?raw=1" alt="Mecanismo de cuatro barras ensamblado en FreeCAD" />
</div>

El archivo contiene el bastidor fijado y las cuatro uniones `Revolute` que forman un mecanismo de un grado de libertad. El vídeo muestra el movimiento de la manivela y la inspección de distintas poses. La captura permite identificar la geometría ensamblada; el documento `.FCStd` conserva las piezas y juntas para explorar el mecanismo en FreeCAD.

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| El ensamblaje se mueve entero. | Fija un componente base o `Ground` antes de definir joints. |
| La pieza gira alrededor de un eje desplazado. | Inspecciona el sistema local del joint y las referencias seleccionadas. |
| Hay sobre-restricción o el solver falla. | Añade joints de uno en uno y elimina relaciones redundantes. |
| La animación parece correcta, pero puede haber piezas solapadas. | Inspecciona poses intermedias; para una pose concreta, contrasta el volumen común de los sólidos y separa el contacto previsto del choque. |
| Se interpreta la animación como cálculo de fuerzas. | Trátala como comprobación cinemática; las fuerzas y deformaciones requieren análisis específico. |

#### Resumen

Fija una base, crea relaciones de movimiento coherentes y revisa ejes, límites y colisiones. Mantén separadas la representación mecánica detallada y la cadena robótica simplificada cuando tengan propósitos distintos.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [6.1. Links, joints, ejes y propiedades del modelo](RobotCAD-URDF-y-Trabajo-Final#subapartado-6-1-links-joints-ejes-y-propiedades-del-modelo) | Abstrae el ensamblaje como la estructura del robot. |
| [5.2. Cargas, masas e inercias](#subapartado-5-2-cargas-masas-inercias-y-comprobaciones-mecanicas) | Añade propiedades físicas que la animación cinemática no calcula. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [FreeCAD: Assembly Workbench](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Assembly_Workbench.md), [Toggle Grounded](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Assembly_ToggleGrounded.md) y [Create Simulation](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Assembly_CreateSimulation.md) | Joints incluidos, fijación del bastidor, inserción de componentes y flujo de animación cinemática en FreeCAD 1.1. |
| [FreeCAD: Assembly](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Assembly.md) | Workbench integrado y advertencia sobre mezclar workbenches de ensamblaje distintos. |
| [FreeCAD: Part Common](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Part_Common.md) | Obtiene el volumen común de dos sólidos para inspeccionar una pose concreta. |
| [On the derivation and application of mobility formulas](https://www.iri.upc.edu/people/ros/Master/2011/modul-1-derivation-mobility.pdf) | Criterio de movilidad planar y límites de su aplicación. |

<a id="apartado-4-tolerancias-y-fabricacion-aditiva"></a>

## 4. Tolerancias y fabricación aditiva

¿Por qué dos piezas que tienen la misma medida nominal no siempre encajan? El proceso, material, orientación y parámetros influyen en las dimensiones finales. Por eso las holguras funcionales se definen y comprueban con piezas fabricadas, no se copian de una cifra universal.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["4.1 Orientación y proceso"] --> B["Pieza fabricada"]
    B --> C["4.2 Medición de probetas"]
    C --> D["Ajuste documentado"]
    click A "#subapartado-4-1-proceso-de-impresion-y-preparacion-de-piezas" "Ir a 4.1"
    click B "#subapartado-4-1-proceso-de-impresion-y-preparacion-de-piezas" "Ir a 4.1"
    click C "#subapartado-4-2-tolerancias-ajustes-y-probetas" "Ir a 4.2"
    click D "#subapartado-4-2-tolerancias-ajustes-y-probetas" "Ir a 4.2"
```

<a id="subapartado-4-1-proceso-de-impresion-y-preparacion-de-piezas"></a>

### 4.1. Proceso de impresión y preparación de piezas

El modelo CAD describe una forma nominal. El laminador convierte esa forma en trayectorias de fabricación y la impresora deposita material según material, boquilla, capas, refrigeración y orientación. Una pieza puede ser geométricamente correcta en CAD y fallar por soportes, contracción, delaminación o por no poder montarse.

#### Preparar una pieza para imprimir

1. Asegúrate de que el objeto es un sólido cerrado y que no contiene caras o cuerpos accidentales.
2. Define la función de la pieza: ¿qué caras apoyan?, ¿qué agujeros alojan fijaciones?, ¿qué dirección soportará la carga?, ¿qué superficies deben quedar accesibles?
3. Elige una orientación que equilibre resistencia por capas, acabado funcional, necesidad de soportes y tiempo de impresión.
4. Exporta el sólido a un formato de malla aceptado por el laminador, normalmente STL o 3MF según el flujo. Conserva el archivo paramétrico nativo como fuente editable; una malla no conserva el historial de operaciones CAD.
5. Abre la malla en el laminador y comprueba escala, orientación, soportes, paredes, infill y vista previa de capas. No aceptes automáticamente los valores por defecto para una pieza estructural.
6. Imprime una pieza de prueba antes de fabricar el conjunto completo. Revisa visualmente capas, deformaciones, agujeros, superficies de apoyo y dimensiones funcionales.
7. Registra material, perfil, boquilla, altura de capa, orientación y mediciones para interpretar el resultado.

La dirección de capas puede cambiar el comportamiento mecánico; la pieza no debe considerarse isotrópica sin evidencia. Las paredes delgadas, voladizos, puentes y agujeros horizontales requieren atención. El laminador puede compensar ciertas geometrías, pero la compensación depende de la impresora y del perfil usado.

| Decisión | Pregunta de diseño |
|---|---|
| Orientación | ¿Qué caras necesitan precisión y en qué dirección actúa la carga? |
| Soportes | ¿Puede cambiarse la forma u orientación para reducir soportes sin perjudicar la función? |
| Paredes | ¿El espesor puede formarse con el ancho de extrusión y perímetros elegidos? |
| Exportación | ¿La escala y la resolución de la malla conservan la geometría necesaria? |

> [!NOTE]
> **TODO — Capturas y modelo:** mostrar la orientación de una pieza estructural en el laminador y una variante rediseñada para reducir soportes; permitirá comparar anisotropía, acabado y accesibilidad.

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| Exportar una cara o superficie abierta. | Comprueba que el sólido está cerrado antes de laminar. |
| Imprimir el brazo completo antes de validar piezas. | Prueba primero uniones, alojamientos y soportes críticos en probetas. |
| Suponer que el filamento impreso tiene las mismas propiedades en todas las direcciones. | Considera orientación y adhesión entre capas; valida con piezas de prueba. |
| Perder la fuente paramétrica al guardar solo STL. | Conserva `.FCStd` y exporta la malla como archivo de fabricación derivado. |

#### Resumen

La orientación y el laminado forman parte del diseño. Conserva la fuente editable, inspecciona la vista previa de capas y fabrica probetas antes de comprometer muchas piezas.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [4.2. Tolerancias, ajustes y probetas](#subapartado-4-2-tolerancias-ajustes-y-probetas) | Mide el efecto del proceso en dimensiones funcionales. |
| [7.4. Impresión, montaje y validación final](RobotCAD-URDF-y-Trabajo-Final#subapartado-7-4-impresion-montaje-y-validacion-final) | Aplica el flujo al brazo y registra desviaciones. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [Prusa: Modeling with 3D printing in mind](https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135) | Espesores, voladizos, orientación y holguras como decisiones de diseño para impresión. |
| [NIST: Additive Manufacturing Part Qualification](https://www.nist.gov/programs-projects/additive-manufacturing-part-qualification) | Medición, caracterización y limitaciones de la cualificación de piezas AM. |

<a id="subapartado-4-2-tolerancias-ajustes-y-probetas"></a>

### 4.2. Tolerancias, ajustes y probetas

Una dimensión nominal indica el tamaño previsto; una tolerancia establece el intervalo aceptable. Un ajuste describe cómo interactúan dos dimensiones, como eje y agujero. La impresión FDM/FFF no garantiza una dimensión exacta por el simple hecho de modelarla con ese valor.

#### Diseñar una unión eje-agujero

1. Define la función: ¿el eje debe deslizar, girar con poco juego, quedar fijo a presión o poder desmontarse?
2. Identifica qué superficies hacen funcionar la unión y qué dimensiones son críticas.
3. Selecciona una primera diferencia nominal entre agujero y eje basada en el proceso y la impresora disponibles. No existe un valor que valga para todas las máquinas, materiales, orientaciones y geometrías.
4. Modela una probeta con varios pares de diámetros o anchos, marcados con su medida nominal.
5. Imprime la probeta con la misma orientación y parámetros que tendrá la pieza final.
6. Mide con el instrumento adecuado y registra la medida real, dirección, material y perfil de impresión.
7. Ensambla cada pareja y clasifica el resultado: juego, transición o interferencia. Repite si cambias de material, orientación o perfil.
8. Aplica el ajuste elegido al CAD y revisa la acumulación de tolerancias en el conjunto completo.

Para un agujero nominal de 10 mm y un eje nominal de 10 mm no se puede deducir de esas dos cifras si encajarán. Hay que conocer límites dimensionales de ambas piezas y cómo el proceso produce las superficies. Las tolerancias geométricas controlan también forma, orientación y posición; son útiles cuando la función depende de coaxialidad, perpendicularidad o posición relativa, pero su especificación completa requiere consultar la norma técnica aplicable.

#### Acumulación de tolerancias

Cuando varias dimensiones forman una cadena, sus desviaciones pueden desplazar una interfaz final. Como primera aproximación educativa, suma los extremos desfavorables para obtener un límite conservador; los métodos estadísticos requieren conocer distribuciones y condiciones del proceso y no deben aplicarse por asumir que las desviaciones se compensan.

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| Asignar la misma holgura a todos los materiales. | Imprime y mide para cada combinación relevante de máquina, material y orientación. |
| Confundir resolución de malla con precisión dimensional. | La densidad de triángulos no corrige calibración, contracción ni deformación. |
| Especificar una tolerancia sin indicar superficie o función. | Relaciona cada control dimensional con una interfaz y método de inspección. |
| Ignorar la cadena de dimensiones del ensamblaje. | Revisa cotas acumuladas entre datums funcionales. |

> [!NOTE]
> **TODO — Probeta, fotos y registro:** generar una serie de agujeros/ejes con cotas nominales, imprimirla en la impresora/material elegidos y añadir fotos, medidas y criterio de selección de ajuste; permitirá derivar holguras del proceso real.

#### Resumen

Las tolerancias comunican límites funcionales. Para impresión 3D, una probeta propia y medidas registradas permiten elegir holguras razonables; el ajuste final depende del proceso, la pieza y la función.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [3.1. Ejes, rodamientos, fijaciones y transmisiones](#subapartado-3-1-ejes-rodamientos-fijaciones-y-transmisiones) | Aplica ajustes a componentes mecánicos. |
| [7.3. Estructura de seis ejes y cableado](RobotCAD-URDF-y-Trabajo-Final#subapartado-7-3-estructura-de-seis-ejes-y-cableado) | Las holguras y posiciones afectan a la muñeca modular y las articulaciones. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [Prusa: FAQ sobre precisión de impresión](https://help.prusa3d.com/article/faq-frequently-asked-questions_1932) | La precisión depende de máquina, calibración y material; sus valores se refieren a sus equipos probados. |
| [NIST: GD&T en fabricación aditiva](https://www.nist.gov/publications/investigating-role-geometric-dimensioning-and-tolerancing-additive-manufacturing) | Retos de tolerancias en geometrías AM y características funcionales. |

<a id="apartado-5-criterios-de-diseno-e-integracion-de-actuadores"></a>

## 5. Criterios de diseño e integración de actuadores

El modelo debe reservar espacio para componentes reales y permitir montaje y mantenimiento. Antes de cerrar una carcasa, define requisitos, localiza datos de componentes y calcula si la arquitectura propuesta tiene sentido. Los objetivos actuales del brazo son preliminares.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["5.1 Requisitos y fichas"] --> B["Envolventes e interfaces"]
    B --> C["5.2 Masa y centro de gravedad"]
    C --> D["Par, rigidez y comprobación"]
    click A "#subapartado-5-1-requisitos-componentes-reales-y-envolventes" "Ir a 5.1"
    click B "#subapartado-5-1-requisitos-componentes-reales-y-envolventes" "Ir a envolventes"
    click C "#subapartado-5-2-cargas-masas-inercias-y-comprobaciones-mecanicas" "Ir a 5.2"
    click D "#subapartado-5-2-cargas-masas-inercias-y-comprobaciones-mecanicas" "Ir a comprobaciones"
```

<a id="subapartado-5-1-requisitos-componentes-reales-y-envolventes"></a>

### 5.1. Requisitos, componentes reales y envolventes

El texto de partida propone un brazo de 6 DoF, 1 m de alcance, 1 kg de carga útil y presupuesto máximo de 900 €. También propone como inicio seis actuadores BLDC integrados: RS03 en el hombro, RS02 con correa 3:1 en el codo, y cuatro EduLite 05 para base y muñeca; una compensación gravitatoria para el hombro; perfiles de aluminio y piezas impresas. Estos datos se registran como objetivos y candidatos recibidos, no como especificaciones comprobadas.

#### Definir qué significa cada objetivo

Antes de dimensionar hay que decidir:

- Desde qué datum se mide el alcance de 1 m y hasta qué punto del efector final.
- Si el kilogramo de carga útil incluye el efector, adaptadores y cableado distal.
- En qué orientación y postura debe sostenerse la carga y si se exige una condición estática, movimiento lento o aceleración concreta.
- Qué partidas entran en los 900 €: impuestos, transporte, filamento, herramientas, protecciones, fuente y adaptadores.
- Qué partes se imprimirán y cuáles serán comerciales o de aluminio.

Estos acuerdos convierten una intención en criterios que pueden verificarse. Sin ellos, una estimación de par o un presupuesto puede estar contestando una pregunta diferente a la del proyecto.

#### Integrar un componente a partir de una ficha

1. Elige la variante exacta y guarda el enlace y fecha de la ficha técnica.
2. Extrae dimensiones de montaje, masa, eje de salida, tensión, corriente, par nominal y condiciones térmicas cuando el fabricante las publique.
3. Distingue los valores continuos de los picos y comprueba las condiciones bajo las que se midieron.
4. Importa el STEP del fabricante si está disponible; verifica escala con una dimensión de la ficha.
5. Crea la envolvente mecánica y las interfaces, incluyendo cable y conector, disipación, fijaciones y acceso de servicio.
6. Añade carcasas y soportes alrededor de esa envolvente, no alrededor de una forma exterior imaginada.
7. Registra cada supuesto no confirmado y qué dimensiones cambiarían si se sustituye el actuador.

Los modelos comerciales y sus especificaciones pueden cambiar de revisión o proveedor. En esta primera wiki no fijamos todavía una lista de compra, datos de precio ni una arquitectura irreversible. Los candidatos se contrastarán antes de dimensionar el prototipo y podrán modificarse con el usuario.

##### Obtener una envolvente aproximada desde un STEP

Para el RobStride RS03 se importa el STEP disponible en [Descargas](https://github.com/IvanCS-Chenfu/Modelado-3D/tree/main/Ejercicios/3-Componentes/Descargas) y se conserva el archivo original. La envolvente es una caja alineada con los ejes de la orientación actual del modelo. Sirve para estimar el espacio exterior ocupado en esa orientación, pero no reemplaza las cotas de montaje ni describe la geometría de las interfaces.

En FreeCAD, selecciona el objeto STEP importado y abre la consola de Python. Ejecuta:

```python
o=Gui.Selection.getSelection()[0]; b=o.Shape.BoundBox; print("X:",b.XLength,"Y:",b.YLength,"Z:",b.ZLength)
```

La consola muestra las longitudes de la caja envolvente en X, Y y Z. Para esta orientación del RS03 se obtuvieron aproximadamente **98,54 × 100,20 × 56,60 mm**. Al reorientar el modelo y repetir la consulta, las longitudes pueden cambiar porque la caja se alinea con los ejes de esa orientación. Con las medidas obtenidas se crea una caja de referencia y se coloca manualmente en el centro del actuador; el comando calcula sus dimensiones, pero no crea ni centra la caja. Cada caja representa una orientación concreta, no todo el volumen que ocupa el actuador durante el movimiento del brazo.

<p align="center">
  <img src="https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Figuras/5-Criterios_Dise%C3%B1o/5.1_Envolvente_RS03.png?raw=1" alt="Modelo STEP del RS03 y caja envolvente aproximada en FreeCAD" />
</p>

[Ver el vídeo: obtener y comprobar las dimensiones de la envolvente](https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Figuras/5-Criterios_Dise%C3%B1o/5.1_Envolvente_RS03.webm)

**Archivos de práctica:** [proyecto FreeCAD con la envolvente](https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Ejercicios/5-Criterios_Dise%C3%B1o/5.1_Envolvente_RS03.FCStd?raw=1) · [STEP original del RS03](https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Ejercicios/3-Componentes/Descargas/RS03-20261030.stp)

> [!NOTE]
> **Pendiente — interfaces CAD:** cuando se seleccionen los actuadores, preparar sus envolventes y referencias de montaje a partir de los STEP y planos del fabricante. La caja exterior ayuda a reservar espacio, pero no confirma por sí sola el ajuste ni el patrón de fijación.

#### Modularidad, cableado y mantenimiento

Diseñar modularmente significa definir interfaces que permitan reemplazar un subsistema sin rediseñar todo el brazo. Para cada interfaz registra datum, patrón de tornillos, centrado, longitud de conectores, espacio de herramientas y paso de cables. La muñeca tendrá una interfaz común para montar pinza, módulo de destornillador y superficie plana. La conexión mecánica se dimensionará primero; las conexiones eléctricas o de control de una herramienta dependerán de la decisión de hardware.

Los cables deben seguir el movimiento sin pinzarse, tensarse ni superar las condiciones indicadas por su fabricante. Reserva volumen para conectores y radios de curvatura recomendados; comprueba las posiciones límite de cada joint. La ventilación y disipación también dependen del actuador y del perfil de operación, por lo que no se definirán agujeros decorativos sin analizar fuente de calor y flujo de aire.

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| Diseñar el soporte sin saber la variante del motor. | Congela la referencia de componente o parametriza la interfaz con supuestos marcados. |
| Comparar par pico con una demanda continua. | Separa condiciones de operación y verifica el dato continuo en la ficha del fabricante. |
| Olvidar el cableado al revisar interferencias. | Modela una envolvente de cable y revisa todo el recorrido articular. |
| Cambiar un módulo y descubrir que no hay acceso a tornillos. | Incluye montaje, desmontaje y herramienta en la revisión del CAD. |

#### Resumen

Los requisitos deben ser medibles y los componentes deben integrarse desde sus fichas, envolventes e interfaces. Mantener una tabla de decisiones ayuda a cambiar hardware sin perder la relación entre requisitos y CAD.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [5.2. Cargas, masas, inercias y comprobaciones mecánicas](#subapartado-5-2-cargas-masas-inercias-y-comprobaciones-mecanicas) | Comprueba fuerzas y pares a partir de masas y geometría. |
| [7.1. Requisitos y arquitectura del brazo](RobotCAD-URDF-y-Trabajo-Final#subapartado-7-1-requisitos-y-arquitectura-del-brazo) | Convierte los objetivos iniciales en un plan dimensionable. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [FreeCAD: Part scripting](https://github.com/FreeCAD/FreeCAD-documentation-docusaurus/blob/Stable/docs/python-scripting/part-scripting.md) | Uso de `BoundBox` para consultar la caja que contiene una forma. |
| [Documentación oficial de RobStride](https://github.com/RobStride/Product_Information) | Procedencia de los modelos STEP y consulta de las fichas y planos del actuador. |

<a id="subapartado-5-2-cargas-masas-inercias-y-comprobaciones-mecanicas"></a>

### 5.2. Cargas, masas, inercias y comprobaciones mecánicas

La masa de cada eslabón y su distancia a una articulación influyen en el par gravitatorio. Una primera estimación estática permite detectar órdenes de magnitud, pero no basta para elegir un motor: también importan aceleración, fricción, eficiencia, flexión, temperatura y condiciones de control.

#### Estimar el par gravitatorio

Para una masa puntual a distancia perpendicular (r) del eje, el módulo del par gravitatorio es:

\[
\tau = m g r
\]

Para varias masas, suma las contribuciones según su posición y orientación respecto al eje:

\[
\tau_g = \sum_i m_i g r_{i,\perp}
\]

En el brazo, incluye carga útil, efector, motores distales, tornillería, cableado y eslabones. Para un cuerpo distribuido usa su centro de masa; FreeCAD puede mostrar propiedades de forma, pero la masa requiere densidad/material real o una masa asignada. Si el material, porcentaje de relleno o construcción no están verificados, registra el supuesto.

#### Procedimiento de primera estimación

1. Divide el brazo en links y componentes que se mueven con cada eje.
2. Obtén masa y centro de gravedad de cada pieza a partir de material/densidad o medición.
3. Elige una postura de análisis, por ejemplo el brazo extendido horizontal, y documenta sus coordenadas.
4. Calcula la distancia perpendicular del centro de masa de cada componente al eje de giro.
5. Suma (m g r_{\perp}) para las masas que la articulación sostiene.
6. Compara la demanda con la capacidad del actuador en las condiciones continuas indicadas por el fabricante; añade eficiencias y factores apropiados solo con una justificación documentada.
7. Repite con la herramienta y carga útil previstas y con otras posturas relevantes.
8. Trata compensación por muelle, transmisión o contrapeso como otro subsistema que requiere cálculo, límites de recorrido y pruebas.

La compensación gravitatoria puede descargar parte del par de un eje, pero no confirma por sí sola la capacidad de sostener la carga. Para estudiar aceleración hay que considerar inercia rotacional y dinámica del conjunto. El momento de inercia depende de cómo se distribuye masa respecto al eje, no solo del peso total.

> [!NOTE]
> **TODO — Hoja de cálculo:** construir un ejemplo de par gravitatorio con varias masas y centros de gravedad conocidos; permitirá comparar la articulación extendida con una postura recogida y dejar visibles los supuestos.

#### Rigidez y FEM

Un brazo largo puede flexionarse y perder precisión aunque el URDF se vea perfecto. Revisa longitud libre, sección, uniones, orientación de capas y material. Un análisis FEM depende de geometría, material, restricciones, contactos y cargas; una malla coloreada no constituye verificación si no se justifican esos supuestos ni se contrasta con medición.

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| Usar solo la carga útil para calcular par. | Incluye todas las masas distales y sus centros de gravedad. |
| Usar distancia al origen en vez del brazo perpendicular. | Calcula el brazo de palanca perpendicular a la fuerza gravitatoria. |
| Comparar demanda estática con par pico. | Revisa valores continuos y condiciones térmicas del fabricante. |
| Asumir que FEM demuestra seguridad. | Documenta modelo, condiciones de contorno, propiedades y validación física. |

#### Resumen

La distribución de masa y la postura determinan el esfuerzo gravitatorio. Las estimaciones iniciales orientan el diseño, mientras que la selección final exige datos reales, análisis de movimiento y pruebas prudentes.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [6.1. Links, joints, ejes y propiedades del modelo](RobotCAD-URDF-y-Trabajo-Final#subapartado-6-1-links-joints-ejes-y-propiedades-del-modelo) | El URDF requiere masa e inercia para los links. |
| [7.2. Actuador y articulación de referencia](RobotCAD-URDF-y-Trabajo-Final#subapartado-7-2-actuador-y-articulacion-de-referencia) | Integra el cálculo en una articulación real del diseño. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [OpenStax: rotational inertia](https://openstax.org/books/college-physics/pages/10-3-dynamics-of-rotational-motion-rotational-inertia) | Relación de masa, distancia al eje e inercia rotacional. |
| [ROS 2: modelo móvil URDF](https://docs.ros.org/en/rolling/Tutorials/Intermediate/URDF/Building-a-Movable-Robot-Model-with-URDF.html) | Propiedades de links/joints y límites articulares en un modelo móvil. |

## 🧭 Navegación

- ⬅️ [Hoja anterior: fundamentos y geometría](Modelado-3D-con-FreeCAD-y-RobotCAD)
- ➡️ [Hoja siguiente: RobotCAD, URDF y trabajo final](RobotCAD-URDF-y-Trabajo-Final)
- 🏠 [Inicio de esta wiki](Home)
