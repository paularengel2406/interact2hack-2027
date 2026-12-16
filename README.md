# Interact2Hack 2027

Sitio web desarrollado para la tercera edición de **Interact2Hack**, el hackathon de la Universidad San Francisco de Quito, organizado por la carrera de Diseño de Medios Interactivos y NESTLab.

El proyecto presenta el evento, sus retos, premios y actividades, con el objetivo de facilitar el acceso a las inscripciones. Se desarrolló como una página única en español, con un enfoque *mobile-first*.

- **Fecha:** 19, 20 y 21 de febrero de 2027.
- **Lugar:** Campus Cumbayá, Universidad San Francisco de Quito.
- **Modalidad:** presencial, con 32 horas de desarrollo.
- **Sitio web:** [paularengel2406.github.io/interact2hack-2027](https://paularengel2406.github.io/interact2hack-2027/)

## Integrantes

- Paula Rengel
- Luz Benítez

Desarrollo Web 1 · Universidad San Francisco de Quito · Diciembre de 2026.

## Concepto creativo

**Hackea el sistema.** La página se presenta como una interfaz que se edita mientras el usuario la recorre. Un cursor tacha, selecciona y escribe distintos elementos, acompañado por Nooby, la mascota de Interact2Hack, que reacciona a lo largo del sitio.

La propuesta se basa en el brandboard «Señal Neón»: fondo negro, morado como color de identidad, verde lima para datos clave y estados activos, tipografías Big Shoulders Display y Sora, y fotografías con el tratamiento visual del evento.

## Tecnologías

- HTML5, CSS3 y JavaScript nativo, sin frameworks ni compilación.
- AOS 2.3.4 (Animate On Scroll) para las animaciones de entrada.
- Google Fonts: Big Shoulders Display y Sora.
- Recursos gráficos en WebP, PNG, JPG y SVG.

## Estructura del proyecto

```text
index.html
interact.css
img/
├── fotos/
├── logos/
│   └── aliados/
├── nooby/
├── deco/
└── og/
README.md
.gitignore
```

- `index.html`: estructura, contenido e interacciones mediante JavaScript.
- `interact.css`: estilos, animaciones y adaptación a diferentes pantallas.
- `img/`: fotografías, logotipos, ilustraciones, elementos decorativos e imagen para compartir el sitio.
- `README.md`: documentación del proyecto.
- `.gitignore`: archivos excluidos del repositorio.

## Funcionalidades

- Navegación fija y menú adaptable a dispositivos móviles.
- Cuenta regresiva y actualización automática de las fases del evento según la hora de Ecuador (UTC−5).
- Cursor narrativo y animaciones de Nooby.
- Retos y preguntas frecuentes mediante elementos expandibles.
- Cronograma interactivo mediante pestañas.
- Carrusel de nueve fotografías de ediciones anteriores.
- Reproducción de los dos videos recap de YouTube al hacer clic.
- Enlaces de contacto y redes sociales.

## Responsive, accesibilidad y rendimiento

El diseño utiliza CSS Grid, Flexbox, unidades relativas y media queries para adaptarse a celulares, tablets y computadoras. Se realizaron pruebas en anchos de 320 a 1920 px y en orientación horizontal de dispositivos móviles.

Se incorporaron medidas de accesibilidad como HTML semántico, encabezados ordenados, textos alternativos, navegación con teclado, foco visible, enlace para saltar al contenido, áreas táctiles de al menos 44 × 44 px y compatibilidad con la preferencia de movimiento reducido. Se revisó el contraste de color según los criterios WCAG AA.

Las imágenes utilizan tamaños adecuados, formatos optimizados y carga diferida cuando corresponde. Los reproductores de YouTube se cargan únicamente cuando el usuario decide reproducirlos.

## Ejecución local

No se requiere instalar dependencias del proyecto ni compilar el código. Las fuentes externas, AOS y los videos necesitan conexión a internet.

### Visual Studio Code

1. Descargar o clonar el repositorio.
2. Abrir la carpeta del proyecto en Visual Studio Code.
3. Instalar la extensión Live Server, si todavía no está instalada.
4. Hacer clic derecho sobre `index.html` y seleccionar **Open with Live Server**.

### Terminal

Con Python 3 instalado, ejecutar desde la raíz del proyecto:

```bash
python -m http.server 8000
```

Abrir [http://localhost:8000/](http://localhost:8000/) en el navegador.

Se recomienda utilizar un servidor HTTP en lugar de abrir el HTML con doble clic, ya que YouTube requiere información del origen de la página para reproducir los videos incrustados. Al abrir el sitio como archivo local, los botones de reproducción dirigen a YouTube.

## Publicación

El sitio está preparado para publicarse mediante GitHub Pages:

1. Subir los archivos a un repositorio de GitHub.
2. En **Settings → Pages**, seleccionar **Deploy from a branch**.
3. Elegir la rama `main` y la carpeta raíz (`/`). Guardar los cambios.
4. Una vez disponible la URL pública, agregar `og:url` y cambiar `og:image` por su ruta absoluta en el `<head>` de `index.html`, siguiendo el comentario `PENDIENTE`.
5. Actualizar el enlace al sitio web al inicio de este README.
6. Verificar la navegación, las imágenes, las interacciones, los videos y la vista previa al compartir la URL.

## Contenido provisional

De acuerdo con el brief, parte de la información de la edición 2027 está pendiente de confirmación. Los datos de referencia están identificados en el sitio y mediante comentarios `PROVISIONAL` en `index.html` para facilitar su actualización. Los niveles de aliados aún no confirmados se mantienen documentados en el código, sin mostrarse en la página.

| Contenido pendiente | Información actual | Dónde actualizar en `index.html` |
| --- | --- | --- |
| Agenda de los tres días | Distribución general del evento | `#como-funciona` |
| Retos 2027: nombres, categorías, empresas, descripciones y logos | Cinco retos con categorías de 2026 como referencia | `#retos` |
| Premios, becas, trainee programs y beneficios para colegios | Información de referencia y aviso provisional | `#premios` |
| Precios de inscripción | USD 10 y USD 15, correspondientes a 2026 | `#inscripcion` |
| Formulario o portal de pago | Enlace interno y aviso de disponibilidad futura | `#inscripcion`, enlace con `data-cta-inscripcion` y demás llamadas a la inscripción |
| Horarios de las fases y cierre de inscripciones generales | Fechas disponibles y aviso provisional | `#cronograma` |
| Aliados principales y resto de aliados | Cuatro logos en «Presentado por» | `#aliados`, comentario `PROVISIONAL` debajo de «Presentado por» |
| Respuestas oficiales de las preguntas frecuentes | Respuestas de referencia con aviso | `#preguntas` |
| Cargo del contacto | Datos de contacto disponibles | `#contacto` |
| Horas exactas de apertura y cierre de las fases | Medianoche de las fechas correspondientes, en hora de Ecuador | Objeto `F` del JavaScript, comentario «Fechas del evento» |

Al recibir el enlace oficial de inscripción, se deberá actualizar el `href` del botón con `data-cta-inscripcion`, revisar las demás llamadas a la inscripción y retirar el aviso `#aviso-enlace` junto con la referencia `aria-describedby` correspondiente. Los enlaces de navegación interna pueden mantenerse para acceder a la sección de precios.

Para incorporar los niveles de aliados pendientes, se puede reutilizar la estructura de «Presentado por» con los títulos y logotipos confirmados por la organización.

Antes del lanzamiento oficial, se deberá reemplazar el contenido provisional por la información confirmada por la organización.

## Recursos y créditos

- **Contenido e identidad visual:** brief de Interact2Hack 2027, reportes de impacto de las ediciones 2025 y 2026 y brandboard «Señal Neón».
- **Fotografías y videos:** bancos oficiales y recaps de Interact2Hack 2025 y 2026.
- **Ilustraciones:** Nooby, mascota oficial de Interact2Hack.
- **Logotipos:** Interact2Hack, USFQ Medios Interactivos, NESTLab, NTT DATA, Supabase, Cursor y Grok.
- **Tipografías:** Big Shoulders Display y Sora, disponibles en Google Fonts (SIL Open Font License).
- **Librería de animaciones:** AOS 2.3.4, de Michał Sajnóg (licencia MIT).

## Uso de inteligencia artificial

Durante el desarrollo se utilizó Claude Code como apoyo para la planificación, implementación del código, optimización, pruebas y documentación.

Se utilizó ChatGPT para generar siete poses complementarias de Nooby a partir de su diseño oficial: programando, curioso con lupa, señalando, con mapa, con álbum de fotos, pensativo y avanzando. Su uso fue aprobado y los recursos se encuentran en `img/nooby/poses-ia/`.

La dirección artística, las decisiones de diseño, la selección de recursos y la revisión del proyecto estuvieron a cargo del equipo.
