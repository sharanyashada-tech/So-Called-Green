# So-Called Green: Cosmetic Greenwashing Detector

"So-Called Green" is an application that detects greenwashing on cosmetic packaging by scanning vague eco claims, harmful ingredients, and ecolabels. This project was created for the SJCOE STEAM Fair.

**Try it:** https://sharanyashada-tech.github.io/So-Called-Green/

## Why I made it
I made this application because I wanted to help shoppers question eco claims on products and make better-informed choices on the products they buy.

## How to use it
1. Take or upload a clear photo of a product label, or type the text.
2. Fix any words the photo reader got wrong.
3. Press **Check**.

## What it shows
It shows any ecolabels, vague words, and flagged ingredients found. It also shows a final "verdict" that shows if there were any ecolabels found. If any one of the 27 environmental ecolabels in this application are found on the product, the product has a third-party(s) support for at least one environmental claim.

## How it works
Tesseract.js, a machine learning text reader, turns the photo into text. The code then compares that text to my lists of ecolabels, vague words, and ingredients.

## Built with
Scratch (first prototype), HTML, JavaScript, and Tesseract.js

## Limitations
- This application can only read words, not logo pictures.
- Any blurry, curved, or small text may be read incorrectly.
- This application only finds items on my lists.
- A verdict is not proof that a product is safe or eco-friendly.
- A product that does not receive a good verdict is not necessarily harmful to the environment. It only means the application did not find an ecolabel on the packaging to support its claims. This could mean it did not read the ecolabel correctly.

## Future improvements
- Recognize ecolabel logos with Teachable Machine
