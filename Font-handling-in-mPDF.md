This is to brainstorm on how to improve font handling in mPDF

Related links
* [Support for Font Awesome and Glyphicons by default (and perhaps other icon fonts)](https://github.com/mpdf/mpdf/issues/49)

The mPDF font configuration needs to be more flexible so it
can take account of whichever fonts are available locally or via
@font-face. We might start this by creating configuration snippets for
popular fonts, which can be inserted into the mPDF configuration
automatically if the corresponding file names are present in the font path.

In general, mPDF should not bundle any fonts itself, as this makes
redistribution difficult (for example Debian or Ubuntu already ship some
of mPDF's fonts, but not others, and these distros don't want to ship
duplicates). It also means that the bundled fonts can get stale, which
is particularly an issue for icon fonts which are updated regularly with
new glyphs.

My suggestion would be to provide mPDF with scripts that can download
the required fonts at installation time, for example
https://packages.debian.org/jessie/fonts-font-awesome if your server
runs Debian. Most Western users do not need the CJK or Arabic fonts,
which are the biggest downloads.