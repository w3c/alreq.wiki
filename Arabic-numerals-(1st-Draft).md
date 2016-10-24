> Topics to talk about

>     Different families
>     Origin
>     Writing/Reading digits
>     Issues related to families (fonts, keyboards ...)
>     What else...

There are  mostly two families of numerals in Arabic script. One  known as Western digits aka as Arabic Digit (Unicode range U+0030-U+0039), the second is Arabic-Indic digits (Unicode range U+0660-U+0669). The latter is further gave another sub-notation called Persian/Urdu digits, aka Extended Arabic-Indic digits (Unicode range U+06F0-U+06F9), in which digits 4, 5 and 6 have another glyph. The following table summarizes those families  
> (TO DO may be put a bigger table with Unicode values/names for each character).

![Arabic Numerals](https://github.com/ntounsi/alreq/blob/gh-pages/images/Arabic-numeral.png)

> TODO here in some words, historical considerations about the origin of these three families and why they differ, although they have the same indian origin.

The first line above lists digits which are mostly used in western  Arabic regions (Maghreb),  while the second lists digits used in most Middle-East countries. Persian (and Urdu) mostly uses the third category, even though some fonts may not distinguish between the changing glyph.

An important fact to note here is the bidirectional category of these numbers (General Bidi behavior of numbers will be discussed later). Western digits (U+003n) are of category "EN - European number", while the latter (Arabic-digit indic U+066n) are "AN - Arabic number". Moreover, the other numbers (Extended Arabic-digit indic U+06Fn) are classified "EN - European number", differently from their Arabic-digit-indic counterpart. This therefore has a consequence in the display of the same visual text: `a ٢ b` will be displayed in rtl context as "b ٢ a" if ٢ is Arabic number, and "a ٢ b" if European number".

Arabic numbers are written left to right, and are read in Arabic in different ways
* almost from right to left

       23 three and twenty  
      423 three and twenty and four hundreds  
     3423 three and twenty and four hundreds and three thousands  
    23423 three and twenty and four hundreds and (three and twenty) thousands  
* from left to right, but from right to left for the two first digits  

   23 three and twenty  
  423 four hundreds and three and twenty  
23423 (three and twenty) thousands and four hundreds and three and twenty  

Although this is about how different languages read their texts, numbers might be written in all letters (cf. money an payment documents, checks etc.) and this is worth to mention.

Numerals do not always appear alone, and could come with other characters like financial symbols, fraction sign,  decimals and/or thousands signs. A particular attention is needed here. Firstly, numbers have a weak directionality with regards to Bidi algorithm and secondly, the placement of the accompanying signs and symbols is dependent on regions.

> Other topics to talk about: keyboards layout WRT regions, which digits are used by default in different OS/Applications ...

