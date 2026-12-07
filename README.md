# Machine learning lab · Machine learning laboratoriyasi

An interactive page that teaches how machine learning actually works — by letting you train the models yourself. No libraries, no build step, no data files: one HTML file, everything written from scratch in plain JavaScript.

**[▶ Open the lab](https://isroilruzimurodov.github.io/machine-learning-lab/)** · Available in English and Uzbek (toggle in the top right).

---

## What's inside

**1 · Finding the line** — linear regression trained with gradient descent. Click the canvas to place your own points, press Train, and watch the line move while the error curve falls. The whole model is two numbers, `w` and `b`.

**2 · Separating two classes** — logistic regression against a small neural network (2 → 10 → 8 → 1, tanh hidden layers, sigmoid output, hand-written backpropagation). Load the circle preset and run both: the linear model stalls around 50%, the network passes 95%. This is the clearest demonstration of why neural networks exist.

**3 · The memorising problem** — polynomial fitting from degree 1 to 12, with a held-out test set. Drag the slider and watch the training error fall to zero while the test error flies up. Overfitting, visible in one control.

Every model trains live in the browser. Nothing is pre-computed, and nothing is faked.

## Why it exists

Most machine learning explainers either stay at the level of analogies or jump straight to matrix calculus. This one sits in between: you watch gradient descent happen, step by step, on data you placed yourself.

It is also one of very few hands-on ML resources available in Uzbek.

## Running it locally

```bash
git clone https://github.com/isroilruzimurodov/machine-learning-lab.git
cd machine-learning-lab
python3 -m http.server 8000
```

Then open `http://localhost:8000`. You can also just double-click `index.html` — there are no dependencies and nothing is loaded at runtime except the web fonts.

## Adding a language

All text lives in the `I18N` object near the top of the `<script>` block in `index.html`. Copy the `en` block, change the key to your language code, translate the values, and add a button to the toggle in the header. Pull requests welcome.

## Technical notes

- Single file, no dependencies, no build.
- Light and dark mode via `prefers-color-scheme`.
- Canvases are redrawn at device pixel ratio, so the plots stay sharp on high-DPI screens.
- Respects `prefers-reduced-motion`.
- Chosen language is remembered in `localStorage`; a browser that is not set to Uzbek opens in English.

## Licence

MIT — see [LICENSE](LICENSE). Use it in a class, fork it, translate it.

---

## O'zbekcha

Machine learning qanday ishlashini **o'zingiz model o'qitib** tushuntiradigan interaktiv sahifa. Kutubxona ham, build ham, ma'lumot fayli ham yo'q: bitta HTML fayl, hammasi toza JavaScript'da noldan yozilgan.

**[▶ Laboratoriyani ochish](https://isroilruzimurodov.github.io/machine-learning-lab/)** · O'ng yuqoridagi tugmadan tilni almashtiring.

### Ichida nima bor

**1 · Chiziq topish** — gradient descent bilan o'qitiladigan chiziqli regressiya. Canvas'ga o'z nuqtalaringizni qo'ying, «O'qit» bosing va chiziq qanday joyiga tushishini, xato grafigi qanday pasayishini kuzating. Butun model ikkita son: `w` va `b`.

**2 · Ikki sinfni ajratish** — chiziqli model va kichik neyron tarmoq (2 → 10 → 8 → 1, tanh qatlamlar, sigmoid chiqish, qo'lda yozilgan backpropagation) yonma-yon. «Aylana» namunasini ikkalasida ham o'qiting: chiziqli model ~50% da qotadi, neyron tarmoq 95%+ ga chiqadi. Neyron tarmoq nima uchun kerakligini shundan aniqroq ko'rsatadigan misol kam.

**3 · Yodlab olish muammosi** — 1 dan 12 gacha darajali polinom va model ko'rmagan tekshiruv to'plami. Slayderni suring: o'qitishdagi xato nolga tushadi, tekshiruvdagi xato esa yuqoriga uchadi. Overfitting bitta slayderda ko'rinadi.

Har bir model brauzerda jonli o'qitiladi — hech narsa oldindan hisoblangan emas.

### Nega kerak

ML haqidagi ko'p materiallar yo faqat o'xshatishlar bilan cheklanadi, yo to'g'ridan-to'g'ri matritsa hisobiga o'tib ketadi. Bu sahifa o'rtada turadi: gradient descent'ni o'zingiz qo'ygan ma'lumotda, qadam-baqadam ko'rasiz.

Shu bilan birga, bu o'zbek tilidagi sanoqli amaliy ML resurslaridan biri.

### Litsenziya

MIT. Darsda ishlating, fork qiling, boshqa tilga tarjima qiling.
