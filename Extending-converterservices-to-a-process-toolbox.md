# Scenarios of Use
* Synchronous web API (Sparkjava)
* Asynchonous web API (web socket)?
* Use as library module in Java application
* Module in BaseX XQuery web app -> public static methods and constructors
* Command line tool with process description file as parameter

# Data Delivery
* direct
1. as parameters/return value
2. as request/response body (web)
* indirect
1. local path
2. remote path -> FTP
3. API request initiated by _converterservices_

Depending on scenario different demands have to be met for clean-up of temporary data after the process.

# Concurrent conditions
* Logging

# Components
* Validation

Relax NG/XML Schema/Schematron?

* Converter
1. Saxon (XSLT)
2. FOP (XSL-FO)
3. Json (org.json)
4. DITA-OT?
5. POI (Excel, spreadsheets)
6. Pandoc?
7. ghostscript?
8. pdf2svg?
9. ImageMagick

* File/IO tools
1. Exif
2. pdfbox (PDF split/merge)
3. ZIP
4. FTP
5. HttpWrapper

* Logging/Reporting
1. log4j
2. emailwrapper

# Process Chaining
* Fluent API
* XML definition