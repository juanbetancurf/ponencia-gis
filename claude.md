# claude.md

## Objetivo del proyecto

Construir una **presentación HTML interactiva de 30 minutos** sobre la aplicación de los **Sistemas de Información Geográfica (SIG / GIS)** en la **sanidad de cultivos**, con énfasis en **palma de aceite** y **banano**, contextualizada para **Sioma**.

La salida debe ser una experiencia visual tipo landing/presentación ejecutiva, moderna e interactiva, pensada para exposición en vivo. El contenido debe mostrar cómo GIS apoya la detección, seguimiento, priorización y toma de decisiones en sanidad vegetal, integrando mapas, capas, análisis espacial, monitoreo e interpretación de hallazgos.

---

## Resultado esperado

Generar una solución en **HTML + CSS + JavaScript** que incluya:

- Una presentación interactiva de 30 minutos.
- Diseño profesional alineado con la identidad visual de Sioma.
- Uso de imágenes reales y recursos visuales provistos en la carpeta del proyecto.
- Secciones con narrativa clara, orientada a negocio y operación agrícola.
- Elementos interactivos que faciliten la explicación en vivo.
- Enfoque práctico: diagnóstico, monitoreo, priorización, alertas, interpolaciones, recorridos, mapas de calor y decisiones.
- Una experiencia pulida, responsiva y visualmente coherente.

---

## Contexto temático

La presentación debe explicar, con lenguaje claro pero técnico, cómo los SIG ayudan a resolver problemas de sanidad en campo agrícola. El contenido debe aterrizarse a casos de uso como:

- Detección y seguimiento de focos sanitarios.
- Mapas de incidencia y severidad.
- Priorización de zonas para intervención.
- Monitoreo espacial de plagas y enfermedades.
- Uso de interpolaciones y superficies continuas.
- Correlación entre sanidad y variables ambientales.
- Visualización de recorridos de inspección y cobertura.
- Generación de alertas geográficas.
- Toma de decisiones basada en evidencia espacial.

El discurso debe funcionar especialmente para cultivos de **banano** y **palma**, pero con lógica extensible a otros cultivos.

---

## Público objetivo

La presentación debe hablarle a una audiencia mixta:

- Directivos o tomadores de decisión.
- Equipo técnico agronómico.
- Personal de sistemas / datos / innovación.
- Usuarios operativos de campo.
- Clientes o prospectos interesados en analítica espacial aplicada al agro.

El nivel de profundidad debe ser **ejecutivo con sustancia técnica**, evitando exceso de teoría académica. Debe priorizar claridad, utilidad y casos de aplicación.

---

## Duración y ritmo narrativo

La experiencia debe estar estructurada para una exposición de aproximadamente **30 minutos**, con un flujo sugerido de:

- **Apertura / contexto**: 3 min
- **Problema sanitario y oportunidad del GIS**: 5 min
- **Casos de uso aplicados**: 12 min
- **Demostración visual / mapas / interacción**: 6 min
- **Beneficios, recomendaciones y cierre**: 4 min

El contenido debe permitir una presentación fluida, sin saturar texto, con apoyo visual dominante.

---

## Arquitectura de contenido sugerida

La presentación debe estar organizada en secciones tipo slide / bloque narrativo:

### 1. Portada
Mensaje potente sobre GIS aplicado a sanidad agrícola.
Debe incluir:
- Título principal.
- Subtítulo contextualizado a Sioma.
- Imagen de fondo o composición visual con mapas y agricultura.
- Sensación corporativa y tecnológica.

### 2. ¿Por qué GIS en sanidad?
Explicar el problema operativo:
- La sanidad cambia en el espacio.
- Los problemas no se distribuyen de forma uniforme.
- Decidir sin geografía puede llevar a intervenciones ineficientes.
- GIS permite ver patrones, focos y expansión.

### 3. De dato a decisión
Mostrar el flujo:
- Captura en campo.
- Georreferenciación.
- Validación.
- Análisis espacial.
- Priorización.
- Acción.
- Seguimiento.

### 4. Casos de uso en sanidad
Incluir bloques diferenciados como:
- Focos de enfermedad.
- Plagas y presión sanitaria.
- Mapa de riesgos.
- Cobertura de monitoreo.
- Historial espacial de eventos.
- Zonas de contención o intervención.

### 5. Capas y datos que alimentan el análisis
Mostrar ejemplos de capas como:
- Lotes.
- Caminos / accesos.
- Puntos de monitoreo.
- Polígonos de focos.
- Imágenes satelitales o dron.
- Variables climáticas.
- Historial de inspecciones.

### 6. Interpolaciones y superficies
Explicar visualmente cómo los puntos se convierten en información territorial:
- Heatmaps.
- IDW / Kriging / superficies continuas.
- Zonas críticas.
- Gradientes de riesgo.

### 7. Monitoreo operacional
Mostrar cómo GIS ayuda a organizar:
- Rutas de inspección.
- Frecuencia de visitas.
- Cobertura por cuadrilla.
- Detección de vacíos de monitoreo.

### 8. Beneficios para Sioma y clientes
Traducir GIS a valor:
- Menos tiempo de respuesta.
- Mejor focalización.
- Reducción de pérdidas.
- Mejor trazabilidad.
- Mayor soporte a decisiones.
- Más control de la sanidad.

### 9. Recomendaciones de implementación
Debe cerrar con recomendaciones concretas:
- Estandarizar captura geográfica.
- Definir taxonomía sanitaria.
- Crear capas base confiables.
- Automatizar cargas y validaciones.
- Integrar tableros con mapas.
- Hacer seguimiento por periodo.
- Priorizar alertas accionables.

### 10. Cierre
Mensaje final contundente:
- GIS no es solo mapas.
- GIS es un sistema para decidir mejor.
- En sanidad agrícola, el espacio explica buena parte del problema.
- Sioma puede convertir datos geográficos en acción.

---

## Reglas de estilo visual

### Look & feel
- Profesional, moderno, corporativo y limpio.
- Debe sentirse como una pieza de alto nivel para presentación comercial / técnica.
- Mucha jerarquía visual.
- Uso moderado de texto.
- Visuales grandes, claros y bien enmarcados.

### Colores
- Alinear al **brandbook de Sioma**.
- Si existen colores oficiales en los assets, usarlos como fuente de verdad.
- Si no es posible detectarlos, inferir una paleta sobria basada en los materiales de marca.
- Mantener contraste alto para legibilidad.

### Tipografía
- Tipografía sans-serif moderna.
- Títulos con peso fuerte.
- Texto limpio y cómodo de leer en proyector.

### UI
- Tarjetas, paneles, indicadores y bloques visuales.
- Animaciones sutiles y elegantes.
- Transiciones suaves entre secciones.
- Elementos interactivos sin sobrecargar.

---

## Interactividad esperada

La página debe incluir interacciones que aporten a la explicación, por ejemplo:

- Navegación por secciones con scroll o botones.
- Tarjetas expandibles.
- Cambio entre casos de uso.
- Tabs o pestañas por cultivo: palma / banano / transversal.
- Mini mapas o paneles demostrativos.
- Tooltips o notas emergentes.
- Resaltado visual de capas o componentes.
- Línea de tiempo de flujo de trabajo.
- Indicadores con hover.
- Animaciones leves al entrar en vista.

La interactividad debe ayudar a comunicar, no distraer.

---

## Uso de imágenes y recursos

La carpeta del proyecto puede contener imágenes reales para enriquecer la presentación.

### Deben usarse, cuando existan:
- Imágenes del brandbook de Sioma.
- Logos oficiales.
- Capturas o exportaciones de mapas en QGIS.
- Mapas de sanidad, monitoreo, interpolación o heatmaps.
- Imágenes de campo, recorridos, drones o evidencias de monitoreo.
- Cualquier recurso visual que represente agricultura, espacialidad y sanidad.

### Instrucciones para el uso de imágenes
- Usar imágenes reales antes que genéricas.
- Priorizar imágenes nítidas y bien recortadas.
- Si una imagen no encaja, no forzarla.
- Integrarlas con marcos, sombras suaves y composición consistente.
- Evitar desorden visual por exceso de imágenes.
- Si faltan imágenes, crear placeholders elegantes para que luego sean reemplazados.

---

## Estructura de carpetas esperada

El proyecto debe asumir una estructura similar a esta:

```text
/proyecto
  /assets
    /brandbook
    /logos
    /maps
    /field
    /icons
  index.html
  styles.css
  script.js
  claude.md
```

### Convenciones para assets
- Logos: preferiblemente en PNG transparente o SVG.
- Mapas: PNG/JPG de alta resolución.
- Imágenes de campo: JPG o PNG.
- Íconos: SVG preferiblemente.
- Si hay referencias de color o marca, documentarlas en comentarios del código.

---

## Requisitos funcionales del HTML

La salida debe cumplir con lo siguiente:

- Un solo HTML principal o una estructura web sencilla de abrir localmente.
- Sección por sección, muy bien narrada.
- Navegación clara entre módulos.
- Diseño responsive.
- Sin depender de backend.
- Sin requerir conexión a internet si los assets están locales.
- Código ordenado y fácil de modificar.
- Contenido editable para futuras versiones.

---

## Requisitos de contenido

El contenido debe:

- Ser preciso.
- Tener enfoque en valor práctico.
- Evitar generalidades vacías.
- Hablar de GIS con casos concretos en sanidad.
- Incluir insights accionables.
- Incluir recomendaciones de implementación.
- Conectar datos, territorio y decisión.
- Mostrar el diferencial de Sioma como empresa que integra analítica y operación.

---

## Tono editorial

El texto debe sonar como:

- Consultivo.
- Técnico pero accesible.
- Estratégico.
- Claro.
- Convincente.
- Enfocado en productividad, sanidad y decisión.

Evitar:
- Texto académico denso.
- Frases genéricas de mercadeo.
- Humo tecnológico.
- Exceso de términos sin explicación.
- Párrafos largos sin jerarquía.

---

## Mensaje central que debe quedar claro

La presentación debe dejar una idea fuerte:

> En sanidad agrícola, los problemas tienen ubicación, patrones y comportamiento espacial.  
> GIS permite verlos, entenderlos y actuar con más precisión.

Y aterrizado a Sioma:

> Sioma puede convertir mapas, monitoreos y datos espaciales en decisiones sanitarias más rápidas, más precisas y más rentables.

---

## Guía para la narrativa de cada sección

Cada bloque de contenido debe seguir esta lógica:

1. **Qué problema resuelve**
2. **Qué muestra el mapa o visual**
3. **Qué decisión permite tomar**
4. **Qué beneficio genera**

Esto debe repetirse a lo largo de toda la presentación para mantener consistencia narrativa.

---

## Ideas de visualización recomendadas

Incluir, en la medida de lo posible:

- Mapas de calor de sanidad.
- Polígonos de lotes con focos.
- Capas superpuestas de monitoreo.
- Tarjetas de métricas.
- Diagramas de flujo espacial.
- Antes / después de intervenciones.
- Panel comparativo palma vs banano.
- Mini storytelling visual de un caso real o simulado.

---

## Recomendaciones de diseño para el desarrollador

Al implementar el HTML:

- Usar jerarquía tipográfica fuerte.
- Hacer que cada sección tenga un foco visual dominante.
- Emplear animaciones con moderación.
- Mantener lectura cómoda desde proyector.
- Evitar elementos muy pequeños.
- Dar espacio entre bloques.
- Usar íconos solo cuando aporten claridad.
- Crear una narrativa visual elegante, no recargada.

---

## Criterios de calidad

Antes de considerar terminado el trabajo, validar que:

- La presentación se entiende sin explicación adicional.
- El flujo de 30 minutos es natural.
- El tema central de GIS y sanidad queda claro.
- Los casos de palma y banano se perciben diferenciados pero conectados.
- Los visuales tienen coherencia entre sí.
- El estilo visual refleja a Sioma.
- El HTML es funcional, limpio y presentable.

---

## Entregables esperados

El proyecto debe generar, como mínimo:

- `index.html`
- `styles.css`
- `script.js`

Opcionalmente puede incluir:
- Componentes reutilizables.
- Data de ejemplo para tarjetas o mapas.
- Comentarios en el código para futuras mejoras.

---

## Instrucción final para Claude Code

Construye una presentación HTML interactiva, elegante y sólida, pensada para exponer en 30 minutos ante una audiencia agrícola y técnica, mostrando cómo los GIS transforman la sanidad de palma y banano en una ventaja operativa y estratégica para Sioma. Usa los assets locales disponibles, respeta la identidad visual de marca y prioriza claridad, impacto e ինտeligencia visual.
