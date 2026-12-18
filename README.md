# Mi cocina

Portal de trabajo para una pastry chef: recetas y sub-recetas con costeo (food cost, mano de obra, empaque), precio al detal y al por mayor, pedidos, despensa con inventario, lista de compras, plan de negocio (pedidos / ghost kitchen / café) y escáner de recetas y recibos.

Es una sola página (`index.html`), sin build ni dependencias.

## Usarla en el teléfono o iPad
1. Activa GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.
2. Abre el link de Pages en Safari → **Compartir → Agregar a pantalla de inicio**. Queda como app, a pantalla completa.
3. Después de abrirla una vez, funciona sin internet (`sw.js`). Al volver a tener conexión baja la versión nueva sola.

## Dónde se guardan los datos
- Desde GitHub Pages: en el navegador del dispositivo. Usa **Ajustes → Copiar mis datos** de vez en cuando como respaldo, o para pasarlos a otro dispositivo.
- Abierta como artifact de Claude: se sincroniza con la cuenta de Claude entre dispositivos.

## Escáner
- Dentro de Claude funciona solo.
- Desde GitHub Pages necesita una clave de la API de Anthropic en **Ajustes**. La clave se guarda solo en ese dispositivo y nunca entra en el respaldo.

## Nota
GitHub Pages en un repo privado necesita un plan de pago de GitHub, y el sitio publicado se puede abrir con el link aunque el repo sea privado. Los datos de ella no están en el sitio: viven en su dispositivo.
