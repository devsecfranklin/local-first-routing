# SPDX-FileCopyrightText: 2026 Franklin E. Diaz <franklin@bitsmasher.net>
#
# SPDX-License-Identifier: MIT

DECK          = slides
TEX_SRC       = $(DECK).tex
PREAMBLE_SRC  = preamble.tex
DATA_CSV      = $(top_srcdir)/results/task_completion_times.csv
LOGO_IMG      = $(top_srcdir)/images/ucd-wide.jpg
PDF_OUT       = $(DECK).pdf
LOG_OUT       = $(DECK).log
PREVIEW_DIR   = $(top_builddir)/build/preview/slides

# Zero --shell-escape multi-pass compilation (per n0ctilucent/latex-tips)
LATEXMK_FLAGS = -pdf -file-line-error -interaction=nonstopmode -synctex=1

EXTRA_DIST = $(TEX_SRC) $(PREAMBLE_SRC) compile.sh

.PHONY: slides check-log preview watch sanitize-check clean-aux mrproper

all-local: $(PDF_OUT)

pdf-local: $(PDF_OUT)

slides: $(PDF_OUT)

$(PDF_OUT): $(TEX_SRC) $(PREAMBLE_SRC) $(DATA_CSV) $(LOGO_IMG)
	$(LATEXMK) $(LATEXMK_FLAGS) $(TEX_SRC)

check-log: $(PDF_OUT)
	@echo "Checking slides/$(LOG_OUT) for warnings, overfull/underfull boxes, and errors..."
	@if [ -f "$(LOG_OUT)" ]; then \
		grep -E "Warning|Overfull|Underfull|Error" "$(LOG_OUT)" || echo "Clean log: no warnings or box overflows."; \
	else \
		echo "No $(LOG_OUT) found; run 'make slides' first."; \
	fi

preview: $(PDF_OUT)
	@if [ -z "$(PDFTOPPM)" ]; then \
		echo "Error: pdftoppm was not found during ./configure." >&2; \
		exit 1; \
	fi
	@mkdir -p $(PREVIEW_DIR)
	rm -f $(PREVIEW_DIR)/slide-*.png
	$(PDFTOPPM) -png -r 150 $(PDF_OUT) $(PREVIEW_DIR)/slide
	@echo "Rendered slide preview PNGs in $(PREVIEW_DIR)/"

sanitize-check:
	@echo "Checking slides/$(TEX_SRC) for stray TODO/FIXME/XXX draft comments..."
	@if grep -niE '%.*\b(TODO|FIXME|XXX|HACK)\b' $(TEX_SRC) $(PREAMBLE_SRC); then \
		echo "Found stray draft comments above; review before release."; \
		exit 1; \
	else \
		echo "Clean source: no stray TODO/FIXME/XXX comments in slides/."; \
	fi

watch:
	$(LATEXMK) -pvc $(LATEXMK_FLAGS) $(TEX_SRC)

clean-aux:
	$(LATEXMK) -c $(TEX_SRC)
	rm -f $(DECK).nav $(DECK).snm $(DECK).vrb $(DECK).fdb_latexmk $(DECK).fls $(DECK).synctex.gz

clean-local: clean-aux
	rm -rf $(PREVIEW_DIR)

mrproper: clean-local
	$(LATEXMK) -C $(TEX_SRC)
