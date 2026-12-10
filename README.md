# Bulínova skripta z NAIL062 VaPL – vylepšená verze

[PDF dostupné na Matfyz Wiki](https://wiki.matfyz.cz/NAIL062/skripta-vapl-lepsi.pdf).

## Změny
- Odstraněna nadbytečná kapitola Úvod do logiky
- Přidány seznamy definic a vět
- Možnost exportu do A5

Vše v `/lecture/skripta/`.

## Kompilace
```sh
make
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