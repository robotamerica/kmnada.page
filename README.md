# kmnada.page

chapbooks, zines, collage and photos by km. nada. static, no build step, no analytics.

- `index.html` the whole page, fonts included
- `covers/`, `art/` small previews. the full files live on r2
- `photos/` the four film boxes. each opens its roll on kmnada.site
- `pdf-lib.min.js` lays out booklets in the visitor's browser, loaded only when someone presses "make a booklet" or "print at home"

to change an amount, edit `AMOUNTS` near the top of the script in `index.html`.

mercado pago: paste one payment link per peso amount into `MERCADO`, just under `PAYPAL`. an empty one keeps the button hidden for that amount.

booklets are letter paper, two-sided, flip on short edge. the r2 bucket needs a cors policy allowing GET from `https://kmnada.page`, or the buttons fall back to a link to the original file.
