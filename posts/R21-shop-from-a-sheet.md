# R21: My shop's prices live in a sheet

**Video:** 2026-12-11 · English voice

Changing a price in an online store shouldn't mean calling the developer. My demo hardware
shop reads its catalog from a Google Sheet: change a cell, reload the page, the new price is
there. Three steps.

> **This was an exercise, not a finished shop.** The shop is fictional and takes no payments:
> orders go to a WhatsApp message. Before you take real orders or payments, get a security
> review, above all of the payment flow: who can edit the sheet, whether someone can change a
> price or a total in the browser before paying, and how the page handles what it reads, so
> attackers can't slip in fake products or links.

## The three steps

1. **A Google Sheet with one row per product.** Columns for the name, the price and the stock.
   Set File > Settings > Locale to United States so prices use a dot (8.75).
2. **File > Share > Publish to web.** Pick the sheet and "Comma-separated values (.csv)",
   then Publish and copy the link.
3. **Ask your AI for a page that reads that link.** The prompt is below.

## Measured

On 2026-12-11 I changed the hammer in the demo sheet from 8.75 to 9.50 and reloaded the shop:
the first reload showed $9.50. My shop reads the sheet's share link (anyone with the link can
view). A "Publish to web" link can take a few minutes to show an edit: Google republishes it
on its own schedule.

## Cost (prices as of Dec 2026)

**$0**: Google Sheets is free, and my demo shop runs on my laptop. To put a page online you
need somewhere to host it; many static hosts have free plans, check their limits.

## Try it

Paste this into your AI and replace the link and the column names with yours.

Tested 2026-12-11 with Claude Code on the demo sheet (its Spanish column names in the prompt): the page showed all 12 products with
their prices, and the one product with stock 0 showed "Sold out" with its button disabled.

```text
Make me a web page for my shop as a single HTML file, with CSS and JavaScript and no server. It reads the products from this Google Sheets CSV link: [paste your link]
The columns are name, price and stock. Show each product in a card with its name and price. If stock is 0, show "Sold out" and disable its Add button. Read the link again every time the page loads, without using an old cached copy.
```

## Gotchas

- **Open the page from a web address, not by double-clicking the file.** Opened as a file,
  the browser blocked the sheet in my test. A free static host, or a local server like
  `python3 -m http.server`, works.
- **Everything in that sheet is public** to anyone with the link. Prices and stock only:
  never customer data.
- **Don't reorder rows while people have items in a cart** if your page saves the cart by row
  number. Mine does; the price is always read again from the sheet.

---

**En español:** Mi tienda demo lee su catálogo de una hoja de Google: cambias una celda,
recargas y aparece el precio nuevo. Tres pasos: una fila por producto (nombre, precio, stock),
Archivo > Compartir > Publicar en la web como CSV, y pedirle a tu IA una página que lea ese
enlace (el prompt de arriba, en inglés, probado el 2026-12-11). Ábrela desde una dirección web,
no con doble clic. Fue un ejercicio con una tienda ficticia y sin pagos: antes de cobrar de
verdad, haz una revisión de seguridad, sobre todo de los pagos. Costo: $0 (precios a dic 2026).
