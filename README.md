# เสี่ยหนูช่วยด้วยยยย 🇹🇭

A tiny web app to figure out "how much the government covers vs. how much you actually pay" — co-pay style.

Backstory: found some calculator site online and the thing straight up forgot the 200/day cap. Weak af. So I just built my own.

The rule: the state covers 60% of the price, capped at 200 baht/day. You pay the rest.

Just punch in a few item prices and it tells you:

- the total price
- how much the state covers (with a heads-up when you hit the 200 cap)
- how much you need to top up / pay yourself
- plus a per-item breakdown

Single file (`index.html`), just open it in a browser. Works on desktop, mobile, and iPad — dark mode included.

Wanna tweak the 200 cap or the % the state covers? Edit the top of the `<script>` tag.

> just a silly side project — Kuea666
