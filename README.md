# So-Called Green: Cosmetic Greenwashing Detector

An app that checks cosmetic and personal care packaging for vague eco claims, harmful ingredients, and ecolabels. Created for the SJCOE STEAM Fair (Investigative – Engineering).

**Try it:** https://sharanyashada-tech.github.io/So-Called-Green/

## Why I made it
Many products use words like "natural," "eco," or "clean" without proof. This app helps people look closer at what a label really says.

## How to use it
1. Take or upload a clear photo of a product label, or type the text.
2. Fix any words the photo reader got wrong.
3. Press **Check**.

## What it shows
- Ecolabels found
- Vague words found
- Flagged ingredients
- A verdict: whether the product has an ecolabel to support it

## How it works
Tesseract.js, a machine learning text reader, turns the photo into text. The code then compares that text to my lists of ecolabels, vague words, and ingredients.

## Built with
Scratch (first prototype), HTML, JavaScript, and Tesseract.js

## Limitations
- It reads words, not logo pictures.
- Blurry, curved, or small text may be read incorrectly.
- It only finds items on my lists.
- A verdict is not proof that a product is safe or eco-friendly.

## Future improvements
- Recognize ecolabel logos with Teachable Machine
