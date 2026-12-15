# barcode

Barcodes for [Sharp](https://github.com/AndroDevcd/Sharp): a number or a text becomes a barcode, and the barcode an SVG, a
PNG, a picture or its bar pattern. A port of [JsBarcode](https://github.com/lindell/JsBarcode) (MIT): every one of its
encoders - Code 128 (A, B, C and the automatic choice), EAN-13, EAN-8, EAN-5, EAN-2, UPC-A, UPC-E, Code 39, Code 93, ITF,
ITF-14, Codabar, MSI with its check digit variants and Pharmacode - gives the same bars for the same text, proven by its
tests, and its renderers' layout: bar width, height, margins, colours, the text under or over the bars, EAN and UPC guard
bars reaching into the digits as on a real label. Written entirely in Sharp; the PNG is written by the standard library's
`std.image`.

![EAN-13](docs/ean13.png) ![UPC-A](docs/upca.png) ![Code 128](docs/code128.png)

## Install

```
hone install github.com/androdevcd/barcode
```

```
import ( barcode )
```

Needs Sharp 0.7.8 or newer.

## Use

```
import ( std.io, barcode )

def main() {
    barcode.ean13("9780306406157").to_png("isbn.png");                  // the check digit is checked, the guards longer
    barcode.code128("SHIP-4471-AX").height(80).to_svg("label.svg");
    svg := barcode.upc("036000291452").to_svg();                          // a string
    barcode.of("any text at all").to_png("code.png");                    // Code 128, the code sets chosen for the text

    println(barcode.ean13("590123412345").encode().data);                 // 5901234123457: the check digit added
    println(barcode.ean8("9638507").bars());                              // the modules, 1 dark and 0 light
    pattern := barcode.itf14("9876543210921").bars();
    println("" + pattern.size() + " modules, the first is dark: " + pattern.dark(0));

    barcode.ean13("9780306406157").gap(20)                               // an ISBN with its price add-on
        .then(barcode.ean5("90000").height(85).text_top().margin_top(15))
        .to_png("isbn_price.png");
    barcode.code39("sharp-42").mod43().scale(1).height(40).dark(0x1E50A0FF).no_text().to_png("small.png");

    try {
        barcode.ean13("9780306406158");
    } catch(e: barcode_exception) {
        println(e.get_message());                                         // EAN-13 "9780306406158": the check digit is 7, not 8
    }
}
```

prints

```
5901234123457
1010001011010111101111010110111010101001110111001010001001011100101
135 modules, the first is dark: true
EAN-13 "9780306406158": the check digit is 7, not 8
```

and `isbn_price.png` is

![EAN-13 with an EAN-5 add-on](docs/ean13_ean5.png)

One function a symbology, each taking the text (and `pharmacode` a number too):

| | |
|---|---|
| `code128(text)`, `of(text)` | Code 128 of any ASCII text, switching code sets A, B and C as JsBarcode does |
| `code128a`, `code128b`, `code128c` | Code 128 held to one code set |
| `ean13(digits)`, `ean8(digits)` | 12 or 7 digits get their check digit; 13 or 8 are checked |
| `ean5(digits)`, `ean2(digits)` | the add-ons printed beside an EAN-13 or UPC-A |
| `upc(digits)` | UPC-A: 11 digits get their check digit, 12 are checked |
| `upce(digits)` | UPC-E: 6 digits (number system 0), or 8 with the number system and the check digit |
| `code39(text)` | digits, letters (written as capitals) and `- . space $ / + %` |
| `code93(text)`, `code93_full_ascii(text)` | the same characters, or all of ASCII as shift pairs |
| `itf(digits)`, `itf14(digits)` | Interleaved 2 of 5 (pairs of digits); ITF-14 with its check digit |
| `codabar(text)` | digits and `- $ : / . +` between start and stop letters A to D (A and A added when missing) |
| `msi`, `msi10`, `msi11`, `msi1010`, `msi1110` | MSI Plessey without, with one or with two check digits |
| `pharmacode(n)` | a number from 3 to 131070 |

A text a symbology cannot hold - a wrong length, a wrong check digit, a character it does not have - throws
`barcode_exception` at the call that makes the barcode, with a message that names the symbology, the text and what is
wrong (`Code 39 "AB!12": it holds digits, capitals and - . space $ / + %, and character 3 is "!"`).

The settings, each returning the barcode so that calls chain; sizes are pixels, JsBarcode's option beside each:

| | | JsBarcode |
|---|---|---|
| `scale(n)` | the width of the narrowest bar (2) | `width` |
| `height(n)` | the height of the bars (100) | `height` |
| `margin(n)` | the space on every side (10); `margin_top`, `margin_bottom`, `margin_left`, `margin_right` for one | `margin`, `marginTop`, ... |
| `dark(c)`, `light(c)` | bars and text, background: `0xRRGGBBAA` (black, white); an alpha of 0 leaves the background out | `lineColor`, `background` |
| `font_size(n)` | the size of the text (20); EAN and UPC keep it at ten times the scale at most, to fit between the guards | `fontSize` |
| `text_margin(n)` | between the bars and the text (2) | `textMargin` |
| `text(s)` | print this instead of the data (EAN and UPC split it around the guards) | `text` |
| `no_text()` | print no text | `displayValue: false` |
| `text_top()` | the text above the bars | `textPosition: "top"` |
| `text_left()`, `text_right()` | the text at an edge instead of in the middle | `textAlign` |
| `font(name)`, `bold()` | the font family the SVG names (`monospace`), bold | `font`, `fontOptions` |
| `flat()` | EAN-13, EAN-8, UPC-A, UPC-E with every bar the same length | `flat` |
| `ean128()` | Code 128 as GS1-128, an FNC1 first | `ean128` |
| `mod43()` | Code 39 with its check character | `mod43` |
| `last_char(s)` | a character printed after an EAN-13, such as `>` | `lastChar` |
| `then(other)`, `gap(n)` | another barcode to the right, with its own settings; `n` modules of space | chained calls, `blank(n)` |

A setting that belongs to another symbology (`mod43()` on a Code 128) throws `barcode_exception`.

The outputs: `to_svg()` (a string), `to_svg(path)`, `to_png()` (the bytes), `to_png(path)`, `to_image()` (a `std.image`
picture, to draw on or save in another format), `bars()` (a `bar_pattern`: `size()` modules, `dark(i)`, `to_array()` of
booleans, printed as ones and zeros - for a program that draws the bars itself), `encode()` (a `barcode_symbol`: `kind`,
`data` with the check digits that were added, `text`, and the `parts` as they are drawn, each with its `bars`, `text` and
what it sets for itself - the guards' height, the digits' font size, the alignment of the digits outside the bars).

The function characters of Code 128 go into the text as `code128_encoder.fnc1`, `fnc2` and `fnc3`
(`barcode.code128(code128_encoder.fnc1 + "42184020500")`).

The lower layer is public: `barcode_encoders` (`data_of(kind, text)` checks a text, `encode(kind, data, options)` makes
the pieces), the encoders `code128_encoder`, `ean_encoder`, `code39_encoder`, `code93_encoder`, `itf_encoder`,
`msi_encoder`, `codabar_encoder`, `pharmacode_encoder` with their check digit functions, `bar_options` (JsBarcode's
options as fields), `barcode_render` (the layout, `svg(pieces, page)`, `picture(pieces, page)`), `bitmap_font`.

### The text in a PNG

The standard library cannot draw text into a picture (std.guikit's fonts need a window), so the PNG's text is drawn with a
bitmap font of this package: the printable ASCII characters, five columns by seven rows above the baseline and two below,
scaled to the font size, a character 0.6 of the size wide as in a monospace font. A character outside it is drawn as a
box. The SVG writes a `<text>` element and the viewer draws it in the font it names. Both measure text the same way, so
the two outputs have the same layout.

## Tests

```
sharpc -P <this folder> -tests -run
```

35 tests in the groups `barcode.code128`, `barcode.ean_upc`, `barcode.others`, `barcode.errors` and `barcode.rendering`.
JsBarcode's `test/node` vectors are there as named rows - the bars of every symbology (flat and with guards), the check
digits added, the printed texts, the texts refused and accepted (about 150 cases) - and its canvas tests
(`JsBarcode.test.js`: the width of two symbologies differs, the same input draws the same picture, the background colour,
the text shown or not, the three alignments). The rest checks the layout against JsBarcode's renderers, the picture
against the bar pattern, the messages of the exceptions.

The PNGs above were also read back by a scanline decoder written for the check (pixels to module widths to digits, with
the EAN check digit recomputed): the EAN-13 reads 9780306406157 and the UPC-A 036000291452, the Code 128 SHIP-4471-AX
with a correct check symbol. No independent barcode reader was at hand, so they have not been read by a scanner or a
third-party decoder.

## What is not here

- **A decoder.** Nothing reads a barcode.
- **JsBarcode's front end**: rendering onto a canvas, an `<img>`, an `<svg>` element in a page or through jQuery, the
  `format: "auto"` option strings, the `valid` callback (a Sharp program gets a `barcode_exception` instead), the
  `GenericBarcode` placeholder encoder.
- **Italic text** (JsBarcode's `fontOptions: "italic"`); `bold()` is there.
- **The font in a PNG.** `font(name)` names the family in the SVG only; the PNG always draws the bitmap font, which has
  the printable ASCII characters and draws others as boxes.
- **Text measured by a real font.** In a browser JsBarcode measures the text with the canvas; here every character is
  0.6 of the font size wide. A text much wider than its bars (a long `text(...)` under an EAN-2) can therefore be laid
  out a few pixels differently from JsBarcode in a browser.
- **Empty `<text>` elements.** JsBarcode's SVG writes one for every piece, the guards included; this package writes
  only those with text.
- **A margin of 0 for one side falling back to `margin`.** JsBarcode treats `marginTop: 0` as unset; here 0 is 0.
- **Where JsBarcode fails or guesses**, this package refuses with a message: Code 128's characters 208 to 211 in the
  automatic mode (JsBarcode throws a TypeError), a Pharmacode with letters after its digits (JsBarcode reads `"12abc"` as
  12), an empty MSI text (JsBarcode encodes `msi10("")` as "0").
- **Code 128's extended characters (128 to 255 through FNC4) and GS1 Application Identifier syntax** (`(01)...`):
  not in JsBarcode either. Its characters 200 to 211 are bytes here; `code128_encoder.fnc1`, `fnc2`, `fnc3` hold them.
- **PNG without the VM's native library.** `to_png` goes through `std.image`, whose encoder is native; `to_image()`,
  `to_svg()`, `bars()` and `encode()` need nothing.
- **A `file` argument for the outputs.** `to_png` and `to_svg` take a path; with both a path and a `file` overload a
  literal path would be ambiguous.

## License

Apache 2.0, see LICENSE. The port carries JsBarcode's notice (NOTICE): the MIT License, Copyright (c) 2016 Johan Lindell.
UPC and EAN are GS1 standards; "Codabar", "Code 39", "Code 93", "Code 128", "MSI" and "Pharmacode" name public
symbologies.
