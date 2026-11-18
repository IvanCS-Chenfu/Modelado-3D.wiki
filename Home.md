# 🌍 Modelado 3D con FreeCAD y RobotCAD

> Aprende diseño mecánico paramétrico desde cero y aplícalo a un brazo robótico modular que puedas fabricar por impresión 3D y revisar en Gazebo.

Esta wiki recorre desde los primeros croquis hasta un modelo de seis articulaciones. Los ejemplos prácticos se incorporan gradualmente: ya hay recursos descargables para algunos subapartados y otros siguen pendientes.

> [!IMPORTANT]
> Los objetivos iniciales del brazo son 6 DoF, 1 m de alcance, 1 kg de carga útil y un presupuesto máximo objetivo de 900 €. Son metas pendientes de dimensionamiento y comprobación. Los actuadores del texto de partida son candidatos, no una lista de compra confirmada.

## 🎯 Qué aprenderás

Aprenderás a definir croquis, construir sólidos editables, modelar formas complejas, ensamblar mecanismos y diseñar ajustes para piezas impresas. Después convertirás el conjunto mecánico en una descripción de robot con links y joints, y revisarás que pueda cargarse en Gazebo.

## 🧭 Hojas disponibles

| Bloque | Hoja | Qué contiene | Nivel |
|---|---|---|---|
| 🧩 Fundamentos y modelado | [Modelado 3D con FreeCAD y RobotCAD](Modelado-3D-con-FreeCAD-y-RobotCAD) | Croquis, sólidos paramétricos, operaciones, barridos, Loft, hélices y diseño robusto. | Inicial → avanzado |
| 🛠️ Diseño mecánico y fabricación | [Diseño mecánico y fabricación](Diseno-Mecanico-y-Fabricacion) | Componentes, ensamblajes, joints, tolerancias, impresión y criterios de integración de actuadores. | Inicial → avanzado |
| 🤖 Integración robótica | [RobotCAD, URDF y trabajo final](RobotCAD-URDF-y-Trabajo-Final) | Links, joints robóticos, RobotCAD, URDF/Xacro, Gazebo y brazo modular de seis ejes. | Intermedio → proyecto |

## 🧠 Mapa global

```mermaid
flowchart LR
    A["Croquis y sólidos"] --> B["Geometría paramétrica"]
    B --> C["Componentes y ensamblajes"]
    C --> D["Tolerancias e impresión"]
    D --> E["Integración mecánica"]
    E --> F["RobotCAD y URDF"]
    F --> G["Brazo modular en Gazebo"]
    click A "Modelado-3D-con-FreeCAD-y-RobotCAD#apartado-1-fundamentos-de-freecad-y-modelado-parametrico" "Ir a fundamentos"
    click B "Modelado-3D-con-FreeCAD-y-RobotCAD#apartado-2-geometrias-complejas-y-diseno-parametrico-robusto" "Ir a geometrías"
    click C "Diseno-Mecanico-y-Fabricacion#apartado-3-componentes-mecanicos-y-ensamblajes" "Ir a componentes y ensamblajes"
    click D "Diseno-Mecanico-y-Fabricacion#apartado-4-tolerancias-y-fabricacion-aditiva" "Ir a tolerancias"
    click E "Diseno-Mecanico-y-Fabricacion#apartado-5-criterios-de-diseno-e-integracion-de-actuadores" "Ir a integración mecánica"
    click F "RobotCAD-URDF-y-Trabajo-Final#apartado-6-modelo-robotico-robotcad-y-gazebo" "Ir a RobotCAD"
    click G "RobotCAD-URDF-y-Trabajo-Final#apartado-7-proyecto-final-brazo-robotico-de-6-dof" "Ir al trabajo final"
```

## 📚 Ruta de lectura

1. [Empieza por los fundamentos de FreeCAD](Modelado-3D-con-FreeCAD-y-RobotCAD#apartado-1-fundamentos-de-freecad-y-modelado-parametrico) y aprende a crear piezas paramétricas.
2. [Continúa con el diseño mecánico](Diseno-Mecanico-y-Fabricacion#apartado-3-componentes-mecanicos-y-ensamblajes) para entender componentes y movimiento.
3. [Estudia tolerancias y fabricación](Diseno-Mecanico-y-Fabricacion#apartado-4-tolerancias-y-fabricacion-aditiva) antes de imprimir piezas funcionales.
4. [Convierte el diseño en un robot](RobotCAD-URDF-y-Trabajo-Final#apartado-6-modelo-robotico-robotcad-y-gazebo) y termina con el [brazo de seis DoF](RobotCAD-URDF-y-Trabajo-Final#apartado-7-proyecto-final-brazo-robotico-de-6-dof).

## 🧪 Recursos pendientes

- **TODO — Archivos FreeCAD:** preparar piezas paramétricas de práctica para croquis, operaciones, Loft, alojamientos y ensamblajes; permitirán abrir, modificar y comparar modelos. Ya están publicados los ejemplos de barrido y Loft de 2.1 y la base paramétrica de 2.2.
- **TODO — Probetas de impresión:** preparar geometrías de agujeros, ejes y acoples, además de una hoja para anotar material, parámetros y medidas reales; servirá para fijar holguras con datos de la impresora utilizada.
- **TODO — Imágenes y vídeos:** faltan recursos de varias secuencias de FreeCAD, joints, exportación con RobotCAD y carga en Gazebo. Barrido y Loft de 2.1 incluyen imagen y vídeo; 2.2 incluye un vídeo y una captura de su hoja de parámetros. Los vídeos pendientes los grabará el usuario.
- **TODO — Herramientas intercambiables:** desarrollar los modelos CAD de una pinza, un módulo de destornillador y una superficie plana que compartan la interfaz de muñeca definida para el brazo.

## 🔗 Conexiones

Las wikis de ROS 2, Gazebo y Manipulator-Robot se encuentran pendientes de planificación. Esta wiki explicará los conceptos mínimos necesarios y enlazará a sus páginas cuando estén definidas y aceptadas.

## 🌐 Accesos

- 🏠 [Wiki principal del ecosistema](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
- 💻 [Repositorio Modelado-3D](https://github.com/IvanCS-Chenfu/Modelado-3D)
- 🧭 [Volver al inicio de esta wiki](Home)
