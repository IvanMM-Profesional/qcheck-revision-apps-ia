# QCheck — revisión automática de aplicaciones con IA gobernada

> *Automated application review in which the AI only reads and proposes findings, while the final verdict is computed by deterministic rules.*
> *Private codebase; this repository documents the design, governance controls and current status.*

**Código privado. Demostración disponible bajo petición.**

Proyecto propio, desarrollado en colaboración.

---

## Resumen

QCheck revisa una aplicación antes de entregarla, sea una carpeta de código, un repositorio o un instalador. La instala en una copia aislada, la prueba, intenta romperla y emite un veredicto con tres valores:

- **Apto.**
- **Apto con condiciones.**
- **No apto.**

Junto al veredicto entrega la lista concreta de lo que falta para llegar a Apto.

La idea central es de **gobierno de IA**: un modelo de lenguaje analiza el código y la evidencia, pero **solo lee y propone hallazgos**. El veredicto lo calcula **código con reglas fijas**, no el modelo.

## Problema

Pedir a un modelo de IA que diga si una aplicación está lista para producción tiene tres riesgos:

- **Respuestas no reproducibles:** la misma aplicación puede recibir veredictos distintos.
- **Criterio opaco:** no queda claro qué regla hizo que algo se considerase bloqueante.
- **Acciones no deseadas:** un agente con permisos de escritura o de ejecución puede modificar lo que revisa.

## Solución

- **Separar la evidencia del juicio y el juicio de la decisión:**
  1. Un ejecutor automático reúne evidencia objetiva: análisis estático, pruebas, auditoría de dependencias y comportamiento al arrancar, cerrar o actualizar.
  2. Un juez de IA con permisos de solo lectura revisa código y evidencia, y devuelve hallazgos en un formato JSON validado contra un esquema.
  3. Un módulo de reglas fijas convierte los hallazgos en un veredicto, según el destino declarado de la aplicación: uso propio, beta cerrada o cliente.
- **El juez no puede rebajar un bloqueante:** solo puede convertirlo en una condición que decide una persona.
- **Coste acotado:** cada revisión tiene un límite de gasto en el modelo.

## Arquitectura

```mermaid
flowchart TD
    E[Entrada<br/>carpeta, repositorio o instalador] --> X[Ejecutor<br/>copia aislada]
    X --> X1[Inventario y entorno]
    X --> X2[Análisis estático,<br/>pruebas y dependencias]
    X --> X3[Pruebas de robustez<br/>arranque, cierre, doble instancia,<br/>actualización, sin red]
    X --> X4[Instalador en<br/>entorno aislado]
    X1 & X2 & X3 & X4 --> EV[(Evidencia)]
    EV --> J[Juez de IA<br/>solo lectura]
    J --> H[Hallazgos JSON<br/>validados con esquema]
    H --> V[Veredicto por reglas fijas<br/>según destino]
    EV --> V
    V --> D{Decisión humana<br/>sobre condiciones<br/>y riesgos aceptados}
    D --> I[Informe<br/>Markdown, Word, PDF]
    I --> P[Filtro de privacidad]
    P --> C[Comparación con<br/>revisiones anteriores]
```

- **Ejecutor:**
  - trabaja siempre sobre una copia y solo borra las copias que ha creado él;
  - los instaladores se prueban en un entorno aislado de Windows;
  - incluye sondas que buscan patrones peligrosos en el código.
- **Juez de IA:** se invoca en modo no interactivo con un conjunto mínimo de herramientas (leer, buscar y listar). Escritura, ejecución de comandos, red e integraciones externas quedan desactivadas por configuración.
- **Veredicto:** es una función determinista. La misma evidencia y los mismos hallazgos producen siempre el mismo veredicto.
- **Informe:** sale en tres formatos y pasa un filtro de privacidad que anonimiza rutas y datos personales antes de generarse.

## Supervisión humana y control

| Control | Cómo se aplica |
|---|---|
| Juez de solo lectura | Lo garantiza la configuración de herramientas del modelo y lo verifica una prueba automática específica. |
| Bloqueantes no descartables | El modelo no puede eliminar un bloqueante; como mucho lo convierte en una condición para decisión humana. |
| Aceptación de riesgo | Exige quién lo acepta y hasta cuándo. |
| Destino «cliente» | Requiere además la aceptación de una persona y revisión legal. |
| Trazabilidad | Cada revisión guarda su evidencia completa y el coste del modelo. |
| Reversibilidad | Un registro documenta cada cambio hecho fuera del proyecto revisado y cómo revertirlo. |
| Coste | Cada revisión tiene un límite de gasto en el modelo. |

## Calidad y pruebas

- **Batería automática:** 102 pruebas en verde y 1 omitida. Son 73 funciones de prueba; algunas son parametrizadas y se ejecutan varias veces con datos distintos.
- **Áreas cubiertas:**
  - reglas de veredicto;
  - validación de hallazgos;
  - restricción de solo lectura del juez;
  - filtro de privacidad;
  - comparación de revisiones;
  - servidor local;
  - revisión de punta a punta sobre una aplicación de ejemplo.
- **Aplicación de ejemplo con 5 fallos introducidos a propósito:** QCheck detecta los 5.
- **Instalador probado en un entorno aislado de Windows:** 9 de 9 pasos correctos.
- **Autorrevisión:** QCheck se ha revisado a sí mismo dos veces. La primera dio *No apto* y, tras las correcciones, la segunda *Apto con condiciones*.

## Tecnología

- **Python 3.12:** Flask, pywebview, jsonschema, python-docx, fpdf2.
- **Herramientas de calidad que orquesta:** ruff, pytest, pip-audit.
- **Juez de IA:** Claude Code en modo no interactivo, con límite de gasto por revisión. Hay un segundo juez de otro proveedor previsto como validación cruzada opcional.
- **Interfaz:** aplicación de escritorio sobre un servidor local, con HTML, CSS y JavaScript sin frameworks.
- **Empaquetado:** PyInstaller e Inno Setup.
- **Entorno aislado:** Windows Sandbox para probar instaladores.

## Estado

**Versión 1.0.0, con instalador generado y probado.**

- El juez de IA **aún no se ha probado en real**. Hasta que se pruebe, ningún veredicto puede superar *Apto con condiciones*.
- El instalador no está firmado digitalmente.
- La validación cruzada con un segundo proveedor está prevista y no instalada.

El código es privado. Este repositorio documenta el diseño y los controles.

## Contacto

Iván Miura Márquez · Barcelona
[LinkedIn](https://www.linkedin.com/in/iv%C3%A1n-miura-m%C3%A1rquez-92314843b) · ivanmiuramarquez@gmail.com

© 2026 Iván Miura Márquez. Todos los derechos reservados.
