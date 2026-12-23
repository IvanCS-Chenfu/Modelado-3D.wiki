# 🎨 Preparación de modelos robóticos con Blender

Esta hoja enseña a preparar las geometrías de un robot que ya tiene su estructura cinemática en FreeCAD/RobotCAD. Blender se usa para organizar y editar las mallas visuales y de colisión; los archivos resultantes se enlazan desde los links existentes del URDF y se inspeccionan en Gazebo. La geometría que se destine a impresión se comprueba por separado en el laminador.

> [!IMPORTANT]
> Blender modifica aquí recursos geométricos. La autoría de links, joints, ejes y límites sigue en FreeCAD/RobotCAD. Los formatos, unidades y pasos de exportación concretos se cerrarán con las versiones que se utilicen en las prácticas.

## 📌 Ficha rápida

| Campo | Descripción |
|---|---|
| Público | Lectores que reconocen piezas, links y joints en un robot de FreeCAD/RobotCAD. No se presupone experiencia previa con Blender. |
| Resultado | Un proyecto Blender trazable, mallas visuales y de colisión por link, referencias URDF revisadas y una geometría de fabricación identificada. |
| Prerrequisitos | [Modelo robótico y URDF](RobotCAD-URDF-y-Trabajo-Final#apartado-5-modelo-robotico-robotcad-y-gazebo); manejo básico de archivos. |
| Límite | No se reconstruye la cinemática del robot en Blender ni se usa la simulación como prueba de seguridad o resistencia física. |
| Fase | Primera versión teórica. Los recursos prácticos quedan descritos en TODOs. |

## 📑 Índice maestro

- [1. Del modelo CAD a Blender](#apartado-1-del-modelo-cad-a-blender)

  - [1.1. Estructura del robot y preparación de archivos](#subapartado-1-1-estructura-del-robot-y-preparacion-de-archivos)

  - [1.2. Importación y organización de mallas](#subapartado-1-2-importacion-y-organizacion-de-mallas)

- [2. Geometría visual del robot](#apartado-2-geometria-visual-del-robot)

  - [2.1. Edición de la malla visual](#subapartado-2-1-edicion-de-la-malla-visual)

  - [2.2. Apariencia y preparación para impresión](#subapartado-2-2-apariencia-y-preparacion-para-impresion)

- [3. Geometrías de colisión](#apartado-3-geometrias-de-colision)

  - [3.1. Diseño y simplificación de la malla de colisión](#subapartado-3-1-diseno-y-simplificacion-de-la-malla-de-colision)

  - [3.2. Validación geométrica por link](#subapartado-3-2-validacion-geometrica-por-link)

- [4. Exportación e integración en URDF](#apartado-4-exportacion-e-integracion-en-urdf)

  - [4.1. Exportar y referenciar mallas por link](#subapartado-4-1-exportar-y-referenciar-mallas-por-link)

  - [4.2. Comprobación en Gazebo](#subapartado-4-2-comprobacion-en-gazebo)

- [5. Fabricación y comparación del modelo modificado](#apartado-5-fabricacion-y-comparacion-del-modelo-modificado)

  - [5.1. Preparación de la pieza para impresión](#subapartado-5-1-preparacion-de-la-pieza-para-impresion)

  - [5.2. Comparación físico-digital](#subapartado-5-2-comparacion-fisico-digital)

- [6. Integración de Codex con Blender mediante MCP](#apartado-6-integracion-de-codex-con-blender-mediante-mcp)

  - [6.1. Instalación y configuración del MCP](#subapartado-6-1-instalacion-y-configuracion-del-mcp)

  - [6.2. Uso de Codex para editar y verificar una escena](#subapartado-6-2-uso-de-codex-para-editar-y-verificar-una-escena)

- [Trabajo Final](#trabajo-final)

## 🧠 Mapa del tema

```mermaid
flowchart LR
    A["FreeCAD / RobotCAD<br/>estructura y links"] --> B["Preparar e importar<br/>mallas"]
    B --> C["Editar geometría<br/>visual"]
    B --> D["Crear geometría<br/>de colisión"]
    C --> E["Exportar y enlazar<br/>en URDF"]
    D --> E
    E --> F["Revisar en Gazebo"]
    C --> G["Elegir geometría<br/>para impresión"]
    F --> H["Comparar resultados<br/>y documentar"]
    G --> H
    I["Codex mediante MCP<br/>apoyo opcional"] -. "consulta y cambios revisados" .-> B
    I -.-> C
    click A "RobotCAD-URDF-y-Trabajo-Final#apartado-5-modelo-robotico-robotcad-y-gazebo" "Abrir el tema de FreeCAD y RobotCAD"
    click B "#apartado-1-del-modelo-cad-a-blender" "Ir a preparación e importación"
    click C "#apartado-2-geometria-visual-del-robot" "Ir a malla visual"
    click D "#apartado-3-geometrias-de-colision" "Ir a geometrías de colisión"
    click E "#apartado-4-exportacion-e-integracion-en-urdf" "Ir a URDF"
    click F "#subapartado-4-2-comprobacion-en-gazebo" "Ir a comprobación en Gazebo"
    click G "#apartado-5-fabricacion-y-comparacion-del-modelo-modificado" "Ir a fabricación"
    click H "#trabajo-final" "Ir al Trabajo Final"
    click I "#apartado-6-integracion-de-codex-con-blender-mediante-mcp" "Ir al apartado MCP"
```

<a id="apartado-1-del-modelo-cad-a-blender"></a>

## 1. Del modelo CAD a Blender

Este apartado responde a una pregunta de trazabilidad: ¿cómo pasar del ensamblaje fuente a una escena editable sin perder qué geometría corresponde a cada link? Primero se inventarían piezas y archivos; después se comprueban unidades, transformaciones e identidad en Blender.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["1.1 Identificar la estructura"] --> B["Preparar exportación y tabla de links"]
    B --> C["1.2 Importar y organizar"]
    C --> D["Verificar escala, ejes y nombres"]
    click A "#subapartado-1-1-estructura-del-robot-y-preparacion-de-archivos" "Ir a 1.1"
    click C "#subapartado-1-2-importacion-y-organizacion-de-mallas" "Ir a 1.2"
```

<a id="subapartado-1-1-estructura-del-robot-y-preparacion-de-archivos"></a>

### 1.1. Estructura del robot y preparación de archivos

#### Qué se conserva al salir del CAD

Un ensamblaje contiene componentes colocados; una descripción URDF contiene links rígidos y joints que relacionan sus marcos. La exportación de una forma a una malla no conserva por sí sola el árbol paramétrico, las restricciones ni la intención mecánica del documento fuente. Por eso se mantiene el archivo CAD como fuente editable y se anota una correspondencia explícita entre cada pieza exportada y su link.

Antes de exportar, define un identificador estable, por ejemplo `base_link`, `hombro_link` o `herramienta_link`. Para cada uno registra: objetos CAD que aporta, transformación respecto al marco del link, recurso visual que se generará, recurso de colisión previsto y destino de fabricación si corresponde. Una pieza que cruce dos links debe revisarse en el ensamblaje: la geometría rígida debe dividirse o asignarse según la articulación real, no según la comodidad de exportación.

#### Preparar una copia de intercambio

1. Guarda una copia identificada del modelo fuente y registra su versión.
2. Oculta elementos que no formen parte del robot que se quiere exportar, como cotas, ejes auxiliares o componentes de documentación.
3. Decide si exportarás cuerpos separados o conjuntos por link. Mantener separación ayuda a revisar procedencia; fusionar reduce objetos, pero dificulta corregir una sola pieza.
4. Conserva una tabla de transforms y dimensiones de referencia. El origen global del CAD no tiene por qué coincidir con el origen de cada link del URDF.
5. Elige el formato en función del destino y de la información necesaria. Una malla triangular sirve para muchas visualizaciones y laminadores, pero no sustituye al sólido paramétrico.

No se fijan aquí opciones de un exportador concreto: la fidelidad, las unidades y el tratamiento de objetos dependen del formato y de la versión instalados. Las opciones escogidas se documentarán en la práctica y se validarán midiendo una dimensión conocida.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Exportar el robot completo como un objeto sin conservar su mapa de links. | Mantener una tabla de componentes y destinos antes de convertir la geometría. |
| Usar el archivo de malla como único original. | Conservar el documento paramétrico y registrar la exportación como derivada. |
| Suponer que el origen del ensamblaje representa todos los marcos URDF. | Registrar y comprobar cada transformación con una referencia identificable. |

> [!NOTE]
> **TODO — Proyecto CAD y tabla de correspondencia:** preparar un robot articulado pequeño, distinto del brazo de seis ejes, con una tabla pieza → link → marco → archivo exportado. Servirá para seguir la procedencia de cada malla durante el resto del tema.

#### Resumen

La primera tarea no es editar polígonos, sino asegurar la correspondencia entre CAD, piezas, links y marcos. Mantén un original editable y una copia de intercambio reproducible.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [5.1. Links, joints, ejes y propiedades](RobotCAD-URDF-y-Trabajo-Final#subapartado-5-1-links-joints-ejes-y-propiedades-del-modelo) | Define la estructura robótica que se debe conservar. |
| [1.2. Importación y organización](#subapartado-1-2-importacion-y-organizacion-de-mallas) | Continúa con la comprobación en Blender. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [FreeCAD: Mesh](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Mesh.md) | Una malla y un sólido CAD tienen estructuras y capacidades distintas; la malla no conserva por sí sola el modelo paramétrico. |
| [ROS 2: modelo URDF móvil](https://docs.ros.org/en/rolling/Tutorials/Intermediate/URDF/Building-a-Movable-Robot-Model-with-URDF.html) | Organización básica de un robot mediante links, joints y geometrías. |

<a id="subapartado-1-2-importacion-y-organizacion-de-mallas"></a>

### 1.2. Importación y organización de mallas

#### Escena, objetos y geometría

En Blender, un objeto tiene una transformación y puede referenciar datos de malla. Esa distinción importa: dos objetos pueden compartir geometría, y una transformación de objeto puede diferir de las coordenadas de sus vértices. Las colecciones ayudan a organizar la escena por link, tipo de recurso o etapa; no crean por sí mismas relaciones cinemáticas de robot.

Usa nombres semánticos y predecibles, por ejemplo `link_hombro_visual_src` y `link_hombro_collision`. Conserva una colección para el original importado y otra para el resultado de trabajo. Evita cambiar el nombre del link solo porque se renombró un objeto en Blender: el identificador de URDF debe seguir siendo el acordado en el modelo robótico.

#### Verificar unidades y transformaciones

Comprueba una cota que conozcas del CAD con la herramienta de medida, no solo el tamaño aparente en pantalla. Registra las unidades de escena, la escala del objeto, la rotación, el origen y los ejes. Una malla que se ve correcta puede exportarse con una escala o una orientación distinta si sus transformaciones no se entienden.

Aplicar transformaciones puede dejar valores de objeto más sencillos, pero modifica cómo se representa la geometría y puede afectar jerarquías o datos compartidos; no es una operación automática de reparación. Antes de aplicarlas, guarda la copia fuente y verifica que la forma y sus referencias no se desplazan. Revisa también normales y caras duplicadas o degeneradas cuando la importación lo justifique.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Corregir una pieza de escala equivocada escalando solo la vista. | Comparar medidas numéricas contra una cota CAD y registrar la conversión aplicada. |
| Confundir objeto, colección y link. | Mantener una tabla explícita; Blender organiza recursos, el URDF define los links. |
| Aplicar transforms a todo el robot sin revisar los orígenes. | Probar primero en una copia y comparar posiciones antes y después. |

> [!NOTE]
> **TODO — Escena Blender de diagnóstico:** preparar la escena importada con una escala intencionadamente errónea y otro objeto con origen desplazado. El ejercicio hará practicar medición, diagnóstico y corrección sin perder la tabla de links.

#### Resumen

Organizar por link facilita editar y exportar, pero no convierte la escena en un ensamblaje cinemático. La escala, el origen, los ejes y las transformaciones se validan con referencias medibles.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.1. Preparación de archivos](#subapartado-1-1-estructura-del-robot-y-preparacion-de-archivos) | Aporta la tabla de correspondencias que organiza la escena. |
| [4.1. Exportar y referenciar mallas](#subapartado-4-1-exportar-y-referenciar-mallas-por-link) | Usa nombres, transformaciones y recursos organizados aquí. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Blender Manual: Apply transforms](https://docs.blender.org/manual/en/4.4/scene_layout/object/editing/apply.html) | Aplicar transforma los datos del objeto y puede afectar descendientes o datos compartidos; debe usarse con intención. |
| [Blender Manual: STL import/export](https://docs.blender.org/manual/en/5.3/files/import_export/stl.html) | Opciones de escala, unidades y conversión de ejes al intercambiar STL. |

<a id="apartado-2-geometria-visual-del-robot"></a>

## 2. Geometría visual del robot

La geometría visual responde a qué forma se presenta en el visor o render. Puede contener detalles finos, piezas separadas y materiales de apariencia. No determina automáticamente ni la geometría de contacto ni la masa física.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["2.1 Modificar la forma"] --> B["Limpiar y revisar la malla"]
    B --> C["2.2 Definir apariencia"]
    B --> D["Seleccionar geometría de fabricación"]
    click A "#subapartado-2-1-edicion-de-la-malla-visual" "Ir a 2.1"
    click C "#subapartado-2-2-apariencia-y-preparacion-para-impresion" "Ir a 2.2"
```

<a id="subapartado-2-1-edicion-de-la-malla-visual"></a>

### 2.1. Edición de la malla visual

#### Cambiar la forma sin perder el origen

La malla visual se puede editar para corregir, adaptar o presentar un componente. Antes de mover vértices, define qué parte se quiere modificar y qué interfaz debe seguir coincidiendo con el CAD: caras de apoyo, agujeros, ejes, conectores o superficies de unión. Conserva esos datums o añade una referencia que permita recuperarlos.

La edición de malla trabaja con vértices, aristas y caras. Es adecuada para una modificación de geometría poligonal; no equivale a cambiar una cota del croquis paramétrico original. Si la modificación altera una interfaz mecánica, devuelve el cambio al CAD o documenta que la malla ya no representa el diseño de origen. No ocultes una discrepancia retocando solo la representación exportada.

#### Calidad suficiente para la función

La densidad de polígonos es una decisión de representación: una malla muy densa conserva más detalle, pero aumenta almacenamiento, carga y coste de procesamiento. Una malla ligera puede suavizar una curva o perder un borde significativo. Compara visualmente con el CAD y revisa silueta, huecos, normales, escala y separación entre piezas. Los modificadores se deben revisar en el estado que realmente se exportará; el viewport puede mostrar un resultado distinto del dato base.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Alisar una superficie y perder un borde funcional. | Mantener referencias geométricas y revisar la forma frente al CAD. |
| Exportar el estado base cuando la escena muestra modificadores. | Confirmar qué malla evaluada exporta el formato elegido y revisar el archivo resultante. |
| Tratar una malla visual como el nuevo CAD paramétrico. | Identificar la malla como derivada y propagar cambios mecánicos al modelo fuente. |

> [!NOTE]
> **TODO — Ejercicio antes/después:** modificar una cubierta del robot de práctica preservando sus apoyos, exportar ambas versiones y comparar silueta, interfaces y conteo de polígonos. Enseñará a distinguir cambio visual de cambio funcional.

#### Resumen

Edición visual significa intervenir una representación poligonal manteniendo las interfaces y el vínculo con su fuente. La forma resultante debe comprobarse después de exportarla.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [2.2. Apariencia e impresión](#subapartado-2-2-apariencia-y-preparacion-para-impresion) | Distingue materiales de apariencia y forma fabricable. |
| [3.1. Malla de colisión](#subapartado-3-1-diseno-y-simplificacion-de-la-malla-de-colision) | Produce un recurso con una finalidad distinta. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Blender Manual: importación y exportación](https://docs.blender.org/manual/en/latest/files/import_export/index.html) | Los formatos disponibles y sus opciones dependen del formato y de complementos habilitados. |
| [Blender Manual: STL](https://docs.blender.org/manual/en/5.3/files/import_export/stl.html) | El exportador STL puede usar malla evaluada y filtrar objetos seleccionados; hay que verificar la salida. |

<a id="subapartado-2-2-apariencia-y-preparacion-para-impresion"></a>

### 2.2. Apariencia y preparación para impresión

#### Material visual frente a material físico

Un material de Blender describe cómo se muestra una superficie en un modo de visualización o render. Su color, textura o sombreado no asigna automáticamente densidad, masa o propiedades al URDF. El material físico de una pieza fabricada se registra en el inventario de fabricación con su identidad y fuente, como se desarrolla en [propiedades físicas](Propiedades-Fisicas-Piezas-y-Links-para-URDF).

La geometría que se imprime debe elegirse de manera deliberada. Puede partir de la malla visual, de una exportación CAD o de una pieza reparada; no se debe usar la malla de colisión solo porque sea más simple. Comprueba que las superficies formen la pieza que esperas fabricar y que la exportación incluya la geometría correcta, no la escena completa.

#### Preparar el intercambio con el laminador

Revisa escala, orientación, dimensiones y número de objetos en el archivo exportado. Abre el resultado en el laminador y comprueba la caja dimensional y la orientación antes de ajustar impresión. La malla debe ser adecuada al importador del laminador y a la pieza que se pretende fabricar; la apariencia, los shaders y la jerarquía de colecciones no son sustitutos de esa comprobación.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Creer que un color o shader establece el polímero de fabricación. | Registrar por separado apariencia, material físico y perfil del laminador. |
| Mandar al laminador una malla visual unida de todo el robot. | Seleccionar y exportar la pieza o piezas que se fabricarán, con nombres trazables. |
| Confiar en la escala visible sin medir la importación. | Comparar dimensiones de Blender y laminador con la cota nominal. |

> [!NOTE]
> **TODO — Comparativa de exportación:** mostrar una misma carcasa en Blender con material visual distinto y con un cambio geométrico real; exportar la pieza modificada al laminador y verificar cotas. Hará visible qué información altera la forma fabricable.

#### Resumen

Los materiales de apariencia no representan por sí solos material físico. La pieza de fabricación es un recurso identificado que se exporta y mide de forma separada.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [5.1. Preparar una pieza para impresión](#subapartado-5-1-preparacion-de-la-pieza-para-impresion) | Detalla los controles previos al laminado. |
| [1.1. Datos de material y geometría](Propiedades-Fisicas-Piezas-y-Links-para-URDF#apartado-1-modelo-cad-laminado-y-pieza-impresa) | Separa propiedades de CAD, laminador y pieza real. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Blender Manual: formatos de intercambio](https://docs.blender.org/manual/en/latest/files/import_export/index.html) | Blender permite intercambiar geometría con formatos como OBJ, PLY y STL; cada formato tiene capacidades propias. |
| [3MF Core Specification](https://3mf.io/spec/core-v1-3-0/) | La especificación define unidades, malla, recursos y elementos de construcción; no implica que todo proyecto de laminador guarde la misma información de fabricación. |

<a id="apartado-3-geometrias-de-colision"></a>

## 3. Geometrías de colisión

La colisión responde a qué volumen usa el simulador para detectar contactos. No tiene que reproducir cada detalle visible, pero sí representar los contornos e interfaces relevantes para la interacción prevista.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["3.1 Elegir una aproximación"] --> B["Revisar detalle y coste"]
    B --> C["3.2 Validar por link"]
    C --> D["Inspeccionar poses y contactos"]
    click A "#subapartado-3-1-diseno-y-simplificacion-de-la-malla-de-colision" "Ir a 3.1"
    click C "#subapartado-3-2-validacion-geometrica-por-link" "Ir a 3.2"
```

<a id="subapartado-3-1-diseno-y-simplificacion-de-la-malla-de-colision"></a>

### 3.1. Diseño y simplificación de la malla de colisión

#### Visual y collision son recursos diferentes

En URDF, un link puede declarar una geometría visual y otra de colisión. La visual atiende a la representación; la de colisión se usa para comprobar contacto en las herramientas que la interpretan. Pueden coincidir, pero separar ambas permite retirar tornillos, ranuras o detalles que no cambian la interacción y que encarecen la geometría de contacto.

Una primitiva geométrica es fácil de inspeccionar y puede ser suficiente para una caja, cilindro o esfera que aproxime bien el link. Una malla de colisión conserva contornos más complejos, pero su idoneidad depende del simulador, motor y configuración. No existe una regla universal de “menos polígonos siempre mejor”: simplificar demasiado puede producir penetración visual, contactos prematuros o desaparecer una característica importante.

#### Diseñar la aproximación

1. Decide qué contactos se esperan y qué superficies los determinan.
2. Separa partes que se mueven como links distintos; la colisión de una pieza no debe convertir todo el conjunto móvil en un único cuerpo rígido.
3. Prueba primero primitivas si aproximan de forma suficiente la zona de contacto.
4. Si necesitas una malla, elimina detalles irrelevantes y conserva una correspondencia clara con el link.
5. Documenta el error geométrico aceptado y las poses en las que se inspeccionará.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar una única malla detallada para visual y contacto sin comprobarla. | Comparar coste y contactos; justificar si se reutiliza el mismo archivo. |
| Simplificar una cubierta hasta cubrir una articulación vecina. | Revisar el volumen en cada pose representativa del joint. |
| Desplazar colisión para que “parezca encajar” sin respetar el marco del link. | Corregir el origen de colisión medido respecto a ese link y documentarlo. |

> [!NOTE]
> **TODO — Escena comparativa:** incluir en un link una visual detallada y tres colisiones (primitiva ajustada, malla simplificada y malla sobredimensionada). La comparación enseñará precisión de contacto y complejidad.

#### Resumen

La malla de colisión es una aproximación funcional asociada a un link. Se elige según contactos esperados y se comprueba dentro del modelo articulado.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [3.2. Validación por link](#subapartado-3-2-validacion-geometrica-por-link) | Comprueba posiciones e intersecciones en movimiento. |
| [4.1. Referencias URDF](#subapartado-4-1-exportar-y-referenciar-mallas-por-link) | Asigna el recurso al link correspondiente. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [URDF: tutorial oficial de estructura móvil](https://docs.ros.org/en/rolling/Tutorials/Intermediate/URDF/Building-a-Movable-Robot-Model-with-URDF.html) | Link, joint y declaraciones de geometría dentro de una descripción URDF. |
| [Gazebo Classic: URDF](https://classic.gazebosim.org/tutorials?tut=ros_urdf) | Visual y colisión tienen funciones separadas en el uso de URDF en Gazebo; una geometría más simple puede ayudar al rendimiento según la configuración. |

<a id="subapartado-3-2-validacion-geometrica-por-link"></a>

### 3.2. Validación geométrica por link

#### Revisar identidad, marco y poses

Para cada link, compara el recurso visual, el recurso de colisión y su origen respecto al marco del link. Comprueba que una geometría no se ha asignado al link vecino por un nombre parecido. Revisa el robot en configuración de reposo y en poses intermedias, extendidas y próximas a límites mecánicos; una colisión que parece correcta en una postura puede invadir otra pieza al moverse.

La vista de colisiones del simulador ayuda a detectar formas desplazadas, duplicadas o excesivas. Si los contactos no se comportan como se espera, separa el diagnóstico: inspecciona el archivo exportado, la transformación URDF y la configuración del motor antes de cambiar toda la geometría. La carga visual correcta solo demuestra que la malla pudo representarse, no que la física sea válida.

#### Registro de revisión

Mantén una fila por link con nombre URDF, archivo visual, archivo de colisión, origen/transform, poses verificadas, incidencias y decisión. Guarda también una captura o salida de validación cuando el flujo de trabajo la produzca. Esa tabla permite volver a la fuente correcta si se descubre una colisión mal colocada.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Revisar solo la pose de inicio. | Inspeccionar varias poses y registrar límites y posiciones intermedias. |
| Corregir una colisión localmente sin saber qué transformación falló. | Comparar archivo, origen URDF y marco del link en ese orden. |
| Suponer que mallas visuales y de colisión tienen el mismo origen. | Revisar ambos `origin` de forma independiente. |

> [!NOTE]
> **TODO — Archivo de diagnóstico y hoja de validación:** preparar un robot con una colisión desplazada, otra duplicada y otra demasiado grande, junto con una tabla link–recurso–marco–pose–resultado. Servirá para practicar un diagnóstico reproducible.

#### Resumen

La validación se realiza por link y a través de varias poses. El registro identifica si el error está en la malla, la asignación o la transformación.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [3.1. Diseño de colisiones](#subapartado-3-1-diseno-y-simplificacion-de-la-malla-de-colision) | Establece el criterio de aproximación que se verifica. |
| [4.2. Comprobación en Gazebo](#subapartado-4-2-comprobacion-en-gazebo) | Lleva la validación al simulador. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Gazebo Sim: Spawn URDF](https://gazebosim.org/docs/dome/spawn_urdf/) | Procedimiento general para cargar un URDF en Gazebo Sim; el flujo concreto debe corresponder a la distribución instalada. |
| [ROS REP-103](https://www.ros.org/reps/rep-0103.html) | Convenciones de unidades y ejes comunes en ROS. |

<a id="apartado-4-exportacion-e-integracion-en-urdf"></a>

## 4. Exportación e integración en URDF

Este apartado conecta archivos de Blender con elementos URDF. La estructura cinemática se mantiene; el trabajo consiste en asignar geometrías, rutas y transforms coherentes y luego revisar la carga del conjunto.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["4.1 Exportar recursos por link"] --> B["Referenciar y comprobar rutas"]
    B --> C["4.2 Cargar en Gazebo"]
    C --> D["Inspeccionar visual, colisión y joints"]
    click A "#subapartado-4-1-exportar-y-referenciar-mallas-por-link" "Ir a 4.1"
    click C "#subapartado-4-2-comprobacion-en-gazebo" "Ir a 4.2"
```

<a id="subapartado-4-1-exportar-y-referenciar-mallas-por-link"></a>

### 4.1. Exportar y referenciar mallas por link

#### Identificar archivos y destinos

Exporta cada recurso con nombre que permita asociarlo a su link y finalidad, por ejemplo `hombro_visual.stl` y `hombro_collision.stl`. Guarda las mallas en una estructura predecible dentro del paquete. La ruta usada por el URDF debe resolver desde el entorno en que se abrirá el robot; una ruta absoluta del equipo de autoría no es una entrega portable.

En URDF, `<visual>` y `<collision>` son elementos de un `<link>`. Cada uno puede incluir su geometría y un origen propio respecto al marco de ese link. Una declaración ilustrativa —no un paquete completo— puede ser:

```xml
<link name="hombro_link">
  <visual>
    <origin xyz="0 0 0" rpy="0 0 0"/>
    <geometry><mesh filename="package://robot_description/meshes/hombro_visual.stl"/></geometry>
  </visual>
  <collision>
    <origin xyz="0 0 0" rpy="0 0 0"/>
    <geometry><mesh filename="package://robot_description/meshes/hombro_collision.stl"/></geometry>
  </collision>
</link>
```

El ejemplo presupone que los recursos están alineados con el marco de `hombro_link`; si no lo están, la transformación debe ser explícita y comprobada. La sintaxis aceptada y los prefijos de ruta se validarán contra el parser y el paquete concretos. Los factores de escala no se deben improvisar: normaliza y registra unidades en el paso de exportación, luego compara una dimensión conocida.

#### Conservar lo que no se está editando

No reemplaces `<joint>`, ejes o límites al actualizar la geometría. Comprueba que los nombres de links siguen idénticos y que cada malla se referencia desde el elemento correcto. Empaqueta los archivos junto al URDF y ejecuta el validador o visor escogido antes de considerar completa la integración.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Ruta que solo existe en el ordenador de quien exporta. | Usar una ruta portable dentro del paquete y probar desde su raíz. |
| Malla en milímetros interpretada en otra escala. | Registrar unidades y comparar dimensión CAD, exportada e importada. |
| Reemplazar un link o alterar un joint al integrar recursos. | Hacer un diff estructural y limitar el cambio a las referencias de geometría previstas. |

> [!NOTE]
> **TODO — Paquete URDF mínimo:** incluir un link con visual y colisión distintas, rutas relativas al paquete y una tabla de marcos. Se verificará la escala y se mostrará el cambio sin modificar joints.

#### Resumen

La integración es una asociación verificable de archivo, link, finalidad y marco. Una ruta resuelta y una malla visible no bastan: se comprueban escala, origen y estructura cinemática.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [5.2. RobotCAD y exportación URDF/Xacro](RobotCAD-URDF-y-Trabajo-Final#subapartado-5-2-robotcad-y-exportacion-a-urdfxacro) | Conserva la estructura de links y joints generada desde FreeCAD. |
| [4.2. Comprobación en Gazebo](#subapartado-4-2-comprobacion-en-gazebo) | Comprueba el paquete integrado. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ROS 2: modelo URDF móvil](https://docs.ros.org/en/rolling/Tutorials/Intermediate/URDF/Building-a-Movable-Robot-Model-with-URDF.html) | Sintaxis y relación de links, joints y recursos geométricos en un modelo móvil. |
| [Gazebo Sim: Spawn URDF](https://gazebosim.org/docs/dome/spawn_urdf/) | Carga de descripciones URDF en Gazebo Sim y relación con Xacro. |

<a id="subapartado-4-2-comprobacion-en-gazebo"></a>

### 4.2. Comprobación en Gazebo

#### Cargar e inspeccionar

Usa el procedimiento apropiado a la versión de Gazebo y ROS acordada. Confirma que el modelo aparece completo, que no hay errores de recursos y que la escala coincide con una referencia conocida. Luego inspecciona por separado la apariencia y las colisiones, y mueve las articulaciones definidas en el modelo fuente.

La revisión es incremental: un error de paquete se corrige antes de examinar contactos; una discrepancia de pose se rastrea hasta la transformación de link o joint; una colisión incorrecta se compara con su archivo de Blender. Mantén un caso mínimo que falle, porque ayuda a reproducir el diagnóstico.

#### Qué permite concluir y qué no

Si Gazebo carga el modelo, queda demostrado que en ese entorno se pudieron interpretar sus archivos con esa configuración. La carga no prueba dimensiones reales, resistencia, pares, seguridad, comportamiento del filamento ni exactitud de una masa. La simulación ofrece una comprobación de integración y de comportamiento modelado, condicionada por datos y motores configurados.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Declarar que el robot es físicamente correcto porque se muestra en pantalla. | Limitar la conclusión a la carga y a las comprobaciones realizadas. |
| Depurar todo a la vez. | Separar rutas, escala, transforms, cinemática y contacto en pruebas sucesivas. |
| Comparar una postura distinta de la usada al editar. | Registrar la configuración articular reproducible para cada revisión. |

> [!NOTE]
> **TODO — Guion de validación y paquete con fallos:** preparar el paquete de práctica con una ruta incorrecta y un origen desplazado; grabar, por parte del usuario, una revisión que cargue el modelo y compruebe visual, colisión y joints. El recurso enseñará un diagnóstico por capas.

#### Resumen

Gazebo cierra el flujo de integración, no una certificación física. Los fallos se rastrean entre paquete, mallas, marcos y estructura robótica con casos reproducibles.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [3.2. Validación geométrica por link](#subapartado-3-2-validacion-geometrica-por-link) | Define las poses y recursos que se inspeccionan. |
| [5.2. Comparación físico-digital](#subapartado-5-2-comparacion-fisico-digital) | Amplía la revisión al objeto fabricado. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Gazebo Sim: Spawn URDF](https://gazebosim.org/docs/dome/spawn_urdf/) | Pasos para introducir un URDF en Gazebo Sim. |
| [Gazebo: URDF](https://get.gazebosim.org/tutorials/?tut=ros_urdf) | Distingue elementos URDF que se usan para la simulación de aspectos que requieren extensiones/configuración adicional. |

<a id="apartado-5-fabricacion-y-comparacion-del-modelo-modificado"></a>

## 5. Fabricación y comparación del modelo modificado

El modelo preparado en Blender puede producir una pieza y una descripción simulada, pero cada salida requiere un control propio. Este apartado enlaza exportación de fabricación, medición física y revisión digital sin confundirlas.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["5.1 Elegir la pieza fabricable"] --> B["Exportar y revisar en laminador"]
    B --> C["Fabricar y medir"]
    D["URDF y Gazebo"] --> E["5.2 Comparar y registrar diferencias"]
    C --> E
    click A "#subapartado-5-1-preparacion-de-la-pieza-para-impresion" "Ir a 5.1"
    click E "#subapartado-5-2-comparacion-fisico-digital" "Ir a 5.2"
```

<a id="subapartado-5-1-preparacion-de-la-pieza-para-impresion"></a>

### 5.1. Preparación de la pieza para impresión

#### Elegir la geometría y dejar rastro

Identifica qué pieza se fabricará, qué fuente geométrica se usa y qué modificación se aplicó en Blender. Exporta únicamente los objetos previstos y conserva versión, unidades, orientación y dimensiones de referencia. Si la modificación cambia una interfaz de montaje, registra la decisión y asegúrate de que el CAD o la tabla del conjunto refleja esa variación.

En el laminador, revisa que el objeto importe completo, con la escala esperada y sin piezas inesperadas. El laminador permite examinar la preparación para imprimir; la configuración exacta de material, perímetros, relleno, soportes y orientación dependerá de la práctica y se tratará en su tema específico. Aquí basta documentar el perfil usado para que la comparación posterior sea reproducible.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Imprimir el recurso de colisión por accidente. | Identificar los archivos por propósito y revisar la vista previa del laminador. |
| Perder correspondencia entre geometría fuente y pieza fabricada. | Registrar nombres de archivo, versión, cota de control y perfil. |
| Tratar la previsualización del laminador como medida real de la pieza. | Medir la pieza fabricada con instrumento y método adecuados. |

> [!NOTE]
> **TODO — Ficha de exportación y práctica:** preparar una ficha con archivo fuente, pieza, link, unidad, orientación, dimensiones y perfil de laminado, y una práctica que compare la cota de Blender con la del laminador. Permitirá repetir la fabricación y detectar escala equivocada.

#### Resumen

La pieza imprimible es una salida identificada y separada de visuales y colisiones. La vista del laminador revisa preparación; las dimensiones finales se miden en el objeto físico.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [2.2. Apariencia e impresión](#subapartado-2-2-apariencia-y-preparacion-para-impresion) | Explica por qué apariencia y geometría de fabricación son distintas. |
| [Calibración QIDI](Home) | El plan de pruebas por material está pendiente; se conectará cuando esa wiki exista. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [3MF Core Specification](https://3mf.io/spec/core-v1-3-0/) | Unidades, objetos, mallas y elementos de construcción del formato 3MF. |
| [Blender Manual: STL](https://docs.blender.org/manual/en/5.3/files/import_export/stl.html) | Conversión de ejes/unidades y opciones del intercambio STL. |

<a id="subapartado-5-2-comparacion-fisico-digital"></a>

### 5.2. Comparación físico-digital

#### Comparar la misma propiedad en las tres salidas

Usa una tabla de identidad para enlazar CAD, escena Blender, archivo del laminador, pieza impresa y URDF. Compara primero magnitudes compatibles: una dimensión nominal frente a la misma dimensión medida, y la posición/orientación de las mallas frente a su referencia digital. Para diferencias, registra método, instrumento, resolución disponible, lugar de medición y versión de archivo.

No atribuyas cada desviación a Blender. Puede proceder del CAD, triangulación, transformación, exportación, laminador, impresora, material, orientación o método de medida. Cambia una variable cada vez cuando investigues y conserva el dato original junto a la corrección.

#### Interpretar el resultado con límites

La comparación geométrica puede mostrar que una carcasa se parece o que una interfaz requiere ajuste. No establece por sí sola la resistencia del componente ni la masa distribuida exacta. Para masa y centro de masa hace falta un inventario de material/componentes y medidas apropiadas, tema desarrollado en [propiedades físicas de piezas y links](Propiedades-Fisicas-Piezas-y-Links-para-URDF).

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Comparar dimensiones tomadas en lugares distintos. | Definir datums y puntos de medida comunes antes de comparar. |
| Corregir el URDF para esconder una pieza fabricada fuera de cota. | Registrar la desviación y decidir en qué fuente corresponde aplicar la corrección. |
| Inferir masa o resistencia a partir de que la malla coincide. | Medir y calcular cada propiedad por su método propio. |

> [!NOTE]
> **TODO — Hoja y galería de comparación:** documentar una carcasa en CAD, Blender, laminador y estado impreso, con cotas comunes y fotos del instrumento de medida. Hará visible dónde aparece cada diferencia.

#### Resumen

La comparación sirve para localizar discrepancias entre salidas y conservar su procedencia. Una coincidencia geométrica no sustituye a mediciones de masa o pruebas mecánicas.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.1. Preparación de archivos](#subapartado-1-1-estructura-del-robot-y-preparacion-de-archivos) | Define el registro de procedencia desde el comienzo. |
| [5.1. Preparación para impresión](#subapartado-5-1-preparacion-de-la-pieza-para-impresion) | Define la pieza y el archivo que se comparan. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [NIST: Additive Manufacturing Part Qualification](https://www.nist.gov/programs-projects/additive-manufacturing-part-qualification) | Importancia de caracterizar y cualificar piezas de fabricación aditiva mediante evidencia. |
| [3MF Core Specification](https://3mf.io/spec/core-v1-3-0/) | Intercambio de geometría, unidades y estructura de piezas; la verificación física requiere medidas adicionales. |

<a id="apartado-6-integracion-de-codex-con-blender-mediante-mcp"></a>

## 6. Integración de Codex con Blender mediante MCP

MCP es un protocolo de interoperabilidad para conectar una aplicación anfitriona con servidores que exponen datos o herramientas. No es una capacidad automática de Blender ni un modelo de seguridad. El flujo de este tema seleccionará un servidor compatible, inspeccionará qué herramientas ofrece y comprobará cada cambio en Blender antes de exportarlo.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["6.1 Elegir servidor y configurar cliente"] --> B["Descubrir capacidades y permisos"]
    B --> C["6.2 Solicitar una edición acotada"]
    C --> D["Revisar escena y resultado"]
    D --> E["Aceptar, ajustar o revertir"]
    click A "#subapartado-6-1-instalacion-y-configuracion-del-mcp" "Ir a 6.1"
    click C "#subapartado-6-2-uso-de-codex-para-editar-y-verificar-una-escena" "Ir a 6.2"
```

<a id="subapartado-6-1-instalacion-y-configuracion-del-mcp"></a>

### 6.1. Instalación y configuración del MCP

#### Qué aporta el protocolo

La arquitectura MCP separa host, cliente y servidor. El servidor puede anunciar herramientas, recursos o prompts; la aplicación anfitriona decide cómo mostrar y utilizar esas capacidades. MCP normaliza intercambio y descubrimiento, pero no promete que un servidor concreto pueda controlar Blender ni define por sí mismo el resultado de una operación geométrica.

El servidor que se elija debe documentar cómo se comunica con Blender, qué versión requiere, qué acciones expone y cómo limitar el acceso al proyecto. Antes de configurarlo, revisar su repositorio, licencia, instrucciones, issues relevantes y alcance de permisos. La disponibilidad y seguridad se revisan para el servidor real, no se infieren del nombre “MCP”.

#### Conectar y comprobar

El cliente Codex puede configurarse con servidores MCP según las opciones actuales de su host. Los detalles de CLI, archivo de configuración, transportes y capacidades cambian entre versiones; por eso esta hoja no presenta un comando congelado como universal. La práctica registrará host y versión, servidor y commit/tag, transporte, configuración usada, herramientas visibles y resultado de una consulta de solo lectura.

Prueba primero una acción que inspeccione nombres o dimensiones, si el servidor la ofrece. Después confirma el modelo activo, carpeta de trabajo, archivos que puede modificar y modo de guardar. Mantén una copia de escena y evita probar una herramienta de escritura en el archivo único.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que MCP es una función universal de Blender. | Identificar el servidor y las herramientas que realmente anuncia. |
| Copiar una configuración de otra versión de Codex o Blender. | Consultar la documentación vigente y registrar las versiones probadas. |
| Conceder acceso a una carpeta amplia sin necesidad. | Limitar la sesión al proyecto de práctica y revisar cada capacidad. |

> [!NOTE]
> **TODO — Guía de conexión versionada:** seleccionar un servidor mantenido y compatible, reproducir su instalación con la versión elegida de Codex y Blender, registrar herramientas/permisos y probar primero una consulta no destructiva. Servirá para que el lector compruebe la conexión antes de editar.

#### Resumen

MCP estandariza una conexión, no la integración específica ni sus permisos. La guía final se escribirá tras probar un servidor y documentar sus capacidades reales.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [6.2. Uso de Codex con una escena](#subapartado-6-2-uso-de-codex-para-editar-y-verificar-una-escena) | Aplica la conexión a una petición concreta. |
| [MCP en FreeCAD](RobotCAD-URDF-y-Trabajo-Final#apartado-6-integracion-de-codex-con-freecad-mediante-mcp) | Presenta una integración MCP en otra aplicación CAD; las capacidades no se presuponen iguales. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [MCP: arquitectura](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture) | Roles host, cliente y servidor, transportes y primitivas del protocolo. |
| [Codex: Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp) | Formas actuales de configurar y usar servidores MCP con Codex; se volverá a consultar al producir la guía práctica. |

<a id="subapartado-6-2-uso-de-codex-para-editar-y-verificar-una-escena"></a>

### 6.2. Uso de Codex para editar y verificar una escena

#### Encargar un cambio revisable

Una solicitud útil especifica archivo o colección, objeto, cambio, límites que no deben alterarse y evidencia de aceptación. Por ejemplo: “duplica la escena como versión de trabajo; en `link_hombro_visual` modifica solo la carcasa exterior, conserva el patrón de tornillos y no cambies objetos de colisión; indica dimensiones antes y después”. El ejemplo expresa el tipo de encargo, no una herramienta disponible concreta.

Divide el flujo en cuatro momentos: inspección, propuesta, ejecución y revisión. Pide primero información sobre objetos, dimensiones y transforms. Si la operación modifica geometría, realiza una copia y limita el cambio. Después abre la escena en Blender, revisa el árbol, compara datums y mide la dimensión acordada. Solo entonces acepta la salida o la revierte.

#### Evaluar el resultado

Codex puede ayudar a localizar objetos, repetir operaciones y resumir cambios cuando el servidor expone esas acciones. La persona responsable sigue comprobando geometría, marcos, nombres, integridad de la escena y exportación. Si una herramienta no permite entregar trazabilidad suficiente, no se usa para esa operación; se vuelve a la edición manual o a otro flujo verificable.

#### Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Pedir “mejora el robot” sin límites ni criterios. | Especificar objeto, cambio, invariantes y comprobaciones. |
| Aceptar una escena solo porque Codex dice que terminó. | Revisar el archivo en Blender y medir la condición acordada. |
| Guardar encima de la fuente antes de inspeccionar. | Trabajar en copia versionada y conservar opción de revertir. |

> [!NOTE]
> **TODO — Caso MCP antes/después:** grabar una escena con un fallo de nombre u orientación, solicitar a Codex una operación acotada mediante el servidor elegido, inspeccionar los cambios en Blender y comparar la tabla de links. El vídeo mostrará qué aporta la conexión y qué debe verificar la persona.

#### Resumen

La conexión sirve para apoyar tareas delimitadas. La decisión de conservar una edición depende de inspección independiente en Blender y de invariantes explícitos.

#### Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.2. Organización de mallas](#subapartado-1-2-importacion-y-organizacion-de-mallas) | Da nombres y colecciones que el encargo debe respetar. |
| [4.1. Exportación URDF](#subapartado-4-1-exportar-y-referenciar-mallas-por-link) | La escena aceptada produce recursos que luego se integran. |

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [MCP: herramientas](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) | Las herramientas MCP se descubren y pueden invocarse desde el cliente; el protocolo no impone una interfaz de usuario concreta. |
| [Codex: Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp) | Configuración actual del cliente Codex y diferencias entre servidores. |

<a id="trabajo-final"></a>

## Trabajo Final

### Robot articulado con una modificación geométrica trazable

Parte de un robot articulado distinto del brazo de seis DoF del tema de FreeCAD. Conserva el ensamblaje y la estructura de links/joints como fuente, modifica en Blender una carcasa o cubierta, prepara su geometría de colisión, integra ambas referencias en el URDF, revisa la carga en Gazebo y fabrica una pieza seleccionada.

#### Entregables y criterio de revisión

| Entregable | Evidencia esperada |
|---|---|
| Tabla de correspondencia | Pieza CAD, link, marcos, escena y mallas con versión. |
| Escena Blender | Original importado separado del trabajo y organización por link. |
| Recursos | Geometrías visuales y de colisión con nombres y propósito claros. |
| Integración | URDF que conserva links/joints y resuelve las rutas de malla en el entorno acordado. |
| Comprobación | Escala, transforms, articulaciones y colisiones revisadas en poses registradas. |
| Pieza fabricada | Archivo elegido, perfil registrado y dimensiones comparadas con datums comunes. |
| MCP opcional | Si hay servidor verificado, una operación acotada con antes/después e inspección humana. |

El resultado no se considerará prueba de seguridad ni certificación dimensional. Se distinguirán observaciones de simulación, medidas físicas y estimaciones.

> [!NOTE]
> **TODO — Paquete completo y guion:** construir el robot de práctica acordado, su proyecto de Blender, mallas, URDF y documentación de impresión; añadir capturas de la comparación por link. El usuario grabará el vídeo de integración en Gazebo y, si el MCP elegido está validado, la edición asistida.

#### Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [ROS 2: URDF móvil](https://docs.ros.org/en/rolling/Tutorials/Intermediate/URDF/Building-a-Movable-Robot-Model-with-URDF.html) | Descripción de geometría y articulación en URDF. |
| [Gazebo Sim: Spawn URDF](https://gazebosim.org/docs/dome/spawn_urdf/) | Carga de URDF en Gazebo Sim. |
| [NIST: Additive Manufacturing Part Qualification](https://www.nist.gov/programs-projects/additive-manufacturing-part-qualification) | Necesidad de caracterizar resultados de fabricación con evidencia. |

## 🧭 Navegación

- 🏠 [Home del repositorio](Home)
- ⬅️ [Tema previo: FreeCAD y RobotCAD](Modelado-3D-con-FreeCAD-y-RobotCAD)
- ➡️ [Tema siguiente: propiedades físicas para URDF](Propiedades-Fisicas-Piezas-y-Links-para-URDF)
- 🌐 [Wiki principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
