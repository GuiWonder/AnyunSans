<p align="right">
  <a href="README.md">繁體中文</a> | <a href="README.zh-CN.md">简体中文</a> | English
</p>

# Anyun Sans

Anyun Sans is an open-source Chinese sans-serif typeface based on the Traditional Chinese (TC) version of [IBM Plex Sans](https://github.com/IBM/plex).

Building upon the distinctive traditional print-inspired aesthetics of IBM Plex Sans, this project expands Han character coverage and refines selected glyph structures. It offers two stylistic variants — **General** and **Retro** — along with eight font weights, providing greater flexibility for a wide range of reading and design applications.

The project also includes **AnyunF Sans**, an automatic Simplified-to-Traditional Chinese variant. Leveraging OpenType features, AnyunF Sans dynamically substitutes glyphs according to contextual rules, allowing Simplified Chinese text to be displayed using corresponding Traditional Chinese glyphs.

---

## Typeface Family

The project includes two typefaces designed for different Chinese typography and typesetting needs.

| Typeface | Description |
|---|---|
| Anyun Sans | A Chinese sans-serif typeface featuring General and Retro variants. |
| AnyunF Sans | A Chinese sans-serif typeface featuring contextual Simplified-to-Traditional Chinese glyph substitution. |

Both typefaces provide two stylistic variants:

- **General:** Designed for general reading, everyday typesetting, and contemporary design.
- **Retro:** Inspired by historical Chinese printing typography, featuring distinctive vintage glyph characteristics.

---

## 1. Anyun Sans

Based on IBM Plex Sans Traditional Chinese (TC), Anyun Sans preserves its traditional print-inspired aesthetics while expanding character coverage and improving glyph consistency.

### Features

#### 1.1 Traditional Print Typography

Unlike many Chinese typefaces that follow modern educational standard glyph conventions, IBM Plex Sans Traditional Chinese features glyph structures inspired by traditional Chinese printing typography.

This design gives the typeface a balanced and refined appearance while retaining the distinctive historical character and visual weight of traditional printed Chinese text.

Anyun Sans builds upon this design philosophy, bringing traditional typographic aesthetics into modern digital typography.

#### 1.2 General and Retro Variants

Anyun Sans provides two stylistic variants to accommodate different visual preferences and design requirements:

- **General:** Retains the original traditional print-inspired appearance, making it suitable for general reading, everyday typesetting, and contemporary design.
- **Retro:** Incorporates historical Chinese printing glyph characteristics, creating a distinctive vintage aesthetic. Ideal for cultural publications, nostalgic designs, and projects that seek a sense of history.

#### 1.3 Expanded Han Character Coverage

Using IBM Plex Sans Traditional Chinese (TC) as its foundation, Anyun Sans incorporates additional character resources from the Japanese (JP) and Simplified Chinese (SC) versions of IBM Plex Sans to expand its Han character coverage.

Selected Chinese characters have also been redrawn and refined to improve structural consistency across glyphs from different sources.

#### 1.4 Eight Font Weights

![Weights Preview](images/weights.png)

Following the eight-weight configuration of IBM Plex Sans Traditional Chinese, Anyun Sans offers a complete range of weights from Thin to ExtraBold.

The available weights accommodate various typographic needs, including body text, captions, headings, and emphasized content.

### Typeface Preview

**General**

![General Preview](images/general.png)

**Retro**

![Retro Preview](images/retro.png)

---

## 2. AnyunF Sans

AnyunF Sans is an automatic Simplified-to-Traditional Chinese variant derived from Anyun Sans.

By utilizing OpenType layout features, AnyunF Sans allows text originally written in Simplified Chinese to be displayed using corresponding Traditional Chinese glyphs, provided that the relevant substitution rules are supported.

This eliminates the need to manually convert the original text before typesetting, making it particularly useful for applications that need to display Simplified Chinese content in Traditional Chinese typography.

### Features

#### 2.1 Context-Aware Simplified-to-Traditional Glyph Substitution

Chinese contains many characters that have multiple Traditional Chinese equivalents. A single Simplified Chinese character may correspond to different Traditional Chinese characters depending on its context.

For example:

| Simplified Chinese | Traditional Chinese | Substitution |
|:---:|:---:|---|
| 干活 | 幹活 | 干 → 幹 |
| 干燥 | 乾燥 | 干 → 乾 |

Simple character-by-character conversion cannot always handle these cases accurately.

AnyunF Sans utilizes OpenType contextual substitution features to dynamically select the appropriate Traditional Chinese glyph based on predefined character combinations and contextual rules.

Compared with basic character substitution, this approach provides more accurate handling of common one-to-many Simplified-to-Traditional character mappings, improving the overall presentation of Traditional Chinese text.

**Note:** This feature performs glyph-level substitution rather than full semantic language conversion. Actual results depend on the substitution rules embedded in the font and the OpenType feature support of the rendering environment.

#### 2.2 General and Retro Variants

Like Anyun Sans, AnyunF Sans provides two stylistic variants:

- **General:** Suitable for general reading, everyday typesetting, and contemporary design.
- **Retro:** Retains traditional print-inspired glyph characteristics, making it suitable for vintage and cultural design projects.

### Glyph Variant Comparison

Selected glyph differences between the General and Retro variants.

![Variant Comparison](images/comparison.png)

---

## 📦 Download and Installation

This project provides two commonly used font formats:

| Format | Extension | Description |
|---|---|---|
| OpenType | `.otf` | Suitable for design and typesetting applications with OpenType support. |
| TrueType | `.ttf` | Compatible with most operating systems and applications. |

### Download

Visit the project's [Releases](../../releases) page and download the latest font archive.

Extract the downloaded archive, select the desired font files, and install them using your operating system's standard font installation procedure.

### Recommended Usage

- **Contemporary and general-purpose design:** Choose the General variant.
- **Vintage and traditional print-inspired design:** Choose the Retro variant.
- **Displaying Simplified Chinese content with Traditional Chinese glyphs:** Use AnyunF Sans.

---

## 📜 License

This project is licensed under the **SIL Open Font License 1.1 (OFL-1.1)**.

The typeface is free to use, share, and modify for both personal and commercial purposes, subject to the terms of the license.

### Permissions

- 🟢 **Free to Use:** Free for both personal and commercial use.
- 🟢 **Redistribution:** May be copied, shared, and redistributed.
- 🟢 **Commercial Use:** May be used in printed materials, websites, applications, videos, logos, and other commercial design projects.
- 🟢 **Modification:** May be modified and redistributed in accordance with the OFL-1.1 terms.
- 🟢 **Embedding:** May be embedded in software, documents, and other applications.

### Restrictions

Redistribution and modification must comply with the OFL-1.1 terms, including the following requirements:

- The font software itself may not be sold by itself.
- A copy of the applicable license must accompany redistributed versions.
- Modified and redistributed versions must comply with the Reserved Font Name provisions.
- The original license terms must not be removed or circumvented.

For the complete licensing terms, please refer to the `LICENSE.txt` file included in this project.

---

## 🤝 Acknowledgements

This project would not have been possible without the resources and tools provided by the following outstanding open-source projects.

Special thanks to their developers and contributors:

- [IBM Plex Sans](https://github.com/IBM/plex) — Provides the typographic foundation and character resources.
- [FontTools](https://github.com/fonttools/fonttools) — Provides tools for font parsing, processing, and modification.
- [fontmake](https://github.com/googlefonts/fontmake) — Provides font building and compilation tools.
- [OpenCC](https://github.com/BYVoid/OpenCC) — Provided the Simplified-Traditional Chinese conversion lexicon referenced in this project.

Sincerely appreciate the contributions of the open-source community, which make projects like this possible through collaboration and shared resources.

