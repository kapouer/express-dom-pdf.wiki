Fonts must be available to ghostscript
--------------------------------------

Typically on a debian server, the website fonts ttf files need to be copied in `.local/share/fonts/` for ghostscript to be able to find them.


alpha channel ghostscript woes
------------------------------

- Transparent png are not well supported by gs. Use flattened image instead.
- some css are known to **** up with gs: `filter:invert(100%);` on a svg image will switch the whole page into bitmap rendering

