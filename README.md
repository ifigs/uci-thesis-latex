uci-thesis-latex
================

### A LaTeX template for thesis and dissertation documents at UC Irvine.

#### Download

Open the template in Overleaf using the UCI Libraries templates link: https://guides.lib.uci.edu/gradmanual/templates

#### Usage

The main file is `thesis.tex`, from which a number of other files are included. Take a look at the comments in the LaTeX sources for thesis/dissertation manual guidance and LaTeX notes.

**Compiler settings:** Use **LuaLaTeX** to compile the template. It's the compiler with the best support for accessibility tagging, including tagging math equations with MathML for screen readers. We recommend **TeX Live 2026**; TeX Live 2025 is also supported. See comments in `thesis.tex` on the `unicode-math` package.

In Overleaf, open Settings (File → Settings, or the gear icon at the bottom left), go to the **Compiler** tab, and set:
- **Compiler:** LuaLaTeX
- **TeX Live version:** 2026


#### PDF/UA-2 Accessibility Tagging

This template uses the modern LaTeX tagging system (`\DocumentMetadata{tagging=on, pdfstandard=ua-2}`) to produce a tagged, accessible PDF that aims to conform to PDF/UA-2 / Section 508 guidelines.

**Known issues:**

The template compiles without warnings as provided with LuaLaTeX on both TeX Live 2025 and 2026. The class detects the LaTeX version and uses the matching tagging commands, so no changes are needed when switching.

You may notice that TOC entries in the tag tree have `<Lbl>` nested inside the outer `<Link>` rather than as a direct child of `<TOCI>` (which the PDF/UA-2 ISO spec recommends as the strictest form). The produced PDF is still structurally PDF/UA-2 compliant.

Packages that aren't yet compatible with the LaTeX Tagging Project may still produce a tagged PDF, but with warnings, and the result is untested and may not be compliant. For example, with the `caption` or `subcaption` packages you may see warnings such as `Destination 'figure.caption.N' (or 'table.caption.N') has no related structure. /Ref not updated`, plus mixed icons in Acrobat's tag panel for some paragraphs. We recommend leaving these packages out (they are commented out in `thesis.tex`).

Issues like these come from limitations in the LaTeX Tagging Project (`tagpdf` / `latex-lab` modules in TeX Live 2025/2026) that aren't yet fixed upstream.


**Math equations:** Math is tagged with MathML using `math/setup={mathml-SE}` in `thesis.tex`, which works best with Adobe Acrobat. For numbered equations, use `gather` instead of `equation`: on TeX Live 2026, `equation` drops the equation number from the tags (warning: `Structure ... has 1 kids but no parent`) and can fail to compile with the `fleqn` option ([tagging-project issue #1696](https://github.com/latex3/tagging-project/issues/1696)). If you hit a MathML-related compile error, switch to `math/setup={mathml-AF}` as a temporary workaround.

The LaTeX Tagging Project is still under active development, so these quirks should go away in future releases. For current upstream status, see the [LaTeX Tagging Project status page](https://latex3.github.io/tagging-project/tagging-status/).

**Verifying conformance:**

Use an up-to-date Adobe Acrobat (2026 or newer) for inspecting and finalizing tagging. Older Acrobat versions have stale tag-tree panels for PDF 2.0 tags. For example, the `<Title>` tag appears as `<p>` in Acrobat 2023's tree view (the underlying type is correct in the document Properties → Type field, and Acrobat 2026+ may display it correctly). Acrobat 2026 also handles PDF 2.0 features and namespaced tags properly, so any manual review or remediation should be done there.

For accessibility validation outside of Adobe Acrobat Pro, use a PDF/UA-2-aware checker such as:

- **PAC** (PDF Accessibility Checker, for Windows) — https://pac.pdf-accessibility.org/en
- **axesPDF QuickFix** — https://www.axes4.com/

These tools read the actual structure stream rather than Acrobat's UI display.



#### Disclaimer

See the UCI Thesis/Dissertation Manual for the most up-to-date information https://guides.lib.uci.edu/gradmanual/home

This Overleaf template has been created and updated periodically by grad students, so it may not stay as up-to-date as the Word version. When in doubt, refer to the Manual.


#### Credits

This template has been adapted by Isabela Figueira and Alyson Yin (graduate students at UC Irvine), and supported by Carrie Cullen, UCI Research Librarian, to include accessibility tagging and PDF 2.0 support. 

This template was adapted from https://github.com/lotten/uci-thesis-latex, which was authored by Xianping Ge, Trevor Harmon, and Lars Otten, and previously adapted from a blog post: http://vocaro.com/trevor/blog/2008/01/08/a-latex-template-for-uci-dissertations/.


Contents of the template follow the UCI Thesis/Dissertation Manual: https://guides.lib.uci.edu/gradmanual/home


Last Updated: December 5, 2026