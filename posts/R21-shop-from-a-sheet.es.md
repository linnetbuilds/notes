# R21: Los precios de mi tienda viven en una hoja de cálculo

**Video:** 2026-12-11 · voz en inglés

Cambiar un precio en una tienda en línea no debería obligarte a llamar al programador. Mi
tienda de ferretería de demo lee su catálogo de una hoja de Google: cambias una celda,
recargas la página y aparece el precio nuevo. Tres pasos.

> **Fue un ejercicio, no una tienda terminada.** La tienda es ficticia y no cobra: los pedidos
> van a un mensaje de WhatsApp. Antes de recibir pedidos o pagos de verdad, haz una revisión
> de seguridad, sobre todo del pago: quién puede editar la hoja, si alguien puede cambiar un
> precio o un total en el navegador antes de pagar, y cómo trata la página lo que lee, para
> que nadie cuele productos o enlaces falsos.

## Los tres pasos

1. **Una hoja de Google con una fila por producto.** Columnas para el nombre, el precio y el
   stock. En Archivo > Configuración > Configuración regional elige Estados Unidos, para que
   los precios usen punto (8.75).
2. **Archivo > Compartir > Publicar en la web.** Elige la hoja y "Valores separados por comas
   (.csv)", publica y copia el enlace.
3. **Pídele a tu IA una página que lea ese enlace.** El prompt está abajo.

## Medido

El 2026-12-11 cambié el martillo en la hoja de demo de 8.75 a 9.50 y recargué la tienda: la
primera recarga ya mostró $9.50. Mi tienda lee el enlace para compartir de la hoja
(cualquiera con el enlace puede ver). Un enlace de "Publicar en la web" puede tardar unos
minutos en mostrar un cambio: Google lo vuelve a publicar a su ritmo.

## Costo (precios a dic 2026)

**$0**: Google Sheets es gratis y mi tienda de demo corre en mi laptop. Para poner una página
en internet necesitas dónde alojarla; muchos alojamientos estáticos tienen planes gratis,
revisa sus límites.

## Pruébalo

Pega esto en tu IA y cambia el enlace y los nombres de las columnas por los tuyos.

Probado el 2026-12-11 con Claude Code en la hoja de demo (con sus columnas en español en el
prompt): la página mostró los 12 productos con sus precios, y el único producto con stock 0
mostró "Sold out" con el botón desactivado.

El prompt va en inglés, que es como lo probé.

```text
Make me a web page for my shop as a single HTML file, with CSS and JavaScript and no server. It reads the products from this Google Sheets CSV link: [paste your link]
The columns are name, price and stock. Show each product in a card with its name and price. If stock is 0, show "Sold out" and disable its Add button. Read the link again every time the page loads, without using an old cached copy.
```

## Detalles a tener en cuenta

- **Abre la página desde una dirección web, no con doble clic en el archivo.** Abierta como
  archivo, el navegador bloqueó la hoja en mi prueba. Sirve un alojamiento estático gratis o
  un servidor local como `python3 -m http.server`.
- **Todo lo que hay en esa hoja es público** para cualquiera con el enlace. Solo precios y
  stock: nunca datos de clientes.
- **No reordenes filas mientras hay gente con productos en el carrito** si tu página guarda
  el carrito por número de fila. La mía lo hace; el precio siempre se vuelve a leer de la
  hoja. Un código fijo por producto es más seguro que el número de fila.

---

**In English:** My demo shop reads its catalog from a Google Sheet: change a cell, reload, the
new price is there. Three steps: one row per product, publish the sheet as CSV, ask your AI for
a page that reads the link (prompt above, tested 2026-12-11). Fictional shop, no payments: get
a security review before taking real money. Cost: $0 (prices as of Dec 2026).
