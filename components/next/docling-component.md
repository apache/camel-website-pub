# Docling

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Docling component allows you to convert and process documents using [IBM’s Docling AI document parser](https://github.com/DS4SD/docling). Docling is a powerful Python library that can parse and convert various document formats including PDF, Word documents, PowerPoint presentations, and more into structured formats like Markdown, HTML, JSON, or plain text.

-   **Category**: Transformation, AI
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 4.15
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/docling.md), [Quarkus](../../camel-quarkus/next/reference/extensions/docling.md) (JVM and native)
-   **Secrets**: [`authenticationToken`](#_endpoint_query_option_authenticationToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run docling` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-docling</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-docling-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-docling</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-docling` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Prerequisites

This component supports two modes of operation:

1.  **CLI Mode (default)**: Requires Docling to be installed on your system via pip:
    
    ```bash
    pip install docling
    ```
    
2.  **API Mode**: Requires a running docling-serve instance. The component uses the official [docling-java](https://github.com/docling-project/docling-java) library for communication with docling-serve, providing robust API integration with native async support. You can run docling-serve using:
    
    ```bash
    # Install docling-serve
    pip install docling-serve
    
    # Run docling-serve
    docling-serve --host 0.0.0.0 --port 5001
    ```
    
    Or using Docker:
    
    ```bash
    docker run -p 5001:5001 ghcr.io/docling-project/docling-serve:latest
    ```
    

## URI format

```
docling:operation[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (90) | [Component Options](#_generated_component) (72) | [Message Headers](#_generated_headers) (39) | [Message Body](#_generated_body)

Where `operation` represents the document processing operation to perform.

### Supported Operations

The component supports the following operations:

 
| Operation | Description |
| --- | --- |
| `CONVERT_TO_MARKDOWN` | Convert document to Markdown format (default) |
| `CONVERT_TO_HTML` | Convert document to HTML format |
| `CONVERT_TO_JSON` | Convert document to JSON format. Returns a `DoclingDocument` object (`ai.docling.core.DoclingDocument`) in both API and CLI modes. |
| `EXTRACT_TEXT` | Extract plain text content from document |
| `EXTRACT_STRUCTURED_DATA` | Extract structured data with table structure recognition enabled by default. Returns a `DoclingDocument` object in both API and CLI modes. Additional enrichment features (code, formula, picture classification) can be enabled via configuration. |
| `EXTRACT_METADATA` | Extract document metadata (title, page count, document type, MIME type, file name and size) |
| `SUBMIT_ASYNC_CONVERSION` | Submit an async conversion and return task ID (docling-serve only). The result is in the format of the `outputFormat` option or of the `CamelDoclingOutputFormat` header; `doclang` is DocLang, the native format of Granite-Docling v2 |
| `CHECK_CONVERSION_STATUS` | Check the status of an async conversion task (docling-serve only) |
| `CHUNK_HYBRID` | Chunk document using HybridChunker — token-aware and structure-aware (docling-serve only) |
| `CHUNK_HIERARCHICAL` | Chunk document using HierarchicalChunker — structure-aware (docling-serve only) |

## Usage

### Input Types

The component accepts the following input types in the message body:

-   `String` - Document content. It is only read as a location when the endpoint opts in - see [Input Sources](#_input_sources) below
    
-   `byte[]` - Binary document content, written to a temporary file
    
-   `File` - File object
    
-   `InputStream` - Input stream containing document data, such as the stream body of an HTTP or FTP consumer, or the stream cache that stream caching makes of a stream. It is written to a temporary file as a `byte[]` is; a stream cache is reset afterwards, so the route can read it again.
    

A `byte[]` or `InputStream` body larger than `maxFileSize`, and a `File` larger than it, is rejected.

For the batch operations the body may also be a `List<String>` or `String[]` of file paths, a `List<File>` or `File[]`, or a single directory path `String`.

### Input Sources

A `String` body is ambiguous: it could be the document itself, a URL to fetch, or a path to read. By default the component treats it as the document, and the two location readings must be enabled explicitly:

  
| Option | Default | Effect when enabled |
| --- | --- | --- |
| `allowUrlSource` | `false` | A body starting with `http://` or `https://` is handed to Docling as a remote URL to fetch. |
| `allowFilePathSource` | `false` | A body starting with `/`, or containing `\`, is read from the local filesystem. This also covers the single directory-or-file `String` body accepted by the batch operations. |
| `inputBaseDirectory` | _(none)_ | When set, every local input path must resolve inside this directory once normalized. Applies to the `CamelDoclingInputFilePath` header, to file path bodies, and to the paths used by the batch operations. |
| `outputBaseDirectory` | _(none)_ | When set, the output directory passed to the docling CLI must resolve inside this directory once normalized. Applies to the `CamelDoclingOutputFilePath` header. When not set, that header must be a relative path. |

With both options left at their defaults, a body that is neither a URL nor a path is written to a temporary file and converted as document content, exactly as before.

The `CamelDoclingInputFilePath` header is an explicit "the document lives here" signal from the route, so it keeps working without `allowFilePathSource`. It is still subject to `inputBaseDirectory` when one is set. Typed bodies - `File`, `byte[]`, `InputStream`, and the explicit path collections used by the batch operations - are unambiguous and are likewise unaffected.

The `CamelDoclingOutputFilePath` header, which selects the CLI `--output` directory, is normalized lexically and then checked:

-   With `outputBaseDirectory` set, a relative value is resolved against that directory, and the result must stay inside it. An absolute value is accepted when it is inside the directory.
    
-   With `outputBaseDirectory` unset, the value must be a relative path that does not start with `../` once normalized, the same rule as for the custom arguments. It resolves against the CLI working directory. To use absolute output directories, set `outputBaseDirectory` to a directory that contains them.
    

The checks are lexical and do not resolve symbolic links (as with `inputBaseDirectory`).

```java
// the body is the document itself - no opt-in needed
from("direct:content")
    .to("docling:convert?operation=CONVERT_TO_MARKDOWN");

// the body is a path, confined to /var/docs
from("direct:paths")
    .to("docling:convert?operation=CONVERT_TO_MARKDOWN&allowFilePathSource=true&inputBaseDirectory=/var/docs");
```

### Output Behavior

The component behavior depends on the `contentInBody` configuration option:

-   When `contentInBody=true` (default: false): The converted content is placed in the exchange body and the output file is automatically deleted
    
-   When `contentInBody=false`: The file path to the generated output file is returned in the exchange body. When the `CamelDoclingOutputFilePath` header is set, the file is in that directory. Otherwise it is moved next to the input file. When the body is a String, byte\[\] or InputStream (temp input), the conversion fails: the output would be placed in the temp input directory, which is deleted when the exchange completes. Use `contentInBody=true` or set the `CamelDoclingOutputFilePath` header instead.
    

## Examples

### Basic document conversion to Markdown

**Java**

```java
from("file:///data/documents?include=.*\\.pdf")
    .to("docling:CONVERT_TO_MARKDOWN")
    .to("file:///data/output");
```

**YAML**

```yaml
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - to:
            uri: docling:CONVERT_TO_MARKDOWN
        - to:
            uri: file:///data/output
```

### Convert to HTML with content in body

**Java**

```java
from("file:///data/documents?include=.*\\.pdf")
    .to("docling:CONVERT_TO_HTML?contentInBody=true")
    .process(exchange -> {
        String htmlContent = exchange.getIn().getBody(String.class);
        // Process the HTML content
    });
```

**YAML**

```yaml
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - to:
            uri: docling:CONVERT_TO_HTML
            parameters:
              contentInBody: true
        - process:
            ref: "htmlProcessor"
```

### Extract structured data from documents

When using docling-serve API mode, `EXTRACT_STRUCTURED_DATA` returns a `DoclingDocument` object with table structure recognition enabled by default. In CLI mode, the JSON output is parsed into a `DoclingDocument`.

**Java**

```java
from("file:///data/documents?include=.*\\.pdf")
    .to("docling:EXTRACT_STRUCTURED_DATA?useDoclingServe=true&contentInBody=true")
    .process(exchange -> {
        DoclingDocument doc = exchange.getIn().getBody(DoclingDocument.class);

        // Access tables extracted from the document
        List<DoclingDocument.TableItem> tables = doc.getTables();
        for (DoclingDocument.TableItem table : tables) {
            DoclingDocument.TableData data = table.getData();
            log.info("Table: {}x{}", data.getNumRows(), data.getNumCols());
        }
    });
```

**YAML**

```yaml
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - to:
            uri: docling:EXTRACT_STRUCTURED_DATA
            parameters:
              useDoclingServe: true
              contentInBody: true
        - process:
            ref: "structuredDataProcessor"
```

### Convert with OCR disabled

In CLI mode, use `enableOCR=false`. In API mode, setting `enableOCR=false` sends `doOcr(false)` to the server. You can also use the `doOcr` property directly for API mode control.

**Java**

```java
// CLI mode
from("file:///data/documents?include=.*\\.pdf")
    .to("docling:CONVERT_TO_MARKDOWN?enableOCR=false")
    .to("file:///data/output");

// API mode
from("file:///data/documents?include=.*\\.pdf")
    .to("docling:CONVERT_TO_MARKDOWN?useDoclingServe=true&doOcr=false&contentInBody=true")
    .to("file:///data/output");
```

**YAML**

```yaml
# CLI mode
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - to:
            uri: docling:CONVERT_TO_MARKDOWN
            parameters:
              enableOCR: false
        - to:
            uri: file:///data/output

# API mode
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - to:
            uri: docling:CONVERT_TO_MARKDOWN
            parameters:
              useDoclingServe: true
              doOcr: false
              contentInBody: true
        - to:
            uri: file:///data/output
```

### OCR and page headers/footers

Docling recognizes page headers and footers (page numbers, copyright lines, running titles, footnotes, and similar content) during OCR, classifying them as page _furniture_ in docling’s `FURNITURE` content layer.

Docling’s Markdown, text and HTML exports include only the `BODY` layer by default, so header and footer text is omitted from the converted output even though the OCR engine read it correctly. When using `useDoclingServe=true`, the component cannot currently include the `FURNITURE` layer because docling-serve does not expose a content-layer selection option. This is tracked in [docling-serve#271](https://github.com/docling-project/docling-serve/issues/271).

### Using headers to control processing

**Java**

```java
from("file:///data/documents?include=.*\\.pdf")
    .setHeader("CamelDoclingOperation", constant(DoclingOperations.CONVERT_TO_HTML))
    .setHeader("CamelDoclingEnableOCR", constant(true))
    .setHeader("CamelDoclingOCRLanguage", constant("es"))
    .to("docling:CONVERT_TO_MARKDOWN")  // Operation will be overridden by header
    .to("file:///data/output");
```

**YAML**

```yaml
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - setHeader:
            name: "CamelDoclingOperation"
            expression:
              constant:
                expression: "CONVERT_TO_HTML"
        - setHeader:
            name: "CamelDoclingEnableOCR"
            expression:
              constant:
                expression: "true"
        - setHeader:
            name: "CamelDoclingOCRLanguage"
            expression:
              constant:
                expression: "es"
        - to:
            uri: docling:CONVERT_TO_MARKDOWN  # Operation will be overridden by header
        - to:
            uri: file:///data/output
```

### Processing with custom arguments

**Java**

```java
from("file:///data/documents?include=.*\\.pdf")
    .process(exchange -> {
        List<String> customArgs = Arrays.asList("--verbose", "--ocr-mode", "full_page");
        exchange.getIn().setHeader("CamelDoclingCustomArguments", customArgs);
    })
    .to("docling:CONVERT_TO_MARKDOWN")
    .to("file:///data/output");
```

**YAML**

```yaml
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - setHeader:
            name: "CamelDoclingCustomArguments"
            expression:
              method:
                ref: "customArgsBean"
                method: "createCustomArgs"
        - to:
            uri: docling:CONVERT_TO_MARKDOWN
        - to:
            uri: file:///data/output
```

### Custom argument validation

When passing custom CLI arguments via the `CamelDoclingCustomArguments` header, the component enforces an **allowlist** of recognized docling CLI flags. Only the following flags are permitted:

 
| Category | Allowed flags |
| --- | --- |
| Input/output format | `--from`, `--to` |
| Pipeline | `--pipeline`, `--vlm-model`, `--asr-model`, `--vlm-max-new-tokens`, `--doclang-tasks`, `--asr-language` |
| OCR | `--ocr`, `--no-ocr`, `--force-ocr`, `--no-force-ocr`, `--ocr-engine`, `--ocr-lang`, `--psm`, `--ocr-mode`, `--ocr-option`, `--replace-broken-text-layer`, `--no-replace-broken-text-layer` |
| Layout | `--layout-engine`, `--layout-option` |
| Tables | `--tables`, `--no-tables`, `--table-mode`, `--table-structure-engine`, `--table-structure-option` |
| PDF | `--pdf-backend`, `--pdf-password`, `--page-range`, `--parser-threads`, `--heading-hierarchy`, `--no-heading-hierarchy`, `--extract-form-fields`, `--no-extract-form-fields` |
| Enrichment | `--enrich-code`, `--no-enrich-code`, `--enrich-formula`, `--no-enrich-formula`, `--enrich-picture-classes`, `--no-enrich-picture-classes`, `--enrich-picture-description`, `--no-enrich-picture-description`, `--enrich-chart-extraction`, `--no-enrich-chart-extraction`, `--chart-extraction-preset` |
| Output formatting | `--image-export-mode`, `--show-layout`, `--no-show-layout` |
| Advanced | `--headers`, `--artifacts-path`, `--enable-remote-services`, `--no-enable-remote-services`, `--allow-external-plugins`, `--no-allow-external-plugins`, `--show-external-plugins`, `--no-show-external-plugins`, `--document-timeout`, `--device`, `--num-threads`, `--page-batch-size` |
| Debug | `--verbose`, `-v` / `-vv` / `-vvv`, `--quiet` / `-q`, `--debug-visualize-cells`, `--no-debug-visualize-cells`, `--debug-visualize-ocr`, `--no-debug-visualize-ocr`, `--debug-visualize-layout`, `--no-debug-visualize-layout`, `--debug-visualize-tables`, `--no-debug-visualize-tables` |
| Performance and error handling | `--abort-on-error`, `--no-abort-on-error`, `--fail-on`, `--profiling`, `--no-profiling`, `--save-profiling`, `--no-save-profiling` |
| Info | `--version`, `--help`, `--logo` |

docling deprecates `--force-ocr` and `--psm`, which stay allowed: use `--ocr-mode full_page` instead of `--force-ocr`, and `--ocr-option psm=N` instead of `--psm N` with the `tesseract` and `tesserocr` engines only (`--ocr-engine tesseract`). The other engines ignore `--psm`, but reject the `psm` option.

The `--output` (`-o`) and `--output-file` flags are **not permitted** because the output is managed by the producer. Use the `CamelDoclingOutputFilePath` header or endpoint configuration instead. That header must be a relative path, or, when `outputBaseDirectory` is set, a path inside that directory (see the security options above).

The `--trust-remote-code`, `--html-image-fetch`, `--html-image-headers` and `--html-image-headers-origin` flags are left out on purpose: the first runs the code of a model repository, and the others make docling fetch the images of an HTML document, with the given headers.

The value of `--ocr-option`, `--layout-option` and `--table-structure-option` must be an engine option in the `KEY=VALUE` form, such as `--ocr-option psm=6`, where `KEY` is the name of an option. docling reads the argument after these flags as their value, even when it starts with a dash, so these flags cannot be the last argument. The value is checked as follows:

-   The options that choose an executable, a remote endpoint or the headers sent to it are rejected: the keys that end in `_cmd`, such as `tesseract_cmd`, which chooses the executable that the Tesseract engine runs, the keys that contain `url` or `endpoint`, such as `url`, the remote endpoint of the KServe engines, and `headers`.
    
-   `VALUE` is a plain value, such as `fast`, `0.6` or `false`: a JSON string, list or object is rejected. For the OCR languages, which are a list, use the `ocrLanguage` option or the `CamelDoclingOCRLanguage` header.
    
-   `VALUE` follows the same path restrictions as the other arguments.
    

Additionally, the following are rejected:

-   **Shell metacharacters**: `;`, `|`, `` ` `` , `$()` — blocked as defense-in-depth even though ProcessBuilder does not interpret them.
    
-   **Absolute paths and path traversal**: absolute paths, paths that start with `/`, `\` or a drive such as `C:`, a `..` component, and paths that resolve to traversal after normalization.
    
-   **Unknown flags**: any flag not in the allowlist above.
    

### Extracting document metadata

**Java**

```java
from("file:///data/documents?include=.*\\.pdf")
    .to("docling:EXTRACT_METADATA")
    .process(exchange -> {
        DocumentMetadata metadata = exchange.getIn().getBody(DocumentMetadata.class);

        // Access metadata fields
        String title = metadata.getTitle();
        String documentType = metadata.getDocumentType();
        Integer pageCount = metadata.getPageCount();
        String format = metadata.getFormat();

        log.info("Document: {} ({}), Pages: {}, Format: {}",
            title, documentType, pageCount, format);

        // Metadata is also available in headers
        String titleFromHeader = exchange.getIn().getHeader("CamelDoclingMetadataTitle", String.class);
    });
```

**YAML**

```yaml
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - to:
            uri: docling:EXTRACT_METADATA
        - log:
            message: "Document: ${header.CamelDoclingMetadataTitle} (${header.CamelDoclingMetadataDocumentType})"
        - log:
            message: "Pages: ${header.CamelDoclingMetadataPageCount}"
        - process:
            ref: "metadataProcessor"
```

### Extract metadata with all fields

**Java**

```java
from("file:///data/documents?include=.*\\.pdf")
    .to("docling:EXTRACT_METADATA?includeRawMetadata=true")
    .process(exchange -> {
        DocumentMetadata metadata = exchange.getIn().getBody(DocumentMetadata.class);

        log.info("Page Count: {}", metadata.getPageCount());

        // Raw metadata from parser
        Map<String, Object> rawMetadata = metadata.getRawMetadata();
        log.info("Raw metadata: {}", rawMetadata);
    });
```

**YAML**

```yaml
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - to:
            uri: docling:EXTRACT_METADATA
            parameters:
              includeRawMetadata: true
        - process:
            ref: "fullMetadataProcessor"
```

### Route documents based on metadata

**Java**

```java
from("file:///data/documents?include=.*\\.pdf")
    .to("docling:EXTRACT_METADATA")
    .choice()
        .when(simple("${header.CamelDoclingMetadataPageCount} > 100"))
            .log("Large document with ${header.CamelDoclingMetadataPageCount} pages")
            .to("file:///data/large-docs")
        .when(simple("${header.CamelDoclingMetadataTitle} contains 'Invoice'"))
            .log("Invoice document")
            .to("file:///data/invoices")
        .otherwise()
            .to("file:///data/other-docs")
    .end();
```

**YAML**

```yaml
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - to:
            uri: docling:EXTRACT_METADATA
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.CamelDoclingMetadataPageCount} > 100"
                steps:
                  - log:
                      message: "Large document with ${header.CamelDoclingMetadataPageCount} pages"
                  - to:
                      uri: file:///data/large-docs
              - expression:
                  simple:
                    expression: "${header.CamelDoclingMetadataTitle} contains 'Invoice'"
                steps:
                  - log:
                      message: "Invoice document"
                  - to:
                      uri: file:///data/invoices
            otherwise:
              steps:
                - to:
                    uri: file:///data/other-docs
```

### Extract metadata without headers

**Java**

```java
from("file:///data/documents?include=.*\\.pdf")
    .to("docling:EXTRACT_METADATA?includeMetadataInHeaders=false")
    .process(exchange -> {
        DocumentMetadata metadata = exchange.getIn().getBody(DocumentMetadata.class);

        // All metadata is in the body object only
        // Headers are not populated with metadata fields
        log.info("Metadata: {}", metadata);
    });
```

**YAML**

```yaml
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - to:
            uri: docling:EXTRACT_METADATA
            parameters:
              includeMetadataInHeaders: false
        - process:
            ref: "metadataBodyProcessor"
```

### Content in body vs file path output

**Java**

```java
// Get content directly in body (file is automatically deleted)
from("file:///data/documents?include=.*\\.pdf")
    .to("docling:CONVERT_TO_MARKDOWN?contentInBody=true")
    .process(exchange -> {
        String markdownContent = exchange.getIn().getBody(String.class);
        log.info("Converted content: {}", markdownContent);
    });

// Get file path (file is preserved)
from("file:///data/documents?include=.*\\.pdf")
    .to("docling:CONVERT_TO_MARKDOWN?contentInBody=false")
    .process(exchange -> {
        String outputFilePath = exchange.getIn().getBody(String.class);
        log.info("Output file saved at: {}", outputFilePath);
    });
```

**YAML**

```yaml
# Get content directly in body (file is automatically deleted)
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - to:
            uri: docling:CONVERT_TO_MARKDOWN
            parameters:
              contentInBody: true
        - process:
            ref: "contentProcessor"

# Get file path (file is preserved)
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - to:
            uri: docling:CONVERT_TO_MARKDOWN
            parameters:
              contentInBody: false
        - process:
            ref: "filePathProcessor"
```

### Processor Bean Examples

When using YAML DSL, the processor references used in the examples above would be implemented as Spring beans:

_Java-only: Spring bean Processor implementation_

```java
@Component("htmlProcessor")
public class HtmlProcessor implements Processor {
    @Override
    public void process(Exchange exchange) throws Exception {
        String htmlContent = exchange.getIn().getBody(String.class);
        // Process the HTML content
        log.info("Processing HTML content of length: {}", htmlContent.length());
    }
}

@Component("structuredDataProcessor")
public class StructuredDataProcessor implements Processor {
    private static final Logger log = LoggerFactory.getLogger(StructuredDataProcessor.class);

    @Override
    public void process(Exchange exchange) throws Exception {
        DoclingDocument doc = exchange.getIn().getBody(DoclingDocument.class);
        log.info("Document schema: {}, tables: {}", doc.getSchemaName(), doc.getTables().size());
    }
}

@Component("contentProcessor")
public class ContentProcessor implements Processor {
    private static final Logger log = LoggerFactory.getLogger(ContentProcessor.class);

    @Override
    public void process(Exchange exchange) throws Exception {
        String markdownContent = exchange.getIn().getBody(String.class);
        log.info("Converted content: {}", markdownContent);
    }
}

@Component("filePathProcessor")
public class FilePathProcessor implements Processor {
    private static final Logger log = LoggerFactory.getLogger(FilePathProcessor.class);

    @Override
    public void process(Exchange exchange) throws Exception {
        String outputFilePath = exchange.getIn().getBody(String.class);
        log.info("Output file saved at: {}", outputFilePath);
    }
}

@Component("customArgsBean")
public class CustomArgsBean {
    public List<String> createCustomArgs() {
        return Arrays.asList("--verbose", "--ocr-mode", "full_page");
    }
}
```

## Document Chunking

The component supports document chunking via docling-serve, which splits documents into semantically meaningful chunks suitable for RAG (Retrieval-Augmented Generation) pipelines, vector databases, and other NLP workflows. Unlike naive text splitting, docling chunking is structure-aware — it respects document headings, paragraphs, and tables — and the hybrid chunker is also token-aware, ensuring chunks fit within model token limits.

> **Note**
> Both chunking operations require `useDoclingServe=true`. The Docling CLI does not expose chunking as a command — chunking is only available through the docling-serve REST API.

`CHUNK_HYBRID` uses the HybridChunker, which is both structure-aware and token-aware. It respects document structure while ensuring each chunk stays within a configurable token limit. Best for RAG pipelines with embedding models that have fixed token windows. Configure it with the `chunkingTokenizer`, `chunkingMaxTokens`, and `chunkingMergePeers` options (see the endpoint options table above).

`CHUNK_HIERARCHICAL` uses the HierarchicalChunker, which is structure-aware only. It splits at document structure boundaries (sections, paragraphs) without enforcing token limits. Best when chunk size is less important than preserving complete structural units.

When `contentInBody=true`, the exchange body is set to a `List<Chunk>` (`ai.docling.serve.api.chunk.response.Chunk`), ready for use with Camel’s `.split(body())` EIP. Each `Chunk` object provides:

-   `text` — the chunk text content
    
-   `chunkIndex` — zero-based position in the document
    
-   `filename` — source document filename
    
-   `headings` — list of heading strings leading to this chunk
    
-   `pageNumbers` — list of page numbers this chunk spans
    
-   `captions` — list of captions (e.g., table or figure captions)
    
-   `numTokens` — token count (hybrid chunker only)
    

When `contentInBody=false`, the full `ChunkDocumentResponse` is returned.

docling-serve chunks only the documents that it converted completely. A document that it could not convert fails the exchange, and one that it converted only in part gives no chunks, with the `CamelDoclingDocumentStatus` header set to `partial_success` (see [Document status](#_document_status)).

### Basic Chunking

**Java**

```java
from("file:///data/documents?include=.*\\.pdf")
    .setHeader("CamelDoclingInputFilePath", simple("${file:absolute.path}"))
    .to("docling:CHUNK_HYBRID?" +
        "useDoclingServe=true&" +
        "contentInBody=true&" +
        "chunkingTokenizer=sentence-transformers/all-MiniLM-L6-v2&" +
        "chunkingMaxTokens=128&" +
        "chunkingMergePeers=true")
    .split(body())
        .log("Chunk ${body.chunkIndex}: ${body.text}")
    .end();
```

**YAML**

```yaml
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - setHeader:
            name: CamelDoclingInputFilePath
            expression:
              simple:
                expression: "${file:absolute.path}"
        - to:
            uri: docling:CHUNK_HYBRID
            parameters:
              useDoclingServe: true
              contentInBody: true
              chunkingTokenizer: "sentence-transformers/all-MiniLM-L6-v2"
              chunkingMaxTokens: 128
              chunkingMergePeers: true
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "Chunk ${body.chunkIndex}: ${body.text}"
```

### Chunking for RAG Pipelines

A common use case is to chunk documents, generate embeddings, and store them in a vector database. The `docling:chunk-texts` data type transformer turns the chunks into what an embeddings call takes, so that all the chunks of a document are embedded in one call, with their metadata:

-   the body becomes the `List<String>` of the texts of the chunks, in their order. The text of a chunk is its `text`, with the context of its headings, as docling-serve gives it;
    
-   the `CamelDoclingChunkMetadatas` header becomes a `List<String>` with the metadata of each chunk, a JSON object, in the same order.
    

The transformer takes the `List<Chunk>` of `contentInBody=true`, the `ChunkDocumentResponse` of `contentInBody=false`, or a single `Chunk`, which gives a `List` of one text. The metadata has the keys and the types of the `langchain4j-embeddings:docling-chunks` transformer, so that a document gets the same metadata whatever the path:

  
| Key | Type | Value |
| --- | --- | --- |
| `filename` | string | The file name of the source document. Left out when docling-serve gives none. |
| `chunk_index` | number | The zero-based position of the chunk in the document. |
| `page_numbers` | string | The pages of the chunk, a JSON array written as a string, such as `"[1,2]"`. Left out when there are none. |
| `headings` | string | The headings the chunk is under, a JSON array written as a string, such as `"[\"Report\",\"Intro\"]"`. Left out when there are none. |

A chunk without text fails, and so does a file name with a NUL character (U+0000), which PostgreSQL `jsonb` cannot store. No chunks give an empty `List` and an empty `CamelDoclingChunkMetadatas` header. Every docling operation removes the `CamelDoclingChunkMetadatas` header, so that it is not paired with the texts of another document.

The route below embeds the chunks of a document with the [OpenAI](openai-component.md) component, in requests of at most 256 texts (see the `maxEmbeddingInputsPerRequest` option), and stores them in one batch UPSERT of the [PGVector](pgvector-component.md) component, with the metadata of each chunk. The `pgvector:batch-embeddings` transformer turns the vectors and the texts into the message of the batch, and removes the `CamelPgVectorMetadatas` header, as OpenAI gives no metadata: the route sets it after the transformer, from the `CamelDoclingChunkMetadatas` header. The example needs the `baseUrl` of the embeddings server, a `DataSource` and a table with the dimensions of the vectors of the model (see the [PGVector](pgvector-component.md#_ingesting_the_chunks_of_a_document) page).

**Java**

```java
from("direct:ingest-pdf")
    .setHeader("CamelDoclingInputFilePath", header("pdfFilePath"))
    .to("docling:CHUNK_HYBRID?" +
        "useDoclingServe=true&" +
        "contentInBody=true&" +
        "chunkingTokenizer={{embedding.tokenizer}}&" +
        "chunkingMaxTokens={{embedding.max-tokens}}&" +
        "chunkingMergePeers=true")
    .transformDataType(new DataType("docling:chunk-texts"))
    // a document that docling-serve converted only in part gives no chunks, and embeddings need a text
    .filter(simple("${size()} > 0"))
        .to("openai:embeddings?embeddingModel={{embedding.model}}&maxEmbeddingInputsPerRequest=256")
        .transformDataType(new DataType("pgvector:batch-embeddings"))
        .setHeader("CamelPgVectorMetadatas", header("CamelDoclingChunkMetadatas"))
        .setHeader("CamelPgVectorAction", constant("UPSERT"))
        .to("pgvector:documents")
    .end();
```

**YAML**

```yaml
- route:
    id: ingest-pdf
    from:
      uri: direct:ingest-pdf
      steps:
        - setHeader:
            name: CamelDoclingInputFilePath
            expression:
              simple:
                expression: "${header.pdfFilePath}"
        - to:
            uri: docling:CHUNK_HYBRID
            parameters:
              useDoclingServe: true
              contentInBody: true
              chunkingTokenizer: "{{embedding.tokenizer}}"
              chunkingMaxTokens: "{{embedding.max-tokens}}"
              chunkingMergePeers: true
        - transformDataType:
            toType: "docling:chunk-texts"
        - filter:
            expression:
              simple:
                expression: "${size()} > 0"
            steps:
              - to:
                  uri: openai:embeddings
                  parameters:
                    embeddingModel: "{{embedding.model}}"
                    maxEmbeddingInputsPerRequest: 256
              - transformDataType:
                  toType: "pgvector:batch-embeddings"
              - setHeader:
                  name: CamelPgVectorMetadatas
                  expression:
                    simple:
                      expression: "${header.CamelDoclingChunkMetadatas}"
              - setHeader:
                  name: CamelPgVectorAction
                  expression:
                    constant:
                      expression: UPSERT
              - to:
                  uri: pgvector:documents
```

The filter skips a document without chunks, such as one that docling-serve converted only in part (see [Document status](#_document_status)), which the embeddings call would fail. Set `failOnPartialSuccess=true` to fail such a document instead; keep the filter for a document that docling-serve converted but that gives no chunks.

Apply the transformer to all the chunks that are embedded together, after any split of the `List`: a split, such as `${collate(100)}`, gives each part a copy of the headers, so the `CamelDoclingChunkMetadatas` header would hold the metadata of all the chunks, not of the chunks of the part. The `maxEmbeddingInputsPerRequest` option of OpenAI already sends a large `List` in several requests, and keeps the vectors in the order of the texts.

Each UPSERT stores new rows with new IDs: to ingest a document again, delete its rows before, or set the `CamelPgVectorRecordIds` header to IDs that the route computes again (see [Ingesting the chunks of a document](pgvector-component.md#_ingesting_the_chunks_of_a_document)).

To store the chunks with LangChain4j or Spring AI, map them with the `langchain4j-embeddings:docling-chunks` data type transformer to LangChain4j ``TextSegment`s (see [LangChain4j Embeddings](langchain4j-embeddings-component.md#_docling_chunks)), or with `spring-ai-vector-store:docling-chunks`` to Spring AI \`Document\`s (see [Spring AI Vector Store](spring-ai-vector-store-component.md#_add_docling_chunks)). Both pages have an ingest route and the metadata keys.

### Hierarchical Chunking

Use hierarchical chunking when you want to preserve complete structural units without token limits:

**Java**

```java
from("file:///data/documents?include=.*\\.pdf")
    .setHeader("CamelDoclingInputFilePath", simple("${file:absolute.path}"))
    .to("docling:CHUNK_HIERARCHICAL?" +
        "useDoclingServe=true&" +
        "contentInBody=true")
    .split(body())
        .log("Section [${body.headings}] page ${body.pageNumbers}: ${body.text}")
    .end();
```

**YAML**

```yaml
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - setHeader:
            name: CamelDoclingInputFilePath
            expression:
              simple:
                expression: "${file:absolute.path}"
        - to:
            uri: docling:CHUNK_HIERARCHICAL
            parameters:
              useDoclingServe: true
              contentInBody: true
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "Section [${body.headings}] page ${body.pageNumbers}: ${body.text}"
```

## Advanced Processing Options (API Mode)

When using docling-serve API mode (`useDoclingServe=true`), the component exposes advanced processing options that control how the server processes documents. These options are passed directly to the docling-serve API and provide fine-grained control over OCR, table recognition, enrichment features, and output formatting.

### OCR Options

  
| Parameter | Default | Description |
| --- | --- | --- |
| `doOcr` | _not set_ | Enable OCR processing in docling-serve API mode. When not set, OCR is turned on if `ocrLanguage` is set, and otherwise the server uses its own defaults. Set `enableOCR` to `false` to explicitly disable OCR. |
| `ocrLanguage` | _not set_ | Language for OCR. When set, it is sent as `ocr_lang` with `do_ocr=true`, unless `enableOCR` or `doOcr` is `false`. When not set, the server uses its own default languages. |
| `forceOcr` | _not set_ | Force OCR processing even for digital documents (documents with selectable text). |
| `ocrPreset` | _not set_ | OCR preset, sent as `ocr_preset`: an OCR engine such as `auto`, `easyocr`, `rapidocr`, `tesserocr`, `tesseract` or `ocrmac`, or a custom OCR preset of the server (docling-serve 1.37.0 or later). Unlike the other presets, there is no built-in `default` preset: docling-serve rejects `default` unless a custom OCR preset has that name. It wins over `ocrEngine` when both are set. |
| `ocrEngine` | _not set_ | **Deprecated**: use `ocrPreset`, with the engine in lower case. OCR engine to use, sent as `ocr_engine`, which docling-serve deprecates. Supported values: `AUTO`, `EASYOCR`, `OCRMAC`, `RAPIDOCR`, `TESSEROCR`, `TESSERACT`. |
> **Note**
> In API mode, use `doOcr` to explicitly control OCR behavior. When `doOcr` is not set, a configured `ocrLanguage` turns OCR on, the same way as the `CamelDoclingOCRLanguage` header; otherwise the server uses its own defaults. Setting `enableOCR=false` will send `doOcr(false)` to the server to disable OCR. In CLI mode, `ocrLanguage` defaults to `en` when it is not set.

### Table and Structure Options

  
| Parameter | Default | Description |
| --- | --- | --- |
| `doTableStructure` | _not set_ | Enable table structure recognition. Automatically enabled for `EXTRACT_STRUCTURED_DATA` operations. |
| `tableMode` | _not set_ | Table structure recognition mode. Supported values: `ACCURATE`, `FAST`. |
| `tableCellMatching` | _not set_ | Enable table cell matching post-processing for better cell boundary detection. |
| `tableStructurePreset` | _not set_ | Preset of the table structure model, such as `tableformer_v1_accurate`, `tableformer_v1_fast`, `tableformer_v2` or `default`. When it is set, docling-serve ignores `tableMode` and `tableCellMatching`. |
| `layoutPreset` | _not set_ | Preset of the layout model: `default`, or another preset that the server allows. |
| `doPdfHeadingHierarchy` | `false` | Infer the levels of the section headers of PDF and image documents from the bookmarks, the numbering and the font style of the headings, with the default settings of the server. Otherwise every heading has level 1. Standard pipeline only. |

### Enrichment Options

  
| Parameter | Default | Description |
| --- | --- | --- |
| `doCodeEnrichment` | _not set_ | Enable code enrichment in document processing. Identifies and annotates code blocks. |
| `doFormulaEnrichment` | _not set_ | Enable formula enrichment in document processing. Detects and processes mathematical formulas. |
| `codeFormulaPreset` | _not set_ | Preset of the model that recognizes code and formulas, with `doCodeEnrichment` or `doFormulaEnrichment`. |
| `doPictureClassification` | _not set_ | Enable picture classification (e.g., chart, photo, diagram). May require additional ML models on the server. |
| `pictureClassificationPreset` | _not set_ | Preset of the picture classification model, with `doPictureClassification`. |
| `doPictureDescription` | _not set_ | Enable picture description generation. May require a Vision Language Model (VLM) on the server. |
| `pictureDescriptionPreset` | _not set_ | Preset of the model that describes the pictures, with `doPictureDescription`, such as `smolvlm` or `granite_vision`. |
| `doChartExtraction` | _not set_ | Extract the data of the bar, pie and line charts. Requires a Vision Language Model (VLM) on the server. |
| `chartExtractionPreset` | _not set_ | Preset of the chart extraction model, with `doChartExtraction`, such as `granite_vision_v4`. |

The presets are sent to docling-serve as they are configured. docling-serve accepts only the presets that it allows, and `default` selects the preset that its administrator chose for the stage (except for `ocrPreset`). When a preset is not set, the server default applies.

### Pipeline and Output Options

  
| Parameter | Default | Description |
| --- | --- | --- |
| `pipeline` | _not set_ | Processing pipeline to use. Supported values: `ASR`, `STANDARD`, `VLM`. |
| `vlmPipelinePreset` | _not set_ | Preset of the VLM pipeline, sent as it is: `default` for the default preset of the server, or the ID of a preset such as `granite_docling_v2_500m` or `granite_docling_v2_2b`. See the note below. |
| `pdfBackend` | _not set_ | PDF parsing backend. Supported values: `DLPARSE_V1`, `DLPARSE_V2`, `DLPARSE_V4`, `PYPDFIUM2`. |
| `pageRange` | _not set_ | The pages to convert: `FIRST-LAST`, such as `2-5`, or a single page. The first page is `1`. |
| `includeImages` | _not set_ | Include images in the conversion output. |
| `includePageImages` | _not set_ | Include an image of each whole page in the output, independently of `includeImages`, which covers the pictures only. |
| `imageExportMode` | _not set_ | Image export mode for referenced images. Supported values: `EMBEDDED`, `PLACEHOLDER`, `REFERENCED`. |
| `imagesScale` | _not set_ | Scale factor for exported images (e.g., `2.0` for double resolution). |
| `mdPageBreakPlaceholder` | _not set_ | Placeholder string for page breaks in markdown output. |
| `mdCompactTables` | _not set_ | Write the Markdown tables without padding in the columns, which suits large tables and further processing. |
| `abortOnError` | _not set_ | Abort processing on error instead of continuing with partial results. |
| `documentTimeout` | _not set_ | Document processing timeout in seconds (server-side timeout). |
> **Note**
> With `pipeline=VLM` and no `vlmPipelinePreset`, docling-serve does not use its default VLM preset: it falls back to the legacy Granite-Docling model. Set `vlmPipelinePreset=default` to use the default preset of the server, which is Granite-Docling v2 (`granite_docling_v2_500m`) since docling-serve 1.41.0, or name a preset. docling-serve accepts the presets of docling that it allows (`allowed_vlm_presets`, all of them when it is not set) and the presets of its administrator. A custom VLM configuration, which this component does not send, also needs `allow_custom_vlm_config` on the server.

### Example: Advanced Processing Configuration

**Java**

```java
from("file:///data/documents?include=.*\\.pdf")
    .to("docling:EXTRACT_STRUCTURED_DATA?" +
        "useDoclingServe=true&" +
        "doOcr=true&" +
        "ocrPreset=tesseract&" +
        "doTableStructure=true&" +
        "tableMode=ACCURATE&" +
        "doCodeEnrichment=true&" +
        "pdfBackend=DLPARSE_V4&" +
        "processTimeout=120000&" +     // 2 minutes for complex PDFs
        "contentInBody=true")
    .process(exchange -> {
        DoclingDocument doc = exchange.getIn().getBody(DoclingDocument.class);
        // Process the structured document
    });
```

**YAML**

```yaml
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - to:
            uri: docling:EXTRACT_STRUCTURED_DATA
            parameters:
              useDoclingServe: true
              doOcr: true
              ocrPreset: "tesseract"
              doTableStructure: true
              tableMode: "ACCURATE"
              doCodeEnrichment: true
              pdfBackend: "DLPARSE_V4"
              processTimeout: 120000
              contentInBody: true
        - process:
            ref: "structuredDataProcessor"
```

## DoclingDocument Return Type

When using docling-serve API mode, the `CONVERT_TO_JSON` and `EXTRACT_STRUCTURED_DATA` operations return a `DoclingDocument` object (from the `ai.docling.core` package) instead of a raw JSON string. This object provides type-safe access to the document structure.

**Java**

```java
from("file:///data/documents?include=.*\\.pdf")
    .to("docling:CONVERT_TO_JSON?" +
        "useDoclingServe=true&" +
        "contentInBody=true")
    .process(exchange -> {
        DoclingDocument doc = exchange.getIn().getBody(DoclingDocument.class);

        // Access document structure
        String schemaName = doc.getSchemaName();

        // Access tables
        List<DoclingDocument.TableItem> tables = doc.getTables();
        for (DoclingDocument.TableItem table : tables) {
            DoclingDocument.TableData data = table.getData();
            int rows = data.getNumRows();
            int cols = data.getNumCols();
            log.info("Table: {}x{}", rows, cols);
        }

        // Access pictures
        List<DoclingDocument.PictureItem> pictures = doc.getPictures();
        log.info("Found {} pictures", pictures.size());
    });
```

**YAML**

```yaml
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - to:
            uri: docling:CONVERT_TO_JSON
            parameters:
              useDoclingServe: true
              contentInBody: true
        - process:
            ref: "doclingDocumentProcessor"
```

## Consuming asynchronous conversions

Instead of submitting a conversion with `SUBMIT_ASYNC_CONVERSION` and then polling `CHECK_CONVERSION_STATUS` by hand, a `docling:` consumer can emit each async conversion event-driven, as soon as it finishes:

```java
// submit conversions asynchronously; each returns a task id and runs in the background
from("direct:submit")
    .to("docling:convert?useDoclingServe=true&operation=SUBMIT_ASYNC_CONVERSION");

// the consumer emits one exchange per completed task; the path ("onComplete") is still the required operationId,
// but the consumer ignores the operation — it always drains the component's completed tasks
from("docling:onComplete?useDoclingServe=true&delay=5000")
    .to("mock:done");
```

The consumer scans the tasks submitted via `SUBMIT_ASYNC_CONVERSION` on the same component and emits one exchange as each task completes:

-   a successful conversion carries the converted content as the message body — extracted in the `outputFormat` the task was **submitted** with (the `CamelDoclingOutputFormat` header, or the submitting endpoint’s `outputFormat`), because docling-serve returns only the requested format — and the task id in the `CamelDoclingTaskId` header;
    
-   a failed conversion completes the exchange with the underlying exception, so the route’s `onException` machinery applies. A document that docling-serve could not convert fails the exchange with a `DoclingConversionException`, and one that it converted only in part carries its content and the document status headers (see [Document status](#_document_status)).
    

It is a scheduled polling consumer, so the poll interval and the other scheduler options (`delay`, `initialDelay`, `useFixedDelay`, …​) are configured on the endpoint as usual.

> **Note**
> The consumer drains the tasks of the **whole component**, whatever endpoint, path or options submitted them. Run at most one consumer per `docling` component — a second consumer competes for the same tasks, and each completed task is emitted by whichever consumer claims it first.
>
> Because the consumer removes each completed task from the shared registry, do not mix it with manual `CHECK_CONVERSION_STATUS` polling on the same component: once the consumer has claimed a task, a later status check for that id no longer finds it locally and falls back to the server, which does not know the local task id.
>
> Pending tasks live in an in-memory map on the component, visible only to the same `CamelContext`. They are not persisted — they are lost on restart, and stopping the context cancels any conversions still in flight.

## Error Handling

The component handles various error scenarios:

-   **File size limit exceeded**: Files larger than `maxFileSize` are rejected
    
-   **Process timeout**: Long-running conversions are terminated after `processTimeout` milliseconds
    
-   **Invalid file formats**: Unsupported file formats result in processing errors
    
-   **Docling not found**: Missing Docling installation causes startup failures (CLI mode)
    
-   **Connection errors**: When using docling-serve API mode, connection failures to the API endpoint will result in errors
    
-   **Authentication errors**: Invalid or missing authentication credentials will result in 401 Unauthorized errors from the docling-serve API
    
-   **Documents that docling-serve could not convert**: see [Document status](#_document_status)
    

### Document status

docling-serve answers with HTTP 200 also when it could not convert the document, and gives the status of the document and the errors in the response:

-   `success`: the content is returned. The `CamelDoclingDocumentStatus` header is not set.
    
-   `partial_success`: docling-serve converted only part of the document, for example because the `documentTimeout` ran out. The content that was converted is returned, and the `CamelDoclingDocumentStatus` header is set to `partial_success`. The errors that docling-serve reports, such as the reason, are in the `CamelDoclingDocumentErrors` header (a `List<String>`), which is not set when it reports none. With `failOnPartialSuccess=true`, such a document fails like a document that could not be converted.
    
-   `failure` or `skipped`: the exchange fails with a `DoclingConversionException`, whose message gives the errors of the server. Its `getDocumentStatus()` and `getDocumentErrors()` methods return them too, so a route can handle such a document apart from a failure to reach the server.
    

This applies to the docling-serve conversion, `EXTRACT_METADATA` and chunking operations, and to the consumer. The headers describe the document of the last docling operation: an operation removes those that an earlier one set. `CHECK_CONVERSION_STATUS` reports a task of `SUBMIT_ASYNC_CONVERSION` whose document could not be converted as a `FAILED` task, with the errors of the server in its error message. The batch operations count such a document as a failure, and give the status and the errors of each document in the `documentStatus` and `documentErrors` of its `BatchConversionResult`; with `batchFailOnFirstError=true`, the exception that stops the batch has the `DoclingConversionException` as its cause.

```java
from("direct:convert")
    .onException(DoclingConversionException.class)
        .handled(true)
        .log("docling-serve could not convert the document: ${exception.message}")
        .to("direct:not-converted")
    .end()
    .to("docling:convert?operation=CONVERT_TO_MARKDOWN&useDoclingServe=true&documentTimeout=120")
    .filter(header("CamelDoclingDocumentStatus").isEqualTo("partial_success"))
        .log("Only part of the document was converted: ${header.CamelDoclingDocumentErrors}")
    .end()
    .to("direct:converted");
```

## Performance Considerations

-   **Process Timeout**: The `processTimeout` setting (default: 30000ms / 30 seconds) controls both the CLI subprocess timeout and the HTTP read timeout for docling-serve API mode. For complex PDF documents that require OCR or enrichment processing, increase this value (e.g., `processTimeout=120000` for 2 minutes).
    
-   OCR processing significantly increases processing time for scanned documents.
    
-   Consider using `contentInBody=true` when using docling-serve API mode to get results directly in the body.
    
-   The `maxFileSize` setting helps prevent resource exhaustion.
    
-   **API Mode vs CLI Mode**: The docling-serve API mode typically offers better performance and resource utilization for high-volume document processing, as it maintains a persistent server instance.
    
-   **Async Mode**: For large documents or high-volume processing, enable `useAsyncMode=true` to prevent blocking the Camel thread pool. The component will poll the docling-serve API for completion status while freeing up processing threads.
    
-   **Async Configuration**: Adjust `asyncPollInterval` (default 2000ms) and `asyncTimeout` (default 300000ms/5 minutes) based on your document size and processing requirements.
    
-   **Batch Processing**: When processing multiple documents, async mode allows better parallelization as the docling-serve instance can process multiple documents concurrently while Camel polls for results.
    
-   **Enrichment Features**: Enabling advanced options like `doPictureClassification` or `doPictureDescription` may require additional ML models on the server and can increase processing time.
    

## Sub-Pages

For more details on specific features, see:

-   [Batch Processing](others/docling-batch-processing.md) - Batch operations, queue-based processing, error handling, and result splitting
    
-   [Asynchronous Processing](others/docling-async-processing.md) - Async mode, custom timeouts, polling patterns, and parallel processing
    
-   [Using Docling-Serve API](others/docling-serve.md) - Remote API usage, URL processing, and authentication methods
    

## HTTP Client Configuration

When using docling-serve API mode, the component uses the [docling-java](https://github.com/docling-project/docling-java) library which internally uses Java’s built-in `HttpClient`. The HTTP client is configured with sensible defaults and connection management is handled automatically by the library.

### Timeout Configuration

  
| Parameter | Default | Description |
| --- | --- | --- |
| `processTimeout` | 30000 | HTTP read timeout in milliseconds for synchronous API calls. Also used as the CLI subprocess timeout. Increase this for large or complex documents (e.g., 120000 for 2 minutes). |
| `asyncPollInterval` | 2000 | Poll interval in milliseconds when checking async task status. |
| `asyncTimeout` | 300000 | Maximum time to wait for async conversion completion in milliseconds (5 minutes). |
| `asyncTaskTtl` | 86400000 | Time-to-live for pending async conversion tasks in milliseconds (24 hours). Tasks older than this will be automatically evicted from memory to prevent leaks. A background cleanup task runs periodically to remove expired entries. |
> **Important**
> The default `processTimeout` of 30 seconds may not be sufficient for complex PDF documents, especially when OCR or enrichment options are enabled. For production use with PDF files, consider increasing `processTimeout` to at least 120000 (2 minutes).

### Configuration Examples

#### Long-Running Document Processing

For large documents that take a long time to process, increase the async timeout:

**Java**

```java
from("file:///data/large-documents?include=.*\\.pdf")
    .to("docling:CONVERT_TO_MARKDOWN?" +
        "useDoclingServe=true&" +
        "useAsyncMode=true&" +
        "asyncPollInterval=5000&" +      // Check every 5 seconds
        "asyncTimeout=600000&" +          // 10 minutes timeout
        "contentInBody=true")
    .to("file:///data/output");
```

**YAML**

```yaml
- route:
    from:
      uri: file:///data/large-documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - to:
            uri: docling:CONVERT_TO_MARKDOWN
            parameters:
              useDoclingServe: true
              useAsyncMode: true
              asyncPollInterval: 5000
              asyncTimeout: 600000
              contentInBody: true
        - to:
            uri: file:///data/output
```

### Best Practices

1.  **Use async mode for large documents**: Enable `useAsyncMode=true` for documents that may take longer to process. The docling-java library handles polling automatically.
    
2.  **Adjust poll interval appropriately**: For high-volume scenarios, increase `asyncPollInterval` to reduce polling overhead. For interactive use cases, a shorter interval provides faster feedback.
    
3.  **Set appropriate timeouts**: Adjust `asyncTimeout` based on your largest expected document size. The default 5 minutes is suitable for most documents.
    
4.  **Monitor with logging**: Use DEBUG level logging to monitor API calls and async task status.
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Docling endpoint is configured using URI syntax:

```
docling:operationId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operationId** (common) | **Required** The name of the operation, such as CONVERT\_TO\_MARKDOWN. When it is one of the operation values, it sets the operation unless the operation option is given; any other value is only a name. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **contentInBody** (common) | With the docling CLI, whether the message body is the content of the output file, which is then deleted. When false, the body is the path of the output file; when the CamelDoclingOutputFilePath header is set the file stays in that directory, otherwise it is moved next to the input file. When the body is a String, byte\[\] or InputStream (temp input), the conversion fails because the output would be placed in the temp input directory, which is deleted when the exchange completes. Use contentInBody=true or set the CamelDoclingOutputFilePath header instead. CONVERT\_TO\_JSON, EXTRACT\_STRUCTURED\_DATA and EXTRACT\_METADATA do not use it: they always read the JSON output and delete the file. With the chunking operations, whether the body is the List of chunks instead of the ChunkDocumentResponse. The other docling-serve operations always return the content. | false | boolean |
| **doclingServeUrl** (common) | Base URL of the docling-serve API, used with useDoclingServe. | [http://localhost:5001](http://localhost:5001) | String |
| **enableOCR** (common) | Whether to run OCR on the bitmap content of the documents, such as scanned pages. When false, the docling CLI gets --no-ocr and docling-serve gets do\_ocr=false. When true, the docling CLI runs OCR, and docling-serve uses doOcr, ocrLanguage or its own default. The CamelDoclingEnableOCR header overrides it per message. | true | boolean |
| **includeLayoutInfo** (common) | **Deprecated** Whether to pass --show-layout to the docling CLI, which draws the bounding boxes of the items on the page images. The docling CLI applies it only to the html\_split\_page output, which this component does not request. Not used with useDoclingServe. Deprecation note: No effect: the docling CLI draws the layout only for the html\_split\_page output, which this component does not request. | false | boolean |
| **ocrLanguage** (common) | Language code for OCR processing. With the docling CLI, en is used when it is not set. With docling-serve, setting it turns OCR on (do\_ocr=true) unless enableOCR or doOcr is false, and when it is not set the server uses its own default languages. |  | String |
| **operation** (common) | 
**Required** The operation to perform. The CamelDoclingOperation header overrides it per message.

Enum values:

-   CONVERT\_TO\_MARKDOWN
    
-   CONVERT\_TO\_HTML
    
-   CONVERT\_TO\_JSON
    
-   EXTRACT\_TEXT
    
-   EXTRACT\_STRUCTURED\_DATA
    
-   SUBMIT\_ASYNC\_CONVERSION
    
-   CHECK\_CONVERSION\_STATUS
    
-   BATCH\_CONVERT\_TO\_MARKDOWN
    
-   BATCH\_CONVERT\_TO\_HTML
    
-   BATCH\_CONVERT\_TO\_JSON
    
-   BATCH\_EXTRACT\_TEXT
    
-   BATCH\_EXTRACT\_STRUCTURED\_DATA
    
-   EXTRACT\_METADATA
    
-   CHUNK\_HYBRID
    
-   CHUNK\_HIERARCHICAL
    





 | CONVERT\_TO\_MARKDOWN | DoclingOperations |
| **outputFormat** (common) | Output format of the SUBMIT\_ASYNC\_CONVERSION operation; the other operations always use their own format. The html\_split\_page value is rejected, as docling-serve does not return the split pages; use html instead. doclang is DocLang, the native format of Granite-Docling v2. An unknown value, such as a typo, is rejected as well. | markdown | String |
| **useDoclingServe** (common) | Whether to call the docling-serve API at doclingServeUrl instead of running the docling CLI. The async, batch and chunking operations require it. | false | boolean |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **abortOnError** (advanced) | Whether docling-serve aborts the conversion on the first error. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **asyncPollInterval** (advanced) | Interval in milliseconds between the status polls of an async docling-serve task, with useAsyncMode and SUBMIT\_ASYNC\_CONVERSION. It must be greater than 0. | 2000 | long |
| **asyncTaskTtl** (advanced) | Time in milliseconds that a task of SUBMIT\_ASYNC\_CONVERSION is kept in memory. A task that is older is cancelled and removed, and can no longer be checked or consumed. Only the value of the component configuration is used. | 86400000 | long |
| **asyncTimeout** (advanced) | Maximum time in milliseconds for an async docling-serve task to complete, with useAsyncMode and SUBMIT\_ASYNC\_CONVERSION. A task that takes longer fails. It must be greater than 0. | 300000 | long |
| **chartExtractionPreset** (advanced) | The preset of the chart extraction model of docling-serve (chart\_extraction\_preset), with doChartExtraction, such as granite\_vision\_v4, or default for the default preset of the server. The server must allow the preset. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **codeFormulaPreset** (advanced) | The preset of the model of docling-serve that recognizes code and formulas (code\_formula\_preset), with doCodeEnrichment or doFormulaEnrichment: default for the default preset of the server, or another preset that the server allows. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **doChartExtraction** (advanced) | Whether docling-serve extracts the data of the bar, pie and line charts with a vision-language model (do\_chart\_extraction). When not set, the server default (false) applies. Used by the docling-serve conversions only. |  | Boolean |
| **doclingCommand** (advanced) | The docling CLI command to run: a name found on the PATH, or the path of the executable. Not used with useDoclingServe. |  | String |
| **doCodeEnrichment** (advanced) | Whether docling-serve runs the code enrichment model on the code blocks. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **documentTimeout** (advanced) | Timeout in seconds for docling-serve to process each document. When not set, the server default applies. Used by the docling-serve conversions only. |  | Long |
| **doFormulaEnrichment** (advanced) | Whether docling-serve recognizes the formulas and returns them as LaTeX. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doOcr** (advanced) | The do\_ocr value sent to docling-serve. When not set, false is sent if enableOCR is false, true if ocrLanguage is set, and otherwise nothing, so the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doPdfHeadingHierarchy** (advanced) | Whether docling-serve infers the levels of the section headers of PDF and image documents from the bookmarks, the numbering and the font style of the headings (do\_pdf\_heading\_hierarchy), with the default settings of the server. When false, every heading has level 1. Standard pipeline only. Used by the docling-serve conversions only. | false | boolean |
| **doPictureClassification** (advanced) | Whether docling-serve classifies the pictures of the documents. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doPictureDescription** (advanced) | Whether docling-serve describes the pictures of the documents with a vision-language model. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doTableStructure** (advanced) | Whether docling-serve extracts the structure of the tables. When not set, the server default applies, except EXTRACT\_STRUCTURED\_DATA and BATCH\_EXTRACT\_STRUCTURED\_DATA, which send true. Used by the docling-serve conversions only. |  | Boolean |
| **failOnPartialSuccess** (advanced) | Whether a document that docling-serve converted only in part (status partial\_success), for example because the documentTimeout ran out, fails like a document that it could not convert. When false, the content that was converted is returned, and the CamelDoclingDocumentStatus and CamelDoclingDocumentErrors headers tell that it is partial. docling-serve chunks only the documents that it converted completely, so the chunking operations return no chunks for such a document. Used with docling-serve by the conversion, chunking and batch operations, by CHECK\_CONVERSION\_STATUS and by the consumer. | false | boolean |
| **forceOcr** (advanced) | Whether docling-serve replaces the existing text of the documents with the text from OCR (force\_ocr). When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **imageExportMode** (advanced) | How docling-serve puts the images in the Markdown, HTML or JSON output: EMBEDDED, PLACEHOLDER or REFERENCED. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **imagesScale** (advanced) | Scale factor of the images that docling-serve exports. When not set, the server default applies. Used by the docling-serve conversions only. |  | Double |
| **includeImages** (advanced) | Whether docling-serve extracts the images of the documents. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **includePageImages** (advanced) | Whether docling-serve generates an image of each whole page and includes it in the output (include\_page\_images), independently of includeImages, which covers the pictures only. When not set, the server default (false) applies. Used by the docling-serve conversions only. |  | Boolean |
| **layoutPreset** (advanced) | The preset of the layout model of docling-serve (layout\_preset): default for the default preset of the server, or another preset that the server allows. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **mdCompactTables** (advanced) | Whether the tables of the Markdown output of docling-serve are compact, without padding in the columns (md\_compact\_tables), which suits large tables and further processing. When not set, the server default (false) applies. Used by the docling-serve conversions only. |  | Boolean |
| **mdPageBreakPlaceholder** (advanced) | Text that docling-serve puts between the pages of the Markdown output. Used by the docling-serve conversions only. |  | String |
| **ocrEngine** (advanced) | **Deprecated** The OCR engine of docling-serve (ocr\_engine). When not set, the server default applies. Used by the docling-serve conversions only. Deprecation note: docling-serve deprecates ocr\_engine in favour of ocr\_preset: use ocrPreset, with the engine in lower case, such as ocrPreset=tesseract. ocrPreset wins when both are set. The --ocr-engine flag of the docling CLI is not deprecated. |  | String |
| **ocrPreset** (advanced) | The OCR preset of docling-serve (ocr\_preset): an OCR engine such as auto, easyocr, rapidocr, tesserocr, tesseract or ocrmac, or a custom OCR preset of the server (docling-serve 1.37.0 or later). Unlike the other presets, there is no built-in default preset: docling-serve rejects default unless a custom OCR preset has that name. It replaces ocrEngine, and wins over it when both are set. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pageRange** (advanced) | The pages that docling-serve converts (page\_range): FIRST-LAST, such as 2-5, or a single page. The first page is 1. When not set, all the pages are converted. Used by the docling-serve conversions only. |  | String |
| **pdfBackend** (advanced) | The backend docling-serve uses to parse PDF files. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pictureClassificationPreset** (advanced) | The preset of the picture classification model of docling-serve (picture\_classification\_preset), with doPictureClassification: default for the default preset of the server, or another preset that the server allows. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pictureDescriptionPreset** (advanced) | The preset of the vision-language model that describes the pictures in docling-serve (picture\_description\_preset), with doPictureDescription, such as smolvlm or granite\_vision, or default for the default preset of the server. The server must allow the preset. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pipeline** (advanced) | The pipeline docling-serve uses to process the documents: STANDARD, VLM (vision-language model) or ASR (speech recognition for audio). When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **processTimeout** (advanced) | Timeout in milliseconds. With the docling CLI, the time to wait for the process to exit before it is killed. With docling-serve, the read timeout of each HTTP request, which also bounds a sync conversion; it must be greater than 0. | 30000 | long |
| **tableCellMatching** (advanced) | Whether docling-serve matches the predicted table cells back to the cells of the PDF. When false, the table structure model defines the text cells. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **tableMode** (advanced) | The mode of the TableFormer model that recognizes the table structure: ACCURATE or FAST. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **tableStructurePreset** (advanced) | The preset of the table structure model of docling-serve (table\_structure\_preset), such as tableformer\_v1\_accurate, tableformer\_v1\_fast, tableformer\_v2, or default for the default preset of the server. The server must allow the preset. When set, docling-serve ignores tableMode and tableCellMatching. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **useAsyncMode** (advanced) | Whether the conversions use the async API of docling-serve: the task is submitted, its status is polled every asyncPollInterval, and the producer waits for the result up to asyncTimeout. Applies to the conversion and batch operations, not to EXTRACT\_METADATA and the chunking operations. The CamelDoclingUseAsyncMode header overrides it per message. | false | boolean |
| **vlmPipelinePreset** (advanced) | The preset of the VLM pipeline of docling-serve (vlm\_pipeline\_preset), sent as it is: default for the default preset of the server (Granite-Docling v2 granite\_docling\_v2\_500m since docling-serve 1.41.0), or the ID of a preset such as granite\_docling\_v2\_2b. The server must allow the preset. When not set, docling-serve runs the VLM pipeline with the legacy Granite-Docling model, not with its default preset. Used by the docling-serve conversions only. |  | String |
| **workingDirectory** (advanced) | Working directory of the docling CLI process. When not set, the process runs in the working directory of the JVM. Not used with useDoclingServe. |  | String |
| **batchFailOnFirstError** (batch) | Whether the batch stops at the first failed document: the documents not started yet are skipped and the exchange fails. When false, all documents are converted and the failures are in the results. The CamelDoclingBatchFailOnFirstError header overrides it per message. | true | boolean |
| **batchParallelism** (batch) | Number of threads that convert the documents of a batch in parallel. The CamelDoclingBatchParallelism header overrides it per message. | 4 | int |
| **batchSize** (batch) | Number of documents to submit per sub-batch. Documents are partitioned into sub-batches of this size and each sub-batch is processed before starting the next one. Within each sub-batch, up to batchParallelism threads are used concurrently. This controls memory usage and back-pressure when processing large document sets. | 10 | int |
| **batchTimeout** (batch) | Maximum time in milliseconds for the whole batch, across all its sub-batches. When it is exceeded, the pending documents are cancelled and the exchange fails. The CamelDoclingBatchTimeout header overrides it per message. | 300000 | long |
| **splitBatchResults** (batch) | Whether the body of a batch operation is a List of BatchConversionResult, one per document, to use with the Split EIP, instead of a single BatchProcessingResults. The CamelDoclingBatchSplitResults header overrides it per message. | false | boolean |
| **chunkingIncludeRawText** (chunking) | Whether each chunk of the chunking operations also holds raw\_text, the text without the context of its headings, besides text. | false | Boolean |
| **chunkingMaxTokens** (chunking) | Maximum number of tokens per chunk of CHUNK\_HYBRID. When not set, the server takes it from the tokenizer. The CamelDoclingChunkingMaxTokens header overrides it per message. |  | Integer |
| **chunkingMergePeers** (chunking) | Whether CHUNK\_HYBRID merges undersized successive chunks that have the same headings. When not set, nothing is sent and the server default (true) applies. The CamelDoclingChunkingMergePeers header overrides it per message. | true | Boolean |
| **chunkingTokenizer** (chunking) | Hugging Face model whose tokenizer CHUNK\_HYBRID uses to count tokens. When not set, the server uses sentence-transformers/all-MiniLM-L6-v2. The CamelDoclingChunkingTokenizer header overrides it per message. |  | String |
| **chunkingUseMarkdownTables** (chunking) | Whether the chunking operations serialize the tables in Markdown instead of as triplets. | false | Boolean |
| **includeMetadataInHeaders** (metadata) | Whether EXTRACT\_METADATA also sets the extracted fields as CamelDoclingMetadata headers. | true | boolean |
| **includeRawMetadata** (metadata) | Whether EXTRACT\_METADATA also returns the whole Docling document as a Map, in the rawMetadata of the DocumentMetadata and, with includeMetadataInHeaders, in the CamelDoclingMetadataRaw header. | false | boolean |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds before the next poll. | 500 | long |
| **greedy** (scheduler) | If greedy is enabled, then the ScheduledPollConsumer will run immediately again, if the previous run polled 1 or more messages. | false | boolean |
| **healthCheckMaxPollDuration** (scheduler) | How long a poll may run before the health check of the consumer reports DOWN. The health check is otherwise based on the polls that are done, so it stays UP while a poll hangs, for example on a read without timeout from a connection that went silent. A poll includes routing the messages it polled, so set this above the longest poll you expect. The poll is not interrupted. The value is in millis (not affected by timeUnit). The default 0 turns this off. | 0 | long |
| **initialDelay** (scheduler) | Milliseconds before the first poll starts. | 1000 | long |
| **repeatCount** (scheduler) | Specifies a maximum limit of number of fires. So if you set it to 1, the scheduler will only fire once. If you set it to 5, it will only fire five times. A value of zero or negative means fire forever. | 0 | long |
| **runLoggingLevel** (scheduler) | 

The consumer logs a start/complete log line when it polls. This option allows you to configure the logging level for that.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | TRACE | LoggingLevel |
| **scheduledExecutorService** (scheduler) | Allows for configuring a custom/shared thread pool to use for the consumer. By default each consumer has its own single threaded thread pool. This option allows you to share a thread pool among multiple consumers. |  | ScheduledExecutorService |
| **scheduler** (scheduler) | The scheduler that fires the polls of the consumer: none (the default) uses the built-in scheduler of the consumer, spring or quartz uses the scheduler of camel-spring or camel-quartz, and a reference such as #myScheduler uses a custom org.apache.camel.spi.ScheduledPollConsumerScheduler from the registry. With a scheduler other than none, the options initialDelay, useFixedDelay, timeUnit and scheduledExecutorService may not be in use. | none | Object |
| **schedulerProperties** (scheduler) | To configure additional properties when using a custom scheduler or any of the Quartz, Spring based scheduler. This is a multi-value option with prefix: scheduler. |  | Map |
| **startScheduler** (scheduler) | Whether the scheduler should be auto started. | true | boolean |
| **timeUnit** (scheduler) | 

Time unit for initialDelay and delay options.

Enum values:

-   NANOSECONDS
    
-   MICROSECONDS
    
-   MILLISECONDS
    
-   SECONDS
    
-   MINUTES
    
-   HOURS
    
-   DAYS
    





 | MILLISECONDS | TimeUnit |
| **useFixedDelay** (scheduler) | Controls if fixed delay or fixed rate is used. See ScheduledExecutorService in JDK for details. | true | boolean |
| **allowFilePathSource** (security) | Whether a String message body that starts with / or contains \\ is interpreted as a local filesystem path to read. When disabled, such a body is rejected instead of being read. This does not affect the CamelDoclingInputFilePath header, nor File, byte\[\] or explicit path collection bodies used by the batch operations. | false | boolean |
| **allowUrlSource** (security) | Whether a String message body that starts with http:// or https:// is interpreted as a remote URL for Docling to fetch. When disabled, such a body is rejected instead of being fetched. This does not affect the CamelDoclingInputFilePath header, nor bodies of any other type. | false | boolean |
| **apiKeyHeader** (security) | **Deprecated** Header name for API key authentication. Deprecation note: Not used: the docling-serve client always sends the API key in the X-Api-Key header. | X-Api-Key | String |
| **authenticationScheme** (security) | 

How authenticationToken is sent to docling-serve: BEARER in the Authorization header, API\_KEY in the X-Api-Key header, or NONE to send no token.

Enum values:

-   NONE
    
-   BEARER
    
-   API\_KEY
    





 | NONE | AuthenticationScheme |
| **authenticationToken** (security) | The token sent to docling-serve: in the Authorization header as a Bearer token with authenticationScheme BEARER, or in the X-Api-Key header with API\_KEY. It is not sent with NONE. |  | String |
| **inputBaseDirectory** (security) | When set, every local input file path must resolve inside this directory once normalized. Applies to the CamelDoclingInputFilePath header, to file path message bodies, and to the paths used by the batch operations. When empty, no directory restriction is applied. |  | String |
| **maxFileSize** (security) | Maximum file size in bytes for processing. | 52428800 | long |
| **oauthProfile** (security) | OAuth profile name for obtaining an access token via the OAuth 2.0 Client Credentials grant. When set, the token is acquired from the configured identity provider for each request and sent to docling-serve in the Authorization header as a Bearer token, whatever authenticationScheme is. Requires camel-oauth on the classpath. |  | String |
| **outputBaseDirectory** (security) | When set, the output directory passed to the docling CLI must resolve inside this directory once normalized. Applies to the CamelDoclingOutputFilePath header. The check is lexical and does not resolve symbolic links, matching inputBaseDirectory. When empty, the header value must be a relative path that does not leave the working directory once normalized; set this option to use absolute output directories. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.docling.`

All 72 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (common) | The shared configuration of the endpoints: each endpoint starts from a copy of it. |  | DoclingConfiguration |
| **contentInBody** (common) | With the docling CLI, whether the message body is the content of the output file, which is then deleted. When false, the body is the path of the output file; when the CamelDoclingOutputFilePath header is set the file stays in that directory, otherwise it is moved next to the input file. When the body is a String, byte\[\] or InputStream (temp input), the conversion fails because the output would be placed in the temp input directory, which is deleted when the exchange completes. Use contentInBody=true or set the CamelDoclingOutputFilePath header instead. CONVERT\_TO\_JSON, EXTRACT\_STRUCTURED\_DATA and EXTRACT\_METADATA do not use it: they always read the JSON output and delete the file. With the chunking operations, whether the body is the List of chunks instead of the ChunkDocumentResponse. The other docling-serve operations always return the content. | false | boolean |
| **doclingServeUrl** (common) | Base URL of the docling-serve API, used with useDoclingServe. | [http://localhost:5001](http://localhost:5001) | String |
| **enableOCR** (common) | Whether to run OCR on the bitmap content of the documents, such as scanned pages. When false, the docling CLI gets --no-ocr and docling-serve gets do\_ocr=false. When true, the docling CLI runs OCR, and docling-serve uses doOcr, ocrLanguage or its own default. The CamelDoclingEnableOCR header overrides it per message. | true | boolean |
| **includeLayoutInfo** (common) | **Deprecated** Whether to pass --show-layout to the docling CLI, which draws the bounding boxes of the items on the page images. The docling CLI applies it only to the html\_split\_page output, which this component does not request. Not used with useDoclingServe. Deprecation note: No effect: the docling CLI draws the layout only for the html\_split\_page output, which this component does not request. | false | boolean |
| **ocrLanguage** (common) | Language code for OCR processing. With the docling CLI, en is used when it is not set. With docling-serve, setting it turns OCR on (do\_ocr=true) unless enableOCR or doOcr is false, and when it is not set the server uses its own default languages. |  | String |
| **operation** (common) | 
**Required** The operation to perform. The CamelDoclingOperation header overrides it per message.

Enum values:

-   CONVERT\_TO\_MARKDOWN
    
-   CONVERT\_TO\_HTML
    
-   CONVERT\_TO\_JSON
    
-   EXTRACT\_TEXT
    
-   EXTRACT\_STRUCTURED\_DATA
    
-   SUBMIT\_ASYNC\_CONVERSION
    
-   CHECK\_CONVERSION\_STATUS
    
-   BATCH\_CONVERT\_TO\_MARKDOWN
    
-   BATCH\_CONVERT\_TO\_HTML
    
-   BATCH\_CONVERT\_TO\_JSON
    
-   BATCH\_EXTRACT\_TEXT
    
-   BATCH\_EXTRACT\_STRUCTURED\_DATA
    
-   EXTRACT\_METADATA
    
-   CHUNK\_HYBRID
    
-   CHUNK\_HIERARCHICAL
    





 | CONVERT\_TO\_MARKDOWN | DoclingOperations |
| **outputFormat** (common) | Output format of the SUBMIT\_ASYNC\_CONVERSION operation; the other operations always use their own format. The html\_split\_page value is rejected, as docling-serve does not return the split pages; use html instead. doclang is DocLang, the native format of Granite-Docling v2. An unknown value, such as a typo, is rejected as well. | markdown | String |
| **useDoclingServe** (common) | Whether to call the docling-serve API at doclingServeUrl instead of running the docling CLI. The async, batch and chunking operations require it. | false | boolean |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **abortOnError** (advanced) | Whether docling-serve aborts the conversion on the first error. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **asyncPollInterval** (advanced) | Interval in milliseconds between the status polls of an async docling-serve task, with useAsyncMode and SUBMIT\_ASYNC\_CONVERSION. It must be greater than 0. | 2000 | long |
| **asyncTaskTtl** (advanced) | Time in milliseconds that a task of SUBMIT\_ASYNC\_CONVERSION is kept in memory. A task that is older is cancelled and removed, and can no longer be checked or consumed. Only the value of the component configuration is used. | 86400000 | long |
| **asyncTimeout** (advanced) | Maximum time in milliseconds for an async docling-serve task to complete, with useAsyncMode and SUBMIT\_ASYNC\_CONVERSION. A task that takes longer fails. It must be greater than 0. | 300000 | long |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **chartExtractionPreset** (advanced) | The preset of the chart extraction model of docling-serve (chart\_extraction\_preset), with doChartExtraction, such as granite\_vision\_v4, or default for the default preset of the server. The server must allow the preset. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **codeFormulaPreset** (advanced) | The preset of the model of docling-serve that recognizes code and formulas (code\_formula\_preset), with doCodeEnrichment or doFormulaEnrichment: default for the default preset of the server, or another preset that the server allows. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **doChartExtraction** (advanced) | Whether docling-serve extracts the data of the bar, pie and line charts with a vision-language model (do\_chart\_extraction). When not set, the server default (false) applies. Used by the docling-serve conversions only. |  | Boolean |
| **doclingCommand** (advanced) | The docling CLI command to run: a name found on the PATH, or the path of the executable. Not used with useDoclingServe. |  | String |
| **doCodeEnrichment** (advanced) | Whether docling-serve runs the code enrichment model on the code blocks. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **documentTimeout** (advanced) | Timeout in seconds for docling-serve to process each document. When not set, the server default applies. Used by the docling-serve conversions only. |  | Long |
| **doFormulaEnrichment** (advanced) | Whether docling-serve recognizes the formulas and returns them as LaTeX. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doOcr** (advanced) | The do\_ocr value sent to docling-serve. When not set, false is sent if enableOCR is false, true if ocrLanguage is set, and otherwise nothing, so the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doPdfHeadingHierarchy** (advanced) | Whether docling-serve infers the levels of the section headers of PDF and image documents from the bookmarks, the numbering and the font style of the headings (do\_pdf\_heading\_hierarchy), with the default settings of the server. When false, every heading has level 1. Standard pipeline only. Used by the docling-serve conversions only. | false | boolean |
| **doPictureClassification** (advanced) | Whether docling-serve classifies the pictures of the documents. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doPictureDescription** (advanced) | Whether docling-serve describes the pictures of the documents with a vision-language model. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doTableStructure** (advanced) | Whether docling-serve extracts the structure of the tables. When not set, the server default applies, except EXTRACT\_STRUCTURED\_DATA and BATCH\_EXTRACT\_STRUCTURED\_DATA, which send true. Used by the docling-serve conversions only. |  | Boolean |
| **failOnPartialSuccess** (advanced) | Whether a document that docling-serve converted only in part (status partial\_success), for example because the documentTimeout ran out, fails like a document that it could not convert. When false, the content that was converted is returned, and the CamelDoclingDocumentStatus and CamelDoclingDocumentErrors headers tell that it is partial. docling-serve chunks only the documents that it converted completely, so the chunking operations return no chunks for such a document. Used with docling-serve by the conversion, chunking and batch operations, by CHECK\_CONVERSION\_STATUS and by the consumer. | false | boolean |
| **forceOcr** (advanced) | Whether docling-serve replaces the existing text of the documents with the text from OCR (force\_ocr). When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **imageExportMode** (advanced) | How docling-serve puts the images in the Markdown, HTML or JSON output: EMBEDDED, PLACEHOLDER or REFERENCED. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **imagesScale** (advanced) | Scale factor of the images that docling-serve exports. When not set, the server default applies. Used by the docling-serve conversions only. |  | Double |
| **includeImages** (advanced) | Whether docling-serve extracts the images of the documents. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **includePageImages** (advanced) | Whether docling-serve generates an image of each whole page and includes it in the output (include\_page\_images), independently of includeImages, which covers the pictures only. When not set, the server default (false) applies. Used by the docling-serve conversions only. |  | Boolean |
| **layoutPreset** (advanced) | The preset of the layout model of docling-serve (layout\_preset): default for the default preset of the server, or another preset that the server allows. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **mdCompactTables** (advanced) | Whether the tables of the Markdown output of docling-serve are compact, without padding in the columns (md\_compact\_tables), which suits large tables and further processing. When not set, the server default (false) applies. Used by the docling-serve conversions only. |  | Boolean |
| **mdPageBreakPlaceholder** (advanced) | Text that docling-serve puts between the pages of the Markdown output. Used by the docling-serve conversions only. |  | String |
| **ocrEngine** (advanced) | **Deprecated** The OCR engine of docling-serve (ocr\_engine). When not set, the server default applies. Used by the docling-serve conversions only. Deprecation note: docling-serve deprecates ocr\_engine in favour of ocr\_preset: use ocrPreset, with the engine in lower case, such as ocrPreset=tesseract. ocrPreset wins when both are set. The --ocr-engine flag of the docling CLI is not deprecated. |  | String |
| **ocrPreset** (advanced) | The OCR preset of docling-serve (ocr\_preset): an OCR engine such as auto, easyocr, rapidocr, tesserocr, tesseract or ocrmac, or a custom OCR preset of the server (docling-serve 1.37.0 or later). Unlike the other presets, there is no built-in default preset: docling-serve rejects default unless a custom OCR preset has that name. It replaces ocrEngine, and wins over it when both are set. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pageRange** (advanced) | The pages that docling-serve converts (page\_range): FIRST-LAST, such as 2-5, or a single page. The first page is 1. When not set, all the pages are converted. Used by the docling-serve conversions only. |  | String |
| **pdfBackend** (advanced) | The backend docling-serve uses to parse PDF files. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pictureClassificationPreset** (advanced) | The preset of the picture classification model of docling-serve (picture\_classification\_preset), with doPictureClassification: default for the default preset of the server, or another preset that the server allows. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pictureDescriptionPreset** (advanced) | The preset of the vision-language model that describes the pictures in docling-serve (picture\_description\_preset), with doPictureDescription, such as smolvlm or granite\_vision, or default for the default preset of the server. The server must allow the preset. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pipeline** (advanced) | The pipeline docling-serve uses to process the documents: STANDARD, VLM (vision-language model) or ASR (speech recognition for audio). When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **processTimeout** (advanced) | Timeout in milliseconds. With the docling CLI, the time to wait for the process to exit before it is killed. With docling-serve, the read timeout of each HTTP request, which also bounds a sync conversion; it must be greater than 0. | 30000 | long |
| **tableCellMatching** (advanced) | Whether docling-serve matches the predicted table cells back to the cells of the PDF. When false, the table structure model defines the text cells. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **tableMode** (advanced) | The mode of the TableFormer model that recognizes the table structure: ACCURATE or FAST. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **tableStructurePreset** (advanced) | The preset of the table structure model of docling-serve (table\_structure\_preset), such as tableformer\_v1\_accurate, tableformer\_v1\_fast, tableformer\_v2, or default for the default preset of the server. The server must allow the preset. When set, docling-serve ignores tableMode and tableCellMatching. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **useAsyncMode** (advanced) | Whether the conversions use the async API of docling-serve: the task is submitted, its status is polled every asyncPollInterval, and the producer waits for the result up to asyncTimeout. Applies to the conversion and batch operations, not to EXTRACT\_METADATA and the chunking operations. The CamelDoclingUseAsyncMode header overrides it per message. | false | boolean |
| **vlmPipelinePreset** (advanced) | The preset of the VLM pipeline of docling-serve (vlm\_pipeline\_preset), sent as it is: default for the default preset of the server (Granite-Docling v2 granite\_docling\_v2\_500m since docling-serve 1.41.0), or the ID of a preset such as granite\_docling\_v2\_2b. The server must allow the preset. When not set, docling-serve runs the VLM pipeline with the legacy Granite-Docling model, not with its default preset. Used by the docling-serve conversions only. |  | String |
| **workingDirectory** (advanced) | Working directory of the docling CLI process. When not set, the process runs in the working directory of the JVM. Not used with useDoclingServe. |  | String |
| **batchFailOnFirstError** (batch) | Whether the batch stops at the first failed document: the documents not started yet are skipped and the exchange fails. When false, all documents are converted and the failures are in the results. The CamelDoclingBatchFailOnFirstError header overrides it per message. | true | boolean |
| **batchParallelism** (batch) | Number of threads that convert the documents of a batch in parallel. The CamelDoclingBatchParallelism header overrides it per message. | 4 | int |
| **batchSize** (batch) | Number of documents to submit per sub-batch. Documents are partitioned into sub-batches of this size and each sub-batch is processed before starting the next one. Within each sub-batch, up to batchParallelism threads are used concurrently. This controls memory usage and back-pressure when processing large document sets. | 10 | int |
| **batchTimeout** (batch) | Maximum time in milliseconds for the whole batch, across all its sub-batches. When it is exceeded, the pending documents are cancelled and the exchange fails. The CamelDoclingBatchTimeout header overrides it per message. | 300000 | long |
| **splitBatchResults** (batch) | Whether the body of a batch operation is a List of BatchConversionResult, one per document, to use with the Split EIP, instead of a single BatchProcessingResults. The CamelDoclingBatchSplitResults header overrides it per message. | false | boolean |
| **chunkingIncludeRawText** (chunking) | Whether each chunk of the chunking operations also holds raw\_text, the text without the context of its headings, besides text. | false | Boolean |
| **chunkingMaxTokens** (chunking) | Maximum number of tokens per chunk of CHUNK\_HYBRID. When not set, the server takes it from the tokenizer. The CamelDoclingChunkingMaxTokens header overrides it per message. |  | Integer |
| **chunkingMergePeers** (chunking) | Whether CHUNK\_HYBRID merges undersized successive chunks that have the same headings. When not set, nothing is sent and the server default (true) applies. The CamelDoclingChunkingMergePeers header overrides it per message. | true | Boolean |
| **chunkingTokenizer** (chunking) | Hugging Face model whose tokenizer CHUNK\_HYBRID uses to count tokens. When not set, the server uses sentence-transformers/all-MiniLM-L6-v2. The CamelDoclingChunkingTokenizer header overrides it per message. |  | String |
| **chunkingUseMarkdownTables** (chunking) | Whether the chunking operations serialize the tables in Markdown instead of as triplets. | false | Boolean |
| **includeMetadataInHeaders** (metadata) | Whether EXTRACT\_METADATA also sets the extracted fields as CamelDoclingMetadata headers. | true | boolean |
| **includeRawMetadata** (metadata) | Whether EXTRACT\_METADATA also returns the whole Docling document as a Map, in the rawMetadata of the DocumentMetadata and, with includeMetadataInHeaders, in the CamelDoclingMetadataRaw header. | false | boolean |
| **allowFilePathSource** (security) | Whether a String message body that starts with / or contains \\ is interpreted as a local filesystem path to read. When disabled, such a body is rejected instead of being read. This does not affect the CamelDoclingInputFilePath header, nor File, byte\[\] or explicit path collection bodies used by the batch operations. | false | boolean |
| **allowUrlSource** (security) | Whether a String message body that starts with http:// or https:// is interpreted as a remote URL for Docling to fetch. When disabled, such a body is rejected instead of being fetched. This does not affect the CamelDoclingInputFilePath header, nor bodies of any other type. | false | boolean |
| **apiKeyHeader** (security) | **Deprecated** Header name for API key authentication. Deprecation note: Not used: the docling-serve client always sends the API key in the X-Api-Key header. | X-Api-Key | String |
| **authenticationScheme** (security) | 

How authenticationToken is sent to docling-serve: BEARER in the Authorization header, API\_KEY in the X-Api-Key header, or NONE to send no token.

Enum values:

-   NONE
    
-   BEARER
    
-   API\_KEY
    





 | NONE | AuthenticationScheme |
| **authenticationToken** (security) | The token sent to docling-serve: in the Authorization header as a Bearer token with authenticationScheme BEARER, or in the X-Api-Key header with API\_KEY. It is not sent with NONE. |  | String |
| **inputBaseDirectory** (security) | When set, every local input file path must resolve inside this directory once normalized. Applies to the CamelDoclingInputFilePath header, to file path message bodies, and to the paths used by the batch operations. When empty, no directory restriction is applied. |  | String |
| **maxFileSize** (security) | Maximum file size in bytes for processing. | 52428800 | long |
| **oauthProfile** (security) | OAuth profile name for obtaining an access token via the OAuth 2.0 Client Credentials grant. When set, the token is acquired from the configured identity provider for each request and sent to docling-serve in the Authorization header as a Bearer token, whatever authenticationScheme is. Requires camel-oauth on the classpath. |  | String |
| **outputBaseDirectory** (security) | When set, the output directory passed to the docling CLI must resolve inside this directory once normalized. Applies to the CamelDoclingOutputFilePath header. The check is lexical and does not resolve symbolic links, matching inputBaseDirectory. When empty, the header value must be a relative path that does not leave the working directory once normalized; set this option to use absolute output directories. |  | String |

## Message Headers

The Docling component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelDoclingOperation** (common) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#OPERATION) | 
The operation to perform, overriding the operation option.

Enum values:

-   CONVERT\_TO\_MARKDOWN
    
-   CONVERT\_TO\_HTML
    
-   CONVERT\_TO\_JSON
    
-   EXTRACT\_TEXT
    
-   EXTRACT\_STRUCTURED\_DATA
    
-   SUBMIT\_ASYNC\_CONVERSION
    
-   CHECK\_CONVERSION\_STATUS
    
-   BATCH\_CONVERT\_TO\_MARKDOWN
    
-   BATCH\_CONVERT\_TO\_HTML
    
-   BATCH\_CONVERT\_TO\_JSON
    
-   BATCH\_EXTRACT\_TEXT
    
-   BATCH\_EXTRACT\_STRUCTURED\_DATA
    
-   EXTRACT\_METADATA
    
-   CHUNK\_HYBRID
    
-   CHUNK\_HIERARCHICAL
    





 |  | DoclingOperations |
| **CamelDoclingOutputFormat** (common) Constant: [`OUTPUT_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#OUTPUT_FORMAT) | The output format of SUBMIT\_ASYNC\_CONVERSION, overriding the outputFormat option. |  | String |
| **CamelDoclingInputFilePath** (common) Constant: [`INPUT_FILE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#INPUT_FILE_PATH) | The input file path of the document. When it is set, the message body is not read. |  | String |
| **CamelDoclingOutputFilePath** (common) Constant: [`OUTPUT_FILE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#OUTPUT_FILE_PATH) | The output directory for saving the CLI result. The docling CLI writes the converted file into this directory; with contentInBody=true the producer reads and deletes it, with contentInBody=false the body is the path of the file inside this directory. |  | String |
| **CamelDoclingProcessingOptions** (common) Constant: [`PROCESSING_OPTIONS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#PROCESSING_OPTIONS) | **Deprecated** Not used by the component. Deprecation note: Not used: configure the conversion on the endpoint, or per message with the CamelDoclingEnableOCR and CamelDoclingOCRLanguage headers. |  | Map |
| **CamelDoclingEnableOCR** (common) Constant: [`ENABLE_OCR`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#ENABLE_OCR) | Whether to run OCR on this message, overriding the enableOCR option. |  | Boolean |
| **CamelDoclingOCRLanguage** (common) Constant: [`OCR_LANGUAGE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#OCR_LANGUAGE) | The OCR language of this message, overriding the ocrLanguage option. With docling-serve, it also turns OCR on unless OCR is turned off. |  | String |
| **CamelDoclingCustomArguments** (common) Constant: [`CUSTOM_ARGUMENTS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#CUSTOM_ARGUMENTS) | Custom command line arguments to pass to the docling CLI. Not used with docling-serve. |  | List |
| **CamelDoclingUseAsyncMode** (common) Constant: [`USE_ASYNC_MODE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#USE_ASYNC_MODE) | Whether to use the async API of docling-serve for this message, overriding the useAsyncMode option. |  | Boolean |
| **CamelDoclingAsyncPollInterval** (common) Constant: [`ASYNC_POLL_INTERVAL`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#ASYNC_POLL_INTERVAL) | **Deprecated** Not used by the component: the asyncPollInterval option applies. Deprecation note: Not used: the asyncPollInterval option applies to every message, as the docling-serve client is created with it when the producer starts. |  | Long |
| **CamelDoclingAsyncTimeout** (common) Constant: [`ASYNC_TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#ASYNC_TIMEOUT) | **Deprecated** Not used by the component: the asyncTimeout option applies. Deprecation note: Not used: the asyncTimeout option applies to every message, as the docling-serve client is created with it when the producer starts. |  | Long |
| **CamelDoclingTaskId** (common) Constant: [`TASK_ID`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#TASK_ID) | The id of an async conversion task. SUBMIT\_ASYNC\_CONVERSION and the consumer set it, and CHECK\_CONVERSION\_STATUS reads it, or the message body when it is not set. |  | String |
| **CamelDoclingBatchSize** (common) Constant: [`BATCH_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_SIZE) | The number of documents per sub-batch of this message, overriding the batchSize option. |  | Integer |
| **CamelDoclingBatchParallelism** (common) Constant: [`BATCH_PARALLELISM`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_PARALLELISM) | The number of threads of the batch of this message, overriding the batchParallelism option. |  | Integer |
| **CamelDoclingBatchFailOnFirstError** (common) Constant: [`BATCH_FAIL_ON_FIRST_ERROR`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_FAIL_ON_FIRST_ERROR) | Whether the batch of this message stops at the first failed document, overriding the batchFailOnFirstError option. |  | Boolean |
| **CamelDoclingBatchTimeout** (common) Constant: [`BATCH_TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_TIMEOUT) | The timeout in milliseconds of the batch of this message, overriding the batchTimeout option. |  | Long |
| **CamelDoclingBatchTotalDocuments** (common) Constant: [`BATCH_TOTAL_DOCUMENTS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_TOTAL_DOCUMENTS) | Total number of documents in the batch. |  | Integer |
| **CamelDoclingBatchSuccessCount** (common) Constant: [`BATCH_SUCCESS_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_SUCCESS_COUNT) | Number of successfully processed documents in the batch. |  | Integer |
| **CamelDoclingBatchFailureCount** (common) Constant: [`BATCH_FAILURE_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_FAILURE_COUNT) | Number of failed documents in the batch. |  | Integer |
| **CamelDoclingBatchProcessingTime** (common) Constant: [`BATCH_PROCESSING_TIME`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_PROCESSING_TIME) | Total processing time for the batch in milliseconds. |  | Long |
| **CamelDoclingBatchSplitResults** (common) Constant: [`BATCH_SPLIT_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_SPLIT_RESULTS) | Whether the body of the batch of this message is a List of BatchConversionResult, overriding the splitBatchResults option. |  | Boolean |
| **CamelDoclingMetadataPageCount** (common) Constant: [`METADATA_PAGE_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_PAGE_COUNT) | Number of pages in the document. |  | Integer |
| **CamelDoclingMetadataTitle** (common) Constant: [`METADATA_TITLE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_TITLE) | The title of the document: its first text labelled as a title. |  | String |
| **CamelDoclingMetadataLanguage** (common) Constant: [`METADATA_LANGUAGE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_LANGUAGE) | **Deprecated** Not set by the component. Deprecation note: Not set: docling does not tell the language of a document. |  | String |
| **CamelDoclingMetadataDocumentType** (common) Constant: [`METADATA_DOCUMENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_DOCUMENT_TYPE) | The type of the document in upper case, such as PDF or DOCX: the extension of its file name, or else the subtype of its MIME type. |  | String |
| **CamelDoclingMetadataFormat** (common) Constant: [`METADATA_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_FORMAT) | The MIME type of the document. |  | String |
| **CamelDoclingMetadataFileSize** (common) Constant: [`METADATA_FILE_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_FILE_SIZE) | The size in bytes of the input file, when it is a local file. |  | Long |
| **CamelDoclingMetadataFileName** (common) Constant: [`METADATA_FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_FILE_NAME) | The name of the input file, when it is a local file. |  | String |
| **CamelDoclingMetadataRaw** (common) Constant: [`METADATA_RAW`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_RAW) | The whole Docling document as a Map, with the includeRawMetadata option. |  | Map |
| **CamelDoclingChunkingTokenizer** (common) Constant: [`CHUNKING_TOKENIZER`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#CHUNKING_TOKENIZER) | The tokenizer model of CHUNK\_HYBRID for this message, overriding the chunkingTokenizer option. |  | String |
| **CamelDoclingChunkingMaxTokens** (common) Constant: [`CHUNKING_MAX_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#CHUNKING_MAX_TOKENS) | The maximum number of tokens per chunk of CHUNK\_HYBRID for this message, overriding the chunkingMaxTokens option. |  | Integer |
| **CamelDoclingChunkingMergePeers** (common) Constant: [`CHUNKING_MERGE_PEERS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#CHUNKING_MERGE_PEERS) | Whether CHUNK\_HYBRID merges undersized peer chunks for this message, overriding the chunkingMergePeers option. |  | Boolean |
| **CamelDoclingTaskStatus** (common) Constant: [`TASK_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#TASK_STATUS) | Status of the async conversion task checked by CHECK\_CONVERSION\_STATUS: PENDING, IN\_PROGRESS, COMPLETED, FAILED or UNKNOWN. |  | String |
| **CamelDoclingTaskProgress** (common) Constant: [`TASK_PROGRESS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#TASK_PROGRESS) | Progress of the async conversion task, when the server reports one. |  | Integer |
| **CamelDoclingResult** (common) Constant: [`TASK_RESULT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#TASK_RESULT) | The converted document of a completed async conversion task. |  | String |
| **CamelDoclingErrorMessage** (common) Constant: [`TASK_ERROR_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#TASK_ERROR_MESSAGE) | The error message of a failed async conversion task. |  | String |
| **CamelDoclingDocumentStatus** (common) Constant: [`DOCUMENT_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#DOCUMENT_STATUS) | The status that docling-serve reports for the document, when it is not success: partial\_success when it converted only part of it, for example when the documentTimeout ran out. Set by the operations that convert or chunk a document with docling-serve, by CHECK\_CONVERSION\_STATUS for a completed task, and by the consumer. A document whose status is failure or skipped fails the exchange instead. The batch operations give the status of each document in its BatchConversionResult. |  | String |
| **CamelDoclingDocumentErrors** (common) Constant: [`DOCUMENT_ERRORS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#DOCUMENT_ERRORS) | The errors that docling-serve reports for the document, such as the reason why it converted only part of it. Set when the server reports errors. |  | List |
| **CamelDoclingChunkMetadatas** (common) Constant: [`CHUNK_METADATAS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#CHUNK_METADATAS) | The metadata of the chunks, set by the docling:chunk-texts transformer: one JSON object per text of the body, in the same order, with the filename (a string), chunk\_index (a number), page\_numbers and headings (JSON arrays written as strings) of the chunk, without the absent ones. Every docling operation removes it. |  | List |

## Message Body

The message body at each side of the Docling component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` | The document of an async conversion that completed (SUBMIT\_ASYNC\_CONVERSION on the same component), as text in the outputFormat it was submitted with: markdown by default, JSON text for json. The task id is in the CamelDoclingTaskId header, and a failed conversion goes to the error handler. |
| **Producer input** | `any` | 
The document: its content as text, bytes or a stream, or a File (the GenericFile of the file consumers too). A Path fails: convert it to bytes first. Text that looks like a URL or a path (it starts with http://, https:// or /, or has a backslash) is read as one only with allowUrlSource or allowFilePathSource, and fails otherwise. With the CamelDoclingInputFilePath header the body is not read. The batch operations take a List or an array of paths or files (a directory path with allowFilePathSource), and CHECK\_CONVERSION\_STATUS the task id, unless the CamelDoclingTaskId header gives it.

-   With `operation=BATCH_CONVERT_TO_MARKDOWN`: `list`
    
-   With `operation=BATCH_CONVERT_TO_HTML`: `list`
    
-   With `operation=BATCH_CONVERT_TO_JSON`: `list`
    
-   With `operation=BATCH_EXTRACT_TEXT`: `list`
    
-   With `operation=BATCH_EXTRACT_STRUCTURED_DATA`: `list`
    





 |
| **Producer output** | `text` | 

By the operation: text for the conversions to markdown, HTML and text, which with the docling CLI is the path of the output file unless contentInBody (useDoclingServe gives the content); the task id for SUBMIT\_ASYNC\_CONVERSION; a DoclingDocument for CONVERT\_TO\_JSON and EXTRACT\_STRUCTURED\_DATA; a BatchProcessingResults for the batch operations, a List of BatchConversionResult with splitBatchResults; and a ChunkDocumentResponse for the chunking, a List of Chunk with contentInBody.

-   With `operation=CONVERT_TO_JSON`: `pojo` (`ai.docling.core.DoclingDocument`)
    
-   With `operation=EXTRACT_STRUCTURED_DATA`: `pojo` (`ai.docling.core.DoclingDocument`)
    
-   With `operation=CHECK_CONVERSION_STATUS`: `pojo` (`org.apache.camel.component.docling.ConversionStatus`)
    
-   With `operation=EXTRACT_METADATA`: `pojo` (`org.apache.camel.component.docling.DocumentMetadata`)
    
-   With `operation=BATCH_CONVERT_TO_MARKDOWN`: `pojo` or `list`
    
-   With `operation=BATCH_CONVERT_TO_HTML`: `pojo` or `list`
    
-   With `operation=BATCH_CONVERT_TO_JSON`: `pojo` or `list`
    
-   With `operation=BATCH_EXTRACT_TEXT`: `pojo` or `list`
    
-   With `operation=BATCH_EXTRACT_STRUCTURED_DATA`: `pojo` or `list`
    
-   With `operation=CHUNK_HYBRID`: `pojo` or `list`
    
-   With `operation=CHUNK_HIERARCHICAL`: `pojo` or `list`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).