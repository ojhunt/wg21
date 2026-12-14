.PHONY: check
check: actual
	# Running rendering tests...
	@diff -ruN expected actual \
		&& printf '\033[32mRendering tests passed: actual output matches expected.\033[0m\n' \
		|| { printf '\033[31mRendering tests failed: actual output differs from expected.\033[0m\n'; exit 1; }
	# Running warning tests...
	@output="$$(pandoc $(DATADIR)/srefs.defs warnings/missing_citation.md \
		-o /dev/null -t html --data-dir=$(DATADIR) -M data-dir=$(DATADIR) \
		-d paper -d formatting 2>&1)" \
		|| { printf '%s\n' "$$output"; exit 1; }; \
	printf '%s\n' "$$output"; \
	grep -Fq 'Tip: run `make update` to refresh it' <<< "$$output"
	@output="$$(pandoc $(DATADIR)/srefs.defs warnings/missing_revision.md \
		-o /dev/null -t html --data-dir=$(DATADIR) -M data-dir=$(DATADIR) \
		-d paper -d formatting 2>&1)" \
		|| { printf '%s\n' "$$output"; exit 1; }; \
	printf '%s\n' "$$output"; \
	grep -Fq 'citation P2806 requires a revision. (e.g. `[@P2806R0]`)' <<< "$$output" \
		&& ! grep -Fq 'make update' <<< "$$output"
	# Running stable name tests...
	@output="$$(pandoc $(DATADIR)/srefs.defs stable_names.md \
		-o actual/stable_names_unnumbered.html --data-dir=$(DATADIR) \
		-M data-dir=$(DATADIR) -d paper -d formatting \
		-M number-srefs=false --wrap=none 2>&1)" \
		|| { printf '%s\n' "$$output"; exit 1; }; \
	printf '%s\n' "$$output"; \
	grep -Fq 'stable name test.new.secton not found.' <<< "$$output" \
		&& grep -Fq 'Check the spelling or run `make update`' <<< "$$output" \
		&& grep -Fq 'stable name test.duplicate declared more than once.' <<< "$$output" \
		&& ! grep -Fq 'stable name expr.add declared more than once.' <<< "$$output" \
		&& ! grep -Fq 'stable name test.new.section not found.' <<< "$$output" \
		&& grep -Fq 'Inline references such as <a href="#test.new.section" title="7.7 New section">[test.new.section]</a>' actual/stable_names_unnumbered.html \
		&& grep -Fq 'Escaped brackets stay literal: [test.new.section].' actual/stable_names_unnumbered.html \
		&& grep -Fq 'href="https://example.com/custom">test.new.section</a>' actual/stable_names_unnumbered.html \
		&& grep -Fq '<span>New section <a href="#test.new.section"' actual/stable_names_unnumbered.html \
		&& ! grep -Fq '<span>7.7 New section <a href="#test.new.section"' actual/stable_names_unnumbered.html \
		&& grep -Fq 'id="toc-test.new.section">7.7 New section<span class="abbr_ref"> [test.new.section]</span></a>' actual/stable_names_unnumbered.html \
		&& grep -Fq 'id="toc-basic.scope.block">Block scope<span class="abbr_ref"> [basic.scope.block]</span></a>' actual/stable_names_unnumbered.html
	# A character reference keeps a whitespace-only attribute valid Markdown.
	@for attributes in '' 'num=7.7' 'title="New section"' \
		'num=7.7 title=""' 'num=7.7 title="&#32;"' \
		'num="" title="New section"' 'num="&#32;" title="New section"'; do \
		if output="$$(printf '%s\n' '---' 'title: Validation' \
			'document: P0000R0' 'date: 2026-01-01' '---' '' \
			"# test.invalid {- .sdef $$attributes}" | \
			pandoc $(DATADIR)/srefs.defs - -o /dev/null -t html \
			--data-dir=$(DATADIR) -M data-dir=$(DATADIR) \
			-d paper -d formatting 2>&1)"; then \
			printf 'Expected .sdef without nonempty num and title to fail.\n' >&2; \
			exit 1; \
		fi; \
		grep -Fq '.sdef for [test.invalid] requires nonempty num and title' <<< "$$output" \
			|| { printf '%s\n' "$$output"; exit 1; }; \
	done
	# Running table-of-contents option tests...
	@pandoc $(DATADIR)/srefs.defs options/toc_disabled.md \
		-o actual/toc_disabled.html --data-dir=$(DATADIR) -M data-dir=$(DATADIR) \
		-d paper -d formatting; \
	grep -Fq '<form class="view-controls">' actual/toc_disabled.html; \
	grep -Fq 'data-theme-value="system"' actual/toc_disabled.html; \
	grep -Fq 'data-theme-value="light"' actual/toc_disabled.html; \
	grep -Fq 'data-theme-value="dark"' actual/toc_disabled.html; \
	! grep -Fq '<nav id="TOC"' actual/toc_disabled.html; \
	! grep -Fq '<header class="toc-mobile-bar">' actual/toc_disabled.html; \
	! grep -Fq "document.querySelector('[role=\"doc-toc\"]')" actual/toc_disabled.html
	# Running embedded Markdown option tests...
	@pandoc $(DATADIR)/srefs.defs options/embedded_md.md \
		-o actual/embedded_md_options.html --data-dir=$(DATADIR) -M data-dir=$(DATADIR) \
		-d paper -d formatting; \
	grep -Fq '<span class="add"><ins>enabled</ins></span>' actual/embedded_md_options.html; \
	grep -Fq '@[disabled]{.add}@' actual/embedded_md_options.html
	@pandoc $(DATADIR)/srefs.defs options/id_prefix.md \
		-o actual/id_prefix.html --data-dir=$(DATADIR) -M data-dir=$(DATADIR) \
		-d paper -d formatting --id-prefix=paper-; \
	grep -Fq '<nav id="paper-TOC"' actual/id_prefix.html; \
	grep -Fq '<dialog id="paper-toc-dialog"' actual/id_prefix.html; \
	grep -Fq 'aria-controls="paper-toc-dialog"' actual/id_prefix.html; \
	grep -Fq 'id="paper-heading"' actual/id_prefix.html; \
	grep -Fq 'href="#paper-heading"' actual/id_prefix.html
	# Running live server tests...
	@$(PYTHON_BIN) test_serve.py
	# Running paper.mk tests...
	@$(MAKE) -C paper check
	# Running slides.mk tests...
	@$(MAKE) -C slides check

.PHONY: actual expected
actual expected:
	rm -rf $@
	@$(MAKE) -f ../flat.mk OUTDIR=$@ html latex

-include ../local.mk
include ../flat.mk
