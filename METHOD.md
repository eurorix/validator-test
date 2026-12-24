# Versions and commands

| Format | Checked with |
| --- | --- |
| XRechnung | [KoSIT validator](https://github.com/itplr-kosit/validator) 1.6.3 with the [XRechnung configuration](https://github.com/itplr-kosit/validator-configuration-xrechnung) of 31 August 2026 |
| Factur-X | [veraPDF](https://verapdf.org/) 1.30.4, profile 3b, and the [EN 16931 CII rules](https://github.com/ConnectingEurope/eInvoicing-EN16931) 1.3.17 on the XML inside |
| Peppol BIS | The EN 16931 UBL rules 1.3.17 and the [Peppol BIS Billing rules](https://github.com/OpenPEPPOL/peppol-bis-invoice-3) 3.1.0, compiled with SchXslt 1.10.1 |
| KSeF FA(3) | The schema of the Polish Ministry of Finance, with xmllint |
| FatturaPA | The Italian schema 1.2.4, with xmllint |

```sh
java -jar validator-standalone.jar -s scenarios.xml -r . files/*xrechnung*.xml
verapdf -f 3b files/*factur-x.pdf
pdfdetach -save 1 -o invoice.xml files/T-01__factur-x.pdf
java -cp validator-standalone.jar net.sf.saxon.Transform -s:invoice.xml -xsl:EN16931-CII-validation.xslt
java -cp validator-standalone.jar net.sf.saxon.Transform -s:files/T-10__peppol.xml -xsl:EN16931-UBL-validation.xslt
xmllint --noout --schema schemat.xsd files/T-13__ksef.xml
xmllint --noout --schema Schema_VFPR12_v1.2.4.xsd files/T-18__fatturapa.xml
```

A file passes the EN 16931 and Peppol rules when the report has no `failed-assert`.
