## Justification

Of the four basic justification methods (flush left, flush right, justified, and centered), justified is the most challenging, as it requires changing the widths of the lines to a pre-defined measure.

In Arabic there are six mechanisms for changing the width of a line of text. Each one has its limitations and considerations on when and how it can be applied. Furthermore, different typographers and calligraphers have divergent preferences for these mechanisms.

These mechanisms are not exclusive. Quite the contrary, they are  commonly used simultaneously to produce better justified paragraphs. Combination of these mechanisms is discussed in Combination of the Mechanisms.

### Adjusting Inter-Word Spaces

This is the same mechanism widely used when justifying Latin scripts, where the width of the spaces between the words can be increased or decreased to change the width of the line.

![](https://www.dropbox.com/s/2i57ui1iewxuv0o/adjusting-inter-word-spaces.svg?dl=1)

**Figure 1:** Aligning lines by increasing and decreasing spaces between the words.

A minimum width is defined for how much the space can be shrunk, because putting the words too close to each other creates aesthetic and legibility problems.

Stretching the space too wide is also undesirable, but is utilized as a last resort when it is not possible to use other solutions to make fully justified paragraphs. In some applications a maximum width for the inter-word space is defined as a soft limit (compared to minimum width which is a hard limit). Reaching the maximum width makes the software to try to use other solutions for justification. If no other solution could yield the required result, the software would fall back to inter-word spacing and stretch the space past the maximum width.

Depending solely on this mechanism for aligning lines in a justified paragraph can lead to unpleasant results, such as rivers (multiple stretched spaces appearing vertically close to each other and forming a white gap inside the paragraph) and uneven distribution of spaces between different lines. Hence, typographers generally use other mechanisms as well to minimize the effect of adjusting inter-word spaces.

### Adjusting Intra-Word Spaces

This solution alters the space between letters of each word to change the width of the text. Like adjusting inter-word spaces, this is used for Latin scripts as well, but using it for Arabic script involves considerations specific to Arabic, as noted in Joining and Intra-Word Spaces.

![](https://www.dropbox.com/s/fvmozfhv39pusql/adjusting-intra-word-spaces.png?dl=1)

**Figure 2:** Altering intra-word spaces between unjoined letters.

Depending on the writing style and the typeface in use, different amounts of alteration to the intra-word space is acceptable for Arabic. Some writing styles allow more liberal adjustments to the closeness of the letter groups, while others can only accept small adjustments in this regard.

### Alternative Shapes

In addition to the four joining forms (isolated, initial, medial, and final), each Arabic letter can come with different shapes while preserving its joining form. For instance, a typeface or writing style can offer two or more shapes for the final form of a single letter.

These variant shapes usually have variant widths and hence can be used to adjust the width of the line.

![](https://www.dropbox.com/s/ccbpz04pzca6bzu/alternative-letter-shapes-kaaf-2.gif?dl=1)

**Figure 3:** Three alternative shapes for changing the width of the text.

**TODO**

### Ligatures

**TODO**

### Kashida

**TODO**

### Tatweel

**TODO**

### Combination of the Mechanisms

**TODO**

***

### Notes, Links, …

- Drop “elongation” from title of this section. It’s one of the mechanisms used for justification.
- Make sure “elongation,” “kashida,” and “tatweel,” have correct definitions in our glossary.
- [Discussion at ALReq meeting on 28 June, 2016](http://www.w3.org/2016/06/28-alreq-minutes.html)
- [Justify Just or Just Justify](http://quod.lib.umich.edu/j/jep/3336451.0013.105?rgn=main;view=fulltext)
- [Arabic text justification](http://www.tug.org/TUGboat/tb27-2/tb87benatia.pdf)
- Thomas Milo’s “Arabic script and typography: A brief historical view”
- [Tasmeem Manual](http://www.decotype.com/pdfs/Tasmeem_Manual.pdf)
- [Justifying Text using Cascading Style Sheets (CSS) in Internet Explorer 5.5](https://www.microsoft.com/middleeast/msdn/JustifyingText-CSS.aspx)
- **TODO:** Improve the images.

***