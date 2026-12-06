# Marketing Agéntico

Sistema de agentes sobre [Claude Code](https://claude.com/claude-code) que lleva un producto de e-commerce contraentrega (COD) desde **un link de proveedor** hasta **la campaña montada en Meta Ads**, con una persona que solo aprueba.

> **English summary.** An agentic marketing pipeline built on Claude Code for cash-on-delivery e-commerce in Latin America. One product link in; research, offer, ad copy, images, landing page, edited videos and a paused Meta Ads campaign out. Deterministic code does the mechanical work, agents do the judgment work, and a human approves at fixed gates. Nothing spends money or goes live without that approval.

## Estado

Proyecto en uso diario en una operación real de dropshipping contraentrega en Colombia (Shopify + Dropi + Meta Ads). Este repositorio se está publicando por partes: hoy contiene la documentación de la arquitectura; el código del pipeline, las recetas y los agentes se suben a medida que se limpian de datos privados (cuentas, costos, clientes).

## Por qué existe

Las herramientas agénticas de marketing que existen son cerradas, en inglés y pensadas para pago con tarjeta. No hay un referente abierto para el modelo contraentrega de Latinoamérica. La meta es que una persona sola opere todo su marketing desde **dos o tres chats, o una sola aplicación**, sin equipo ni agencia.

## Cómo funciona

Tres chats cubren toda la operación:

| Chat | Qué hace |
|---|---|
| **Búsqueda y análisis de productos** | Califica productos y analiza resultados de campañas |
| **Producto** (uno por producto) | Corre el pipeline de punta a punta y muestra lo que hay que aprobar |
| **Edición de video** | Edita los anuncios en video a partir de un paquete que entrega el pipeline |

### Pipeline por producto

Un solo comando (`etapa.py`) mueve el producto por fases. Cada fase devuelve un resumen corto con su costo en tokens; el chat decide con eso.

```
0  Datos e investigación   ficha del proveedor, fotos, reseñas, escucha social,
                           ángulos y ganchos de la competencia en la biblioteca de Meta
1  Brief                   ángulos y oferta                         → aprobación
2  Contenido               textos de landing, guiones, voz en off,
                           textos de imagen y copys de anuncio      → aprobación
4a Imágenes                anuncios 1:1 sobre referencias reales
4b Landing                 página en Shopify, publicada en borrador
4c Video                   edición en Remotion, 9:16                → aprobación del plan
5  Campaña                 se crea en pausa                         → la activa el humano
```

### Búsqueda de productos

Cada candidato recibe un puntaje de 100 en cinco pilares de 20 puntos: **demanda, dolor, valor percibido, efecto WOW y saturación**. Antes del puntaje hay filtros duros (conectores funcionando, stock mínimo, precio real del líder tomado de un anuncio real); si uno falla, el producto queda sin puntaje en vez de con un puntaje supuesto.

### Análisis de productos y campañas

Un agente analista (métricas de anuncios) y un agente financiero (costos, fletes, devoluciones) trabajan por separado sobre los mismos productos y luego cruzan resultados. Las discrepancias se marcan. La salida es una tabla de decisiones (escalar, mantener, detener) que el humano ejecuta; ningún agente toca la cuenta publicitaria.

### Edición de video

- Voz en off generada por script (TTS) con marcas de tiempo por palabra.
- Plan de edición por beat (clip, entrada y salida, texto en pantalla, efecto, música) que se aprueba **antes** de renderizar, con un cuadro real de cada toma.
- OCR sobre los clips del proveedor para detectar texto ajeno y recortarlo o descartar el tramo.
- Composición en Remotion: gancho, subtítulos, efectos, música con ducking.
- Revisión automática de formato y duración antes de entregar.

## Principios de diseño

1. **El código hace lo mecánico, el agente hace el juicio.** Descargas, validaciones, montaje, publicación y verificación son scripts. Los agentes escriben, eligen y revisan con ojos.
2. **Compuertas humanas.** Brief, contenido, plan de video y campaña se aprueban de forma explícita. Gastar créditos, publicar o activar una campaña nunca es automático.
3. **Las reglas son código.** Cada regla de negocio vive en una receta y en un chequeo de lint que bloquea la salida si se incumple. Una regla que solo está en un documento no existe.
4. **Nunca inventar.** Ninguna cifra, especificación, reseña ni beneficio que no esté en la fuente. Lo que falta se marca como pendiente.
5. **Arreglar la causa.** Cuando una etapa falla, un agente reparador corrige el código para todos los productos, no el archivo de ese producto.
6. **Costo medido.** Tokens por etapa, límite de reintentos y alarmas cuando una etapa se pasa.

## Agentes

Orquestador · Cazador · Investigador · Estratega · Guionista · Diseñador · Auditor · Landing · Imágenes · Copys · Pistas · Videos · Editor de video · Campañas · Optimizador · Reparador · Analista · Financiero.

## Tecnología

Claude Code (agentes, skills, hooks) · Python · MCP para Shopify, Dropi y Meta Ads · Remotion · ffmpeg · OCR · TTS.

## Hoja de ruta

- [ ] Publicar el pipeline y el lint sin datos privados
- [ ] Publicar las recetas y las definiciones de los agentes
- [ ] Ejemplo reproducible con un producto de muestra
- [ ] Unificar los tres chats en una sola aplicación
- [ ] Documentación en inglés

## Licencia

[MIT](LICENSE)
