# R15: $10 split 3 ways loses a cent

**Video:** 2026-11-27 · English voice

Ten dollars split three ways: 3.33 each. That adds up to 9.99. A cent disappeared, and that's
how group chat theories start. Three steps fix it, by hand, in a spreadsheet or in your app.

## The three steps

1. **Everything in cents.** $10.00 is 1000. Whole numbers only, never decimals, until you show
   the result.
2. **Divide and round down.** 1000 / 3 = 333 each, 1 left over.
3. **Hand out what's left one cent at a time, always in the same order** of people. This time
   it's Ana: 3.34. Ana has requested an audit.

## Measured

In my demo app, an expense of $10.00 paid by Ana splits into Ana $3.34, Leo $3.33, Max $3.33.
The test version of the prompt below split 10,000 random amounts between 2 and 8 people, and
every total came out exact.

![The app splitting $10.00: Ana $3.34, Leo $3.33, Max $3.33](img/R15-split.jpg)

## Cost (prices as of Oct 2026)

**$0** for me: the app runs in local mode and the data stays in the browser. I built it with
Claude Code (Claude Max, $200/month; Claude Pro, $20/month, also includes Claude Code, with
usage limits).

## Try it

If you're building an app with AI, paste this into it.

Tested 2026-10-29 with Claude Code: $10.00 among Ana, Leo and Max gave 3.34, 3.33 and 3.33, and
10,000 random splits all added up to their totals.

```text
Store all money as whole cents, never as decimals. Convert text like "10.00" to cents without floating point.

To split an expense equally, divide the cents by the number of people and round down; hand out the leftover cents one at a time, always in the same order of people. After every split, check that the parts add up exactly to the total.

Write a test that splits 10,000 random amounts between 2 and 8 people and checks every total.
```

## Gotchas

- **Floating point is the usual culprit.** `0.1 + 0.2` is not `0.3` in most languages. Cents
  as whole numbers avoid it.
- **Pick an order and keep it.** Alphabetical, or the order people joined. If the extra cent
  moves around at random, someone will notice, and the theories start again.
- **Percent and share splits have the same problem.** Round down, then hand out the leftovers
  the same way.

---

**En español:** $10 entre 3 da 3.33 cada uno y suma 9.99: se perdió un centavo. Tres pasos:
todo en centavos, dividir y redondear hacia abajo, y repartir lo que sobra de a un centavo,
siempre en el mismo orden. El prompt de arriba (en inglés) está probado el 2026-10-29 con
10.000 divisiones al azar. Costo: $0 (precios a oct 2026).
