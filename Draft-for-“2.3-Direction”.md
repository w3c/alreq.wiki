# Merged on July 26th, 2016 #

Further changes should be done to the section 2.3 in [editors' draft](http://w3c.github.io/alreq/#h_direction). 

## Direction

Arabic script is written from right to left. Numbers, even Arabic numbers, are written from left to right, as is text in a script that is normally left-to-right.

When the main script is Arabic, the layout and structure of pages and documents are also set from right to left.

[Unicode Standard Annex #9, Unicode Bidirectional Algorithm](http://www.unicode.org/reports/tr9/) details an algorithm for rendering right-to-left text and covers a myriad of situations in mixing different kinds of characters. A simpler explanation of the basics of the algorithm exists in the W3C article [Unicode Bidirectional Algorithm basics](http://www.w3.org/International/articles/inline-bidi-markup/uba-basics). You can refer to these documents for more information about Unicode’s bidirectional algorithm.

A brief overview of the bidirectional (“bidi” for short) algorithm follows, because the direction is an essential part of how Arabic script is used.

The characters of a text are digitally stored and transferred in the same order that they are typed by a user. This is the order in which the text is read and pronounced by people and held in memory by software applications, as shown in Figure 1 for a sample text.

![](https://www.dropbox.com/s/cnpobtywiik6fma/order-in-memory.svg?dl=1)

**Figure 1:** The order of characters in memory

But the order used when displaying text is different. The purpose of the bidi algorithm is to find display positions for the characters of a text. These positions are solely used for displaying texts. Figure 2 shows the same sample text when prepared for display with the bidi algorithm.

![](https://www.dropbox.com/s/70cerd21704apmw/order-when-displayed.svg?dl=1)

**Figure 2:** The order of characters when displayed

An initial step of the process involves determining each paragraph’s “base direction”: whether the paragraph is left-to-right or right-to-left. The base direction is either explicitly set by the author, inherited from the page, or (typically for user-generated content) detected based on the content of the paragraph. The base direction has two important uses later in the process.

The next step is to split the text into “directional runs”. Each directional run is a sequence of characters with the same direction.

![](https://www.dropbox.com/s/kfz4y9w7khq7qh2/directional-runs.svg?dl=1)

**Figure 3:** Splitting a text into 3 directional runs

Inside each run, all the characters follow the same order. The runs themselves are ordered for visual representation from left to right or from right to left, depending on the base direction of the paragraph. Figure 4 demonstrates an example of this. This is the first effect of the base direction.

![](https://www.dropbox.com/s/qb3y9pzf5vdnlih/order-of-directional-runs.svg?dl=1)

**Figure 4:** The effect of base direction on the order of runs

Unicode has a “bidi category” property defined for each character that is used to determine the direction of each character. All the Arabic letters are marked as right-to-left characters, while Latin characters have the left-to-right category.

Some characters, mostly punctuations, are “neutral”. The direction of these characters is derived from their surrounding characters. If a neutral character is surrounded by characters of the same direction (e.g. an space surrounded by Arabic letters), it gets the direction of its neighbors. Otherwise (e.g. a space between an Arabic and a Latin, or a neutral character appearing at the start or the end of a paragraph), the neutral character gets its direction from the paragraph’s base direction. This is another effect of the base direction in the bidi algorithm.

The above explanation of the bidi algorithm is highly simplified, to convey only the essentials of how Arabic text is transformed for rendering. The actual algorithm deals with many more character types and edge cases. Please refer to [Unicode Bidirectional Algorithm basics](http://www.w3.org/International/articles/inline-bidi-markup/uba-basics) for more information or [Unicode Standard Annex #9, Unicode Bidirectional Algorithm](http://www.unicode.org/reports/tr9/) for the official detailed documentation.