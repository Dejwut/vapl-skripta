LATEX  := pdflatex -interaction=nonstopmode -halt-on-error
BIBTEX := bibtex
MAIN   := skripta

SOURCES := $(MAIN).tex hlavicka.tex $(wildcard kapitoly/*.tex) reference.bib

.PHONY: all clean

all: $(MAIN).pdf

# The ToC, lists of definitions/theorems and cross-references are written to
# auxiliary files (.toc, .loe, .aux) on one run and only read back on the next,
# and bibtex needs the .aux from a first run, hence the multiple passes.
$(MAIN).pdf: $(SOURCES)
	$(LATEX) $(MAIN).tex
	$(BIBTEX) $(MAIN)
	$(LATEX) $(MAIN).tex
	$(LATEX) $(MAIN).tex

clean:
	rm -f $(MAIN).aux $(MAIN).bbl $(MAIN).blg $(MAIN).loe $(MAIN).log \
	      $(MAIN).out $(MAIN).toc
