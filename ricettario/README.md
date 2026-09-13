# Basi di Pasticceria — Ricettario Digitale

Prodotto pronto alla vendita: ricettario di pasticceria con **solo le basi**, già impaginato in A4.

## File

| File | Uso |
|------|-----|
| `Basi-di-Pasticceria-Ricettario.pdf` | File da caricare sullo store |
| `basi-di-pasticceria.html` | Sorgente modificabile (logo, brand, prezzi) |
| `generate-pdf.mjs` | Rigenera il PDF dopo le modifiche |

## Contenuto (12 basi)

1. Pasta frolla  
2. Pasta brisée  
3. Pasta bigné  
4. Pan di Spagna  
5. Genoise  
6. Crema pasticcera  
7. Crema al burro  
8. Ganache al cioccolato  
9. Meringa francese  
10. Meringa italiana  
11. Frangipane  
12. Sciroppo e bagna  

+ pagine copyright, indice, metodo, tabelle conservazione.

## Come rivenderlo subito

1. Apri `basi-di-pasticceria.html` e sostituisci **Atelier Dolce Base** con il tuo brand/logo.
2. Rigenera il PDF:
   ```bash
   cd ricettario
   npm i playwright
   npx playwright install chromium
   node generate-pdf.mjs
   ```
3. Carica `Basi-di-Pasticceria-Ricettario.pdf` su:
   - Gumroad / Lemon Squeezy
   - Etsy (digital download)
   - Shopify / Payhip
4. Prezzo suggerito: **9–19 €**

## Testo store (pronto)

**Titolo:** Basi di Pasticceria — 12 Ricette Professionali Impaginate (PDF)

**Descrizione breve:**  
Ricettario digitale già impaginato con le fondamenta della pasticceria: frolle, bigné, pan di Spagna, creme, meringhe e ganache. Dosi in grammi, note tecniche e tabelle di conservazione.

## Licenza consigliata

- Uso personale e di laboratorio dell’acquirente: sì  
- Rivendita del file da parte dell’acquirente finale: no (a meno che tu non venda una licenza commerciale separata)
