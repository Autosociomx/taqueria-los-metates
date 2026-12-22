# Taquería Los Metates — Página de pedidos en línea

Página oficial de pedidos a domicilio de **Taquería Los Metates** (Tepic, Nayarit), construida por Conecta X.
El cliente arma su pedido en la página y lo confirma por el WhatsApp del negocio; el reparto lo hace el mandadito del propio negocio y el pago es en efectivo al recibir. Sin comisiones por pedido.

## Contenido

- `index.html` — la página completa en un solo archivo autocontenido (HTML + CSS + JS + imágenes integradas). No requiere build ni dependencias.
- `ficha-canonica.html` — vista de la ficha canónica (JSON-LD tipo Restaurant) que entregó Claude, revisada por autosocio el 8 dic 2026: la dirección vigente es el número **81** (indicación de Miguel del 21 dic 2026, igual que la ficha de Google ese día; entre el 8 y el 21 de dic se usó 73). Pendiente en la ficha: reemplazar `URL_DE_LA_PAGINA` por la dirección definitiva cuando se compre el dominio.

## Despliegue

- **Netlify:** importar este repositorio, sin comando de build, directorio de publicación = raíz (`/`). El archivo servido es `index.html`.
- **Dominio previsto:** `taquerialosmetates.mx` (página) y `panel.taquerialosmetates.mx` (panel del dueño, cuando exista).

## Datos del negocio (verificados)

- Dirección: Cam. Viejo a los Metates 81, Villas de Matatipac, 63059 Tepic, Nayarit
- Teléfono / WhatsApp: 311 341 88 72
- Horario: jueves a martes, 6:00 p. m. – 11:30 p. m. Miércoles cerrado
- Google: ★4.4 · 47 opiniones

## Pendientes

- Conectar la base de datos de Supabase del negocio (precios editables y CRM desde el panel del dueño).
- Paso 2 del flujo: pago por transferencia a la CLABE del negocio (Conecta X no toca el dinero).

---
Precios y reglas de armado viven en el catálogo canónico del negocio; cualquier cambio de precio debe salir de los dueños.
