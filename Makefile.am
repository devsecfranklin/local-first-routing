# SPDX-FileCopyrightText: 2026 Franklin E. Diaz <franklin@bitsmasher.net>
#
# SPDX-License-Identifier: MIT

ACLOCAL_AMFLAGS = -I aclocal/latex-m4

SUBDIRS = paper slides

PAPER_MD = paper/jetson-tev-cluster-whitepaper.md
BIB_SRC  = paper/mybib.bib

EXTRA_DIST = \
	results/task_completion_times.csv \
	results/backend_comparison.csv \
	results/README.md \
	images/ucd-wide.jpg \
	$(PAPER_MD) \
	docs/EXPERIMENTS-AND-USE-CASES.md \
	llms.txt \
	CITATION.cff \
	.zenodo.json \
	examples \
	README.md \
	bootstrap.sh \
	aclocal/latex-m4

.PHONY: paper slides check-log preview sanitize-check clean-aux mrproper help

paper:
	$(MAKE) -C paper paper

slides:
	$(MAKE) -C slides slides

check-log:
	$(MAKE) -C paper check-log
	$(MAKE) -C slides check-log

preview:
	$(MAKE) -C paper preview
	$(MAKE) -C slides preview

sanitize-check:
	$(MAKE) -C paper sanitize-check
	$(MAKE) -C slides sanitize-check

html-local:
	@if [ -z "$(PANDOC)" ]; then \
		echo "Error: pandoc was not found during ./configure." >&2; \
		exit 1; \
	fi
	@mkdir -p build
	$(PANDOC) --standalone --mathjax --bibliography=$(BIB_SRC) $(PAPER_MD) -o build/jetson-tev-cluster-whitepaper.html
	@echo "Generated semantic HTML5 in build/jetson-tev-cluster-whitepaper.html"

clean-aux:
	$(MAKE) -C paper clean-aux
	$(MAKE) -C slides clean-aux

clean-local:
	rm -rf build/preview

mrproper:
	$(MAKE) -C paper mrproper
	$(MAKE) -C slides mrproper
	rm -rf build

maintainer-clean-local:
	rm -rf autom4te.cache aclocal.m4 config configure Makefile.in paper/Makefile.in slides/Makefile.in

help:
	@echo "Available targets:"
	@echo "  make                 - Build BOTH paper/jetson-tev-cluster-whitepaper.pdf and slides/slides.pdf"
	@echo "  make paper           - Build paper/jetson-tev-cluster-whitepaper.pdf only"
	@echo "  make slides          - Build slides/slides.pdf (Bitsmasher Lab Beamer deck) only"
	@echo "  make check-log       - Scan paper and slides LaTeX logs for warnings or box overflows"
	@echo "  make preview         - Render 150 DPI PNGs into build/preview/{paper,slides}/"
	@echo "  make sanitize-check  - Scan paper/ and slides/ .tex files for stray TODO/FIXME comments"
	@echo "  make html            - Export semantic HTML5 via pandoc (if installed)"
	@echo "  make clean-aux       - Remove LaTeX auxiliary files while keeping compiled PDFs"
	@echo "  make clean           - Remove auxiliary files and preview images (keeps PDFs)"
	@echo "  make mrproper        - Remove all build artifacts including compiled PDFs"
