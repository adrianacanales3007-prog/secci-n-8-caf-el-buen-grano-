# Café El Buen Grano - Landing Page

Proyecto de Landing Page corporativa y responsiva que integra un catálogo de productos estrella utilizando HTML5 semántico, CSS Grid para el macro-layout y CSS Flexbox para el micro-layout, optimizado mediante Inteligencia Artificial.

## Respuestas Técnicas de la Evaluación

### 1. ¿Cuál fue el prompt exacto que mejores resultados te dio?
"Actúa como un Diseñador UI/UX y experto en desarrollo Frontend. Necesito que generes el código para mi archivo `style.css` basado en un HTML que ya tengo estructurado. Debes seguir estas reglas técnicas y de diseño estrictas:
1. Macro-Layout (CSS Grid): Contiene un .contenedor-principal en Grid con tres filas: header, main/hero y footer.
2. Micro-Layout (Flexbox): El header usa Flexbox espaciado. Las tarjetas usan Flexbox en columna para alinear componentes.
3. Enfoque Responsivo: En móvil 1 columna, en PC cambia a 3 columnas usando CSS Grid.
4. Principios UX/UI: Colores minimalistas, tonos café, bastante espacio en blanco y contraste AAA en precios.
5. Feedback Visual: Efectos :hover suaves en botones y sombras en tarjetas."

### 2. ¿Qué principio de usabilidad (UX) consideraste para diseñar los botones de "Añadir al carrito"?
Se aplicó el principio de **Jerarquía Visual y Asequibilidad (Signifiers)**. Los botones de acción (CTA) y los precios utilizan un color de acento con alto contraste y un tamaño destacado para capturar inmediatamente la atención del usuario. Además, se integró feedback inmediato mediante transiciones `:hover`, reduciendo la carga cognitiva y haciendo evidente que son elementos interactivos.

### 3. ¿Por qué utilizamos Flexbox para cambiar la dirección de los componentes internos en lugar de hacerlo todo únicamente con Grid?
Porque **CSS Grid está diseñado para el macro-layout** (la estructura bidimensional de la página en filas y columnas globales), mientras que **Flexbox es ideal para el micro-layout** (la alineación unidimensional de elementos internos). Utilizar Flexbox dentro de las tarjetas y el encabezado permite cambiar su flujo de manera más fluida, flexible y con menos líneas de código de lo que requeriría forzar celdas de Grid en componentes tan pequeños.