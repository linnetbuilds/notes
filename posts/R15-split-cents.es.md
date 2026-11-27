# R15: $10 entre 3 pierde un centavo

**Video:** 2026-11-27 · voz en inglés

Diez dólares entre tres: 3.33 cada uno. Eso suma 9.99. Desapareció un centavo, y así empiezan
las teorías en el chat del grupo. Tres pasos lo arreglan, a mano, en una hoja de cálculo o en
tu app.

## Los tres pasos

1. **Todo en centavos.** $10.00 es 1000. Solo números enteros, nunca decimales, hasta que
   muestres el resultado.
2. **Divide y redondea hacia abajo.** 1000 / 3 = 333 para cada uno, sobra 1.
3. **Reparte lo que sobra de a un centavo, siempre en el mismo orden** de personas. Esta vez
   le toca a Ana: 3.34. Ana ha solicitado una auditoría.

## Medido

En mi app de demo, un gasto de $10.00 que pagó Ana se divide en Ana $3.34, Leo $3.33, Max $3.33.
La versión de prueba del prompt de abajo dividió 10,000 montos al azar entre 2 y 8 personas, y
todos los totales salieron exactos.

![La app dividiendo $10.00: Ana $3.34, Leo $3.33, Max $3.33](img/R15-split.jpg)

## Costo (precios a oct 2026)

**$0** para mí: la app corre en modo local y los datos se quedan en el navegador. La hice con
Claude Code (Claude Max, $200/mes; Claude Pro, $20/mes, también incluye Claude Code, con
límites de uso).

## Pruébalo

Si estás haciendo una app con IA, pégale esto.

Probado el 2026-10-29 con Claude Code: $10.00 entre Ana, Leo y Max dio 3.34, 3.33 y 3.33, y
10,000 divisiones al azar sumaron exactamente sus totales.

El prompt va en inglés, que es como lo probé.

```text
Store all money as whole cents, never as decimals. Convert text like "10.00" to cents without floating point.

To split an expense equally, divide the cents by the number of people and round down; hand out the leftover cents one at a time, always in the same order of people. After every split, check that the parts add up exactly to the total.

Write a test that splits 10,000 random amounts between 2 and 8 people and checks every total.
```

## Ojo con esto

- **El punto flotante suele ser el culpable.** `0.1 + 0.2` no es `0.3` en la mayoría de los
  lenguajes. Los centavos como números enteros lo evitan.
- **Escoge un orden y mantenlo.** Alfabético, o el orden en que la gente se unió. Si el
  centavo extra se mueve al azar, alguien se va a dar cuenta, y vuelven las teorías.
- **Las divisiones por porcentaje o por partes tienen el mismo problema.** Redondea hacia
  abajo y después reparte lo que sobra de la misma forma.

---

**In English:** $10 split 3 ways is 3.33 each and adds up to 9.99. Fix: everything in cents,
round down, hand out leftover cents one at a time in a fixed order. Tested 2026-10-29 with
10,000 random splits. Cost: $0 (prices as of Oct 2026).
