# 🧩 Modelado 3D con FreeCAD y RobotCAD — Fundamentos y geometría

> Primera hoja del tema. Aquí se construye la base paramétrica que después se convertirá en componentes mecánicos y partes de un robot.

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Inicial → avanzado |
| Requisitos | Ninguno en CAD. Se explican las referencias, coordenadas y restricciones necesarias. |
| Resultado | Crear piezas paramétricas estables y elegir operaciones para geometrías simples y complejas. |
| Herramienta | FreeCAD. Las etiquetas exactas pueden variar entre versiones; consulta la versión instalada al comenzar. |

## 🧭 Antes de leer

FreeCAD no es solo un tablero para dibujar formas. Un modelo paramétrico conserva las operaciones y relaciones con las que se creó. Así puedes cambiar una dimensión, revisar qué depende de ella y actualizar el sólido sin volver a empezar.

En las secuencias siguientes, las medidas se usan para aprender el flujo. No son dimensiones aprobadas para el brazo final.

## 📑 Índice maestro del tema

- [1. Fundamentos de FreeCAD y modelado paramétrico](#apartado-1-fundamentos-de-freecad-y-modelado-parametrico)

  - [1.1. Entorno, documentos, cuerpos y referencias](#subapartado-1-1-entorno-documentos-cuerpos-y-referencias)

  - [1.2. Croquis y restricciones geométricas](#subapartado-1-2-croquis-y-restricciones-geometricas)

  - [1.3. Operaciones básicas y árbol de diseño](#subapartado-1-3-operaciones-basicas-y-arbol-de-diseno)

- [2. Geometrías complejas y diseño paramétrico robusto](#apartado-2-geometrias-complejas-y-diseno-parametrico-robusto)

  - [2.1. Barridos, transiciones, hélices y superficies](#subapartado-2-1-barridos-transiciones-helices-y-superficies)

  - [2.2. Parámetros, expresiones y familias de piezas](#subapartado-2-2-parametros-expresiones-y-familias-de-piezas)

- [3. Componentes mecánicos y ensamblajes](Diseno-Mecanico-y-Fabricacion#apartado-3-componentes-mecanicos-y-ensamblajes)

  - [3.1. Ejes, rodamientos, fijaciones y transmisiones](Diseno-Mecanico-y-Fabricacion#subapartado-3-1-ejes-rodamientos-fijaciones-y-transmisiones)

  - [3.2. Ensamblajes, joints e interferencias](Diseno-Mecanico-y-Fabricacion#subapartado-3-2-ensamblajes-joints-e-interferencias)

- [4. Criterios de diseño e integración de actuadores](Diseno-Mecanico-y-Fabricacion#apartado-4-criterios-de-diseno-e-integracion-de-actuadores)

  - [4.1. Requisitos, componentes reales y envolventes](Diseno-Mecanico-y-Fabricacion#subapartado-4-1-requisitos-componentes-reales-y-envolventes)

  - [4.2. Cargas, masas, inercias y comprobaciones mecánicas](Diseno-Mecanico-y-Fabricacion#subapartado-4-2-cargas-masas-inercias-y-comprobaciones-mecanicas)

- [5. Modelo robótico, RobotCAD y Gazebo](RobotCAD-URDF-y-Trabajo-Final#apartado-5-modelo-robotico-robotcad-y-gazebo)

  - [5.1. Links, joints, ejes y propiedades del modelo](RobotCAD-URDF-y-Trabajo-Final#subapartado-5-1-links-joints-ejes-y-propiedades-del-modelo)

  - [5.2. RobotCAD y exportación a URDF/Xacro](RobotCAD-URDF-y-Trabajo-Final#subapartado-5-2-robotcad-y-exportacion-a-urdfxacro)

  - [5.3. Comprobación del modelo en Gazebo](RobotCAD-URDF-y-Trabajo-Final#subapartado-5-3-comprobacion-del-modelo-en-gazebo)

- [6. Integración de Codex con FreeCAD mediante MCP](RobotCAD-URDF-y-Trabajo-Final#apartado-6-integracion-de-codex-con-freecad-mediante-mcp)

  - [6.1. Instalación y configuración del MCP](RobotCAD-URDF-y-Trabajo-Final#subapartado-6-1-instalacion-y-configuracion-del-mcp)

  - [6.2. Inspección, modificación y verificación de un modelo](RobotCAD-URDF-y-Trabajo-Final#subapartado-6-2-inspeccion-modificacion-y-verificacion-de-un-modelo)

- [7. Proyecto final: brazo robótico de 6 DoF](RobotCAD-URDF-y-Trabajo-Final#apartado-7-proyecto-final-brazo-robotico-de-6-dof)

  - [7.1. Requisitos y arquitectura del brazo](RobotCAD-URDF-y-Trabajo-Final#subapartado-7-1-requisitos-y-arquitectura-del-brazo)

  - [7.2. Actuador y articulación de referencia](RobotCAD-URDF-y-Trabajo-Final#subapartado-7-2-actuador-y-articulacion-de-referencia)

  - [7.3. Estructura de seis ejes y cableado](RobotCAD-URDF-y-Trabajo-Final#subapartado-7-3-estructura-de-seis-ejes-y-cableado)

  - [7.4. Impresión, montaje y validación final](RobotCAD-URDF-y-Trabajo-Final#subapartado-7-4-impresion-montaje-y-validacion-final)

- [Trabajo Final](RobotCAD-URDF-y-Trabajo-Final#trabajo-final)

## 🧠 Mapa del tema

```mermaid
flowchart LR
    A["1.1 Referencias y entorno"] --> B["1.2 Croquis restringidos"]
    B --> C["1.3 Sólidos y árbol"]
    C --> D["2.1 Geometrías complejas"]
    C --> E["2.2 Parámetros y variantes"]
    D --> F["Componentes y fabricación"]
    E --> F
    F --> G["Ensamblajes y joints"]
    G --> H["RobotCAD, URDF y Gazebo"]
    click A "#subapartado-1-1-entorno-documentos-cuerpos-y-referencias" "Ir a 1.1"
    click B "#subapartado-1-2-croquis-y-restricciones-geometricas" "Ir a 1.2"
    click C "#subapartado-1-3-operaciones-basicas-y-arbol-de-diseno" "Ir a 1.3"
    click D "#subapartado-2-1-barridos-transiciones-helices-y-superficies" "Ir a 2.1"
    click E "#subapartado-2-2-parametros-expresiones-y-familias-de-piezas" "Ir a 2.2"
    click F "Diseno-Mecanico-y-Fabricacion#apartado-3-componentes-mecanicos-y-ensamblajes" "Ir a diseño mecánico"
    click G "Diseno-Mecanico-y-Fabricacion#subapartado-3-2-ensamblajes-joints-e-interferencias" "Ir a ensamblajes"
    click H "RobotCAD-URDF-y-Trabajo-Final#apartado-5-modelo-robotico-robotcad-y-gazebo" "Ir a robótica"
```

<a id="apartado-1-fundamentos-de-freecad-y-modelado-parametrico"></a>

## 1. Fundamentos de FreeCAD y modelado paramétrico

Este apartado responde a una pregunta práctica: ¿cómo pasar de una forma dibujada a una pieza editable y controlada por dimensiones? Verás cómo se organiza un documento, cómo se restringe un croquis y cómo las operaciones forman un historial de diseño.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["1.1 Entorno y referencias"] --> B["1.2 Restricciones"]
    B --> C["1.3 Operaciones y árbol"]
    A --> C
    click A "#subapartado-1-1-entorno-documentos-cuerpos-y-referencias" "Ir a 1.1"
    click B "#subapartado-1-2-croquis-y-restricciones-geometricas" "Ir a 1.2"
    click C "#subapartado-1-3-operaciones-basicas-y-arbol-de-diseno" "Ir a 1.3"
```

### 📚 Fuentes del apartado

| Fuente utilizada | Concepto respaldado |
|---|---|
| [FreeCAD: Sketcher Workbench](https://github.com/FreeCAD/FreeCAD-documentation-docusaurus/blob/Stable/docs/workbenches/sketcher.md) | Croquis, restricciones geométricas y grados de libertad. |
| [FreeCAD: Part Design Workbench](https://github.com/FreeCAD/FreeCAD-documentation-docusaurus/blob/Stable/docs/workbenches/part-design.md) | Modelo de trabajo de `Body` y operaciones secuenciales. |

<a id="subapartado-1-1-entorno-documentos-cuerpos-y-referencias"></a>

### 1.1. Entorno, documentos, cuerpos y referencias

Un modelo paramétrico está formado por objetos y relaciones. El documento contiene el árbol; un `Body` de Part Design organiza una secuencia de operaciones que construye un sólido. Los planos y ejes de origen son referencias estables para situar croquis y componentes.

#### Del documento a la pieza

1. Abre FreeCAD y crea un documento nuevo.
2. Guarda el archivo con un nombre descriptivo antes de modelar. Guardar al completar operaciones importantes facilita volver atrás.
3. Cambia al banco de trabajo **Part Design** y crea un `Body`. Mantén activo el cuerpo donde vas a añadir las operaciones.
4. Expande `Origin` en el árbol para ver los planos y ejes. Elige un plano según la orientación funcional de la pieza; por ejemplo, para una placa, XY puede servir de base.
5. Crea un croquis sobre ese plano. FreeCAD abre el editor de Sketcher; el plano del croquis define el marco local de sus geometrías.
6. Termina el croquis y observa que aparece anidado en el `Body`. Al crear la primera operación, ese croquis pasará a ser una entrada del historial de la pieza.

[1.1.Entorno.webm](https://github.com/user-attachments/assets/ae5bfc9a-fe71-47ab-8102-831b0c13dbdd)

#### Recursos de la práctica

- **Archivo editable:** [descargar `1.1.Entorno.FCStd`](https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Ejercicios/1-Fundamentos/1.1.Entorno.FCStd?raw=1). Contiene el `Body` y un croquis vacío creado sobre XY para que puedas inspeccionar el árbol y las referencias en FreeCAD.

<p align="center">
  <img src="https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Figuras/1-Fundamentos/1.1.Entorno.png?raw=1" alt="Árbol del documento en FreeCAD con el Body Pieza, Origin y Sketch visibles" />
</p>

Una referencia a un plano de origen suele sobrevivir mejor a cambios que una referencia directa a una cara generada por una operación anterior. Las caras pueden dividirse o cambiar de identidad cuando se edita el modelo; por eso conviene basar las dimensiones funcionales en planos, ejes, croquis maestros o datums cuando el diseño lo necesite.

| Objeto | Función en el modelo |
|---|---|
| Documento | Contiene los objetos y su organización. |
| `Body` | Agrupa la secuencia paramétrica de un sólido de Part Design. |
| Croquis | Define perfiles y trayectorias en un plano. |
| Operación | Añade, quita o transforma material y conserva sus parámetros. |
| Plano/eje de origen | Proporciona una referencia inicial estable para situar geometría. |

> [!NOTE]
> Una pieza mecánica puede requerir varios sólidos o componentes. No fuerces todo el conjunto dentro de un único `Body`: los componentes que se moverán o fabricarán por separado deben conservar una estructura adecuada para ensamblarlos.

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| Crear objetos sin saber qué `Body` está activo. | Comprueba el resaltado del cuerpo en el árbol antes de crear o editar una operación. |
| Dibujar cada croquis sobre una cara por comodidad. | Usa planos/datum estables cuando sea posible y reserva caras para relaciones funcionales necesarias. |
| Perder el archivo al cerrar FreeCAD. | Guarda una copia inicial y vuelve a guardar tras operaciones importantes. |

#### Resumen

El árbol es parte del diseño. Un documento organizado, cuerpos con propósito y referencias elegidas con cuidado hacen que las dimensiones puedan cambiarse sin rehacer toda la pieza.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.2. Croquis y restricciones geométricas](#subapartado-1-2-croquis-y-restricciones-geometricas) | Define la geometría que consumen las operaciones. |
| [2.2. Parámetros y familias de piezas](#subapartado-2-2-parametros-expresiones-y-familias-de-piezas) | Extiende el control dimensional a varias medidas y variantes. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [FreeCAD: Part Design Body](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/PartDesign_Body.md) | Organización y comportamiento de un `Body`. |
| [FreeCAD: Coordinate Systems](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Coordinate_systems.md) | Sistemas de coordenadas y referencias del documento. |

<a id="subapartado-1-2-croquis-y-restricciones-geometricas"></a>

### 1.2. Croquis y restricciones geométricas

Un croquis describe una sección o trayectoria en dos dimensiones. Dibujar una línea donde parece correcta no fija su posición ni su longitud: las restricciones expresan relaciones geométricas y las cotas fijan tamaños. El solucionador de Sketcher calcula los grados de libertad restantes.

#### Construir un perfil restringido

1. En un `Body`, crea un croquis sobre el plano elegido.
2. Dibuja un rectángulo cerrado, sin preocuparte todavía por la medida exacta. La geometría inicial puede moverse y cambiar de tamaño.
3. Aplica restricciones geométricas: coincidencia entre extremos, horizontal y vertical para los lados, y simetría si el diseño debe centrarse respecto al origen.
4. Añade cotas dimensionales para ancho y alto. Usa una restricción horizontal y otra vertical entre puntos cuando esas dimensiones sean las que definen la intención del perfil.
5. Fija la relación del rectángulo con el origen: por ejemplo, usa simetría respecto a los ejes o establece la distancia de una esquina a los ejes.
6. Revisa el indicador de grados de libertad. Arrastra un punto o segmento: si el croquis aún se mueve de una forma no deseada, faltan restricciones; si Sketcher avisa de redundancia o inconsistencia, revisa las restricciones repetidas o incompatibles.
7. Cambia las cotas y comprueba si el perfil conserva la forma y la relación con el origen que esperas.

[1.2.Croquis.webm](https://github.com/user-attachments/assets/14fce8a2-233f-4e49-8208-86fd16132fd9)

**Archivo editable:** [descargar `1.2.Croquis.FCStd`](https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Ejercicios/1-Fundamentos/1.2.Croquis.FCStd?raw=1). Contiene un rectángulo de 40 × 50 mm totalmente restringido, con una esquina coincidente con el origen.

<p align="center">
  <img src="https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Figuras/1-Fundamentos/1.2.Croquis.png?raw=1" alt="Croquis de 40 por 50 mm totalmente restringido en Sketcher, con las cotas y el árbol del documento visibles" />
</p>

El color o estado visual del croquis puede ayudar a identificar si está subrestringido, pero el criterio útil es el comportamiento: ¿puede moverse o deformarse de una forma no prevista? No se recomienda bloquear indiscriminadamente toda la geometría con una restricción `Block`, porque eso puede ocultar la intención dimensional que después necesitas modificar.

| Restricción | Qué expresa |
|---|---|
| Coincidente | Dos puntos comparten posición. |
| Horizontal/vertical | Orienta una línea o alinea puntos. |
| Tangente | Conecta curvas sin quiebre angular local. |
| Igual | Igualdad de longitud o radio, según geometría. |
| Simétrica | Relación espejo respecto a un eje o línea. |
| Cota | Longitud, distancia o ángulo funcional. |

#### Diagnóstico de grados de libertad

Piensa en cada elemento geométrico como algo que puede cambiar de posición, orientación o tamaño. Una restricción elimina una o más de esas posibilidades. Por ejemplo, una línea aislada en el plano tiene posición, ángulo y longitud variables. Si se obliga a ser horizontal, se elimina su rotación; si se acota la longitud, se fija su tamaño; si se ancla un extremo al origen, se fija su posición.

Una restricción redundante no significa que el croquis sea “más preciso”: significa que hay una condición duplicada o derivable de otras. Una cota de referencia, en cambio, muestra un valor calculado sin imponerlo al solucionador.

El vídeo muestra cómo disminuyen los grados de libertad al añadir restricciones y termina con el croquis totalmente restringido. La imagen permite reconocer ese estado final; la explicación anterior describe cómo interpretar grados de libertad y detectar restricciones redundantes o incompatibles.

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| Dibujar con precisión visual y asumir que el croquis está definido. | Prueba a arrastrar geometría y añade las relaciones que describan el diseño. |
| Añadir una cota que contradice una restricción existente. | Lee el mensaje del solucionador y elimina la condición duplicada o corrige la dimensión. |
| Fijar todos los elementos con `Block`. | Prefiere restricciones geométricas y cotas editables que expliquen la intención. |

#### Resumen

Las restricciones convierten un dibujo aproximado en una definición geométrica. Primero establece relaciones; después añade cotas funcionales y comprueba que el croquis cambia de forma predecible.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.3. Operaciones básicas y árbol de diseño](#subapartado-1-3-operaciones-basicas-y-arbol-de-diseno) | Convierte croquis cerrados en sólidos. |
| [2.2. Parámetros y familias de piezas](#subapartado-2-2-parametros-expresiones-y-familias-de-piezas) | Reutiliza cotas y relaciones en variantes. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [FreeCAD: Sketcher Workbench](https://github.com/FreeCAD/FreeCAD-documentation-docusaurus/blob/Stable/docs/workbenches/sketcher.md) | Restricciones geométricas, dimensionales y grados de libertad. |

<a id="subapartado-1-3-operaciones-basicas-y-arbol-de-diseno"></a>

### 1.3. Operaciones básicas y árbol de diseño

Part Design crea un sólido mediante una secuencia de operaciones aditivas y sustractivas. Cada operación mantiene sus parámetros y depende de croquis, caras o resultados anteriores. El orden debe representar un diseño fácil de entender y editar.

#### Secuencia guiada: placa con agujeros

1. Crea un documento, un `Body` y un croquis sobre XY.
2. Dibuja un rectángulo cerrado y céntralo respecto al origen. Para el ejemplo didáctico, asigna 60 mm de ancho y 40 mm de alto.
3. Cierra el croquis y selecciónalo en el árbol. Pulsa **Pad**, indica 6 mm y confirma. Ya tienes el espesor de la placa.
4. Selecciona la cara superior de la placa y crea un croquis nuevo. Dibuja cuatro círculos cerca de las esquinas.
5. Añade restricciones de igualdad para que los cuatro diámetros sean iguales. Define una cota para el diámetro y cotas de posición desde los bordes o desde los ejes. No coloques los agujeros “a ojo” si su posición define una fijación.
6. Cierra el croquis y crea un **Pocket** que atraviese la placa. Usa la opción de profundidad pasante si está disponible en la versión elegida; verifica que los agujeros salen por la cara opuesta.
7. Añade un **Fillet** o **Chamfer** al final solo si hay una finalidad: eliminar aristas vivas, facilitar el montaje o cumplir una decisión de diseño. Selecciona aristas y un valor pequeño adecuado al ejemplo.
8. Renombra croquis y operaciones con nombres descriptivos, por ejemplo `Perfil_placa`, `Espesor_placa` y `Agujeros_fijacion`.
9. Cambia el ancho o la separación de agujeros y comprueba si el árbol se recomputa sin errores.

[1.3.Placa.webm](https://github.com/user-attachments/assets/d31f1257-7444-4fbc-a15d-e56922980909)

**Copia descargable:** [`1.3.Placa.webm` (9,33 MB)](https://raw.githubusercontent.com/IvanCS-Chenfu/Modelado-3D/main/Figuras/1-Fundamentos/1.3.Placa.webm).

**Archivo editable:** [descargar `1.3.Placa.FCStd`](https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Ejercicios/1-Fundamentos/1.3.Placa.FCStd?raw=1). Incluye el perfil de 60 × 40 mm, la extrusión de 6 mm y cuatro agujeros pasantes de 5 mm.

<p align="center">
  <img src="https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Figuras/1-Fundamentos/1.3.Placa.png?raw=1" alt="Placa de 60 por 40 mm y 6 mm de espesor con cuatro agujeros pasantes, modelada en FreeCAD" />
</p>

**Pad** extruye un perfil; **Pocket** sustrae material; **Hole** crea taladros con parámetros de rosca/avellanado según opciones; **Revolution** genera geometría girando un perfil alrededor de un eje; **Pattern** repite una operación; **Fillet** redondea y **Chamfer** bisela aristas. Estas operaciones no son decoración: conviene incorporarlas cuando cumplen una función geométrica o de fabricación.

#### Diseñar el árbol para que sobreviva a cambios

- Construye primero la forma general y añade detalles después.
- Mantén operaciones simples y pon nombres que describan la función.
- Evita depender de una cara pequeña generada por un redondeo para ubicar un croquis importante.
- Si una dimensión afecta varias operaciones, controla la relación desde una cota maestra o una hoja de parámetros.
- Si una operación falla, edita las últimas operaciones una por una; no borres el árbol completo antes de entender la dependencia que falló.

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| Pad no crea un sólido. | Comprueba que el perfil está cerrado y no contiene contornos cruzados o duplicados. |
| Pocket corta en la dirección incorrecta o no atraviesa. | Revisa la orientación del croquis, la dirección y el tipo de profundidad. |
| Un cambio de cota rompe el modelo. | Localiza la primera operación con error; revisa referencias a caras y el orden de las operaciones. |
| Añadir fillets demasiado grandes al principio. | Déjalos hacia el final: son sensibles a cambios de arista y pueden hacer fallar operaciones siguientes. |

#### Resumen

Una pieza editable combina croquis bien restringidos con operaciones que construyen la forma paso a paso. El árbol debe comunicar la intención y tolerar cambios razonables de dimensiones.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [3.1. Ejes, rodamientos, fijaciones y transmisiones](Diseno-Mecanico-y-Fabricacion#subapartado-3-1-ejes-rodamientos-fijaciones-y-transmisiones) | Aplica operaciones a interfaces funcionales. |
| Tema QIDI: calibración por material | Sus pruebas dimensionales permitirán elegir ajustes de agujeros y ejes para piezas impresas. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [FreeCAD: Pad](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/PartDesign_Pad.md) | Creación de una operación aditiva a partir de un croquis. |
| [FreeCAD: Part Design feature editing](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Feature_editing.md) | Secuencia paramétrica y edición de operaciones. |
| [FreeCAD: Fillet](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/PartDesign_Fillet.md) | Función y selección de aristas para redondeo. |

<a id="apartado-2-geometrias-complejas-y-diseno-parametrico-robusto"></a>

## 2. Geometrías complejas y diseño paramétrico robusto

Cuando una pieza cambia de sección o sigue una trayectoria, una extrusión puede dejar de ser la herramienta adecuada. Este apartado compara operaciones para formas complejas y muestra cómo estructurar parámetros para que las variantes se mantengan controlables.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["2.1 Trayectorias y secciones"] --> B["Sweep, Loft y hélices"]
    C["2.2 Parámetros maestros"] --> D["Expresiones y variantes"]
    B --> E["Pieza robusta y reutilizable"]
    D --> E
    click A "#subapartado-2-1-barridos-transiciones-helices-y-superficies" "Ir a 2.1"
    click B "#subapartado-2-1-barridos-transiciones-helices-y-superficies" "Ir a 2.1"
    click C "#subapartado-2-2-parametros-expresiones-y-familias-de-piezas" "Ir a 2.2"
    click D "#subapartado-2-2-parametros-expresiones-y-familias-de-piezas" "Ir a 2.2"
    click E "#subapartado-2-2-parametros-expresiones-y-familias-de-piezas" "Ir a 2.2"
```

### 📚 Fuentes del apartado

| Fuente utilizada | Concepto respaldado |
|---|---|
| [FreeCAD: Part Workbench](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Part_Workbench.md) | Operaciones de Part, incluidos barridos y Loft. |
| [FreeCAD: Spreadsheet Workbench](https://github.com/FreeCAD/FreeCAD-documentation-docusaurus/blob/Stable/docs/workbenches/spreadsheet.md) | Uso de expresiones y celdas como parámetros de un modelo. |

<a id="subapartado-2-1-barridos-transiciones-helices-y-superficies"></a>

### 2.1. Barridos, transiciones, hélices y superficies

Un **Sweep** desplaza un perfil a lo largo de una trayectoria. Un **Loft** construye una transición entre dos o más secciones. Una hélice es una trayectoria que combina giro y avance. La elección depende de qué geometría se quiere controlar: un conducto de sección constante suele ser un barrido; una carcasa que cambia de forma puede requerir Loft.

#### Crear un conducto con un barrido

1. Crea un croquis para la trayectoria y dibuja un arco abierto que empiece en el origen; en esta práctica se usa un arco semicircular.
2. Crea un segundo croquis en un plano normal a la tangente inicial de la trayectoria. Aquí se usa el plano XZ y un círculo de 3 mm de diámetro.
3. Comprueba que el perfil está cerrado, centrado en el inicio de la trayectoria y orientado perpendicularmente a ella.
4. Selecciona el perfil y utiliza **Part → Sweep** o la operación equivalente disponible. Añade la trayectoria como objeto de barrido.
5. Revisa orientación, transición y solidez en la vista previa. Si el perfil se tuerce, cambia la orientación o divide la curva en segmentos más controlables.
6. Confirma y verifica que el resultado es un sólido válido. Si es una cara o una shell, revisa cierre y continuidad del perfil.

[2.1.Barrido.webm](https://github.com/user-attachments/assets/2a24f28e-3ac4-4681-b67e-9b05a23ab3b1)

**Archivo editable:** [descargar `2.1.Barrido.FCStd`](https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Ejercicios/2-Geometrias/2.1.Barrido.FCStd?raw=1). Contiene el perfil circular de 3 mm y el sólido obtenido al desplazarlo por la trayectoria.

<p align="center">
  <img src="https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Figuras/2-Geometrias/2.1.Barrido.png?raw=1" alt="Conducto curvo de sección circular creado con Part Sweep en FreeCAD" />
</p>

#### Construir una transición con Loft

1. Crea varios croquis en planos separados y coloca una sección en cada uno.
2. Mantén un orden consistente de vértices y segmentos entre las secciones; así se reduce el riesgo de que el Loft conecte puntos cruzados.
3. Selecciona los perfiles en el orden de transición y crea un **Loft**.
4. Decide si el resultado debe ser sólido, superficie reglada o transición suave según la función de la pieza.
5. Revisa si aparecen torsiones, pliegues o autointersecciones. Mueve secciones, simplifica perfiles o añade una sección intermedia para guiar la forma.

[2.1.Loft.webm](https://github.com/user-attachments/assets/f8cbf2a2-bbfe-4758-85c1-c6c711dba2e6)

**Archivo editable:** [descargar `2.1.Loft.FCStd`](https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Ejercicios/2-Geometrias/2.1.Loft.FCStd?raw=1). Contiene dos círculos coaxiales de 20 mm y 10 mm de diámetro, separados 30 mm, y el sólido Loft resultante.

<p align="center">
  <img src="https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Figuras/2-Geometrias/2.1.Loft.png?raw=1" alt="Transición cónica maciza creada con Loft entre dos círculos" />
</p>

#### Hélices y superficies

Una hélice se define mediante parámetros como radio, paso, altura o número de vueltas. Puede servir de trayectoria para una rosca o un canal helicoidal; el paso es la distancia axial por vuelta. Modelar una rosca completa con geometría detallada aumenta mucho el número de caras, por lo que para visualización, fabricación o URDF puede convenir simplificarla o representarla mediante una geometría funcional equivalente.

Las superficies permiten representar envolventes sin cerrar necesariamente un sólido. Una superficie solo se convierte en pieza sólida cuando sus bordes se cierran y se limita un volumen válido. Distingue superficie de diseño, carcasa y sólido imprimible.

| Operación | Úsala cuando | Vigila |
|---|---|---|
| Revolución | La sección gira alrededor de un eje. | El perfil no debe cruzar el eje de forma que cree una forma inválida. |
| Sweep | Una sección sigue una trayectoria. | Curvatura, orientación del perfil e intersecciones. |
| Loft | La sección cambia a lo largo de una transición. | Orden y correspondencia de perfiles; torsión o pliegues. |
| Hélice | La trayectoria gira mientras avanza axialmente. | Paso, radio, altura y coste geométrico. |

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| Sweep no genera sólido. | Comprueba que el perfil está cerrado, cruza el comienzo de la trayectoria y no se autointerseca. |
| Loft aparece retorcido. | Alinea el inicio de los perfiles y mantén el mismo orden de segmentos; añade secciones guía si hace falta. |
| Una superficie se exporta como si fuera una pieza cerrada. | Verifica si el objeto es sólido; cierra contornos antes de exportar a fabricación. |
| Se modela cada diente o rosca en el colisionador del robot. | Usa geometría de colisión simplificada y reserva el detalle para la geometría visual cuando aporte. |

#### Resumen

Sweep controla una sección que recorre una trayectoria; Loft controla cómo cambia entre secciones; la hélice define un recorrido giratorio. La calidad del resultado depende de perfiles válidos, orden, orientación y finalidad de la geometría.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.3. Operaciones básicas y árbol de diseño](#subapartado-1-3-operaciones-basicas-y-arbol-de-diseno) | Aporta el flujo de croquis y operaciones paramétricas. |
| [4.1. Requisitos y envolventes de componentes](Diseno-Mecanico-y-Fabricacion#subapartado-4-1-requisitos-componentes-reales-y-envolventes) | Los barridos ayudan a reservar pasos de cables y conductos. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [FreeCAD: Part Sweep](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Part_Sweep.md) | Perfil y trayectoria de una operación Sweep. |
| [FreeCAD: Part Loft](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Part_Loft.md) | Secciones, opciones y limitaciones del Loft. |
| [FreeCAD: Part Helix](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Part_Helix.md) | Parámetros de la geometría helicoidal. |

<a id="subapartado-2-2-parametros-expresiones-y-familias-de-piezas"></a>

### 2.2. Parámetros, expresiones y familias de piezas

Una pieza reutilizable separa las dimensiones de diseño de las operaciones que las consumen. FreeCAD permite usar expresiones y hojas de cálculo para reunir medidas relacionadas y derivar unas de otras.

#### Crear una base controlada por parámetros

La práctica usa una base rectangular sencilla para mostrar cómo una hoja de cálculo puede conducir las cotas de un croquis y la longitud de un `Pad`. No pretende definir un soporte mecánico listo para fabricar: su objetivo es hacer visibles las relaciones paramétricas.

1. Crea un documento de Part Design con un `Body` y una hoja de cálculo. En el archivo de práctica, FreeCAD la muestra como `Spreadsheet` en el árbol.
2. Introduce tres valores: altura `120`, anchura `50` y espesor `80`. Asigna los alias `altura_base`, `anchura_base` y `espesor_base` a las celdas correspondientes.
3. Crea un croquis rectangular en el plano XY y céntralo respecto al origen. Acota un lado horizontal y otro vertical.
4. En la cota horizontal, usa la expresión `Spreadsheet.anchura_base`; en la vertical, `Spreadsheet.altura_base`.
5. Cierra el croquis y crea un `Pad`. En la propiedad `Length`, usa `Spreadsheet.espesor_base`.
6. Cambia uno de los valores de la hoja y comprueba que FreeCAD actualiza la dimensión del croquis o la extrusión correspondiente.

En este ejemplo, las dos cotas del perfil dependen de la hoja y la profundidad del `Pad` depende del tercer parámetro. Los alias permiten reconocer la intención de cada celda sin tener que recordar sus coordenadas, como `B1` o `B3`.

[2.2.SoporteParametrico.webm](https://github.com/user-attachments/assets/bb53a09d-3436-4ee5-a530-af5cc3ff31f6)

**Archivo editable:** [descargar `2.2.SoporteParametrico.FCStd`](https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Ejercicios/2-Geometrias/2.2.SoporteParametrico.FCStd?raw=1). Contiene el croquis rectangular y el `Pad` relacionados con los tres alias de la hoja `Spreadsheet`.

<p align="center">
  <img src="https://github.com/IvanCS-Chenfu/Modelado-3D/blob/main/Figuras/2-Geometrias/2.2.SoporteParametrico.png?raw=1" alt="Hoja de cálculo Spreadsheet en FreeCAD con los valores y alias que controlan la base rectangular" />
</p>

La captura muestra la hoja de parámetros; el vídeo muestra la edición del modelo. Abre el archivo editable para inspeccionar cómo se enlazan los alias con las cotas del croquis y la propiedad `Length` del `Pad`.

#### Robustez y cambios

- Usa cotas maestras para las interfaces que deben mantenerse entre variantes.
- Nombra croquis, operaciones y celdas por su función.
- No conduzcas una pieza importante desde una dimensión visual que no representa una necesidad real.
- Antes de reutilizar un modelo, prueba cambios cerca de los extremos esperados, no solo una variación mínima.
- Si el cambio de variante altera la topología o el número de componentes, conviene crear modelos o configuraciones explícitas en lugar de una sola pieza con demasiadas ramas condicionales.

#### Errores frecuentes

| Error | Cómo corregirlo |
|---|---|
| La expresión no encuentra una celda. | Revisa el alias, nombre de hoja y sintaxis en el editor de expresiones. |
| El modelo forma un ciclo de dependencias. | Asegura que cada parámetro deriva de una fuente anterior, sin volver a depender de su propio resultado. |
| Una variante genera geometría inválida. | Define rangos permitidos y valida dimensiones de pared, distancia al borde e interferencias. |

#### Resumen

Las hojas y expresiones centralizan parámetros y aceleran variantes. La robustez depende de relaciones con sentido, nombres claros y pruebas en los rangos previstos.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.2. Croquis y restricciones geométricas](#subapartado-1-2-croquis-y-restricciones-geometricas) | Las expresiones controlan cotas de croquis. |
| [4.1. Requisitos y envolventes de componentes](Diseno-Mecanico-y-Fabricacion#subapartado-4-1-requisitos-componentes-reales-y-envolventes) | Las dimensiones de componentes comerciales pueden ser parámetros maestros. |

#### Bibliografía

| Fuente | Concepto respaldado |
|---|---|
| [FreeCAD: Spreadsheet Workbench](https://github.com/FreeCAD/FreeCAD-documentation-docusaurus/blob/Stable/docs/workbenches/spreadsheet.md) | Celdas, alias y uso de datos de hojas en expresiones. |
| [FreeCAD: Expressions](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Expressions.md) | Sintaxis y relaciones paramétricas entre propiedades. |

## ➡️ Continuar

- [Diseño mecánico y fabricación](Diseno-Mecanico-y-Fabricacion) — componentes, joints, integración de actuadores. La preparación y calibración de impresión, incluidas las tolerancias medidas por material, se tratarán en el tema QIDI cuando su planificación y wiki se desarrollen.
- [RobotCAD, URDF y trabajo final](RobotCAD-URDF-y-Trabajo-Final) — descripción del robot y proyecto de seis ejes.
- [Volver al inicio de esta wiki](Home)
