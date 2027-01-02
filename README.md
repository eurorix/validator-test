# Eurorix validator test

[Eurorix](https://eurorix.com) is a free e-invoice generator and converter for France, Germany, Belgium, Poland and Italy. One file at a time is free, with no account. Many files at once cost €9 a month, tax included. Payments are not open yet.

This repository holds the files from our own test of 24 December 2026, so that you can repeat it:

- 24 made-up invoices as JSON. The company names and tax numbers are invented.
- The 106 files the Eurorix converter wrote from them: XRechnung, Factur-X, Peppol BIS, KSeF FA(3) and FatturaPA.
- The versions of the official validators, and the commands we ran.

All 106 files passed. We made both the tool and the test, so run it yourself before you rely on it. The December invoices have no discounts, prepayments or credit notes, so this test does not cover those.

You may use the files however you like.
