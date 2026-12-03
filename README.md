# hitszonokrend_liturgia-main

A collection of LaTeX typesetting files, compiled PDFs (including print/booklet versions), and chant/score sources (`.gabc` and `.tex`) for Compline (*Completorium*), Marian antiphons (*Antiphonae BMV*), post-Compline material, appendices, and psalm/chant tones (*toni*) in both *EE* and *OP* (Dominican) traditions, with Hungarian and Latin liturgical texts.

## Repository Structure

### Root & Compilation Files

* `preamb_zsolozsma.tex` — Shared LaTeX preamble for the Liturgy of the Hours (*zsolozsma*) documents.

* `liturgy.ttf` — Custom font used in typesetting the liturgical sheets and booklets.

* `LICENSE` & `.gitignore` — Repository license and Git ignore rules.

### Liturgical Documents & Booklets (`.tex` and `.pdf`)

* **Compline (Sunday II):** `completorium_vasarnap_II.tex` / `completorium_vasarnap_II.pdf`, plus booklet variants `completorium_vasarnap_II_booklet.tex` / `completorium_vasarnap_II_booklet.pdf`.

* **Post-Compline:** `post_comlpetorium.tex` / `post_comlpetorium.pdf`, plus booklet variants `post_completorium_booklet.tex` / `post_completorium_booklet.pdf`.

* **Marian Antiphons (BMV):**

  * `antiphonae_BMV.tex` / `antiphonae_BMV.pdf` and booklet `antiphonae_BMV-booklet.tex` / `antiphonae_BMV-booklet.pdf`.

  * Individual/related antiphon sources: `alma_redemptoris.tex` / `alma_redemptoris.pdf` and `ave_regina_caelorum.tex`.

* **Appendices:** `appendix.tex` / `appendix.pdf` and printable variant `appendix_printeble.tex` / `appendix_printeble.pdf`.

* **Chant Tones (*Toni*):**

  * `toni_EE.tex` / `toni_EE.pdf` and booklet `toni_EE_booklet.tex` / `toni_EE_booklet.pdf`.

  * `toni_op.tex` / `toni_op.pdf` and booklet `toni_op_booklet.tex` / `toni_op_booklet.pdf`.

### `scores/` Directory

* `antiphona/` — `.gabc` chant scores including *Alma Redemptoris Mater* (`simplex-hu`, `simplex`, `solesmes.1`), *Ave Regina Caelorum* (`simplex`), *O Lumen* (`dominican`), *Salva nos* (`hu_op`), *Salve Regina* (`dominican`), and Hungarian antiphons (`szarnyaval_vedve_takargat-ee.gabc`, `szarnyaval_vedve_takargat-op.gabc`).

* `canticle/` — *Nunc dimittis* settings (`ca--nunc_dimitis-hu-simple.tex`, `ca--nunc_dimitis-hu.gabc`, `ca--nunc_dimitis.tex`).

* `hymns/` — Hymn files including `immar_a_nap-CC.tex` and `gregorio-files/immar_a_nap-CC.gabc`.

* `nepenek/` — Vernacular/popular hymn (*népének*) files: `ee--221_udvozitonk_edesanyja.tex` and `ee--221_udvozitonk_edesanyja.jpg`.

* `psalms/` — Psalm 90 settings (`90.tex` and `90-simple.tex`).

* `responsorium/` — Responsory chant source (`in_manus_hu.gabc`).

* `toni_communes/` — Common tones and texts (`bevezeto_vers.gabc`, `kozgyonas_op.tex`).

* `tonus/` — Modular `.gabc` tone bases and terminations for both `ee_*` and `op_*` sets (tones 1–8, *in directum*, *peregrinus*, and termination variants).

## Building from Source

1. Ensure a LaTeX distribution (such as TeX Live) with **Gregorio** (for compiling `.gabc` chant scores) is installed.

2. Make sure `liturgy.ttf` and `preamb_zsolozsma.tex` remain accessible to the main `.tex` files during compilation.

3. For automatic score compilation (`autocompile`), remove `\usepackage{gregoriotex}` from the preamble (`preamb_zsolozsma.tex`) and replace it with:

   ```
   \usepackage[autocompile]{gregoriotex}
   ```

4. Compile the desired `.tex` or `*_booklet.tex` file with your configured LaTeX/Gregorio engine (e.g., `lualatex` or `pdflatex` depending on the preamble setup; note that `autocompile` typically requires shell-escape enabled, such as `--shell-escape`).

## Helpful Resources

* [GregoBase](https://gregobase.selapa.net/) — Database of Gregorian chant scores in `gabc` format.
* [jGabc Transcriber](https://bbloomf.github.io/jgabc/transcriber.html) — Interactive `gabc` score generator and editor.
* [Fr. Innocent OP — Atelier](https://github.com/innocentop/atelier) — GitHub repository with dominican liturgical and chant typesetting resources.
