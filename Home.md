# 🌍 Modelado 3D

Este repositorio reúne materiales para diseñar piezas y robots, preparar sus geometrías para simulación y fabricación, y relacionar el modelo digital con propiedades de componentes físicos. La wiki está organizada por temas: el primero desarrolla FreeCAD y RobotCAD; los temas de Blender y propiedades físicas tienen ahora su primera versión teórica y están en revisión; el tema de perfiles QIDI sigue en planificación.

## 🎯 Qué encontrarás

- **FreeCAD y RobotCAD:** diseño paramétrico, ensamblajes, actuadores, links/joints y exportación para Gazebo. Hay ejercicios y archivos en desarrollo; el usuario revisa la organización actualizada.
- **Blender:** preparación de mallas visuales y de colisión, integración URDF, comprobación en Gazebo y una propuesta de flujo MCP. La explicación está redactada; los recursos prácticos quedan en TODO para desarrollarlos después de revisar esta versión.
- **Propiedades físicas:** trazabilidad de piezas, material, laminado, dimensiones y marcos; cálculo de masa, centro de masas e inercia por pieza y link. La primera versión distingue expresamente datos medidos de estimaciones.
- **QIDI:** calibración prevista por material, con pruebas de primera capa, temperatura, flujo, Pressure Advance, retracción, ajuste dimensional y perfil final. La planificación sigue pendiente de revisión; aún no hay páginas de wiki.

## 🧭 Explorar la wiki

### 🧩 Diseño mecánico y geometría

| Hoja | Qué aprenderás | Nivel | Enlace |
|---|---|---|---|
| Modelado 3D con FreeCAD y RobotCAD | Croquis, sólidos paramétricos, operaciones, barridos, Loft, hélices y diseño de piezas editables. | Inicial → avanzado | [Abrir](Modelado-3D-con-FreeCAD-y-RobotCAD) |
| Diseño mecánico y fabricación | Componentes, ensamblajes, joints y criterios de integración de actuadores. | Inicial → avanzado | [Abrir](Diseno-Mecanico-y-Fabricacion) |

### 🎨 Mallas robóticas y simulación

| Hoja | Qué aprenderás | Nivel | Enlace |
|---|---|---|---|
| Preparación con Blender | Organizar mallas por link, diferenciar visual y colisión, exportar, integrar URDF, revisar Gazebo y preparar una pieza. | Inicial → intermedio | [Abrir](Preparacion-de-modelos-roboticos-con-Blender) |
| RobotCAD, URDF y proyecto final | Describir links/joints desde FreeCAD, exportar el robot y comprobarlo en Gazebo. | Intermedio → proyecto | [Abrir](RobotCAD-URDF-y-Trabajo-Final) |

### ⚖️ Fabricación y propiedades físicas

| Hoja | Qué aprenderás | Nivel | Enlace |
|---|---|---|---|
| Piezas y links para URDF | Diferenciar CAD, laminado y pieza real; plantear inventario, masa, centro de masas, tensor y transformaciones. | Intermedio | [Abrir](Propiedades-Fisicas-Piezas-y-Links-para-URDF) |
| Cálculo y validación | Diseñar el programa, integrar propiedades en URDF y contrastar estimaciones con laminador y medidas. | Intermedio → avanzado | [Abrir](Calculo-y-validacion-de-propiedades-fisicas-URDF) |
| Calibración por material con QIDI | Plan pendiente: PLA Basic, PLA Rapido Matte, PETG Basic y PETG-CF con un conjunto común de pruebas. | Pendiente | Sin página todavía |

## 🧠 Mapa global de conocimiento

```mermaid
flowchart LR
    A["FreeCAD: geometría y ensamblaje"] --> B["RobotCAD: links y joints"]
    A --> C["Blender: mallas por link"]
    B --> C
    B --> D["Inventario de piezas y propiedades físicas"]
    C --> E["URDF y Gazebo"]
    D --> E
    F["QIDI: calibración por material<br/>plan pendiente"] -. "datos de fabricación" .-> D
    G["Trabajo final: robot fabricado y descrito"]
    E --> G
    D --> G
    click A "Modelado-3D-con-FreeCAD-y-RobotCAD" "Abrir tema FreeCAD"
    click B "RobotCAD-URDF-y-Trabajo-Final#apartado-5-modelo-robotico-robotcad-y-gazebo" "Abrir RobotCAD"
    click C "Preparacion-de-modelos-roboticos-con-Blender" "Abrir Blender"
    click D "Propiedades-Fisicas-Piezas-y-Links-para-URDF" "Abrir propiedades físicas"
    click E "Preparacion-de-modelos-roboticos-con-Blender#apartado-4-exportacion-e-integracion-en-urdf" "Abrir integración"
    click G "RobotCAD-URDF-y-Trabajo-Final#apartado-7-proyecto-final-brazo-robotico-de-6-dof" "Abrir trabajo final FreeCAD"
```

## 📚 Ruta de lectura

1. [Modela una pieza en FreeCAD](Modelado-3D-con-FreeCAD-y-RobotCAD) y aprende a construir geometría paramétrica.
2. [Estudia componentes y ensamblajes](Diseno-Mecanico-y-Fabricacion) y reconoce la estructura física del robot.
3. [Prepara las mallas con Blender](Preparacion-de-modelos-roboticos-con-Blender) sin cambiar la estructura de links y joints.
4. [Construye el inventario de propiedades](Propiedades-Fisicas-Piezas-y-Links-para-URDF) y continúa con su [cálculo e integración](Calculo-y-validacion-de-propiedades-fisicas-URDF).
5. Revisa el robot en Gazebo y contrasta sus modelos con componentes y piezas fabricadas. El plan QIDI aportará más adelante pruebas de calibración por material.

## 🧪 Prácticas y trabajo final

El tema de FreeCAD incluye recursos publicados para varios ejercicios de modelado y ensamblaje. En Blender y propiedades físicas, esta publicación es la primera versión teórica: ejemplos prácticos completos, código, figuras y vídeos aparecen como TODOs específicos en las hojas. El Trabajo Final integrador de este repositorio se concretará cuando se revisen y acepten los planes de los temas.

## 🛠️ Recursos pendientes

- Desarrollar los ejercicios, escenas Blender, archivos de cálculo, figuras y guiones indicados en cada subapartado de las nuevas hojas después de que se acepte su texto.
- Revisar y aceptar la planificación del tema QIDI antes de redactar su wiki.
- Mantener enlazados los datos reales del brazo con el inventario, los perfiles de fabricación y las propiedades exportadas a URDF.

## 🌐 Accesos

- 💻 [Repositorio Modelado-3D](https://github.com/IvanCS-Chenfu/Modelado-3D)
- 🌐 [Wiki principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
