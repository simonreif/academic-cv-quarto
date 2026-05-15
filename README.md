# Academic CV with Quarto and Typst

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Quarto](https://img.shields.io/badge/Quarto-%E2%89%A51.7.0-blue)](https://quarto.org)
[![Version](https://img.shields.io/badge/Version-0.1.0-brightgreen)](https://github.com/simonreif/academic-cv-quarto/releases)

A modern, flexible CV template using **Quarto** and **Typst**. Features customizable colors, social media links and multiple literature lists from `.bib` files.

## Preview

<table>
  <tr>
    <td><img src="assets/screenshot_cv.png" width="100%">
    <td><img src="assets/screenshot_letter.png" width="100%">
  </tr>
</table>

A real life example is [here](https://simonreif.github.io/assets/CV_SimonReif.pdf). 

## Features

**Fully Customizable** - Colors, margins, fonts

**Flexible Social Links** - Any FontAwesome icon, fully configurable  

**Multiple bibliographies** - Support for multiple `.bib` files with custom sections  

## Quick Start

### Installation

```bash
quarto use template simonreif/academic-cv-quarto
```

### Requirements

- Quarto ≥ 1.7.0
- Typst (bundled with Quarto)

## Usage

### Preview with live reload

```bash
quarto preview CV.qmd
```

### Render to PDF only

```bash
quarto render CV.qmd
```
## Font Setup

This template works best with fonts that users must download on their own. If no fonts are provided, quarto falls back to Arial. 

### Recommended Fonts

1. **Roboto** - Primary body font
   - Source: [Google Fonts - Roboto](https://fonts.google.com/specimen/Roboto)
   - License: Open Font License (OFL)
   - Weights needed: Regular, Bold, Light, Medium

2. **Source Sans 3** - Alternative professional font
   - Source: [Adobe Source Sans 3](https://github.com/adobe-fonts/source-sans)
   - License: Open Font License (OFL)
   - Weights needed: Regular, Bold, Italic, BoldItalic

3. **FontAwesome 7 Free** - Icon fonts
   - Source: [FontAwesome Free](https://fontawesome.com/download)
   - License: Free (with attribution)

#### Installation

Download fonts from links above and extract to `fonts/`:

```
fonts/
├── Roboto-Regular.ttf
├── Roboto-Bold.ttf
├── Roboto-Light.ttf
├── Roboto-Medium.ttf
├── SourceSans3-Regular.ttf
├── SourceSans3-Bold.ttf
├── SourceSans3-Italic.ttf
├── SourceSans3-BoldItalic.ttf
├── fontawesome-free-7.2.0-desktop/
│   ├── otfs/
│      ├── Font Awesome 7 Brands-Regular-400.otf 
│      ├── Font Awesome 7 Free-Regular-400.otf 
│      ├── Font Awesome 7 Free-Solid-900.otf 
```

## Customization Guide

### Main data

There are fields to provide the key data for the CV.

```yaml
# Main Info
main_info_location: "Inverness Castle, Scotland"
main_info_phone: "Raven's Messenger"
main_info_email: "macbeth@shakespearesglobe.com"
main_info_website: "https://www.shakespearesglobe.com"
main_info_research_area: "Ambition Studies, Witchcraft & Prophecy, Scottish Politics"

# CV Metadata
cvdate: "March 1041"
```

### Social links

Add any number of social media links with any FontAwesome icon using a list format:

```yaml
# Socials
socials:
  - url: "https://github.com/simonreif"
    icon: "github"
    label: "GitHub"
  - url: "https://en.wikipedia.org/wiki/William_Shakespeare"
    icon: "wikipedia-w"
    label: "Wikipedia"
  - url: "https://scholar.google.de/citations?user=L3raObsAAAAJ"
    icon: "google-scholar"
    label: "Google Scholar"
```

The format is flexible:

- **url**: The link destination (required)
- **icon**: Any [FontAwesome 7 Free icon](https://fontawesome.com/search?o=r&m=free) name (required)
- **label**: Display text for the icon (required)

### Appearance

There are a couple of parameters that can be changed to change the appearance of the CV. The defaults (current values) will also get applied when nothing is provided.

```yaml
# Colors
colors_main: "#000000"
colors_accent: "#8C1111"
colors_light: "#999999"

# Typography
typography_heading_font: "Roboto"
typography_body_font: "Source Sans 3"

# Text Settings
text_settings_body_size: 11pt
text_settings_body_line_height: 0.7em
text_settings_heading_1_size: 17pt
text_settings_heading_1_top: -14pt
text_settings_heading_1_bottom: 0pt
text_settings_heading_2_size: 12pt
text_settings_contact_size: 9pt
text_settings_footer_size: 9pt
text_settings_section_spacing: 10pt
text_settings_entry_spacing: 18pt

# Margins
margins_top: 2.5cm
margins_bottom: 2.5cm
margins_left: 2.5cm
margins_right: 2.5cm
```


### CV Sections

The template uses the `cv-entry` shortcode to render CV entries (positions, activities, teaching) from YAML files into formatted tables.

Basic usage:

```
{{< cv-entry file="filename.yaml" columnWidth="80pt" >}}
{{< cv-entry file="filename.yaml" columnWidth="80pt" align="right, left" >}}
```

**Complete Parameter Reference:**

| Parameter | Required | Default | Purpose | Examples |
|-----------|----------|---------|---------|----------|
| `file` | Yes | — | YAML file path with entries | `"positions-current.yaml"` |
| `columnWidth` | Yes | — | Left column width (date field) | `"60pt"`, `"80pt"`, `"270pt"` |
| `align` | No | `"left, left"` | Column alignment (date, content) | `"right, left"`, `"right, right"` |

**YAML Entry Format:**

Each entry requires `date` and `content` fields:

```yaml
- date: "2024 - Present"
  content: "**Title**, Organization; Detail"

- date: "2020 - 2024"
  content: "**Role**, *Department*; ***bold-italic*** text"
```

Supports Markdown: `**bold**`, `*italic*`, `***bold-italic***`. Technically, also raw typst can be used here.


### Research & Publications

Link multiple BibTeX files and create separate bibliography sections:

```yaml
bib-files:
  books: books.bib
  journal: journals.bib
```

They can then be referenced in the CV with section headers:

```markdown
## Books

::: {#refs-books}
:::

## Journal Articles

::: {#refs-journal}
:::

```

The custom bibliography parser automatically sorts entries by year (newest first), formats author lists, and creates DOI/URL links. This is not done via a classical reference list - instead a dedicated lua filter (`parse-bibtex.lua`) is used.

The `parse-bibtex.lua` filter automatically:

- Sorts entries by year (newest first)
- Formats author lists with proper "et al." handling
- Creates links for DOI/URL fields
- Maintains consistent spacing with rest of CV

The supported entry formats are

- `article`
- `book`
- `inproceedings`
- `phdthesis`
- `masterssthesis`

These formats should cover almost any use case. The way the bibliographies are printed is highly opinionated but as long as typst cannot handle bibliographies better such workarounds will be needed.

## File Structure

```
academic-cv-quarto/
├── CV.qmd                                  # Main CV document
├── _extensions/academic-cv-quarto/         # CV template
│   ├── typst-show.typ             
│   ├── cv-entry.lua               
│   └── parse-bibtex.lua          
├── Letter.qmd                              # Main Letter document
├── _extensions/academic-letter-quarto/     # Letter template
│   └── typst-show.typ             
├── input1.yaml                             # First cv entry input
├── input2.yaml                             # Second cv entry input
├── lit1.bib                                # First bibliography input
├── lit2.bib                                # Second bibliography input
└── fonts/                                  # User-provided font files 
```




## Inspiration & Credits

Inspired by [quarto-awesomecv-typst](https://github.com/kazuyanagimoto/quarto-awesomecv-typst) by Kazuya Nagimoto.

## Support
This is more "public code" than "open source" in the sense that I built this for myself and I will not be able to spend much time for enhancing this project. Ideally, there will be a less hacky way to read the `.bib` files that relies on standard `.csl` files in the future, since this would allow to used different reference stylings and is probably less picky about edge cases than this implementation.
