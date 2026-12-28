# POS Loyalty Refund - Notas de flujo (resumen)

## Idea clave
- El vínculo **línea POS ↔ tarjeta regalo** se crea en backend en `confirm_coupon_programs`.
- `_postPushOrderResolve` (frontend) **no crea** tarjetas ni puntos: solo lee/mapea lo ya calculado en backend.

## Flujo mínimo
1. POS valida pedido/abono.
2. Backend ejecuta `confirm_coupon_programs`:
   - crea/actualiza `loyalty.card`,
   - enlaza `gift_card_id` en líneas de producto de tarjeta regalo.
3. Frontend ejecuta `_postPushOrderResolve` y llama a `get_giftcard_lines`.
4. Con ese payload, rellena `line.gift_card_id` en el pedido del cliente para impresión.
5. El ticket imprime código/saldo si `line.gift_card_code` está presente.

## Por qué hace falta "match por importes"
- En un abono puede haber **más de una línea relacionada con tarjeta**:
  - una línea por **emitir** nueva tarjeta (devolución),
  - y otra(s) por **consumir** tarjeta anterior (pago/recompensa).
- Si solo se "coge una línea de tarjeta" sin criterio, se puede enlazar el código equivocado.
- El match por importe intenta enlazar cada `loyalty.card` creada con la línea de emisión correcta.

## Criterios de match
- Se compara contra subtotal **sin** y **con** impuestos (`price_subtotal` / `price_subtotal_incl`) con tolerancia.
- Esto evita fallos por redondeo/impuestos (puntos vs importe de línea).
- Si no hay relación en backend (`gift_card_id`/`coupon_id`), el frontend no puede inventarla.

## Depuración rápida
- Navegador (con `localStorage.pos_giftcard_debug=1`): revisar `RPC get_giftcard_lines`.
- Servidor: buscar logs `[pos_loyalty_refund]` en `confirm_coupon_programs` y `get_giftcard_lines`.

## Incidencias de impresión del ticket

### Sale una segunda hoja en blanco
**Causa conocida (dic-2026):** una extensión del navegador (AI Sidebar for DeepSeek) añade sus elementos en `<html>`, fuera de `<body>`. Odoo solo oculta al imprimir lo que está dentro de `<body>`, así que quedan debajo del ticket y fuerzan otra página.

**Protección:** regla `html > *:not(head):not(body):not(#wsem#wsem#wsem)` en `static/src/scss/custom_receipt.scss`. Los `#wsem` no existen en la página: solo suben la prioridad, porque la extensión usa `!important`. No quitarlos. No cubre un `display: ... !important` puesto en el atributo `style` del propio elemento.

**Cómo diagnosticarlo, en este orden:**
1. Imprimir el mismo ticket sin extensiones: ventana de incógnito en Chrome, o *Ayuda > Modo de resolución de problemas* en Firefox.
   - Sale 1 hoja: es una extensión. Desactivarlas de una en una, **recargando el TPV cada vez** (lo ya insertado permanece hasta recargar).
   - Salen 2 hojas: seguir con los pasos siguientes.
2. Mirar dónde acaba el texto en la primera hoja del PDF.
   - Acaba mucho antes del final: hay un elemento ajeno debajo del ticket.
   - Llega casi al final: el ticket no cabe en el papel. Revisar papel, escala y `receipt_width`.
3. Revisar lo que recuerda el navegador de cada PC: papel de 80 mm (no 58) y escala predeterminada. Con 58 mm se corta texto.
4. Comprobar que el navegador carga el CSS nuevo: actualizar el módulo y recargar con Ctrl+F5.

**Para ver qué hay en la página al imprimir**, pegar esto en la consola (F12) y reimprimir. Descarga `ticket.html` en vez de imprimir; F5 lo deshace. En `<html>` solo debería haber `<head>` y `<body>`.
```js
window.print = () => { const a = document.createElement('a'); a.href = URL.createObjectURL(new Blob([document.documentElement.outerHTML], {type: 'text/html'})); a.download = 'ticket.html'; a.click(); }
```

**Qué no influye:**
- La plantilla de cabecera/pie de empresa: es para informes PDF. Los textos del ticket salen de los ajustes del TPV.
- El botón "Sin Precio": lanza dos impresiones independientes (la segunda, si `enable_second_print_with_price` está activo), no añade páginas.
- El código de barras de tarjeta regalo de `pos_loyalty`: va dentro del ticket y solo lo alarga.

**Al probar cambios:** un navegador limpio no reproduce el fallo. Probar con la extensión activa, en Chrome y en Firefox, con precio y "Sin Precio".
