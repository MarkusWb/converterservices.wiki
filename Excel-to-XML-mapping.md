**converterservices** provides a special way to map XLSX files to XML by providing a mapping definition between columns and XML elements. This export method is also supported by the [pipeline](https://github.com/MarkusWb/converterservices/wiki/Use-of-Pipeline-class-in-Java#step-types). For some use cases it might save you an additional XSLT step.

The function `ExcelUtils.excelSheetTransformString` expects a String with `newline`-separated _column header_-_element_ mappings. Each mapping in this definition itself has to be `tab`-separated. Additionally, the function requires the name of the sheet to be epxorted and the name of the root element of the resulting xml.

A file defining a mapping could contain the following lines:

<pre><code>Auftragsnummer	order/number
Belegnummer	order/receiptNumber
Datum	order/date
Vorkasse	order/advancePayment
Rechnungsanschrift E-Mail	order/billingAddress/email
</code></pre>
where the first parts denote the header cell entries in the Excel sheet.

With _orders_ provided as root element parameter, the export would be in the form

<pre><code>&lt;orders&gt;
	&lt;order&gt;
		&lt;number&gt;24605&lt;/number&gt;
		&lt;receiptNumber&gt;XX1824020&lt;/receiptNumber&gt;
		&lt;date&gt;6/27/18&lt;/date&gt;
		&lt;advancePayment&gt;FALSE&lt;/advancePayment&gt;
		&lt;billingAddress&gt;
			&lt;email&gt;zab@outlook.de&lt;/email&gt;
		&lt;/billingAddress&gt;
	&lt;/order&gt;
	&lt;order&gt;
		&lt;number&gt;AB18192298&lt;/number&gt;
		&lt;receiptNumber&gt;XX1824727&lt;/receiptNumber&gt;
		&lt;date&gt;6/29/18&lt;/date&gt;
		&lt;advancePayment&gt;TRUE&lt;/advancePayment&gt;
		&lt;billingAddress&gt;
			&lt;email&gt;xy@gmx.de&lt;/email&gt;
		&lt;/billingAddress&gt;
	&lt;/order&gt;
&lt;/orders&gt;
</code></pre>