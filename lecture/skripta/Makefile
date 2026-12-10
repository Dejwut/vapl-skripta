LATEX  := pdflatex -interaction=nonstopmode -halt-on-error
BIBTEX := bibtex
MAIN   := skripta

SOURCES := $(MAIN).tex hlavicka.tex $(wildcard kapitoly/*.tex) reference.bib

.PHONY: all a4 a5 clean

all: a4 a5

a4: $(MAIN).pdf
a5: $(MAIN)-a5.pdf

# The ToC, lists of definitions/theorems and cross-references are written to
# auxiliary files (.toc, .loe, .aux) on one run and only read back on the next,
# and bibtex needs the .aux from a first run, hence the multiple passes.
#   $(call build,<jobname>,<paper size>)
define build
	$(LATEX) -jobname=$(1) '\def\papersize{$(2)}\input{$(MAIN).tex}'
	$(BIBTEX) $(1)
	$(LATEX) -jobname=$(1) '\def\papersize{$(2)}\input{$(MAIN).tex}'
	$(LATEX) -jobname=$(1) '\def\papersize{$(2)}\input{$(MAIN).tex}'
endef

$(MAIN).pdf: $(SOURCES)
	$(call build,$(MAIN),a4)

$(MAIN)-a5.pdf: $(SOURCES)
	$(call build,$(MAIN)-a5,a5)

AUX_EXT := aux bbl blg loe log out toc
clean:
	rm -f $(foreach j,$(MAIN) $(MAIN)-a5,$(addprefix $(j).,$(AUX_EXT)))
	rm -f $(MAIN).pdf $(MAIN)-a5.pdf
