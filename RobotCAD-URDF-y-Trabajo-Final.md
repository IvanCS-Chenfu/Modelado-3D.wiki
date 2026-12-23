# 🤖 RobotCAD, URDF, MCP y trabajo final

> Esta hoja convierte el conjunto mecánico en una descripción robótica, explica una integración MCP con FreeCAD y reúne el proyecto final. Continúa desde [Diseño mecánico y fabricación](Diseno-Mecanico-y-Fabricacion).

⬅️ [Hoja anterior: diseño mecánico y fabricación](Diseno-Mecanico-y-Fabricacion)

## 📑 Índice de esta hoja

- [5. Modelo robótico, RobotCAD y Gazebo](#apartado-5-modelo-robotico-robotcad-y-gazebo)

  - [5.1. Links, joints, ejes y propiedades del modelo](#subapartado-5-1-links-joints-ejes-y-propiedades-del-modelo)

  - [5.2. RobotCAD y exportación a URDF/Xacro](#subapartado-5-2-robotcad-y-exportacion-a-urdfxacro)

  - [5.3. Comprobación del modelo en Gazebo](#subapartado-5-3-comprobacion-del-modelo-en-gazebo)

- [6. Integración de Codex con FreeCAD mediante MCP](#apartado-6-integracion-de-codex-con-freecad-mediante-mcp)

  - [6.1. Instalación y configuración del MCP](#subapartado-6-1-instalacion-y-configuracion-del-mcp)

  - [6.2. Inspección, modificación y verificación de un modelo](#subapartado-6-2-inspeccion-modificacion-y-verificacion-de-un-modelo)

- [7. Proyecto final: brazo robótico de 6 DoF](#apartado-7-proyecto-final-brazo-robotico-de-6-dof)

  - [7.1. Requisitos y arquitectura del brazo](#subapartado-7-1-requisitos-y-arquitectura-del-brazo)

  - [7.2. Actuador y articulación de referencia](#subapartado-7-2-actuador-y-articulacion-de-referencia)

  - [7.3. Estructura de seis ejes y cableado](#subapartado-7-3-estructura-de-seis-ejes-y-cableado)

  - [7.4. Impresión, montaje y validación final](#subapartado-7-4-impresion-montaje-y-validacion-final)

- [Trabajo Final](#trabajo-final)

<a id="apartado-5-modelo-robotico-robotcad-y-gazebo"></a>

## 5. Modelo robótico, RobotCAD y Gazebo

El conjunto CAD puede contener muchos componentes de ingeniería, pero el modelo robótico necesita describir cuerpos rígidos, conexiones móviles, geometría visible, colisiones y propiedades físicas. Esta abstracción permite inspeccionar la cinemática y cargar el robot en herramientas ROS/Gazebo.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["5.1 Links, joints y frames"] --> B["5.2 Estructura RobotCAD"]
    B --> C["URDF/Xacro y mallas"]
    C --> D["5.3 Carga en Gazebo"]
    D --> E["Inspección y corrección"]
    click A "#subapartado-5-1-links-joints-ejes-y-propiedades-del-modelo" "Ir a 5.1"
    click B "#subapartado-5-2-robotcad-y-exportacion-a-urdfxacro" "Ir a 5.2"
    click C "#subapartado-5-2-robotcad-y-exportacion-a-urdfxacro" "Ir a exportación"
    click D "#subapartado-5-3-comprobacion-del-modelo-en-gazebo" "Ir a 5.3"
    click E "#subapartado-5-3-comprobacion-del-modelo-en-gazebo" "Ir a validación"
```

<a id="subapartado-5-1-links-joints-ejes-y-propiedades-del-modelo"></a>

### 5.1. Links, joints, ejes y propiedades del modelo

URDF representa el robot como una estructura conectada: cada `link` es un cuerpo rígido y cada `joint` describe la relación entre un cuerpo padre y uno hijo. El modelo básico tiene forma de árbol con un link raíz. El ensamblaje detallado de FreeCAD se puede simplificar al abstraer las piezas que no necesitan aparecer como movimientos independientes.

#### Separar el modelo en links y joints

1. Decide cuál es la base fija del robot y nómbrala como link raíz.
2. Recorre la cadena mecánica desde la base hasta el efector final. Marca cada cuerpo que se mueve como unidad rígida independiente.
3. Para cada conexión, registra qué link es padre, cuál es hijo, dónde está el origen del joint y en qué dirección apunta su eje.
4. Asigna tipo de joint: `fixed` para unión rígida; `revolute` para giro con límites angulares; `continuous` para giro sin límites angulares finitos; `prismatic` para traslación. El tipo debe corresponder al diseño mecánico y al recorrido permitido.
5. Define límites de posición y, cuando aplique, velocidad/esfuerzo según documentación del mecanismo y hardware. No deduzcas límites de lo que parece moverse en pantalla.
6. Comprueba la cadena visualmente y con una articulación cada vez. Si un eslabón se mueve alrededor del punto equivocado, revisa el origen y orientación del joint.

Un modelo de transmisión puede contener muchos ejes internos, engranajes y rodamientos, mientras que el URDF use un joint equivalente entre dos eslabones. Esta simplificación es útil para representar la cinemática, pero no modela cada engranaje, fricción, holgura o elasticidad.

#### Visual, colisión e inercia

Cada link puede tener una geometría `visual` para representar su aspecto, una geometría `collision` para detectar contactos y datos `inertial` para masa, centro de masa e inercia. Las dos geometrías no tienen por qué ser iguales. Para el cálculo de colisiones suele convenir una forma más simple que la malla visual, siempre que conserve el volumen relevante.

| Elemento | Pregunta que responde | Criterio de diseño |
|---|---|---|
| `visual` | ¿Qué forma debe verse? | Puede conservar detalles y apariencia necesarios para inspección. |
| `collision` | ¿Qué volumen debe contar en colisiones? | Simplifica detalles y evita mallas innecesariamente pesadas. |
| `inertial` | ¿Qué masa y distribución de masa tiene el link? | Usa unidades coherentes y datos de masa/centro de gravedad defendibles. |
| `joint` | ¿Cómo se conecta y mueve el link hijo? | Define padre, hijo, origen, eje y límites válidos. |

El marco `inertial` no debe colocarse arbitrariamente: su origen representa el centro de masa según la definición del modelo y la matriz de inercia está expresada en ese marco. El fabricante o FreeCAD pueden proporcionar masa y propiedades si la densidad/material y geometría representan el objeto real. En piezas impresas, el relleno y la orientación pueden cambiar la masa respecto al sólido macizo; pesa las piezas cuando sea posible y registra aproximaciones.

#### Unidades y marcos

Mantén un sistema consistente para longitudes, masas y ángulos. REP-103 recomienda unidades SI y convenciones de ejes para ROS; las mallas importadas deben comprobarse porque un error de escala de milímetros a metros cambia drásticamente el tamaño aparente. Cada malla debe quedar posicionada en relación con el marco del link al que pertenece.

#### Errores frecuentes

| Error | Cómo reconocerlo o corregirlo |
|---|---|
| El joint gira alrededor de un punto desplazado. | Comprueba su origen y orientación respecto al link padre y al hijo. |
| El brazo se ve bien, pero las colisiones son enormes o invisibles. | Muestra colisiones en el visor y revisa su malla, escala y transformación. |
| Se usa la misma malla detallada para visual y colisión. | Simplifica las formas de colisión sin eliminar partes que realmente deban evitar contacto. |
| Se asigna inercia ficticia o no positiva. | Recalcula a partir de masa y geometría; inspecciona valores y marco de referencia. |
| El robot aparece a escala incorrecta. | Confirma unidades del CAD, factor de escala y unidades del archivo de malla. |

> [!NOTE]
> **TODO — Diagrama y modelo de práctica:** representar en un archivo pequeño la misma pieza como visual y como colisión simplificada, con un link y un joint; permitirá comparar geometría, marcos y propiedades.

#### Resumen

La cadena de links y joints define la cinemática; visual, colisión e inercia cubren necesidades distintas. La geometría correcta no basta si marcos, escalas, límites y masas no corresponden al diseño.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [3.2. Ensamblajes, joints e interferencias](Diseno-Mecanico-y-Fabricacion#subapartado-3-2-ensamblajes-joints-e-interferencias) | Compara joints mecánicos de Assembly con la abstracción robótica. |
| [4.2. Cargas, masas, inercias y comprobaciones](Diseno-Mecanico-y-Fabricacion#subapartado-4-2-cargas-masas-inercias-y-comprobaciones-mecanicas) | Aporta datos para las propiedades físicas de cada link. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [ROS 2: building a visual robot model with URDF](https://docs.ros.org/en/rolling/Tutorials/Intermediate/URDF/Building-a-Visual-Robot-Model-with-URDF-from-Scratch.html) | Links, joints, árbol URDF, orígenes y geometría visual. |
| [ROS 2: building a movable robot model](https://docs.ros.org/en/rolling/Tutorials/Intermediate/URDF/Building-a-Movable-Robot-Model-with-URDF.html) | Tipos de joints, ejes y límites de movimiento. |
| [ROS REP-103](https://www.ros.org/reps/rep-0103.html) | Unidades estándar y convenciones de coordenadas de ROS. |

<a id="subapartado-5-2-robotcad-y-exportacion-a-urdfxacro"></a>

### 5.2. RobotCAD y exportación a URDF/Xacro

RobotCAD es un workbench para definir una estructura de robot en FreeCAD y generar paquetes de descripción, incluidos URDF/Xacro y mallas según las funciones de la versión. La herramienta cambia y sus requisitos dependen de la rama y distribución instalada; por eso el procedimiento de instalación se confirmará cuando se conozca el entorno del curso.

#### Preparar el ensamblaje para RobotCAD

1. Organiza los componentes y subensamblajes con nombres que identifiquen links del robot, no cada tornillo si no va a moverse de forma independiente.
2. Simplifica piezas importadas y elimina detalles que no afecten a su forma visual, masa relevante o volumen de colisión.
3. Define un sistema local claro para cada link y cada joint. Comprueba que los ejes de articulación coinciden con los ejes mecánicos reales.
4. Decide qué componentes son visuales, qué volúmenes sirven para colisión y qué piezas participan en el cálculo de masa.
5. En RobotCAD, crea/convierte los links y joints según las herramientas disponibles en la versión instalada. Asigna materiales o masas con los datos disponibles y revisa cada transformación antes de exportar.
6. Define límites articulares y comprueba signos y orientación del eje mediante movimiento de prueba.
7. Exporta URDF/Xacro y mallas a una carpeta de paquete ordenada. Conserva el archivo fuente de FreeCAD: el URDF es una descripción derivada, no un reemplazo del CAD paramétrico.
8. Inspecciona las rutas de malla, escala, nombres, links padre/hijo e inercias en los archivos exportados.

El repositorio público de RobotCAD documenta creación de links/joints, geometrías de colisión, propiedades de masa/inercia y exportación de descripciones. Su README muestra requisitos de Python y FreeCAD, pero incluye notas de compatibilidad/instalación que pueden depender de rama. **TODO de entorno:** cuando se decida sistema operativo y versión de FreeCAD, contrastar el README y probar el flujo exacto antes de publicar instrucciones de instalación.

#### Para qué sirve Xacro

Xacro permite escribir macros, propiedades y estructuras reutilizables que se expanden a URDF. Resulta útil si varias articulaciones repiten dimensiones o parámetros, o si se desean variantes del robot. El archivo Xacro no elimina la necesidad de comprobar el URDF expandido y las rutas de recursos.

#### Errores frecuentes

| Error | Cómo reconocerlo o corregirlo |
|---|---|
| El objeto mecánico se convierte en demasiados links. | Agrupa piezas rígidas que no requieren movimiento separado. |
| Mallas no encontradas tras exportar. | Revisa rutas y organiza los archivos dentro del paquete o recurso esperado. |
| El eje funciona al revés. | Comprueba la orientación de los marcos y el signo del vector de eje. |
| Se confía en masa calculada desde un sólido macizo para una pieza aligerada/impresa. | Mide la pieza o calcula su densidad efectiva y documenta el método. |
| Se instalan dependencias de un tutorial antiguo. | Sigue la compatibilidad de la rama concreta y registra FreeCAD/Python/ROS 2 elegidos. |

> [!NOTE]
> **TODO — Vídeo y paquete:** una vez elegida la versión compatible, preparar una demostración de RobotCAD con un manipulador de dos ejes y publicar el paquete de práctica exportado para revisar links, joints y mallas.

#### Resumen

RobotCAD conecta el ensamblaje de FreeCAD con una estructura robótica exportable. Revisa cada link y joint, conserva fuentes editables y verifica compatibilidad antes de instalar.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [5.1. Links, joints, ejes y propiedades del modelo](#subapartado-5-1-links-joints-ejes-y-propiedades-del-modelo) | Define qué estructura y datos hay que exportar. |
| [5.3. Comprobación del modelo en Gazebo](#subapartado-5-3-comprobacion-del-modelo-en-gazebo) | Verifica el paquete resultante. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [RobotCAD: repositorio y documentación del proyecto](https://github.com/FreeCADNexus/freecad.robotcad) | Funciones, formatos de salida e indicaciones de instalación publicadas por el proyecto. |
| [ROS 2: Using Xacro to clean up a URDF file](https://docs.ros.org/en/rolling/Tutorials/Intermediate/URDF/Using-Xacro-to-Clean-Up-a-URDF-File.html) | Macros, propiedades y expansión Xacro. |

<a id="subapartado-5-3-comprobacion-del-modelo-en-gazebo"></a>

### 5.3. Comprobación del modelo en Gazebo

La comprobación inicial busca errores de descripción: recursos ausentes, escala, posición de marcos, articulaciones, límites y colisiones. Que el modelo se vea no demuestra que la dinámica represente fielmente el prototipo ni que sea seguro.

#### Cargar e inspeccionar un modelo

1. Asegúrate de que el paquete y sus rutas de malla están disponibles en el entorno que ejecutará Gazebo.
2. Expande Xacro a URDF si el flujo no lo hace automáticamente. Revisa que el URDF resultante es sintácticamente válido.
3. Inicia Gazebo Sim con una escena vacía o de prueba y carga el robot mediante el flujo documentado para la combinación ROS 2/Gazebo elegida.
4. Confirma que la base aparece en el origen y que los eslabones tienen escala y orientación correctas.
5. Muestra las geometrías de colisión y joints. Revisa visualmente los volúmenes de colisión y la ubicación de cada eje.
6. Mueve una articulación cada vez a valores pequeños, luego revisa los límites mínimo y máximo definidos.
7. Observa si hay colisiones, saltos de posición, visuales desconectados o links que quedan inmóviles por una relación mal definida.
8. Revisa registros y advertencias. Corrige el origen, la ruta de malla, la escala, la masa o la inercia en la fuente que corresponda; vuelve a exportar y repetir.

Gazebo Sim puede convertir URDF a una representación SDF para cargarlo. No todos los detalles o etiquetas específicas de simulador se comportan de forma idéntica entre versiones; define la combinación de versiones y sigue las guías de integración pertinentes. Para esta primera validación, el objetivo es cargar el robot y revisar articulación, colisión y recursos, no demostrar control de motores ni capacidad de carga.

#### Errores frecuentes

| Error | Cómo reconocerlo o corregirlo |
|---|---|
| Robot invisible pero la carga termina. | Inspecciona rutas de mallas, origen visual, escala y logs. |
| Eslabones flotan o se solapan. | Comprueba las transformaciones de joint y origen visual respecto al marco del link. |
| Articulación se mueve fuera del eje esperado. | Compara eje del URDF con marco CAD y joint mecánico. |
| La simulación explota o vibra. | Revisa inercias, colisiones, escala y configuración dinámica; no añadas ganancias de control al azar. |
| Se concluye que el prototipo es seguro porque aparece en Gazebo. | Limita la conclusión a las pruebas realmente realizadas; la simulación no reemplaza ensayos físicos ni evaluación de riesgo. |

> [!NOTE]
> **TODO — Capturas y ejercicio de diagnóstico:** mostrar el modelo en Gazebo con visuales y colisiones visibles, y entregar una variante con un eje o una ruta de malla incorrectos para que el lector localice y corrija el problema.

#### Resumen

Carga, escala, frames, joints, colisiones y propiedades físicas deben comprobarse por separado. Registra la combinación de versiones y entiende Gazebo como parte de la validación del modelo, no como certificación de hardware.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [5.2. RobotCAD y exportación a URDF/Xacro](#subapartado-5-2-robotcad-y-exportacion-a-urdfxacro) | Corrige la fuente de los recursos y la estructura del robot. |
| [Trabajo Final](#trabajo-final) | Usa estas comprobaciones para validar el entregable. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [Gazebo Sim: Spawn URDF](https://gazebosim.org/docs/latest/spawn_urdf/) | Flujo actual para cargar un modelo URDF en Gazebo Sim. |
| [Gazebo: URDF in Gazebo](https://get.gazebosim.org/tutorials?cat=connect_ros&tut=ros_urdf) | Importancia de separar visuales y colisiones y simplificar mallas de colisión. |
| [Gazebo: project assets and resource paths](https://gazebosim.org/docs/latest/ros_gz_project_template_guide/) | Organización y localización de mallas y recursos de simulación. |

<a id="apartado-6-integracion-de-codex-con-freecad-mediante-mcp"></a>

## 6. Integración de Codex con FreeCAD mediante MCP

El Model Context Protocol (MCP) define una forma común para que una aplicación host se comunique con servidores que exponen herramientas, recursos o plantillas. En este curso, Codex sería el host y un servidor compatible actuaría como puente hacia FreeCAD. MCP estandariza el intercambio; no garantiza que exista un servidor para cada versión de FreeCAD ni que una herramienta pueda editar cualquier modelo correctamente.

El flujo que se desarrollará es: elegir un servidor compatible, inspeccionar las herramientas que expone, limitar su acceso a una escena de práctica y comprobar cada cambio en FreeCAD. La selección de servidor y las versiones se fijarán después de probarlas en el entorno acordado.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["6.1 Configurar conexión"] --> B["Descubrir capacidades MCP"]
    B --> C["6.2 Encargar una operación acotada"]
    C --> D["Revisar el documento en FreeCAD"]
    D --> E["Conservar o descartar el cambio"]
    click A "#subapartado-6-1-instalacion-y-configuracion-del-mcp" "Ir a 6.1"
    click C "#subapartado-6-2-inspeccion-modificacion-y-verificacion-de-un-modelo" "Ir a 6.2"
    click D "#subapartado-6-2-inspeccion-modificacion-y-verificacion-de-un-modelo" "Ir a la verificación"
```

<a id="subapartado-6-1-instalacion-y-configuracion-del-mcp"></a>

### 6.1. Instalación y configuración del MCP

En MCP intervienen un host, un cliente que mantiene la conexión y un servidor que anuncia capacidades. Según la integración, el servidor puede exponer herramientas que ejecutan operaciones, recursos que aportan datos o prompts reutilizables. Codex admite conexiones MCP mediante distintas modalidades; la configuración concreta y las opciones disponibles dependen del cliente y del servidor elegido.

Antes de conectar FreeCAD, se comprobarán las versiones, el método de transporte, las capacidades anunciadas y el alcance de acceso. Una conexión no implica que el servidor entienda todas las operaciones de FreeCAD. Las herramientas de lectura y las que modifican o guardan documentos deben identificarse por separado; se usará una copia de práctica y se conservará una forma de revisar o descartar los cambios.

> [!NOTE]
> **TODO — Guía versionada:** seleccionar y probar un servidor MCP que opere con FreeCAD; documentar versiones de Codex, FreeCAD y servidor, instalación, configuración, permisos, herramientas expuestas, diagnóstico y una verificación de conexión que pueda repetirse.

#### Resumen

MCP define el canal y las capacidades que un servidor ofrece; el servidor concreto determina qué operaciones de FreeCAD están disponibles. La integración debe probarse con las versiones y permisos documentados.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.1. Entorno, documentos, cuerpos y referencias](Modelado-3D-con-FreeCAD-y-RobotCAD#subapartado-1-1-entorno-documentos-cuerpos-y-referencias) | Identifica el documento y el árbol que se inspeccionarán. |
| [6.2. Inspección, modificación y verificación de un modelo](#subapartado-6-2-inspeccion-modificacion-y-verificacion-de-un-modelo) | Aplica la conexión a una tarea CAD y revisa el resultado. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [Codex: Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp) | Clientes Codex compatibles, configuración MCP y diferencias entre transportes y superficies. |
| [MCP: arquitectura](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture) | Roles host/cliente/servidor, transporte y capacidades de herramientas, recursos y prompts. |

<a id="subapartado-6-2-inspeccion-modificacion-y-verificacion-de-un-modelo"></a>

### 6.2. Inspección, modificación y verificación de un modelo

La tarea debe describir un resultado comprobable: por ejemplo, consultar objetos y propiedades, cambiar una dimensión acordada o añadir una operación simple. Codex puede usar las herramientas que el servidor exponga, pero la respuesta del agente no demuestra por sí misma que el sólido sea válido ni que el árbol paramétrico conserve la intención de diseño.

El ciclo de trabajo será:

1. Abrir una copia del documento de práctica y registrar su estado inicial.
2. Pedir una inspección o modificación limitada y concreta.
3. Revisar qué herramienta se llamó y qué objetos o propiedades cambiaron.
4. Recalcular y comprobar árbol, dimensiones, geometría y vista en FreeCAD.
5. Guardar una nueva copia solo si el resultado cumple los criterios; en caso contrario, revertir o volver a la copia inicial.

> [!NOTE]
> **TODO — Ejemplo integrado:** usar una pieza paramétrica pequeña, pedir a Codex una modificación de dimensión acordada y comparar el árbol y las medidas antes/después en FreeCAD. El vídeo mostrará la llamada MCP y la revisión manual del resultado.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Confundir conexión con compatibilidad total. | Revisar las herramientas publicadas y probar la operación concreta. |
| Aceptar el cambio solo porque Codex lo describe como correcto. | Comprobar recomputación, árbol, dimensiones y geometría en FreeCAD. |
| Trabajar sobre el único archivo original. | Usar una copia de práctica y conservar el estado inicial. |
| Exponer más acceso del necesario. | Limitar el servidor a las acciones y archivos requeridos y revisar sus permisos. |

#### Resumen

Codex puede ayudar a inspeccionar y cambiar un documento mediante MCP cuando el servidor elegido expone esas capacidades. El resultado se valida en FreeCAD antes de conservarlo.

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Codex: Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp) | Inspección de servidores y capacidades MCP configuradas para Codex. |
| [MCP: herramientas](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) | Herramientas como operaciones invocables y necesidad de definir cómo se controlan. |

<a id="apartado-7-proyecto-final-brazo-robotico-de-6-dof"></a>

## 7. Proyecto final: brazo robótico de 6 DoF

El proyecto se construirá por subsistemas para que una decisión de interfaz o actuador pueda revisarse antes de replicarse en seis ejes. El objetivo inicial es fabricar un brazo modular y modelar su estructura robótica; prestaciones de carga, alcance, coste y operación se comprobarán con el hardware y medidas reales.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["7.1 Requisitos y arquitectura"] --> B["7.2 Actuador de referencia"]
    B --> C["7.3 Brazo modular"]
    C --> D["7.4 Impresión y montaje"]
    D --> E["URDF y Gazebo"]
    click A "#subapartado-7-1-requisitos-y-arquitectura-del-brazo" "Ir a 7.1"
    click B "#subapartado-7-2-actuador-y-articulacion-de-referencia" "Ir a 7.2"
    click C "#subapartado-7-3-estructura-de-seis-ejes-y-cableado" "Ir a 7.3"
    click D "#subapartado-7-4-impresion-montaje-y-validacion-final" "Ir a 7.4"
    click E "#subapartado-7-4-impresion-montaje-y-validacion-final" "Ir a validación final"
```

<a id="subapartado-7-1-requisitos-y-arquitectura-del-brazo"></a>

### 7.1. Requisitos y arquitectura del brazo

Los objetivos iniciales son seis articulaciones, 1 m de alcance, 1 kg de carga útil y un máximo objetivo de 900 €. La propuesta de hardware de partida contempla seis actuadores BLDC integrados: RS03 en hombro; RS02 con reducción exterior por correa en codo; cuatro EduLite 05 en base y muñeca; compensación gravitatoria en el hombro; perfiles de aluminio y piezas impresas. Son datos de inicio tomados del análisis del usuario, no cifras confirmadas en documentación ni compromisos de compra.

#### Convertir objetivos en requisitos medibles

Antes de dimensionar, completa una ficha con:

| Requisito | Definición necesaria |
|---|---|
| Alcance de 1 m | Punto de referencia de la base, punto del efector y postura en que se mide. |
| Carga de 1 kg | Si incluye la herramienta, dónde se sitúa su centro de masa y qué postura debe sostener. |
| Movimiento | Condición estática/dinámica, velocidad y aceleración objetivo, una vez acordadas. |
| Presupuesto | Si incluye IVA, envío, filamento, herramientas, protecciones y cualquier adaptación. |
| Fabricación | Impresora, materiales disponibles, piezas metálicas y capacidades de montaje. |
| Modularidad | Interfaces que deben permanecer compatibles al cambiar actuadores o herramientas. |

No afirmes que el brazo levanta un kilogramo a un metro hasta haber dimensionado actuadores y estructura, montado el prototipo y probado bajo un plan seguro. Un presupuesto máximo también necesita incluir protecciones y contingencias, no solo los componentes principales.

#### Arquitectura y registro de decisiones

1. Dibuja la cadena desde la base hasta el efector final y etiqueta J1–J6 con función, eje y movimiento.
2. Define eslabones y longitudes iniciales como parámetros, no como cotas finales inamovibles.
3. Para cada articulación, lista el actuador candidato, transmisión, apoyo, carcasa, fijaciones, cableado y límites mecánicos.
4. Añade los módulos intercambiables de muñeca y reserva su masa y centro de gravedad en los cálculos.
5. Mantén una matriz: requisito → componente/dimensión → fuente o supuesto → comprobación → estado.
6. Si se cambia el hardware, localiza qué soportes, masa, consumo, cableado, URDF y costes dependen de ese cambio.

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| Tratar las metas como prestaciones alcanzadas. | Márcalas como requisitos objetivos hasta que existan medidas y pruebas. |
| Empezar modelando los seis ejes a la vez. | Valida primero una articulación representativa y sus interfaces. |
| Cambiar un motor sin actualizar el centro de masa o las envolventes. | Usa un registro de dependencias y vuelve a calcular masas, pares y colisiones. |

> [!NOTE]
> **TODO — Diagrama y plantilla:** crear un diagrama de arquitectura J1–J6 y una ficha editable de requisitos con alcance, carga, postura, movimiento y partidas del presupuesto; servirá para acordar una base verificable.

#### Resumen

Un requisito útil define qué medir y bajo qué condición. La arquitectura convierte el brazo en subsistemas con interfaces revisables; los actuadores de partida quedan abiertos a cambio hasta verificar datos y cálculos.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [4.1. Requisitos e integración de actuadores](Diseno-Mecanico-y-Fabricacion#subapartado-4-1-requisitos-componentes-reales-y-envolventes) | Define selección y envolventes. |
| [4.2. Cargas y comprobaciones](Diseno-Mecanico-y-Fabricacion#subapartado-4-2-cargas-masas-inercias-y-comprobaciones-mecanicas) | Comprueba el dimensionamiento. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| Texto de requisitos iniciales aportado por el usuario | Objetivos 6 DoF/1 m/1 kg/900 € y arquitectura candidata; pendiente de verificación técnica. |
| Fichas oficiales de actuadores seleccionados | Prestaciones, interfaces, dimensiones y condiciones de uso. **TODO:** incorporar las fichas tras acordar los componentes. |

<a id="subapartado-7-2-actuador-y-articulacion-de-referencia"></a>

### 7.2. Actuador y articulación de referencia

Antes de copiar un patrón mecánico a todo el brazo, construye una unidad representativa. En ella deben convivir actuador, transmisión, soportes, eje de salida, rodamientos, fijaciones, cableado y carcasa.

#### Integrar el conjunto en CAD

1. Importa la envolvente del motor/reductora y define su patrón de fijación desde el plano del fabricante.
2. Modela una estructura de apoyo que transmita la carga a rodamientos o superficies previstas, no a una tapa delgada por accidente.
3. Define eje de salida, interfaz del eslabón y topes mecánicos. Para transmisión por correa, reserva plano, ancho, tensión/ajuste y protección.
4. Añade volumen para conectores, cableado, ventilación y desmontaje de tornillos.
5. Crea el ensamblaje y revisa el recorrido. Comprueba interferencias en los límites y posturas intermedias.
6. Estima masas y centro de gravedad del módulo y de los componentes distales.
7. Dibuja en paralelo la abstracción robótica: un joint y dos links si el conjunto representa una sola articulación del brazo.

La compensación gravitatoria del hombro puede reducir par en ciertas posturas, pero introduce energía almacenada y fuerzas propias. El tipo de muelle, anclaje, recorrido, carga residual y comportamiento ante pérdida de alimentación deben diseñarse y validarse; en esta primera wiki no se asigna una fuerza o tamaño sin dimensionamiento.

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| El eje de salida depende de un soporte impreso demasiado flexible. | Revisa camino de cargas, apoyos, longitud libre y material. |
| El modelo no permite montar el motor. | Simula la secuencia de ensamblaje y el acceso a cada tornillo/conector. |
| Se integra compensación sin conocer su curva de fuerza. | Modela la relación fuerza-desplazamiento y limita el recorrido antes de probar. |

> [!NOTE]
> **TODO — Archivo CAD:** entregar un actuador de referencia editable, separado por componentes, junto a vistas de montaje y una tabla de interfaces; servirá para revisar accesos, apoyos y recorridos antes de replicar la articulación.

#### Resumen

La articulación de referencia prueba interfaces, montaje, movimiento, masa y acceso antes de escalar a seis ejes. Mantén hipótesis de hardware visibles y actualizables.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [3.1. Componentes mecánicos](Diseno-Mecanico-y-Fabricacion#subapartado-3-1-ejes-rodamientos-fijaciones-y-transmisiones) | Modela alojamientos, ejes y fijaciones. |
| [7.3. Estructura y cableado](#subapartado-7-3-estructura-de-seis-ejes-y-cableado) | Reutiliza la unidad validada en el conjunto. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| Ficha de actuador y reductora que se acuerde | Geometría de montaje, eje y límites. **TODO:** fuente exacta pendiente de selección. |
| [FreeCAD: Assembly Workbench](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Assembly_Workbench.md) | Construcción del conjunto y joints. |

<a id="subapartado-7-3-estructura-de-seis-ejes-y-cableado"></a>

### 7.3. Estructura de seis ejes y cableado

La estructura une seis subsistemas sin perder acceso, rigidez ni posibilidad de sustitución. La muñeca será modular para que distintos efectores puedan compartir una interfaz mecánica común.

#### Diseñar la muñeca y el cambio de herramienta

1. Define el datum común de montaje entre muñeca y herramienta. Registra centrado, plano de contacto, patrón de tornillos, fijación y orientación angular.
2. Decide cómo se retendrá cada herramienta y qué herramienta manual se necesita para cambiarla. El cambio no se considera automático salvo que más adelante se diseñe un mecanismo de acople activo.
3. Modela una placa adaptadora maestra y deriva de ella pinza, módulo para destornillador y superficie plana.
4. Comprueba que el útil no invade las carcasas de la muñeca durante el recorrido de J4–J6.
5. Calcula masa y centro de gravedad de cada herramienta; actualiza la carga distal y el modelo URDF al cambiarla.
6. Si una herramienta necesita motor o alimentación, reserva paso de cable y define las conexiones solo después de elegir ese hardware.

#### Revisar el brazo completo

1. Inserta los seis ejes y los eslabones en el ensamblaje.
2. Revisa las posturas de máxima extensión, recogida y configuraciones que cambian la orientación de la muñeca.
3. Comprueba interferencias entre eslabones, motores, herramienta, cableado y mesa/base.
4. Reserva acceso a conectores, tornillos, ventilación y componentes que requieren mantenimiento.
5. Documenta los límites mecánicos y su relación con límites del joint en URDF.
6. Comprueba que cada módulo puede desmontarse sin retirar piezas que no deberían cambiarse.

El cableado debe modelarse como volumen de movimiento aproximado: revisa torsión, radios recomendados, sujeciones y posibles puntos de pinzamiento. Si todavía no se conocen los cables o conectores, la ruta se marca como envolvente pendiente y se actualizará al elegirlos.

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| La herramienta encaja, pero su masa desbalancea la muñeca. | Registra centro de gravedad y vuelve a comprobar pares y límites. |
| Los cables pasan por el eje sin alivio de tensión. | Diseña guías, radios y sujeciones con datos del cable seleccionado. |
| Los límites URDF son más amplios que los topes físicos. | Mantén ambos límites coherentes y deja margen por seguridad mecánica. |
| La herramienta solo se puede cambiar desmontando toda la muñeca. | Revisa la secuencia de montaje y la accesibilidad de la fijación modular. |

> [!NOTE]
> **TODO — Modelos intercambiables:** proporcionar una muñeca y tres `.FCStd` de herramienta (pinza, soporte de destornillador, placa plana) que compartan el mismo acople; incluir vistas de masas, centros de gravedad e interferencias.

#### Resumen

La modularidad requiere interfaces controladas, acceso y revisión de masas. Cada herramienta cambia geometría, centro de gravedad, posibles colisiones y, a veces, requisitos eléctricos.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| Tema QIDI: calibración por material | Aporta las pruebas de ajuste dimensional que se apliquen a las piezas impresas del brazo. |
| [5.1. Links, joints y propiedades](#subapartado-5-1-links-joints-ejes-y-propiedades-del-modelo) | Representa muñeca y herramienta en la descripción del robot. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| Fichas de cables, conectores y herramientas que se seleccionen | Radios, dimensiones, masa y conexiones. **TODO:** incorporar referencias al cerrar componentes. |
| [ROS REP-103](https://www.ros.org/reps/rep-0103.html) | Convenciones de coordenadas para marcos del robot. |

<a id="subapartado-7-4-impresion-montaje-y-validacion-final"></a>

### 7.4. Impresión, montaje y validación final

La validación compara tres representaciones: CAD editable, piezas fabricadas y modelo robótico. Una discrepancia entre ellas debe registrarse y corregirse en su fuente, sin forzar que una malla o simulación oculte un problema físico.

#### Preparar las piezas y el paquete robótico

1. Revisa cada pieza, material previsto, orientación y tolerancia.
2. Imprime primero probetas y piezas de interfaz; mide antes de fabricar todo el brazo.
3. Exporta las piezas de fabricación a formatos aceptados por el laminador y conserva los originales `.FCStd`.
4. Imprime componentes por etapas y registra cotas CAD frente a medidas reales.
5. Monta el brazo en una base estable y documenta ajustes, tornillería y piezas que requieran modificación.
6. Intercambia los efectores previstos y revisa acople, acceso, holgura y recorrido. No pruebes carga o movimiento energizado sin un plan de ensayo y protecciones adecuados al hardware.
7. Exporta el modelo mediante RobotCAD, verifica mallas y URDF/Xacro, y cárgalo en la combinación de ROS 2/Gazebo decidida.
8. Revisa las seis articulaciones, ejes, límites, colisiones, escala y propiedades físicas. Registra advertencias y discrepancias con el prototipo.

#### Criterios de revisión

| Área | Evidencia que debe quedar registrada |
|---|---|
| CAD | Archivos fuente editables y árbol comprensible. |
| Interfaces | Cotas funcionales y tolerancias justificadas con medición. |
| Impresión | Material, perfil, orientación, fotos y medidas de piezas representativas. |
| Modularidad | Montaje/desmontaje de varios efectores en la interfaz común. |
| URDF/Xacro | Links, joints, límites, geometrías y recursos cargables. |
| Gazebo | Revisión de movimiento, escala, colisiones y errores. |
| Hardware | Componentes realmente usados, coste final y supuestos pendientes. |

La comprobación del modelo en Gazebo valida aspectos de la descripción dentro del simulador. No prueba por sí sola resistencia, precisión física, seguridad eléctrica, temperatura o capacidad de levantar la carga objetivo.

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| Fabricar todas las piezas antes de medir una unión crítica. | Imprime una muestra funcional y ajusta el CAD primero. |
| Corregir la malla exportada sin actualizar el CAD fuente. | Mantén una fuente paramétrica y vuelve a exportar desde ella. |
| Dar por válida una articulación porque gira en Gazebo. | Revisa límites, colisiones, masas y comportamiento físico con pruebas separadas. |
| No registrar qué hardware cambió. | Actualiza tabla de componentes, masas, dimensiones, presupuesto y URDF. |

> [!NOTE]
> **TODO — Registro visual y guía:** preparar una hoja de medidas y fotografías del montaje impreso, el cambio de herramienta y los puntos de inspección; acompañarla con la secuencia para exportar y revisar la versión final en Gazebo.

#### Resumen

El cierre del proyecto requiere trazabilidad entre diseño, fabricación y simulación. Mide piezas, prueba la modularidad y documenta las limitaciones de cada validación.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| Tema QIDI: preparación y calibración por material | Aporta criterios de impresión y mediciones de ajustes, una vez aceptada y desarrollada esa wiki. |
| [5.3. Comprobación en Gazebo](#subapartado-5-3-comprobacion-del-modelo-en-gazebo) | Explica la revisión de la descripción robótica. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [Gazebo Sim: Spawn URDF](https://gazebosim.org/docs/latest/spawn_urdf/) | Carga de URDF en Gazebo Sim. |
| [NIST: AM part qualification](https://www.nist.gov/programs-projects/additive-manufacturing-part-qualification) | Medición y caracterización de piezas fabricadas aditivamente. |

<a id="trabajo-final"></a>

## Trabajo Final

### 🧪 Brazo modular de seis grados de libertad

El trabajo final integra modelado paramétrico, componentes comerciales, joints, tolerancias, impresión y descripción robótica. Los objetivos iniciales son 1 m de alcance, 1 kg de carga útil y presupuesto máximo objetivo de 900 €. La arquitectura candidata del texto de partida (RS03 en hombro, RS02 con correa en codo y cuatro EduLite 05 en base/muñeca) se verificará y podrá cambiar antes de fijar piezas o compras.

#### Ficha rápida

| Campo | Información |
|---|---|
| Requisitos previos | [Modelado paramétrico](Modelado-3D-con-FreeCAD-y-RobotCAD), [componentes y ensamblajes](Diseno-Mecanico-y-Fabricacion#apartado-3-componentes-mecanicos-y-ensamblajes), calibración por material en el tema QIDI (plan pendiente de aceptación) y [modelo robótico](#apartado-5-modelo-robotico-robotcad-y-gazebo). |
| Entregable | CAD editable, piezas impresas acordadas, módulos intercambiables, URDF/Xacro y carga revisada en Gazebo. |
| Estado | Primera versión teórica; decisiones y recursos marcados como pendientes donde falten datos o práctica. |

#### Desarrollo por fases

1. **Fijar requisitos.** Define datum y condición para el alcance, inclusión de la herramienta en la carga útil, postura/velocidad objetivo, presupuesto y material de fabricación.
2. **Revisar el hardware candidato.** Contrasta las fichas oficiales, dimensiones, masas, condiciones térmicas, transmisión, disponibilidad y coste. No compres hasta comprobar que el conjunto cumple los criterios acordados.
3. **Construir la articulación de referencia.** Modela un actuador con su soporte, transmisión, eje, rodamientos, fijaciones, carcasa, cableado y límites.
4. **Probar tolerancias y montaje.** Imprime probetas y piezas de interfaz; mide y ajusta holguras antes de extenderlas al brazo.
5. **Diseñar el conjunto de seis ejes.** Parametriza los eslabones, revisa cargas, centros de masa, interferencias, cableado, mantenimiento y fijación a una base estable.
6. **Diseñar la muñeca modular.** Define un acople común y desarrolla los módulos previstos: pinza, soporte de destornillador y superficie plana. Registra masa, centro de gravedad, sujeción y si requiere conexiones adicionales.
7. **Fabricar y montar.** Exporta las piezas, imprime por etapas, documenta materiales y medidas, monta con fijaciones seleccionadas y registra problemas.
8. **Exportar y revisar el robot.** Define links/joints en RobotCAD, verifica mallas, límites, colisiones, masa e inercia, carga en Gazebo y comprueba el movimiento de cada eje.

#### Resultado y criterios

El resultado será un diseño CAD modificable y documentado, un prototipo con piezas impresas y herramientas intercambiables, y un modelo URDF/Xacro que se carga y puede inspeccionarse en Gazebo. Las pruebas acordadas registrarán dimensiones reales, ajuste, movimiento y errores.

La meta de 1 kg a 1 m y el coste máximo solo se considerarán alcanzados tras dimensionar el hardware, comprobar el coste real y ejecutar ensayos seguros con componentes y protecciones definidos. El documento no afirma que la propuesta inicial ya cumpla esas condiciones. La simulación no sustituye ensayos físicos ni una evaluación profesional de seguridad.

#### Recursos pendientes

> [!NOTE]
> **TODO — Archivos CAD:** crear el actuador de referencia y el brazo por subsistemas en FreeCAD, con árbol paramétrico y componentes comerciales elegidos; permitirán reproducir el diseño.
>
> **TODO — Probetas y fotos:** imprimir y medir las interfaces de eje, rodamiento, fijación y muñeca con la impresora/material disponibles; documentar holguras reales.
>
> **TODO — Módulos de herramienta:** producir archivos de pinza, destornillador y superficie plana sobre el acople común; comprobar montaje e interferencias.
>
> **TODO — Paquete RobotCAD:** generar URDF/Xacro, mallas y recursos para la versión de FreeCAD/RobotCAD/ROS 2 elegida; comprobar carga y movimiento en Gazebo.
>
> **TODO — Vídeos:** preparar guiones y escenarios para la grabación del usuario: montaje del brazo impreso, cambio de herramienta y revisión del modelo en Gazebo.

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| Fichas oficiales de los actuadores finalmente seleccionados | Prestaciones, dimensiones y condiciones del hardware. **TODO:** añadir al acordar componentes. |
| [ROS 2 URDF tutorials](https://docs.ros.org/en/rolling/Tutorials/Intermediate/URDF/Building-a-Movable-Robot-Model-with-URDF.html) | Estructura de links y joints móviles. |
| [Gazebo Sim: Spawn URDF](https://gazebosim.org/docs/latest/spawn_urdf/) | Carga del modelo URDF en Gazebo Sim. |

## 🧭 Navegación

- ⬅️ [Hoja anterior: diseño mecánico y fabricación](Diseno-Mecanico-y-Fabricacion)
- 🏠 [Inicio de esta wiki](Home)
