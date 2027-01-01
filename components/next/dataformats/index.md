# Data Formats Index

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Index of Camel data formats.

# Data Formats

Below is the list of data formats that are provided by Apache Camel.

Number of Data Formats: 59 in 53 JAR artifacts (0 deprecated)

  
| Data Format | Description | Status |
| --- | --- | --- |
| [ASN.1 File](asn1-dataformat.md) `camel-asn1` | Encode and decode data structures using Abstract Syntax Notation One (ASN.1) (File, Binary) | Stable, since 2.20 |
| [Avro](avro-dataformat.md) `camel-avro` | Serialize and deserialize messages using Apache Avro binary data format (Binary) | Stable, since 2.14 |
| [Avro Jackson 2](avroJackson2-dataformat.md) `camel-jackson-avro` | Marshal POJOs to Avro and back using Jackson. (Binary) | Stable, since 3.10 |
| [Avro Jackson 3](avroJackson3-dataformat.md) `camel-jackson3-avro` | Marshal POJOs to Avro and back using Jackson. (Binary) | Stable, since 4.19 |
| [Barcode](barcode-dataformat.md) `camel-barcode` | Transform strings to various 1D/2D barcode bitmap formats and back (Image) | Stable, since 2.14 |
| [Base64](base64-dataformat.md) `camel-base64` | Encode and decode data using Base64 (Encoding) | Stable, since 2.11 |
| [BeanIO](beanio-dataformat.md) `camel-beanio` | Marshal and unmarshal Java beans to and from flat files (such as CSV, delimited, or fixed length formats) (CSV) | Stable, since 2.10 |
| [Bindy](bindy-dataformat.md) `camel-bindy` | Marshal and unmarshal between POJOs and key-value pair (KVP) format using Camel Bindy (CSV) | Stable, since 2.0 |
| [CBOR](cbor-dataformat.md) `camel-cbor` | Unmarshal a CBOR payload to POJO and back (JSON, Binary) | Stable, since 3.0 |
| [Crypto (Java Cryptographic Extension)](crypto-dataformat.md) `camel-crypto` | Encrypt and decrypt messages using Java Cryptography Extension (JCE) (Security) | Stable, since 2.3 |
| [CSV](csv-dataformat.md) `camel-csv` | Handle CSV (Comma Separated Values) payloads (CSV) | Stable, since 1.3 |
| [DFDL](dfdl-dataformat.md) `camel-dfdl` | Transforms fixed format data such as EDI message from/to XML using a Data Format Description Language (DFDL) (XML, EDI) | Stable, since 4.11 |
| [FHIR JSon](fhirJson-dataformat.md) `camel-fhir` | Marshall and unmarshall FHIR objects to/from JSON (Health, JSON) | Stable, since 2.21 |
| [FHIR XML](fhirXml-dataformat.md) `camel-fhir` | Marshall and unmarshall FHIR objects to/from XML (Health, XML) | Stable, since 2.21 |
| [Flatpack](flatpack-dataformat.md) `camel-flatpack` | Marshal and unmarshal Java lists and maps to/from flat files (such as CSV, delimited, or fixed length formats) using Flatpack library (CSV) | Stable, since 2.1 |
| [Fory](fory-dataformat.md) `camel-fory` | Serialize and deserialize messages using Apache Fory (Binary) | Stable, since 4.9 |
| [Grok](grok-dataformat.md) `camel-grok` | Unmarshal unstructured data to objects using Logstash based Grok patterns (Monitoring) | Stable, since 3.0 |
| [Groovy JSon](groovyJson-dataformat.md) `camel-groovy` | Transform between JSon and java.util.Map or java.util.List objects (JSON) | Stable, since 4.19 |
| [Groovy XML](groovyXml-dataformat.md) `camel-groovy` | Transform between XML and Groovy Node (Map structure) objects (XML) | Stable, since 4.15 |
| [GZip Deflater](gzipDeflater-dataformat.md) `camel-zip-deflater` | Compress and decompress messages using java.util.zip.GZIP\*Stream (Compression) | Stable, since 2.0 |
| [HL7](hl7-dataformat.md) `camel-hl7` | Marshal and unmarshal HL7 (Health Care) model objects using the HL7 MLLP codec (Health) | Stable, since 2.0 |
| [iCal](ical-dataformat.md) `camel-ical` | Marshal and unmarshal iCal (\*.ics) documents to/from model objects (Calendar) | Stable, since 2.12 |
| [ISO-8583](iso8583-dataformat.md) `camel-iso8583` | Create, edit and read ISO-8583 messages (Finance) | Stable, since 4.14 |
| [Jackson XML 2](jacksonXml2-dataformat.md) `camel-jacksonxml` | Unmarshal an XML payloads to POJOs and back using XMLMapper extension of Jackson (XML) | Stable, since 2.16 |
| [Jackson XML 3](jacksonXml3-dataformat.md) `camel-jackson3xml` | Unmarshal an XML payloads to POJOs and back using XMLMapper extension of Jackson (XML) | Stable, since 4.19 |
| [JAXB](jaxb-dataformat.md) `camel-jaxb` | Unmarshal XML payloads to POJOs and back using JAXB2 XML marshalling standard (XML) | Stable, since 1.0 |
| [JSON Fastjson](fastjson-dataformat.md) `camel-fastjson` | Marshal POJOs to JSON and back using Fastjson (JSON) | Stable, since 2.20 |
| [JSON Gson](gson-dataformat.md) `camel-gson` | Marshal POJOs to JSON and back using Gson (JSON) | Stable, since 2.10 |
| [JSON Jackson 2](jackson2-dataformat.md) `camel-jackson` | Marshal POJOs to JSON and back using Jackson. (JSON) | Stable, since 2.0 |
| [JSON Jackson 3](jackson3-dataformat.md) `camel-jackson3` | Marshal POJOs to JSON and back using Jackson. (JSON) | Stable, since 4.19 |
| [JSON JSON-B](jsonb-dataformat.md) `camel-jsonb` | Marshal POJOs to JSON and back using JSON-B. (JSON) | Stable, since 3.7 |
| [JSonApi](jsonApi-dataformat.md) `camel-jsonapi` | Marshal and unmarshal JSON:API resources using JSONAPI-Converter library (JSON) | Stable, since 3.0 |
| [LZF Deflate Compression](lzf-dataformat.md) `camel-lzf` | Compress and decompress streams using LZF deflate algorithm (Compression) | Stable, since 2.17 |
| [MIME Multipart](mimeMultipart-dataformat.md) `camel-mail` | Marshal Camel messages with attachments into MIME-Multipart messages and back (Mail, Encoding) | Stable, since 2.17 |
| [OCSF](ocsf-dataformat.md) `camel-ocsf` | Marshal and unmarshal OCSF (Open Cybersecurity Schema Framework) security events to/from JSON (JSON, Security) | Stable, since 4.18 |
| [Parquet File](parquetAvro-dataformat.md) `camel-parquet-avro` | Parquet Avro serialization and de-serialization (File, Binary, Big Data) | Stable, since 4.0 |
| [PGP (Pretty Good Privacy Cryptographic)](pgp-dataformat.md) `camel-crypto-pgp` | Encrypt and decrypt messages using Java Cryptographic Extension (JCE) and PGP (Security) | Stable, since 2.9 |
| [PQC (Post-Quantum Cryptography)](pqc-dataformat.md) `camel-pqc` | Encrypt and decrypt messages using Post-Quantum Cryptography Key Encapsulation Mechanisms (KEM) (Security) | Stable, since 4.16 |
| [Protobuf](protobuf-dataformat.md) `camel-protobuf` | Serialize and deserialize Java objects using Google’s Protocol buffers (Binary) | Stable, since 2.2 |
| [Protobuf Jackson 2](protobufJackson2-dataformat.md) `camel-jackson-protobuf` | Marshal POJOs to Protobuf and back using Jackson. (Binary) | Stable, since 3.10 |
| [Protobuf Jackson 3](protobufJackson3-dataformat.md) `camel-jackson3-protobuf` | Marshal POJOs to Protobuf and back using Jackson. (Binary) | Stable, since 4.19 |
| [RSS](rss-dataformat.md) `camel-rss` | Transform from ROME SyndFeed Java Objects to XML and vice-versa (XML) | Stable, since 2.1 |
| [Smooks](smooks-dataformat.md) `camel-smooks` | Transform and bind XML as well as non-XML data, including EDI, CSV, JSON, and YAML using Smooks (EDI, XML, CSV, JSON) | Stable, since 4.9 |
| [SOAP](soap-dataformat.md) `camel-soap` | Marshal Java objects to SOAP messages and back (XML, Web Service) | Stable, since 2.3 |
| [SWIFT MT](swiftMt-dataformat.md) `camel-swift` | Encode and decode SWIFT MT messages (Finance) | Stable, since 3.20 |
| [SWIFT MX](swiftMx-dataformat.md) `camel-swift` | Encode and decode SWIFT MX messages (Finance, XML) | Stable, since 3.20 |
| [Syslog](syslog-dataformat.md) `camel-syslog` | Marshall SyslogMessages to RFC3164 and RFC5424 messages and back (Monitoring) | Stable, since 2.6 |
| [Tar File](tarFile-dataformat.md) `camel-tarfile` | Archive files into tarballs or extract files from tarballs (File, Compression) | Stable, since 2.16 |
| [Thrift](thrift-dataformat.md) `camel-thrift` | Serialize and deserialize messages using Apache Thrift binary data format (Binary) | Stable, since 2.20 |
| [TOON](toon-dataformat.md) `camel-toon` | Marshal JSON-compatible Java values to TOON (Token-Oriented Object Notation) and unmarshal TOON back to Java objects. (JSON, AI) | Preview, since 4.23 |
| [UBL](ubl-dataformat.md) `camel-ubl` | Marshal and unmarshal UBL 2.1 (Universal Business Language) documents. (XML) | Preview, since 4.23 |
| [uniVocity CSV](univocityCsv-dataformat.md) `camel-univocity-parsers` | Marshal and unmarshal Java objects from and to CSV (Comma Separated Values) using UniVocity Parsers (CSV) | Stable, since 2.15 |
| [uniVocity Fixed Length](univocityFixed-dataformat.md) `camel-univocity-parsers` | Marshal and unmarshal Java objects from and to fixed length records using UniVocity Parsers (CSV) | Stable, since 2.15 |
| [uniVocity TSV](univocityTsv-dataformat.md) `camel-univocity-parsers` | Marshal and unmarshal Java objects from and to TSV (Tab-Separated Values) records using UniVocity Parsers (CSV) | Stable, since 2.15 |
| [XML Security](xmlSecurity-dataformat.md) `camel-xmlsecurity` | Encrypt and decrypt XML payloads using Apache Santuario (Security, XML) | Stable, since 2.0 |
| [XSD JSON](xsdJson-dataformat.md) `camel-xsd-json` | Unmarshal XML to JSON and marshal JSON to XML, driven by an XML Schema (an XSD, or the types of a WSDL), which gives the types, arrays, order and namespaces. (XML, JSON) | Preview, since 4.24 |
| [YAML SnakeYAML](snakeYaml-dataformat.md) `camel-snakeyaml` | Marshal and unmarshal Java objects to and from YAML using SnakeYAML (YAML) | Stable, since 2.17 |
| [Zip Deflater](zipDeflater-dataformat.md) `camel-zip-deflater` | Compress and decompress streams using java.util.zip.Deflater and java.util.zip.Inflater (Compression) | Stable, since 2.12 |
| [Zip File](zipFile-dataformat.md) `camel-zipfile` | Compression and decompress streams using java.util.zip.Zip\*Stream (File, Compression) | Stable, since 2.11 |