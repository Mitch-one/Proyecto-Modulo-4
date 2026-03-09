# 📋 SmartTask — Gestor de Tareas en Java

Proyecto final del **Módulo 4: Fundamentos de Programación en Java**
Curso Full Stack Java · Alkemy

---

## ¿Qué es SmartTask?

SmartTask es una aplicación que funciona desde la consola (la pantalla negra donde se escriben comandos) y permite organizar las tareas del día a día de forma sencilla. Se puede agregar tareas, ver cuáles están pendientes, marcarlas como completadas y eliminarlas cuando ya no se necesitan.

La app fue construida paso a paso a lo largo del módulo, aplicando todo lo aprendido sobre el lenguaje Java.

---

## ¿Qué puede hacer la aplicación?

- ✅ **Agregar tareas normales** — con nombre y nivel de prioridad (alta, media o baja)
- 🚨 **Agregar tareas urgentes** — igual que las normales, pero con una fecha límite
- 📋 **Ver todas las tareas** — muestra una tabla con el estado de cada una
- ⏳ **Ver solo las pendientes** — filtra las tareas que todavía no se completaron
- ✔️ **Ver solo las completadas** — muestra las tareas que ya fueron terminadas
- 🎯 **Marcar una tarea como completada** — usando su número de ID
- 🗑️ **Eliminar una tarea** — buscándola por su ID, con confirmación antes de borrar
- 🔍 **Ver el detalle de una tarea** — muestra toda la información de una tarea específica

---

## ¿Cómo se ejecuta?

### Lo que se necesita tener instalado
- Java JDK 8 o superior → se puede descargar desde [adoptium.net](https://adoptium.net)

### Pasos para abrir la aplicación

1. Abrir una terminal (PowerShell en Windows, Terminal en Mac o Linux)
2. Navegar hasta la carpeta del proyecto con el comando `cd`
3. Ejecutar el siguiente comando:

```
java -jar out/artifacts/SmartTask_jar/SmartTask.jar
```

En Windows con PowerShell:
```
java -jar out\artifacts\SmartTask_jar\SmartTask.jar
```

4. ¡Listo! Aparecerá el menú principal de SmartTask

---

## ¿Cómo se usa el menú?

Al iniciar, la aplicación muestra este menú:

```
  ═══════════════ MENÚ PRINCIPAL ═══════════════
    1. Listar todas las tareas
    2. Listar tareas pendientes
    3. Listar tareas completadas
    4. Agregar tarea NORMAL
    5. Agregar tarea URGENTE
    6. Marcar tarea como completada
    7. Eliminar tarea por ID
    8. Ver detalle de una tarea
    0. Salir
  ══════════════════════════════════════════════
```

Solo hay que escribir el número de la opción y presionar **Enter**.

### Ejemplo: agregar una tarea normal
1. Escribir `4` y presionar Enter
2. Ingresar el nombre de la tarea (ej: `Estudiar para el examen`)
3. Elegir la prioridad: `1` para ALTA, `2` para MEDIA, `3` para BAJA
4. La app confirma el ID asignado a esa tarea

### Ejemplo: agregar una tarea urgente
1. Escribir `5` y presionar Enter
2. Ingresar el nombre (ej: `Entregar trabajo práctico`)
3. Elegir la prioridad
4. Ingresar la fecha límite en formato `AAAA-MM-DD` (ej: `2026-03-15`)

### Ejemplo: marcar una tarea como completada
1. Escribir `6` y presionar Enter
2. Ingresar el ID de la tarea (el número que aparece en la lista)
3. La tarea cambia su estado a ✅ Completada

---

## Estructura del proyecto

```
PROYECTO MODULO 4/
│
├── src/                        ← Código fuente Java
│   ├── Tarea.java              ← Clase base de todas las tareas
│   ├── TareaNormal.java        ← Tarea estándar
│   ├── TareaUrgente.java       ← Tarea con fecha límite
│   ├── Accionable.java         ← Interfaz con operaciones comunes
│   ├── GestorTareas.java       ← Lógica principal del programa
│   ├── MenuPrincipal.java      ← Menú interactivo de consola
│   └── GestorTareasTest.java   ← Pruebas unitarias con JUnit 5
│
├── out/artifacts/SmartTask_jar/
│   └── SmartTask.jar           ← Ejecutable listo para usar
│
├── javadoc/                    ← Documentación técnica generada
│   └── index.html              ← Abrir en el navegador
│
└── capturas/                   ← Pantallazos del programa funcionando
```

---

## Conceptos aplicados en el proyecto

Durante el módulo se fueron incorporando distintos conceptos del lenguaje Java:

| Lección | Concepto | Dónde se ve |
|---------|----------|-------------|
| 3 | Variables, tipos de datos, estructuras de control | Clase `Tarea` |
| 4 | Aplicación de consola, Scanner, menú interactivo | `MenuPrincipal` |
| 5 | Encapsulamiento, POO, getters y setters | Todas las clases |
| 6 | Herencia, polimorfismo, interfaces, clases abstractas | `TareaNormal`, `TareaUrgente`, `Accionable` |
| 7 | Pruebas unitarias con JUnit 5 | `GestorTareasTest` |

---

## Documentación técnica

La documentación completa del código fue generada con **JavaDoc** y se encuentra en la carpeta `javadoc/`. Para verla, abrir el archivo `javadoc/index.html` en cualquier navegador.

---

## Capturas de pantalla

Las capturas del programa en funcionamiento se encuentran en la carpeta `capturas/`:

| Archivo | Descripción |
|--------|-------------|
| `01_menu principal.png` | Pantalla de inicio con el menú |
| `02_agregar tarea normal.png` | Agregar una tarea normal |
| `03_agregar tarea urgente.png` | Agregar una tarea urgente con fecha |
| `04_listar tareas.png` | Lista completa de tareas en tabla |
| `05_tareas completadas.png` | Tareas marcadas como completadas |

---

## Autor

Proyecto desarrollado como entrega final del Módulo 4 del curso Full Stack Java en **Alkemy**.
