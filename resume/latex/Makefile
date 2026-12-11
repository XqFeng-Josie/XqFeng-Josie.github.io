# Build the CV and resumes.
#   make        -> build all three PDFs into build/ and publish the CV to the website
#   make clean  -> remove build/
#
# The website links to ../xiaoqin_cv.pdf, so `make` keeps it in sync with cv.tex.

LATEX := latexmk -pdf -interaction=nonstopmode -outdir=build

all: cv resumes

cv:
	$(LATEX) cv.tex
	cp build/cv.pdf ../xiaoqin_cv.pdf

resumes:
	$(LATEX) resume_mle.tex
	$(LATEX) resume_speech_mle.tex

clean:
	rm -rf build

.PHONY: all cv resumes clean
