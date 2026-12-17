# QCheck — revisión automática de aplicaciones con IA gobernada

> *Revisión automática de aplicaciones en la que la IA solo lee y propone hallazgos, y el veredicto final lo calculan reglas fijas.*
> *Código privado; este repositorio documenta el diseño, los controles de gobierno y el estado actual.*

![Demostración: la revisión termina y aparece el veredicto](docs/demo.gif)

**Qué problema resuelve**

Antes de entregar una app hay que saber si está lista, y preguntárselo a una IA da respuestas que cambian y con un criterio opaco.
Además, un agente con permisos de escritura puede tocar lo que revisa.
QCheck prueba la app de verdad, deja que la IA solo lea y proponga, y calcula el veredicto con reglas fijas y explicables.

**Código privado. Demostración disponible bajo petición.**

**Proyecto desarrollado en colaboración.**

---

## Vídeo

[▶ Ver la demostración completa (58 s)](https://ivanmm-profesional.github.io/qcheck-revision-apps-ia/docs/video/qcheck-revision-apps-ia.mp4) · [MP4 en el repositorio](docs/video/qcheck-revision-apps-ia.mp4)

## Capturas

| | |
|---|---|
| ![Nueva revisión](docs/capturas/01-nueva-revision.png) | ![Revisión en marcha](docs/capturas/02-revision-en-marcha.png) |
| *Nueva revisión: qué revisar (carpeta, repositorio o instalador), para quién es y qué áreas mirar.* | *Revisión en marcha: QCheck prueba una copia de la app y registra cada paso.* |
| ![Veredicto](docs/capturas/03-veredicto.png) | ![Riesgo aceptado](docs/capturas/04-riesgo-aceptado.png) |
| *Veredicto calculado por reglas fijas: «No apto», con los bloqueantes que faltan por arreglar y la nota por área.* | *Un riesgo no bloqueante aceptado por una persona, con nombre, fecha límite y motivo.* |
| ![Informe PDF](docs/capturas/05-informe-pdf.png) | |
| *Primera página del informe: veredicto, lo que falta y el riesgo aceptado.* | |

Demostración sobre una app de ejemplo con fallos introducidos a propósito, con el juez de IA desactivado (sin llamadas a ningún modelo). Por eso dos hallazgos quedan «a confirmar». La parte de la revisión que se graba ha sido acelerada.

## Cómo funciona

- **Qué y para quién:** eliges qué revisar (una carpeta, un repositorio o un instalador) y para quién es: uso propio, beta o cliente. Cada destino tiene su listón.
- **Evidencia sobre una copia:** un ejecutor instala dependencias, pasa análisis estático, pruebas y auditoría de dependencias, busca patrones peligrosos e intenta romper la app: dos copias, cierre brusco, actualización y arranque sin red.
- **Juez de IA de solo lectura:** revisa el código y la evidencia sin poder escribir ni ejecutar nada, y devuelve hallazgos en JSON validado con un esquema, con tope de gasto por revisión.
- **Veredicto determinista:** Apto, Apto con condiciones o No apto lo calcula código con reglas fijas. El juez no puede quitar un bloqueante.
- **Supervisión humana:** una persona puede aceptar un riesgo no bloqueante indicando quién y hasta cuándo; para un cliente hace falta además revisión legal.
- **Local y trazable:** todo se queda en el equipo. Cada revisión guarda su evidencia, y el informe pasa un filtro de privacidad y se compara con la revisión anterior.

## Resumen

QCheck revisa una aplicación antes de entregarla, sea una carpeta de código, un repositorio o un instalador. La instala en una copia aislada, la prueba, intenta romperla y emite un veredicto con tres valores:

- **Apto.**
- **Apto con condiciones.**
- **No apto.**

Junto al veredicto entrega la lista concreta de lo que falta para llegar a Apto.

La idea central es de **gobierno de IA**: un modelo de lenguaje analiza el código y la evidencia, pero **solo lee y propone hallazgos**. El veredicto lo calcula **código con reglas fijas**, no el modelo.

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

## Tecnologías

- **Python 3.12:** Flask, pywebview, jsonschema, python-docx, fpdf2.
- **Herramientas de calidad que orquesta:** ruff, pytest, pip-audit.
- **Juez de IA:** Claude Code en modo no interactivo, con límite de gasto por revisión. Hay un segundo juez de otro proveedor previsto como validación cruzada opcional.
- **Interfaz:** aplicación de escritorio sobre un servidor local, con HTML, CSS y JavaScript sin marcos de trabajo.
- **Empaquetado:** PyInstaller e Inno Setup.
- **Entorno aislado:** Windows Sandbox para probar instaladores.

## Estado

**Versión 1.0.0, con instalador generado y probado.**

- El juez de IA **aún no se ha probado en real**. Hasta que se pruebe, ningún veredicto puede superar *Apto con condiciones*.
- El instalador no está firmado digitalmente.
- La validación cruzada con un segundo proveedor está prevista y no instalada.
- En la versión 1.0.0 el PDF tiene un fallo de maquetación: el texto normal queda fuera de la página. El arreglo está localizado; la captura del informe es de una copia con ese arreglo aplicado.

El código es privado. Este repositorio documenta el diseño y los controles.

## Contacto

Iván Miura Márquez · Barcelona
[LinkedIn](https://www.linkedin.com/in/iv%C3%A1n-miura-m%C3%A1rquez-92314843b) · Más proyectos en [github.com/IvanMM-Profesional](https://github.com/IvanMM-Profesional)

© 2026 Iván Miura Márquez. Todos los derechos reservados.
