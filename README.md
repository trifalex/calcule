# Matematica - Aplicatie Exercitii

Aplicatie web pentru exersarea calculelor matematice in clasa, optimizata pentru proiectare pe tabla sau utilizare pe tableta/telefon.

## Demo

https://trifalex.github.io/calcule/

## Functionalitati

- **4 tipuri de exercitii**: Adunare, Scadere, Inmultire, Impartire
- **Mod aleatoriu**: Amesteca toate tipurile de exercitii
- **3 variante de raspuns** la fiecare intrebare
- **Punctaj persistent**: Salvat in localStorage, ramane intre sesiuni
- **Punctaj separat** pentru fiecare tip de operatie + total general
- **Start automat**: Exercitiile incep imediat la deschidere
- **Design responsive**: Functioneaza pe desktop, tableta si telefon

## Intervale numerice

| Operatie | Interval |
|----------|----------|
| Adunare | Numere pana la 999 (suma maxim 999) |
| Scadere | Numere pana la 999 (rezultat pozitiv) |
| Inmultire | Tabla inmultirii 0-10 |
| Impartire | Tabla inmultirii 0-10 (impartiri exacte) |

## Stocare date

Aplicatia salveaza automat in browser:
- Punctajele pentru fiecare tip de exercitiu
- Ultimul mod de exercitiu selectat

## Tehnologii

- HTML5
- CSS3 (Flexbox, CSS Variables, Animations)
- JavaScript vanilla
- Google Fonts (Quicksand, Fredoka One)
- localStorage pentru persistenta
