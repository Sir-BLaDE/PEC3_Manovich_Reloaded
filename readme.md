# PEC3 · Manovich Reloaded: la hibridación del software en la cultura actual

> **Asignatura:** Cultura Digital (20.644) · Grado en Multimedia (UOC)\
> **Reto:** individual · Dedicación estimada: 25 h\
> **Repositorio:** https://github.com/Sir-BLaDE/PEC3_Manovich_Reloaded

---

## Datos de autoría

| Campo | Valor |
|---|---|
| Autor | Luis Eduardo Penit Velasco |
| Usuario de GitHub | [Sir-BLaDE](https://github.com/Sir-BLaDE) |
| Titulación | Grado en Multimedia (UOC) |
| Curso académico | 2026-2027 |
| Fecha de entrega | 11/12/2026 |
| Licencia | [CC BY-NC-SA 4.0](LICENSE.md) |

---

## Índice

1. [Introducción: mirar con las gafas de Manovich](#1-introducción-mirar-con-las-gafas-de-manovich)
2. [Las gafas de Manovich: de la remediación a la hibridación](#2-las-gafas-de-manovich-de-la-remediación-a-la-hibridación)
3. [Caso 1. IA generativa: cuando el software también crea](#3-caso-1-ia-generativa-cuando-el-software-también-crea)
4. [Caso 2. NFT y arte on-chain: el software toma el mando del mercado del arte](#4-caso-2-nft-y-arte-on-chain-el-software-toma-el-mando-del-mercado-del-arte)
5. [Conclusión: ¿cómo escribiría Manovich hoy sus libros?](#5-conclusión-cómo-escribiría-manovich-hoy-sus-libros)
6. [Uso de la IA](#6-uso-de-la-ia)
7. [Referencias](#7-referencias)
8. [Recursos multimedia (carpeta `media/`)](#8-recursos-multimedia-carpeta-media)

---

## 1. Introducción: mirar con las gafas de Manovich

En *El lenguaje de los nuevos medios* (2001) y en *El software toma el mando* (2013), Lev Manovich explica cómo la mezcla entre las formas culturales de siempre (el cine, el collage, la animación) y el software acabó cambiando las dos cosas. El software se convirtió en una forma cultural más, con sus interfaces, su visualización de datos y su animación por algoritmos, y los medios digitales pasaron a ser cada vez más programables. Desde entonces esa hibridación no ha parado de crecer: la nube, la cultura participativa (GitHub, Linux, el *crowdsourcing*) y la IA generativa han dado lugar a cosas que esos dos libros no llegan a tratar.

En esta PEC propongo dos casos de hibridación recientes que no aparecen en esos libros. Los analizo con las ideas de Manovich y los publico como se publica el software libre: en Markdown, en un repositorio Git y con licencia Creative Commons, siguiendo el espíritu con el que nació Linux (Torvalds, 1992).

1. **IA generativa de imagen y vídeo** (Midjourney, Stable Diffusion, DALL·E, Sora): el software ya no se limita a ejecutar o a representar, ahora también crea.
2. **NFT y arte *on-chain*** (Beeple, Art Blocks): el software se mete en el mercado del arte y decide qué es original y cuánto vale.

Hay que matizar que Manovich sí ha escrito sobre IA generativa en trabajos posteriores (*AI Aesthetics*, 2018, y *Artificial Aesthetics*, con Emanuele Arielli). Aquí el caso se analiza a partir de los conceptos de los dos libros de la asignatura, que son anteriores a su popularización.

Los dos casos son bastante distintos entre sí, porque uno trata de cómo se crea la obra y el otro de cómo circula. Tampoco se parecen a los temas de mis PEC anteriores (la Dreamcast, los salones recreativos y la realidad virtual), así que me obligan a mirar hacia un terreno nuevo.

---

## 2. Las gafas de Manovich: de la remediación a la hibridación

En la PEC2 trabajé con el concepto de remediación de Bolter y Grusin (1999): un medio nuevo incorpora y reformula uno anterior, como hace Fightcade con el salón recreativo. En esta PEC cambio de pregunta. Ya no me interesa tanto qué medio antiguo sobrevive dentro del nuevo, sino qué pasa cuando varios medios comparten el mismo entorno de software.

Para eso Manovich (2013, cap. 3) distingue entre multimedia e hibridación. En la multimedia, varios medios aparecen juntos, pero cada uno conserva su propio lenguaje: un vídeo dentro de una página web sigue siendo un vídeo. En un medio híbrido, en cambio, los lenguajes de medios que antes estaban separados se unen y dan lugar a algo nuevo. El propio Manovich avisa de que el software puede parecer una simple acumulación de medios anteriores, pero que la suma no es el único proceso que explica cómo evoluciona (2013, cap. 3).

Para analizar los dos casos me apoyo en dos ideas concretas del libro:

- **Usar un medio como interfaz de otro.** Es una de las estrategias de hibridación que describe Manovich (2013, cap. 3), con ejemplos como Mappr, que usaba un mapa para recorrer las fotos subidas a Flickr.
- **El medio como datos y algoritmos.** En el capítulo 4, Manovich propone entender un medio como unas estructuras de datos más los algoritmos que operan sobre ellas (2013, cap. 4).

| | Remediación (PEC2) | Hibridación (PEC3) |
|---|---|---|
| Pregunta | ¿Qué medio antiguo sobrevive en el nuevo? | ¿Qué lenguajes se cruzan y qué sale de ese cruce? |
| Ejemplo | Fightcade remedia el salón recreativo | La IA cruza texto e imagen; *Fidenza* cruza código, imagen y registro de propiedad |
| Referencia | Bolter y Grusin (1999) | Manovich (2013) |

*Tabla 1. Remediación frente a hibridación. Elaboración propia.*

```mermaid
flowchart LR
    subgraph C1["Caso 1 · IA generativa"]
        T["Texto (prompt)"] --> M(("Modelo"))
        D[("Dataset")] --> M
        M --> I["Imagen nueva"]
    end
    subgraph C2["Caso 2 · NFT y arte on-chain"]
        H["Hash del token"] --> A(("Algoritmo"))
        A --> O["Obra"]
        H --> R[("Registro en la blockchain")]
        R --> V["Propiedad y valor"]
    end
```

*Esquema 1. Dónde se cruzan los medios en cada caso. Diagrama en Mermaid, editable desde el propio Markdown.*

---

## 3. Caso 1. IA generativa: cuando el software también crea

### 3.1 Qué es y por qué es un caso de hibridación

Midjourney, Stable Diffusion y DALL·E son programas de inteligencia artificial que crean imágenes nuevas a partir de una frase, el *prompt*. No buscan fotos en internet: generan la imagen desde cero. Parten de ruido aleatorio y lo van limpiando paso a paso hasta que sale una imagen que encaja con lo que el modelo ha aprendido de millones de ejemplos. Ahí está la hibridación, porque se juntan dos cosas que antes iban por separado: escribir con palabras y crear imágenes. El *prompt* es a la vez lenguaje humano y una instrucción para la máquina, y el modelo fabrica una escena que no existía. Ni el usuario ni el programa saben cómo va a quedar hasta que aparece en pantalla. Con las gafas de Manovich, es un caso claro de usar un medio como interfaz de otro (2013, cap. 3): igual que en Mappr el mapa servía para recorrer fotos, aquí el texto sirve para fabricar la imagen. Y no es multimedia, porque el texto no se queda al lado de la imagen, sino que se convierte en ella.

### 3.2 La hibridación de andar por casa: miniaturas y anuncios

Esto ya forma parte del día a día. Muchas miniaturas de YouTube y portadas de pódcast llevan imágenes exageradas: alguien gritando delante de un ordenador en llamas, o un personaje de videojuego en una situación absurda que no existe en el juego. El creador pide la escena por texto y consigue llamar la atención sin montar un decorado ni hacer una sesión de fotos. Pasa lo mismo con los anuncios de Instagram o TikTok de cremas, colchones o cursos, que muestran escenas imposibles (una cama flotando en medio de un bosque nevado) para que dejes de hacer *scroll*. Para comprobarlo, le pedí a Gemini justo ese anuncio (figura 1). En unos segundos tenía una imagen con aspecto de campaña publicitaria, sin decorado, sin fotógrafo y sin cama. Comparados con las esculturas de datos de Refik Anadol, son usos muy poco sofisticados, pero son los más extendidos. El software se ha convertido en el taller creativo de la cultura cotidiana.

![Figura 1. Imagen generada con Gemini a partir del prompt «una cama flotando en medio de un bosque nevado, estilo anuncio publicitario». Captura propia.](media/captura-prompt-ia.jpg)

### 3.3 Autoría: el pedido, el plato y la despensa

¿El *prompt* es la obra o solo el encargo? Para mí es el encargo. Es como pedirle algo al camarero: él te trae el plato, y lo que te comes es la imagen. Eso sí, si te trabajas mucho la receta y vas probando hasta afinarla, también hay mérito en cómo has pedido las cosas. La autoría queda repartida. Tú pones la idea y el capricho, el modelo se inventa los detalles que no le has dicho, y las imágenes con las que se entrenó son la despensa de la que sale todo. Decir que la obra es de uno solo se queda corto. Manovich vería aquí una fase nueva de la hibridación: el software ya no solo pone las herramientas, también toma parte de las decisiones creativas.

### 3.4 ¿Vanguardia o uso cotidiano?

Es algo totalmente cotidiano: lo ves en la carta de un bar, en un vídeo de TikTok o en la portada de un libro raro de Amazon. Lo interesante ya no es usar la herramienta, sino conseguir algo que no sea más de lo mismo. Es justo lo que le falta a *El software toma el mando*: la interfaz como autoría compartida y la nube como taller. Los modelos con pesos abiertos, como Stable Diffusion, cumplen un papel parecido al de Linux o GitHub en la cultura participativa.

---

## 4. Caso 2. NFT y arte *on-chain*: el software toma el mando del mercado del arte

### 4.1 Qué es y por qué es un caso de hibridación

Tener el NFT de una imagen es como tener la escritura notarial, con tu nombre y un número de serie, de un cuadro colgado en una galería. No te llevas el cuadro a casa: cualquiera puede hacerle una foto (descargarse el JPG), pero el registro dice que el certificado de ese original es tuyo. La hibridación está en que es como si el cuadro llevara una notaría y una caja registradora cosidas al marco. En el caso 1 el software se encarga de crear; aquí se encarga de la autenticidad, la procedencia y el valor. La obra queda ligada a un contrato inteligente y cualquiera puede consultar en la cadena de bloques quién la ha tenido. Es la lógica de la base de datos de Manovich aplicada a la propia historia de la obra.

### 4.2 Ejemplos: Beeple y el pincel algorítmico

Con Beeple y *Everydays: The First 5000 Days* la cosa se desbordó. Cuando Christie's lo vendió por 69,3 millones de dólares en 2021, lo vi en las noticias sin creérmelo. De repente, gente que no sabía lo que era una cartera digital hablaba de arte en la *blockchain*. Fue el momento en que aquello dejó de ser cosa de cuatro frikis en un foro.

Más allá del dinero, lo que de verdad me llamó la atención fue Art Blocks, y en concreto *Fidenza* de Tyler Hobbs. Viendo esas piezas salir de un algoritmo y de un *hash*, pensé que aquí el código no era solo el notario, también era el pincel. Es la definición de medio de Manovich llevada al extremo: unos datos, el *hash* de cada token, y un algoritmo que opera sobre ellos (2013, cap. 4). La imagen y el registro de propiedad salen del mismo proceso, así que aquí no hay multimedia, sino hibridación. Cada resultado tenía su propio carácter, y ver combinaciones que nadie había dibujado a mano una por una tenía algo hipnótico.

Luego estaban los lanzamientos (*drops*) en OpenSea o SuperRare: colecciones agotadas en minutos, gente que compraba solo para revender y proyectos con mucho *hype* que a las dos semanas parecían viejos. Entre las ideas originales y el circo especulativo, era difícil dejar de mirar.

### 4.3 Valor y autenticidad: la entrada y el concierto

Si todo son unos y ceros, copiar un archivo no cuesta nada y la copia sale idéntica. Aquí lo original ya no es lo que no tiene copias, sino aquello cuyo recibo dice "este es el primero de la fila y este es su dueño". Si a la gente le da igual ese recibo, la palabra *original* pierde el sentido. El valor del token y el de la obra van de la mano, pero cada uno tiene su papel: el token es la entrada numerada y la obra es el concierto. Si el concierto es malo, la entrada no vale nada. Y si cierra el recinto o nadie quiere esa entrada, da igual lo bueno que sea el cartel.

### 4.4 Energía: apagar las estufas

El paso de Ethereum de la minería al *proof of stake* en 2022 fue como apagar un montón de estufas eléctricas que estaban encendidas a tope día y noche: el consumo de la red cayó en picado. Eso sí, ordenadores, móviles y servidores siguen gastando electricidad. La hibridación también tiene una parte ecológica: cuando el software toma el mando del mercado, también se queda con su factura de la luz.

---

## 5. Conclusión: ¿cómo escribiría Manovich hoy sus libros?

Si Manovich reescribiera hoy *El software toma el mando*, creo que añadiría tres cosas:

1. **Un capítulo sobre IA generativa**, sobre la interfaz como autoría compartida entre el *prompt*, el modelo y el *dataset*, y sobre la nube como nuevo taller.
2. **Un capítulo sobre arte *on-chain***, sobre cómo el código se ha apoderado del mercado (NFT, DAO, IPFS) y sobre el software como herramienta para autentificar y poner precio a las obras.
3. **Otro formato.** En lugar de un libro en papel, un repositorio vivo (GitHub, Markdown y licencias Creative Commons), abierto, con versiones y comentado por la comunidad, como el propio Linux. Es la lógica de creación colectiva y conocimiento abierto que defiende Gea (2022) para GitHub y las licencias Creative Commons. Con la cultura participativa, leer se parece más a navegar, y la autoría pasa a ser un híbrido entre el autor, la comunidad y el algoritmo.

Con mis dos casos intento cubrir las dos preguntas que quedan abiertas cuando el software toma el mando: quién crea la obra y cómo circula.

---

## 6. Uso de la IA

> Siguiendo la guía de la Biblioteca de la UOC *¿Cómo citar la IA en los trabajos?*, declaro el uso de la IA en la selección del tema, en el apoyo a la documentación y en la supervisión de la redacción. Los ejemplos, las metáforas y la argumentación personal son míos.

- OpenCode (2026). *Agente de IA para la redacción y la gestión del repositorio* (modelo Qwen4, a través de Ollama). Usado para: contrastar y seleccionar los casos de hibridación, estructurar el ensayo, redactar un primer borrador a partir de mis respuestas y elaborar el diagrama SVG (figura 2).
- Google (2026). *Gemini (Nano Banana)* [generación de imágenes]. Usado para: generar, a partir de mi propio *prompt*, la imagen del anuncio de la cama en el bosque nevado (figura 1, captura propia).
- Anthropic (2026). *Claude* (modelo Claude Opus 5.5) [asistente de IA]. Usado para: reescribir la versión final del ensayo y del mensaje del foro a partir del borrador anterior y de mis respuestas (redacción, registro y erratas), corregir y verificar las referencias y los capítulos citados de Manovich (cotejados con la edición original en inglés, de acceso abierto), ampliar el marco teórico, ajustar los diagramas y generar el PDF de entrega.
- Aportación propia: experiencias previas (Dreamcast, salones recreativos, realidad virtual), metáforas (la escritura notarial, la entrada numerada y el concierto, las estufas) y elección final de los casos.
- Inspiración de compañeros: el índice, el esquema en Mermaid y la tabla de remediación frente a hibridación se inspiran en los repositorios de [victorredho](https://github.com/victorredho/PEC3_Manovich_Reloaded), [malcabaut](https://github.com/malcabaut/PEC3_Manovich_Reloaded) y [fepesg](https://github.com/fepesg/PEC3_Manovich_Reloaded). Los casos, los argumentos y los textos son propios.

## 7. Referencias

- Biblioteca de la UOC (2023). *¿Cómo citar la IA en los trabajos?* http://hdl.handle.net/10609/148823
- Bolter, J. D. y Grusin, R. (1999). *Remediation: Understanding new media*. Cambridge (MA): MIT Press.
- Crawford, K. (2021). *Atlas of AI*. New Haven: Yale University Press. (Lectura complementaria).
- Gea Megías, M. (2022). *Herramientas y metodología crowdsourcing para la participación y creación colectiva de conocimiento abierto* (versión 1.0). GitHub. https://github.com/mgea/CCpapers/blob/main/MetodologiaCrowdsourcing/README.md
- Hobbs, T. (2021). *Fidenza* [serie de arte generativo]. Art Blocks. https://www.artblocks.io/project/78
- Manovich, L. (2005). *El lenguaje de los nuevos medios de comunicación: la imagen en la era digital*. Barcelona: Paidós. (Obra original publicada en 2001).
- Manovich, L. (2013). *El software toma el mando* (Y. Garcia Porres, Trad.). Barcelona: Editorial UOC.
- Manovich, L. (2018). *AI Aesthetics*. Moscú: Strelka Press.
- Manovich, L. y Arielli, E. (2021-2024). *Artificial Aesthetics: Generative AI, Art and Visual Media*. http://manovich.net
- Torvalds, L. (1992). *LINUX's History*. https://www.cs.cmu.edu/~awb/linux.history.html
- Winkelmann, M. [Beeple] (2021). *Everydays: The First 5000 Days* [obra digital]. Christie's. https://www.christies.com
- Herramientas de Markdown: https://markdown.es · https://typora.io · https://stackedit.io

---

## 8. Recursos multimedia (carpeta `media/`)

![Figura 2. Diagrama de hibridación: el caso 1 (IA generativa, el software que crea) frente al caso 2 (NFT, el software que autentifica y hace circular la obra). Elaboración propia.](media/diagram-hibridacion.svg)

![Figura 3. Beeple, *Everydays: The First 5000 Days*, vendida en Christie's en 2021. © Mike Winkelmann (Beeple).](media/beeple-everydays.jpg)

![Figura 4. Una salida de *Fidenza*, de Tyler Hobbs, obra algorítmica publicada en Art Blocks. © Tyler Hobbs.](media/fidenza-render.jpg)

![Figura 5. Identidad visual de Art Blocks (artblocks.io). © Art Blocks.](media/ab-logo.jpg)

> **Licencias de las imágenes.** La licencia CC BY-NC-SA 4.0 del repositorio cubre el texto y las figuras 1 y 2, que son de elaboración propia (la figura 1 es una imagen que generé yo con IA). Las figuras 3 a 5 son obras protegidas de sus autores y se reproducen como cita, con fines docentes y de análisis (art. 32 de la Ley de Propiedad Intelectual).

---

[![Licencia Creative Commons BY-NC-SA 4.0](https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es)

Este trabajo está bajo una licencia [Creative Commons Atribución-NoComercial-CompartirIgual 4.0 Internacional](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es), salvo las imágenes de terceros indicadas en el apartado 8.
