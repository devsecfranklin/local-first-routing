# SPDX-FileCopyrightText: 2026 Franklin E. Diaz <franklin@bitsmasher.net>
#
# SPDX-License-Identifier: MIT

PAPER         = jetson-tev-cluster-whitepaper
TEX_SRC       = $(PAPER).tex
BIB_SRC       = mybib.bib
DATA_CSV      = $(top_srcdir)/results/task_completion_times.csv
PDF_OUT       = $(PAPER).pdf
LOG_OUT       = $(PAPER).log
PREVIEW_DIR   = $(top_builddir)/build/preview/paper

# Zero --shell-escape multi-pass compilation (per n0ctilucent/latex-tips)
LATEXMK_FLAGS = -pdf -file-line-error -interaction=nonstopmode -synctex=1

EXTRA_DIST = $(TEX_SRC) $(BIB_SRC)

.PHONY: paper check-log preview watch sanitize-check clean-aux mrproper

all-local: $(PDF_OUT)

pdf-local: $(PDF_OUT)

paper: $(PDF_OUT)

$(PDF_OUT): $(TEX_SRC) $(BIB_SRC) $(DATA_CSV)
	$(LATEXMK) $(LATEXMK_FLAGS) $(TEX_SRC)

check-log: $(PDF_OUT)
	@echo "Checking paper/$(LOG_OUT) for warnings, overfull/underfull boxes, and errors..."
	@if [ -f "$(LOG_OUT)" ]; then \
		grep -E "Warning|Overfull|Underfull|Error" "$(LOG_OUT)" || echo "Clean log: no warnings or box overflows."; \
	else \
		echo "No $(LOG_OUT) found; run 'make paper' first."; \
	fi

preview: $(PDF_OUT)
	@if [ -z "$(PDFTOPPM)" ]; then \
		echo "Error: pdftoppm was not found during ./configure." >&2; \
		exit 1; \
	fi
	@mkdir -p $(PREVIEW_DIR)
	rm -f $(PREVIEW_DIR)/page-*.png
	$(PDFTOPPM) -png -r 150 $(PDF_OUT) $(PREVIEW_DIR)/page
	@echo "Rendered paper preview PNGs in $(PREVIEW_DIR)/"

sanitize-check:
	@echo "Checking paper/$(TEX_SRC) for stray TODO/FIXME/XXX draft comments..."
	@if grep -niE '%.*\b(TODO|FIXME|XXX|HACK)\b' $(TEX_SRC); then \
		echo "Found stray draft comments above; review before public/arXiv release."; \
		exit 1; \
	else \
		echo "Clean source: no stray TODO/FIXME/XXX comments in paper/$(TEX_SRC)."; \
	fi

watch:
	$(LATEXMK) -pvc $(LATEXMK_FLAGS) $(TEX_SRC)

clean-aux:
	$(LATEXMK) -c $(TEX_SRC)
	rm -f $(PAPER).bbl $(PAPER).blg $(PAPER).fdb_latexmk $(PAPER).fls $(PAPER).synctex.gz

clean-local: clean-aux
	rm -rf $(PREVIEW_DIR)

mrproper: clean-local
	$(LATEXMK) -C $(TEX_SRC)
