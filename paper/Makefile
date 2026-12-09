TARGET = paper
OUT = paper.pdf
TEX = *.tex
BIB = paper.bib
SRC = $(TEX) $(BIB) $(IMG)
FIGFILES = ./figures/
PLOTFILES = ./plots/

all: $(OUT)

fast:
	pdflatex paper

$(OUT): $(SRC)

clean:
	rm -f $(addprefix $(TARGET)., aux bbl blg log dvi toc lof out ps. fls pdf fdb_latexmk synctex.gz)
	find $(FIGFILES) -name "*eps-converted-to.pdf" -type f -delete

.SUFFIXES: .tex .pdf
.tex.pdf:
	pdflatex --shell-escape $(<:.tex=)
	bibtex $(<:.tex=)
	pdflatex $(<:.tex=)
	pdflatex $(<:.tex=)
	rm -f $(addprefix $(TARGET)., aux bbl blg log dvi toc lof out fls ps fdb_latexmk synctex.gz)
