# PEC 3: Manovich Reloaded — Dos nuevos casos de hibridación en la cultura del software

[![Licencia Creative Commons](https://img.shields.io/badge/Licencia-CC%20BY--SA%204.0-lightgrey.svg)](http://creativecommons.org/licenses/by-sa/4.0/)
[![Grado en Multimedia](https://img.shields.io/badge/UOC-Grado%20en%20Multimedia-000078.svg)](https://www.uoc.edu/)
[![Formato](https://img.shields.io/badge/Documento-Hipermedia%20Markdown-blue.svg)](https://markdown.es/)

* **Autor:** Miquel Gimeno Gutiérrez
* **Asignatura:** Cultura Digital / *El software toma el mando* (Grado en Multimedia, UOC)
* **Licencia:** Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)

---

## Índice de contenidos

1. [Introducción: Hibridación y remezclabilidad profunda](#1-introducción-hibridación-y-remezclabilidad-profunda)
2. [Caso 1: Remotion — El vídeo programático desde el código web](#2-caso-1-remotion--el-vídeo-programático-desde-el-código-web)
3. [Caso 2: LaLiga Beyond Stats — La retransmisión deportiva como interfaz de datos y AR](#3-caso-2-laliga-beyond-stats--la-retransmisión-deportiva-como-interfaz-de-datos-y-ar)
4. [Cuadro comparativo de ambos casos](#4-cuadro-comparativo-de-ambos-casos)
5. [Conclusiones y reflexión personal](#5-conclusiones-y-reflexión-personal)
6. [Referencias bibliográficas y declaración de uso de IA](#6-referencias-bibliográficas-y-declaración-de-uso-de-ia)

---

## 1. Introducción: Hibridación y remezclabilidad profunda

En *El software toma el mando* (2013), Lev Manovich explica que la evolución del ordenador como «metamedio» (concepto acuñado por Alan Kay y Adele Goldberg en 1977) atraviesa dos fases fundamentales. En una primera etapa, las tecnologías físicas y electrónicas previas fueron simuladas en el entorno digital; en la segunda, al convivir todas esas herramientas dentro de un mismo entorno de software, sus técnicas —antes incompatibles— comenzaron a cruzarse e intercambiar propiedades. A este fenómeno Manovich lo denomina **hibridación** (el nacimiento de «nuevas especies de medios») y lo vincula a la **remezclabilidad profunda** (*deep remixability*): no se trata simplemente de yuxtaponer contenidos distintos, sino de fusionar los métodos de trabajo, las interfaces y las lógicas estructurales de disciplinas diferentes.

Este ensayo propone dos casos contemporáneos que podrían integrar una segunda edición actualizada de la obra de Manovich: **Remotion**, en el ámbito de la producción audiovisual programática, y **LaLiga Beyond Stats**, en el terreno de las retransmisiones televisivas en directo.

---

## 2. Caso 1: Remotion — El vídeo programático desde el código web

> **Web oficial:** [https://www.remotion.dev/](https://www.remotion.dev/) | **Repositorio abierto:** [GitHub — remotion-dev/remotion](https://github.com/remotion-dev/remotion)

[![Interfaz de Remotion Studio combinando código React y línea de tiempo](assets/remotion-studio.png)](https://www.remotion.dev/)
*Ejemplo de flujo de trabajo en Remotion Studio: reproductor y línea de tiempo audiovisual a la izquierda controlados mediante código React/TSX a la derecha.*

Durante la década de 1990, la adopción de herramientas como Adobe After Effects reconfiguró el lenguaje de los *motion graphics* al reunir en una sola interfaz la animación, la tipografía, el vídeo y la composición por capas (Manovich, 2013). Sin embargo, el flujo de trabajo audiovisual seguía separado del ecosistema de desarrollo web: un vídeo era un archivo cerrado exportado manualmente desde una aplicación de escritorio. **Remotion** (lanzado en 2021 por Jonny Burger) rompe esa frontera al proponer una nueva especie híbrida: **el vídeo programático construido con tecnologías web estándar (HTML5, CSS3, SVG, Canvas y React)**.

Desde «las gafas de Manovich», Remotion constituye un ejemplo paradigmático de **remezclabilidad profunda**. No se limita a incrustar un vídeo en una página web, sino que traslada las técnicas estructurales del desarrollo *frontend* —componentes reutilizables, hojas de estilo en cascada, consumo de APIs en tiempo real y control de versiones en Git— directamente al motor de composición audiovisual. Su funcionamiento invierte la lógica tradicional: cada fotograma del vídeo es, en realidad, una página web renderizada en un navegador sin interfaz (*headless Chromium*) a la que el software inyecta una variable numérica correspondiente al fotograma actual (`useCurrentFrame()`). Posteriormente, el sistema captura esa secuencia de estados del DOM y la ensambla mediante FFmpeg en un archivo MP4 convencional.

```tsx
// Ejemplo conceptual de cómo el código web gobierna la animación temporal en Remotion
import { useCurrentFrame, interpolate } from "remotion";

export const TituloHibrido = ({ datoEnVivo }: { datoEnVivo: string }) => {
  const frame = useCurrentFrame();
  const opacidad = interpolate(frame, [0, 30], [0, 1], { extrapolateRight: "clamp" });

  return (
    <div style={{ opacity: opacidad, fontSize: 64, fontWeight: "bold" }}>
      {datoEnVivo}
    </div>
  );
};
```

Esta arquitectura ilustra varios principios clave de la teoría del software de Manovich. En primer lugar, ejemplifica la **automatización procedimental** y la **variabilidad**: mientras que en un editor tradicional el diseñador manipula manualmente fotogramas clave para producir una única pieza fija, en Remotion el vídeo se convierte en una plantilla algorítmica capaz de generar miles de vídeos personalizados en la nube a partir de bases de datos externas (como ocurre en resúmenes anuales tipo *GitHub Unwrapped* o boletines audiovisuales automatizados). En segundo lugar, materializa la visión de la **ampliabilidad permanente** del metamedio: cualquier librería de JavaScript pensada para visualización de datos (D3.js), gráficos 3D (Three.js) o diseño de interfaces (Tailwind CSS) pasa a funcionar automáticamente como un efecto de posproducción de vídeo. El navegador web deja de ser un mero visor de documentos para convertirse en una mesa de montaje programable, confirmando que las propiedades de un medio contemporáneo no residen en el archivo final, sino en el software que lo ejecuta.

* **Recurso audiovisual recomendado:** [Remotion in 100 Seconds — Fireship (YouTube)](https://www.youtube.com/watch?v=deg8bOoziaE)

---

## 3. Caso 2: LaLiga Beyond Stats — La retransmisión deportiva como interfaz de datos y AR

> **Portal oficial:** [LaLiga Beyond Stats](https://www.laliga.com/beyondstats) | **Infraestructura técnica:** Mediacoach + Microsoft Azure AI

[![Métricas avanzadas e InfoVis de LaLiga Beyond Stats](assets/laliga-beyond-stats.jpg)](https://www.laliga.com/beyondstats)
*Visualización de métricas avanzadas de LaLiga Beyond Stats (jugadores por posesión, posesiones peligrosas y área convexa) calculadas a partir de datos de tracking óptico.*

Históricamente, la retransmisión deportiva en televisión respondía al modelo clásico de transmisión de señales audiovisuales: las cámaras capturaban una acción física y el realizador seleccionaba planos en directo, añadiendo a lo sumo grafismos estáticos en dos dimensiones (marcador y reloj). En los últimos años, proyectos como **LaLiga Beyond Stats** (desarrollado junto a Microsoft y la plataforma de análisis táctico Mediacoach) han transformado el partido televisado en un medio híbrido complejo que fusiona **realización televisiva en directo, visión artificial (*tracking* óptico), aprendizaje automático (*machine learning*), visualización de información (*InfoVis*) y realidad aumentada tridimensional**.

Analizado bajo el marco teórico de Manovich (2013), este caso materializa de forma espectacular la **confluencia entre medios y datos**. En el estadio, un conjunto de cámaras perimetrales de seguimiento óptico registra a alta frecuencia las coordenadas espaciales exactas de los veintidós jugadores y del balón, convirtiendo un acontecimiento físico continuo en millones de datos numéricos discretos por partido. Esos datos se envían en milisegundos a modelos algorítmicos en la nube que calculan métricas predictivas en tiempo real —como la probabilidad de gol (*Goal Probability*), la velocidad punta de un esprint, las zonas de dominio espacial o las líneas de pase posibles—.

Lo verdaderamente disruptivo en términos de hibridación no es únicamente el cálculo estadístico, sino cómo el software reintegra esa capa de datos dentro de la propia imagen cinematográfica del partido. Mediante sensores en las cámaras de televisión y algoritmos de calibración espacial, los gráficos de *InfoVis* (mapas de calor, vectores de trayectoria, arcos de distancia) se proyectan en **realidad aumentada 3D anclados directamente al césped**, respetando la perspectiva óptica, la oclusión cuando un jugador pasa por delante y los movimientos de cámara en vivo.

Si Manovich señalaba a Google Earth como paradigma de hibridación al superponer capas de información geográfica sobre imágenes satelitales, *LaLiga Beyond Stats* traslada esa lógica de los **Sistemas de Información Geográfica (SIG) y las capas de composición digital** a la televisión en directo. El terreno de juego deja de percibirse únicamente como un espacio físico filmado y pasa a operar como una **interfaz de medios** dinámica. Además, en plataformas interactivas y modos multicámara (*Multicam* o *Tactical Cam*), se incorpora el **«control de visualización»** de Douglas Engelbart: el espectador puede alternar entre la realización clásica, una vista táctica cenital poblada de métricas o gráficos comparativos en pantalla. De este modo, el software no solo transmite el deporte, sino que reconfigura culturalmente cómo lo entendemos y narramos, convirtiendo al aficionado en un lector habitual de modelos probabilísticos e infografías vivas.

* **Recurso audiovisual recomendado:** [How Microsoft and LaLiga are transforming football with Beyond Stats (YouTube)](https://www.youtube.com/results?search_query=LaLiga+Beyond+Stats+Microsoft+Azure)

---

## 4. Cuadro comparativo de ambos casos

| Dimensión analítica | Caso 1: Remotion | Caso 2: LaLiga Beyond Stats |
| :--- | :--- | :--- |
| **Medios previos hibridados** | Desarrollo web (HTML/CSS/React) + Edición de vídeo y *motion graphics* | Televisión en directo + Fotografía/tracking óptico + Estadística (*InfoVis*) + Gráficos 3D |
| **Tipo de remezcla profunda** | El código y los componentes web actúan como motor de renderizado audiovisual | Los datos espaciales y predictivos se funden en perspectiva con la señal de vídeo en vivo |
| **Conceptos clave de Manovich** | Automatización procedimental, modularidad, variabilidad, ampliabilidad del metamedio | Confluencia de medios y datos, capas (lógica SIG), ejecución en tiempo real, *InfoVis* |
| **Ámbito cultural** | Producción creativa y automatización de contenido audiovisual | Consumo masivo en directo y análisis deportivo mediado por datos |

---

## 5. Conclusiones y reflexión personal

Tanto **Remotion** como **LaLiga Beyond Stats** demuestran que la tesis central de Lev Manovich sigue plenamente vigente más de una década después de su publicación: el software no es una mera herramienta auxiliar que acelera oficios antiguos, sino una capa transversal que disuelve las fronteras entre disciplinas y da origen a nuevas formas culturales.

Resulta especialmente revelador contrastar ambos ejemplos desde dos extremos del ecosistema digital. En **Remotion**, la hibridación nace en el lado de la creación y el código abierto: quien domina las tecnologías web puede «escribir en el medio» (en el sentido de alfabetización que defendía Alan Kay) para automatizar la producción audiovisual sin depender de interfaces cerradas. En **LaLiga Beyond Stats**, en cambio, la hibridación transforma un espectáculo masivo tradicional en una ejecución de software en tiempo real donde la realidad física y su modelo matemático conviven en un mismo plano visual. En ambos escenarios, la «pureza del medio» defendida por la estética modernista del siglo XX ha quedado definitivamente superada por un entorno donde el vídeo, el código y los datos hablan el mismo idioma.

---

## 6. Referencias bibliográficas y declaración de uso de IA

* Burger, J. (2021). *Remotion: Make videos programmatically using React*. [https://www.remotion.dev/](https://www.remotion.dev/)
* Kay, A. y Goldberg, A. (1977). Personal Dynamic Media. *Computer*, 10(3), 31-41.
* LaLiga y Microsoft. (2021-2026). *Beyond Stats: Estadísticas avanzadas impulsadas por IA y Mediacoach*. [https://www.laliga.com/beyondstats](https://www.laliga.com/beyondstats)
* Manovich, L. (2001). *El lenguaje de los nuevos medios de comunicación: la imagen en la era digital*. Paidós.
* Manovich, L. (2013). *El software toma el mando*. Editorial UOC.

> **Declaración de uso de IA:** Siguiendo la guía de la Biblioteca de la UOC, se indica que en la elaboración de esta actividad se ha utilizado la herramienta de inteligencia artificial generativa Google Gemini (2026) como apoyo en la lluvia de ideas para seleccionar casos no repetidos en el aula, en la revisión sintáctica y estilística del texto y en la estructuración del formato Markdown.
> *Referencia:* Google. (2026). *Gemini* [Modelo de lenguaje de gran tamaño]. https://gemini.google.com

---

### Licencia

Este trabajo está bajo una licencia [Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)](http://creativecommons.org/licenses/by-sa/4.0/). Eres libre de compartir y adaptar este material citando adecuadamente la autoría original y manteniendo la misma licencia.
