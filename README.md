# Bulínova skripta z NAIL062 VaPL – vylepšená verze

Toto je aktualizovaná verze vylepšených skript od Mariána Šámala, kterému děkujeme za jeho vylepšení a doplnění!

## Mariánovy změny oproti originálu
- Odstraněna nadbytečná kapitola Úvod do logiky
- Přidány seznamy definic a vět
- Možnost exportu do A5

## Moje změny oproti Mariánově verzi
- Rebase nad novější verzí oficiálních skript (obsah by tedy *měl* být aktuální)
- Barevné označení nevyžadovaných/bezdůkazových sekcí/podsekcí rovnou v LaTeX zdroji
- Přidání Makefile pro pohodlnější kompilaci do PDF

Vše v `/lecture/skripta/`.

## Kompilace
Build A4 a A5 verze:
```sh
make
```
Build jen A4 verze:
```sh
make a4
```
nebo ručně:
```sh
pdflatex skripta.tex && pdflatex skripta.tex
```

Pokud náhodou potřebujete seznam literatury (obsahující jednu knihu): `bibtex skripta`

## Export A5
Vhodné do čtečky. Místy špatně vyrenderované. [PDF na Matfyz Wiki](https://wiki.matfyz.cz/NAIL062/skripta-vapl-lepsi-a5.pdf).

V adresáři `lecture/skripta`:
```sh
make a5    # vytvoří skripta-a5.pdf (make / make a4 vytvoří A4 skripta.pdf)
```
nebo ručně:
```sh
pdflatex -jobname=skripta-a5 '\def\papersize{a5}\input{skripta.tex}'
```

## Meme
![](meme.png)
