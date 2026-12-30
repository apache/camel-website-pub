# XML Security Sign

**Since Camel 2.12**

**Only producer is supported**

With this Apache Camel component, you can generate and validate XML signatures as described in the W3C standard [XML Signature Syntax and Processing](http://www.w3.org/TR/xmldsig-core/) or as described in the successor [version 1.1](http://www.w3.org/TR/xmldsig-core1/). For XML Encryption support, please refer to the XML Security [Data Format](../../manual/data-format.md).

You can find an introduction to XML signature [here](http://www.oracle.com/technetwork/articles/javase/dig-signatures-141823.html). The implementation of the component is based on [JSR 105](http://docs.oracle.com/javase/6/docs/technotes/guides/security/xmldsig/overview.html), the Java API corresponding to the W3C standard and supports the Apache Santuario and the JDK provider for JSR 105. The implementation will first try to use the Apache Santuario provider; if it does not find the Santuario provider, it will use the JDK provider. Further, the implementation is DOM based.

We also provide support for **XAdES-BES/EPES** for the signer endpoint; see subsection "XAdES-BES/EPES for the Signer Endpoint".

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-xmlsecurity</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## Configuring Options

Camel components are configured on two separate levels:

-   component level
    
-   endpoint level
    

### Configuring Component Options

At the component level, you set general and shared configurations that are, then, inherited by the endpoints. It is the highest configuration level.

For example, a component may have security settings, credentials for authentication, urls for network connection and so forth.

Some components only have a few options, and others may have many. Because components typically have pre-configured defaults that are commonly used, then you may often only need to configure a few options on a component; or none at all.

You can configure components using:

-   the [Component DSL](../../manual/component-dsl.md).
    
-   in a configuration file (`application.properties`, `*.yaml` files, etc).
    
-   directly in the Java code.
    

### Configuring Endpoint Options

You usually spend more time setting up endpoints because they have many options. These options help you customize what you want the endpoint to do. The options are also categorized into whether the endpoint is used as a consumer (_from_), as a producer (_to_), or both.

Configuring endpoints is most often done directly in the endpoint URI as _path_ and _query_ parameters. You can also use the [Endpoint DSL](../../manual/Endpoint-dsl.md) and [DataFormat DSL](../../manual/dataformat-dsl.md) as a _type safe_ way of configuring endpoints and data formats in Java.

A good practice when configuring options is to use [Property Placeholders](../../manual/using-propertyplaceholder.md).

Property placeholders provide a few benefits:

-   They help prevent using hardcoded urls, port numbers, sensitive information, and other settings.
    
-   They allow externalizing the configuration from the code.
    
-   They help the code to become more flexible and reusable.
    

The following two sections list all the options, firstly for the component followed by the endpoint.

## Component Options

The XML Security Sign component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **addKeyInfoReference** (producer) | Whether to add a reference to the KeyInfo element to the SignedInfo element, so that the signature value also protects the KeyInfo element against changes. Only used when keyAccessor returns a KeyInfo with an Id; DefaultKeyAccessor does so when the keystore has a certificate chain for the alias. | true | Boolean |
| **baseUri** (producer) | The base URI that relative URIs of the references are resolved against, set on the XMLSignContext of the signer and the XMLValidateContext of the verifier (XMLCryptoContext.setBaseURI). |  | String |
| **canonicalizationMethod** (producer) | The canonicalization method of the SignedInfo element, which is canonicalized before the signature value is calculated. Create it with XmlSignatureHelper.getCanonicalizationMethod(algorithm) or getCanonicalizationMethod(algorithm, inclusiveNamespacePrefixes). The default is Canonical XML 1.0 ([http://www.w3.org/TR/2001/REC-xml-c14n-20010315](http://www.w3.org/TR/2001/REC-xml-c14n-20010315)). | [http://www.w3.org/TR/2001/REC-xml-c14n-20010315](http://www.w3.org/TR/2001/REC-xml-c14n-20010315) | AlgorithmMethod |
| **clearHeaders** (producer) | Whether to remove the CamelXmlSignature headers of this component from the message after signing or verifying. The CamelCharsetName header is kept. | true | Boolean |
| **contentObjectId** (producer) | The Id attribute of the Object element that holds the signed content of an enveloping signature, which the reference to the content points to. If not set, an Id made of an underscore and a random UUID is generated once and then used for all messages of the endpoint. Only used for an enveloping signature. |  | String |
| **contentReferenceType** (producer) | The Type attribute of the reference to the signed content, for example [http://www.w3.org/2000/09/xmldsig#Object](http://www.w3.org/2000/09/xmldsig#Object). If not set, the reference has no Type attribute. The CamelXmlSignatureContentReferenceType header replaces this option. |  | String |
| **contentReferenceUri** (producer) | The URI of the reference to the signed content of an enveloped signature. If not set, the URI is empty, which signs the whole document. A URI that points to an ID, such as #id, also requires schemaResourceUri, which declares the ID attributes. The CamelXmlSignatureContentReferenceUri header replaces this option. Not used for an enveloping or detached signature. |  | String |
| **cryptoContextProperties** (producer) | Properties that are set on the XMLSignContext of the signer and the XMLValidateContext of the verifier, see XMLCryptoContext.setProperty and the properties that the XML signature provider supports. The verifier sets javax.xml.crypto.dsig.cacheReference and org.jcp.xml.dsig.validateManifests to true itself; these properties are set after that, so a value given here replaces the value that the verifier sets for the same property. |  | Map |
| **digestAlgorithm** (producer) | The URI of the digest algorithm of the references, for example [http://www.w3.org/2001/04/xmlenc#sha512](http://www.w3.org/2001/04/xmlenc#sha512). If not set, the signer takes the digest algorithm that the URI of signatureAlgorithm names (SHA-1, SHA-224, SHA-256, SHA-384, SHA-512 or RIPEMD-160), and fails if it names none. |  | String |
| **disallowDoctypeDecl** (producer) | Whether the parser rejects a message body that contains a DOCTYPE declaration. If false, a DOCTYPE declaration is allowed; external entities stay disabled either way. | true | Boolean |
| **keyAccessor** (producer) | Provides the key that the signer signs with and the optional KeyInfo element that is added to the signature. Required: the signer fails without it. DefaultKeyAccessor of the package org.apache.camel.component.xmlsecurity.api reads the private key and the certificate chain of an alias from a java.security.KeyStore. |  | KeyAccessor |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **omitXmlDeclaration** (producer) | Whether to leave out the XML declaration of the output body. Has no effect when the output of the verifier is text. The CamelXmlSignatureOmitXmlDeclaration header replaces this option. | false | Boolean |
| **outputXmlEncoding** (producer) | The character encoding of the output body. If not set, UTF-8 is used. If set, the CamelCharsetName header is also set to it; for the verifier, the default xmlSignature2Message does this. |  | String |
| **parentLocalName** (producer) | The local name of the element to which an enveloped signature is added as the last child; setting it makes the signature enveloped. The first element of the document with this local name and the namespace of parentNamespace is used. Cannot be combined with parentXpath or xpathsToIdAttributes: the signer then fails. |  | String |
| **parentNamespace** (producer) | The namespace of the parentLocalName element. If not set, that element must have no namespace. |  | String |
| **parentXpath** (producer) | An XPath, as a javax.xml.crypto.dsig.spec.XPathFilterParameterSpec created with XmlSignatureHelper.getXpathFilter, that selects the element to which an enveloped signature is added as the last child; the first element of the result is used. Setting it makes the signature enveloped. Cannot be combined with parentLocalName or xpathsToIdAttributes: the signer then fails. |  | XPathFilterParameterSpec |
| **plainText** (producer) | Whether the message body is plain text instead of an XML document. The signer then puts the text, decoded with plainTextEncoding, into the Object element of an enveloping signature; plain text cannot get an enveloped or detached signature. The CamelXmlSignatureMessageIsPlainText header replaces this option. | false | Boolean |
| **plainTextEncoding** (producer) | The character encoding that the signer decodes a plain text message body with, see plainText. The CamelXmlSignaturePlainTextEncoding header replaces this option. | UTF-8 | String |
| **prefixForXmlSignatureNamespace** (producer) | The namespace prefix of the elements of the XML signature namespace [http://www.w3.org/2000/09/xmldsig#](http://www.w3.org/2000/09/xmldsig#). If empty, the signature elements have no prefix. | ds | String |
| **properties** (producer) | A bean that implements org.apache.camel.component.xmlsecurity.api.XmlSignatureProperties, which adds further references and Object elements to each signature and can set the Id of the Signature element. For XAdES-BES and XAdES-EPES signatures, use XAdESSignatureProperties or DefaultXAdESSignatureProperties. |  | XmlSignatureProperties |
| **schemaResourceUri** (producer) | The XML schema that the message body is validated against while it is parsed, loaded as a resource from the classpath by default. The schema also declares which attributes are of type ID, so it is required for a detached signature and when a reference URI points to an ID. The CamelXmlSignatureSchemaResourceUri header replaces this option when allowSchemaFromHeader is enabled. |  | String |
| **signatureAlgorithm** (producer) | The URI of the signature algorithm, which must fit the key of keyAccessor, for example [http://www.w3.org/2001/04/xmldsig-more#rsa-sha512](http://www.w3.org/2001/04/xmldsig-more#rsa-sha512) or [http://www.w3.org/2001/04/xmldsig-more#ecdsa-sha256](http://www.w3.org/2001/04/xmldsig-more#ecdsa-sha256). The default is RSA with SHA-256. | [http://www.w3.org/2001/04/xmldsig-more#rsa-sha256](http://www.w3.org/2001/04/xmldsig-more#rsa-sha256) | String |
| **signatureId** (producer) | The Id attribute of the Signature element. If not set, a new Id made of an underscore and a random UUID is generated for each signature; if empty, the Signature element has no Id attribute. The XmlSignatureProperties of the properties option can replace it, and XAdESSignatureProperties generates one when it is empty. |  | String |
| **transformMethods** (producer) | The transforms of the reference to the signed content, which are applied to the content before its digest is calculated. Create them with the methods of XmlSignatureHelper. The default is Canonical XML 1.0 ([http://www.w3.org/TR/2001/REC-xml-c14n-20010315](http://www.w3.org/TR/2001/REC-xml-c14n-20010315)), and for an enveloped signature the signer puts the enveloped-signature transform first when the list does not contain it. The CamelXmlSignatureTransformMethods header replaces this option. |  | List |
| **xpathsToIdAttributes** (producer) | XPaths, as javax.xml.crypto.dsig.spec.XPathFilterParameterSpec created with XmlSignatureHelper.getXpathFilter, that select ID attributes; setting them makes the signatures detached. For each element with a selected ID attribute, the signer creates a signature whose reference URI is # followed by the attribute value, adds it as the last child of the parent of that element, and signs deeper elements first. Requires schemaResourceUri and cannot be combined with parentLocalName or parentXpath. The CamelXmlSignatureXpathsToIdAttributes header replaces this option. |  | List |
| **allowSchemaFromHeader** (advanced) | Whether a message can replace the schema of the endpoint with the CamelXmlSignatureSchemaResourceUri header. The header value is loaded from the classpath when it has no scheme, and may use only the classpath:, file:, http: and https: schemes. An empty header value is ignored. Enable it only when the route sets this header, not when it is taken from incoming messages. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **signerConfiguration** (advanced) | A shared XmlSignerConfiguration that the endpoints of the component start from: the component copies it for each new endpoint and then sets the options of the endpoint URI on the copy. |  | XmlSignerConfiguration |
| **uriDereferencer** (advanced) | To use a custom javax.xml.crypto.URIDereferencer that resolves the URIs of the references, for example to control which resources can be read. If not set, the dereferencer of the XML signature provider is used; the Apache Santuario provider, which the component uses, resolves only same-document URIs (fragments and XPointer) by default. |  | URIDereferencer |

## Endpoint Options

The XML Security Sign endpoint is configured using URI syntax:

xmlsecurity-sign:name

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (producer) | **Required** The name of the endpoint, chosen freely to tell endpoints apart. The component does not use it otherwise. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **addKeyInfoReference** (producer) | Whether to add a reference to the KeyInfo element to the SignedInfo element, so that the signature value also protects the KeyInfo element against changes. Only used when keyAccessor returns a KeyInfo with an Id; DefaultKeyAccessor does so when the keystore has a certificate chain for the alias. | true | Boolean |
| **baseUri** (producer) | The base URI that relative URIs of the references are resolved against, set on the XMLSignContext of the signer and the XMLValidateContext of the verifier (XMLCryptoContext.setBaseURI). |  | String |
| **canonicalizationMethod** (producer) | The canonicalization method of the SignedInfo element, which is canonicalized before the signature value is calculated. Create it with XmlSignatureHelper.getCanonicalizationMethod(algorithm) or getCanonicalizationMethod(algorithm, inclusiveNamespacePrefixes). The default is Canonical XML 1.0 ([http://www.w3.org/TR/2001/REC-xml-c14n-20010315](http://www.w3.org/TR/2001/REC-xml-c14n-20010315)). | [http://www.w3.org/TR/2001/REC-xml-c14n-20010315](http://www.w3.org/TR/2001/REC-xml-c14n-20010315) | AlgorithmMethod |
| **clearHeaders** (producer) | Whether to remove the CamelXmlSignature headers of this component from the message after signing or verifying. The CamelCharsetName header is kept. | true | Boolean |
| **contentObjectId** (producer) | The Id attribute of the Object element that holds the signed content of an enveloping signature, which the reference to the content points to. If not set, an Id made of an underscore and a random UUID is generated once and then used for all messages of the endpoint. Only used for an enveloping signature. |  | String |
| **contentReferenceType** (producer) | The Type attribute of the reference to the signed content, for example [http://www.w3.org/2000/09/xmldsig#Object](http://www.w3.org/2000/09/xmldsig#Object). If not set, the reference has no Type attribute. The CamelXmlSignatureContentReferenceType header replaces this option. |  | String |
| **contentReferenceUri** (producer) | The URI of the reference to the signed content of an enveloped signature. If not set, the URI is empty, which signs the whole document. A URI that points to an ID, such as #id, also requires schemaResourceUri, which declares the ID attributes. The CamelXmlSignatureContentReferenceUri header replaces this option. Not used for an enveloping or detached signature. |  | String |
| **cryptoContextProperties** (producer) | Properties that are set on the XMLSignContext of the signer and the XMLValidateContext of the verifier, see XMLCryptoContext.setProperty and the properties that the XML signature provider supports. The verifier sets javax.xml.crypto.dsig.cacheReference and org.jcp.xml.dsig.validateManifests to true itself; these properties are set after that, so a value given here replaces the value that the verifier sets for the same property. |  | Map |
| **digestAlgorithm** (producer) | The URI of the digest algorithm of the references, for example [http://www.w3.org/2001/04/xmlenc#sha512](http://www.w3.org/2001/04/xmlenc#sha512). If not set, the signer takes the digest algorithm that the URI of signatureAlgorithm names (SHA-1, SHA-224, SHA-256, SHA-384, SHA-512 or RIPEMD-160), and fails if it names none. |  | String |
| **disallowDoctypeDecl** (producer) | Whether the parser rejects a message body that contains a DOCTYPE declaration. If false, a DOCTYPE declaration is allowed; external entities stay disabled either way. | true | Boolean |
| **keyAccessor** (producer) | Provides the key that the signer signs with and the optional KeyInfo element that is added to the signature. Required: the signer fails without it. DefaultKeyAccessor of the package org.apache.camel.component.xmlsecurity.api reads the private key and the certificate chain of an alias from a java.security.KeyStore. |  | KeyAccessor |
| **omitXmlDeclaration** (producer) | Whether to leave out the XML declaration of the output body. Has no effect when the output of the verifier is text. The CamelXmlSignatureOmitXmlDeclaration header replaces this option. | false | Boolean |
| **outputXmlEncoding** (producer) | The character encoding of the output body. If not set, UTF-8 is used. If set, the CamelCharsetName header is also set to it; for the verifier, the default xmlSignature2Message does this. |  | String |
| **parentLocalName** (producer) | The local name of the element to which an enveloped signature is added as the last child; setting it makes the signature enveloped. The first element of the document with this local name and the namespace of parentNamespace is used. Cannot be combined with parentXpath or xpathsToIdAttributes: the signer then fails. |  | String |
| **parentNamespace** (producer) | The namespace of the parentLocalName element. If not set, that element must have no namespace. |  | String |
| **parentXpath** (producer) | An XPath, as a javax.xml.crypto.dsig.spec.XPathFilterParameterSpec created with XmlSignatureHelper.getXpathFilter, that selects the element to which an enveloped signature is added as the last child; the first element of the result is used. Setting it makes the signature enveloped. Cannot be combined with parentLocalName or xpathsToIdAttributes: the signer then fails. |  | XPathFilterParameterSpec |
| **plainText** (producer) | Whether the message body is plain text instead of an XML document. The signer then puts the text, decoded with plainTextEncoding, into the Object element of an enveloping signature; plain text cannot get an enveloped or detached signature. The CamelXmlSignatureMessageIsPlainText header replaces this option. | false | Boolean |
| **plainTextEncoding** (producer) | The character encoding that the signer decodes a plain text message body with, see plainText. The CamelXmlSignaturePlainTextEncoding header replaces this option. | UTF-8 | String |
| **prefixForXmlSignatureNamespace** (producer) | The namespace prefix of the elements of the XML signature namespace [http://www.w3.org/2000/09/xmldsig#](http://www.w3.org/2000/09/xmldsig#). If empty, the signature elements have no prefix. | ds | String |
| **properties** (producer) | A bean that implements org.apache.camel.component.xmlsecurity.api.XmlSignatureProperties, which adds further references and Object elements to each signature and can set the Id of the Signature element. For XAdES-BES and XAdES-EPES signatures, use XAdESSignatureProperties or DefaultXAdESSignatureProperties. |  | XmlSignatureProperties |
| **schemaResourceUri** (producer) | The XML schema that the message body is validated against while it is parsed, loaded as a resource from the classpath by default. The schema also declares which attributes are of type ID, so it is required for a detached signature and when a reference URI points to an ID. The CamelXmlSignatureSchemaResourceUri header replaces this option when allowSchemaFromHeader is enabled. |  | String |
| **signatureAlgorithm** (producer) | The URI of the signature algorithm, which must fit the key of keyAccessor, for example [http://www.w3.org/2001/04/xmldsig-more#rsa-sha512](http://www.w3.org/2001/04/xmldsig-more#rsa-sha512) or [http://www.w3.org/2001/04/xmldsig-more#ecdsa-sha256](http://www.w3.org/2001/04/xmldsig-more#ecdsa-sha256). The default is RSA with SHA-256. | [http://www.w3.org/2001/04/xmldsig-more#rsa-sha256](http://www.w3.org/2001/04/xmldsig-more#rsa-sha256) | String |
| **signatureId** (producer) | The Id attribute of the Signature element. If not set, a new Id made of an underscore and a random UUID is generated for each signature; if empty, the Signature element has no Id attribute. The XmlSignatureProperties of the properties option can replace it, and XAdESSignatureProperties generates one when it is empty. |  | String |
| **transformMethods** (producer) | The transforms of the reference to the signed content, which are applied to the content before its digest is calculated. Create them with the methods of XmlSignatureHelper. The default is Canonical XML 1.0 ([http://www.w3.org/TR/2001/REC-xml-c14n-20010315](http://www.w3.org/TR/2001/REC-xml-c14n-20010315)), and for an enveloped signature the signer puts the enveloped-signature transform first when the list does not contain it. The CamelXmlSignatureTransformMethods header replaces this option. |  | List |
| **xpathsToIdAttributes** (producer) | XPaths, as javax.xml.crypto.dsig.spec.XPathFilterParameterSpec created with XmlSignatureHelper.getXpathFilter, that select ID attributes; setting them makes the signatures detached. For each element with a selected ID attribute, the signer creates a signature whose reference URI is # followed by the attribute value, adds it as the last child of the parent of that element, and signs deeper elements first. Requires schemaResourceUri and cannot be combined with parentLocalName or parentXpath. The CamelXmlSignatureXpathsToIdAttributes header replaces this option. |  | List |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **allowSchemaFromHeader** (advanced) | Whether a message can replace the schema of the endpoint with the CamelXmlSignatureSchemaResourceUri header. The header value is loaded from the classpath when it has no scheme, and may use only the classpath:, file:, http: and https: schemes. An empty header value is ignored. Enable it only when the route sets this header, not when it is taken from incoming messages. | false | boolean |
| **uriDereferencer** (advanced) | To use a custom javax.xml.crypto.URIDereferencer that resolves the URIs of the references, for example to control which resources can be read. If not set, the dereferencer of the XML signature provider is used; the Apache Santuario provider, which the component uses, resolves only same-document URIs (fragments and XPointer) by default. |  | URIDereferencer |

## Message Headers

The XML Security Sign component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelXmlSignatureMessageIsPlainText** (producer) Constant: [`HEADER_MESSAGE_IS_PLAIN_TEXT`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#HEADER_MESSAGE_IS_PLAIN_TEXT) | Whether the message body is plain text instead of an XML document. Replaces the plainText option. Plain text can only get an enveloping signature. |  | Boolean |
| **CamelXmlSignaturePlainTextEncoding** (producer) Constant: [`HEADER_PLAIN_TEXT_ENCODING`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#HEADER_PLAIN_TEXT_ENCODING) | The character encoding that the signer decodes a plain text message body with. Replaces the plainTextEncoding option. |  | String |
| **CamelXmlSignatureOmitXmlDeclaration** (producer) Constant: [`HEADER_OMIT_XML_DECLARATION`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#HEADER_OMIT_XML_DECLARATION) | Whether to leave out the XML declaration of the output body. Replaces the omitXmlDeclaration option. The verifier reads it through the default xmlSignature2Message, and it has no effect when the output of the verifier is text. |  | Boolean |
| **CamelXmlSignatureContentReferenceUri** (producer) Constant: [`HEADER_CONTENT_REFERENCE_URI`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#HEADER_CONTENT_REFERENCE_URI) | The URI of the reference to the signed content of an enveloped signature. Replaces the contentReferenceUri option. Not used for an enveloping or detached signature. |  | String |
| **CamelXmlSignatureContentReferenceType** (producer) Constant: [`HEADER_CONTENT_REFERENCE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#HEADER_CONTENT_REFERENCE_TYPE) | The Type attribute of the reference to the signed content. Replaces the contentReferenceType option. |  | String |
| **CamelXmlSignatureSchemaResourceUri** (producer) Constant: [`HEADER_SCHEMA_RESOURCE_URI`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#HEADER_SCHEMA_RESOURCE_URI) | The XML schema that the message body is validated against while it is parsed. Replaces the schemaResourceUri option. Used only when the allowSchemaFromHeader option is enabled. |  | String |
| **CamelXmlSignatureXpathsToIdAttributes** (producer) Constant: [`HEADER_XPATHS_TO_ID_ATTRIBUTES`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#HEADER_XPATHS_TO_ID_ATTRIBUTES) | A java.util.List of javax.xml.crypto.dsig.spec.XPathFilterParameterSpec that selects the ID attributes of the elements that get a detached signature. Replaces the xpathsToIdAttributes option. Only the signer reads it. |  | List |
| **CamelXmlSignatureTransformMethods** (producer) Constant: [`HEADER_TRANSFORM_METHODS`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#HEADER_TRANSFORM_METHODS) | A comma-separated list of the URIs of the transforms of the reference to the signed content, for example [http://www.w3.org/2000/09/xmldsig#enveloped-signature,http://www.w3.org/TR/2001/REC-xml-c14n-20010315](http://www.w3.org/2000/09/xmldsig#enveloped-signature,http://www.w3.org/TR/2001/REC-xml-c14n-20010315). Replaces the transformMethods option; for an enveloped signature, the enveloped-signature transform is then not added automatically. Only transforms without parameters are possible, so not XSLT, XPath or XPath Filter 2.0. |  | String |
| **CamelXmlSignatureXAdESQualifyingPropertiesId** (producer) Constant: [`HEADER_XADES_QUALIFYING_PROPERTIES_ID`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#HEADER_XADES_QUALIFYING_PROPERTIES_ID) | The Id attribute of the XAdES QualifyingProperties element. Only used by the signer when the properties option is an XAdESSignatureProperties. If not set, the element has no Id attribute. |  | String |
| **CamelXmlSignatureXAdESSignedDataObjectPropertiesId** (producer) Constant: [`HEADER_XADES_SIGNED_DATA_OBJECT_PROPERTIES_ID`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#HEADER_XADES_SIGNED_DATA_OBJECT_PROPERTIES_ID) | The Id attribute of the XAdES SignedDataObjectProperties element. Only used by the signer when the properties option is an XAdESSignatureProperties. If not set, the element has no Id attribute. |  | String |
| **CamelXmlSignatureXAdESSignedSignaturePropertiesId** (producer) Constant: [`HEADER_XADES_SIGNED_SIGNATURE_PROPERTIES_ID`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#HEADER_XADES_SIGNED_SIGNATURE_PROPERTIES_ID) | The Id attribute of the XAdES SignedSignatureProperties element. Only used by the signer when the properties option is an XAdESSignatureProperties. If not set, the element has no Id attribute. |  | String |
| **CamelXmlSignatureXAdESDataObjectFormatEncoding** (producer) Constant: [`HEADER_XADES_DATA_OBJECT_FORMAT_ENCODING`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#HEADER_XADES_DATA_OBJECT_FORMAT_ENCODING) | The text of the Encoding element of the XAdES DataObjectFormat element. Only used by the signer when the properties option is an XAdESSignatureProperties that adds a DataObjectFormat element. If not set, there is no Encoding element. |  | String |
| **CamelXmlSignatureXAdESNamespace** (producer) Constant: [`HEADER_XADES_NAMESPACE`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#HEADER_XADES_NAMESPACE) | The namespace of the XAdES elements, which selects the XAdES version: [http://uri.etsi.org/01903/v1.1.1#](http://uri.etsi.org/01903/v1.1.1#), [http://uri.etsi.org/01903/v1.2.2#](http://uri.etsi.org/01903/v1.2.2#) or [http://uri.etsi.org/01903/v1.3.2#](http://uri.etsi.org/01903/v1.3.2#). Replaces the namespace of the XAdESSignatureProperties of the properties option. Only used by the signer. |  | String |
| **CamelXmlSignatureXAdESPrefix** (producer) Constant: [`HEADER_XADES_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#HEADER_XADES_PREFIX) | The namespace prefix of the XAdES elements; an empty value means no prefix. Replaces the prefix of the XAdESSignatureProperties of the properties option, which is etsi by default. Only used by the signer. |  | String |
| **CamelCharsetName** (producer) Constant: [`CHARSET_NAME`](https://javadoc.io/doc/org.apache.camel/camel-xmlsecurity/latest/org/apache/camel/component/xmlsecurity/api/XmlSignatureConstants.html#CHARSET_NAME) | The character encoding of the output body, which the signer and the default xmlSignature2Message of the verifier set when outputXmlEncoding is set. Not removed by clearHeaders. |  | String |

## Message Body

The message body at each side of the XML Security Sign component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `pojo`, as xml | 
The XML document to sign: text, bytes, a stream, a file or a DOM Document. A Map, a POJO that is not XML or no body fails: marshal it first. With plainText (or the CamelXmlSignatureMessageIsPlainText header) the body is any text, which an enveloping signature wraps.

-   With `plainText=true`: `text`, `bytes`, `stream` or `file`
    





 |
| **Producer output** | `bytes` (`byte[]`), as xml | The signed XML document as bytes, in the outputXmlEncoding when set: the document with the signature for enveloped and detached, or the Signature element with the payload inside for enveloping. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## XML Signature Wrapping Modes

XML Signature differs between enveloped, enveloping, and detached XML signature. In the [enveloped](http://www.w3.org/TR/xmldsig-core1/#def-SignatureEnveloped) XML signature case, the XML Signature is wrapped by the signed XML Document; which means that the XML signature element is a child element of a parent element, which belongs to the signed XML Document. In the [enveloping](http://www.w3.org/TR/xmldsig-core1/#def-SignatureEnveloping) XML signature case, the XML Signature contains the signed content. All other cases are called [detached](http://www.w3.org/TR/xmldsig-core1/#def-SignatureDetached) XML signatures.

In the **enveloped XML signature** case, the supported generated XML signature has the following structure (Variables are surrounded by `[]`).

```xml
<[parent element]>
   ... <!-- Signature element is added as last child of the parent element-->
   <Signature Id="generated_unique_signature_id">
       <SignedInfo>
             <Reference URI="">
                   <Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature"/>
                   (<Transform>)* <!-- By default "http://www.w3.org/TR/2001/REC-xml-c14n-20010315" is added to the transforms -->
                   <DigestMethod>
                   <DigestValue>
             </Reference>
             (<Reference URI="#[keyinfo_Id]">
                   <Transform Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315"/>
                   <DigestMethod>
                   <DigestValue>
             </Reference>)?
             <!-- further references possible, see option 'properties' below -->
      </SignedInfo>
      <SignatureValue>
      (<KeyInfo Id="[keyinfo_id]">)?
      <!-- Object elements possible, see option 'properties' below -->
  </Signature>
</[parent element]>
```

In the **enveloping XML signature** case, the supported generated XML signature has the structure:

```xml
<Signature Id="generated_unique_signature_id">
  <SignedInfo>
         <Reference URI="#generated_unique_object_id" type="[optional_type_value]">
               (<Transform>)* <!-- By default "http://www.w3.org/TR/2001/REC-xml-c14n-20010315" is added to the transforms -->
               <DigestMethod>
               <DigestValue>
         </Reference>
         (<Reference URI="#[keyinfo_id]">
               <Transform Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315"/>
               <DigestMethod>
               <DigestValue>
         </Reference>)?
          <!-- further references possible, see option 'properties' below  -->
  </SignedInfo>
  <SignatureValue>
  (<KeyInfo Id="[keyinfo_id]">)?
  <Object Id="generated_unique_object_id"/> <!-- The Object element contains the in-message body; the object ID can either be generated or set by the option parameter "contentObjectId" -->
  <!-- Further Object elements possible, see option 'properties' below -->
</Signature>
```

**Detached XML signatures** with the following structure are supported (see also sub-chapter XML Signatures as Siblings of Signed Elements):

```xml
(<[signed element] Id="[id_value]">
<!-- signed element must have an attribute of type ID -->
      ...

</[signed element]>
<other sibling/>*
<!-- between the signed element and the corresponding signature element, there can be other siblings.
 Signature element is added as last sibling. -->
<Signature Id="generated_unique_ID">
   <SignedInfo>
      <CanonicalizationMethod>
      <SignatureMethod>
      <Reference URI="#[id_value]" type="[optional_type_value]">
      <!-- reference URI contains the ID attribute value of the signed element -->
            (<Transform>)* <!-- By default "http://www.w3.org/TR/2001/REC-xml-c14n-20010315" is added to the transforms -->
            <DigestMethod>
            <DigestValue>
      </Reference>
      (<Reference URI="#[generated_keyinfo_Id]">
            <Transform Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315"/>
            <DigestMethod>
            <DigestValue>
      </Reference>)?
   </SignedInfo>
   <SignatureValue>
   (<KeyInfo Id="[generated_keyinfo_id]">)?
</Signature>)+
```

## URI Format

The camel component consists of two endpoints which have the following URI format:

xmlsecurity-sign:name\[?options\]
xmlsecurity-verify:name\[?options\]

-   With the signer endpoint, you can generate a XML signature for the body of the in-message which can be either a XML document or a plain text. The enveloped, enveloping, or detached (as of 12.14) XML signature(s) will be set to the body of the out-message.
    
-   With the verifier endpoint, you can validate an enveloped or enveloping XML signature or even several detached XML signatures contained in the body of the in-message; if the validation is successful, then the original content is extracted from the XML signature and set to the body of the out-message.
    
-   The `name` part in the URI can be chosen by the user to distinguish between different signer/verifier endpoints within the camel context.
    

## Basic Example

The following example shows the basic usage of the component.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:enveloping")
    .to("xmlsecurity-sign://enveloping?keyAccessor=#accessor")
    .to("xmlsecurity-verify://enveloping?keySelector=#selector")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:enveloping"/>
  <to uri="xmlsecurity-sign://enveloping?keyAccessor=#accessor"/>
  <to uri="xmlsecurity-verify://enveloping?keySelector=#selector"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:enveloping
      steps:
        - to:
            uri: "xmlsecurity-sign://enveloping?keyAccessor=#accessor"
        - to:
            uri: "xmlsecurity-verify://enveloping?keySelector=#selector"
        - to:
            uri: mock:result
```

For the signing process, a private key is necessary. You specify a key accessor bean which provides this private key. For the validation, the corresponding public key is necessary; you specify a key selector bean which provides this public key.

The key accessor bean must implement the [`KeyAccessor`](https://github.com/apache/camel/blob/main/components/camel-xmlsecurity/src/main/java/org/apache/camel/component/xmlsecurity/api/KeyAccessor.java) interface. The package `org.apache.camel.component.xmlsecurity.api` contains the default implementation class [`DefaultKeyAccessor`](https://github.com/apache/camel/blob/main/components/camel-xmlsecurity/src/main/java/org/apache/camel/component/xmlsecurity/api/DefaultKeyAccessor.java) which reads the private key from a Java keystore.

The key selector bean must implement the [`javax.xml.crypto.KeySelector`](http://docs.oracle.com/javase/6/docs/api/javax/xml/crypto/KeySelector.html) interface. The package `org.apache.camel.component.xmlsecurity.api` contains the default implementation class [`DefaultKeySelector`](https://github.com/apache/camel/blob/main/components/camel-xmlsecurity/src/main/java/org/apache/camel/component/xmlsecurity/api/DefaultKeySelector.java) which reads the public key from a keystore.

In the example, the default signature algorithm `http://www.w3.org/2001/04/xmldsig-more#rsa-sha256` is used. You can set the signature algorithm of your choice by the option `signatureAlgorithm` (see below). The signer endpoint creates an _enveloping_ XML signature. If you want to create an _enveloped_ XML signature then you must specify the parent element of the Signature element; see option `parentLocalName` for more details.

For creating _detached_ XML signatures, see sub-chapter "Detached XML Signatures as Siblings of the Signed Elements".

### Output Node Determination in Enveloping XML Signature Case

After the validation, the node is extracted from the XML signature document which is finally returned to the output-message body. In the enveloping XML signature case, the default implementation [`DefaultXmlSignature2Message`](https://github.com/apache/camel/blob/main/components/camel-xmlsecurity/src/main/java/org/apache/camel/component/xmlsecurity/api/DefaultXmlSignature2Message.java) of [`XmlSignature2Message`](https://github.com/apache/camel/blob/main/components/camel-xmlsecurity/src/main/java/org/apache/camel/component/xmlsecurity/api/XmlSignature2Message.java) does this for the node search type `Default` in the following way (see option `xmlSignature2Message`):

-   First, an object reference is determined:
    
    -   Only same document references are taken into account (URI must start with `#`)
        
    -   Also indirect same document references to an object via manifest are taken into account.
        
    -   The resulting number of object references must be 1.
        
    
-   Then, the object is dereferenced and the object must only contain one XML element. This element is returned as output node.
    

This does mean that the enveloping XML signature must have either the structure:

```xml
<Signature>
      <SignedInfo>
         <Reference URI="#object"/>
         <!-- further references possible but they must not point to an Object or Manifest containing an object reference -->
         ...
      </SignedInfo>

      <Object Id="object">
           <!-- contains one XML element which is extracted to the message body -->
      <Object>
      <!-- further object elements possible which are not referenced-->
      ...
      (<KeyInfo>)?
</Signature>
```

or the structure:

```xml
<Signature>
      <SignedInfo>
         <Reference URI="#manifest"/>
         <!-- further references  are possible but they must not point to an Object or other manifest containing an object reference -->
         ...
      </SignedInfo>

      <Object>
         <Manifest Id="manifest">
            <Reference URI=#object/>
         </Manifest>
      </Object>
      <Object Id="object">
          <!-- contains the DOM node which is extracted to the message body -->
      </Object>
       <!-- further object elements possible which are not referenced -->
      ...
      (<KeyInfo>)?
</Signature>
```

## Detached XML Signatures as Siblings of the Signed Elements

You can create detached signatures where the signature is a sibling of the signed element. The following example contains two detached signatures. The first signature is for the element `C` and the second signature is for element `A`. The signatures are _nested_; the second signature is for the element `A` which also contains the first signature.

**Example Detached XML Signatures**

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<root>
    <A ID="IDforA">
        <B>
            <C ID="IDforC">
                <D>dvalue</D>
            </C>
            <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#"
                Id="_6bf13099-0568-4d76-8649-faf5dcb313c0">
                <ds:SignedInfo>
                    <ds:CanonicalizationMethod
                        Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315" />
                    <ds:SignatureMethod
                        Algorithm="http://www.w3.org/2000/09/xmldsig#rsa-sha1" />
                    <ds:Reference URI="#IDforC">
                        ...
                    </ds:Reference>
                </ds:SignedInfo>
                <ds:SignatureValue>aUDFmiG71</ds:SignatureValue>
            </ds:Signature>
        </B>
    </A>
    <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#"Id="_6b02fb8a-30df-42c6-ba25-76eba02c8214">
        <ds:SignedInfo>
            <ds:CanonicalizationMethod
                Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315" />
            <ds:SignatureMethod
                Algorithm="http://www.w3.org/2000/09/xmldsig#rsa-sha1" />
            <ds:Reference URI="#IDforA">
                ...
            </ds:Reference>
        </ds:SignedInfo>
        <ds:SignatureValue>q3tvRoGgc8cMUqUSzP6C21zb7tt04riPnDuk=</ds:SignatureValue>
    </ds:Signature>
<root>
```

The example shows that you can sign several elements and that for each element a signature is created as sibling. The elements to be signed must have an attribute of type ID. The ID type of the attribute must be defined in the XML schema (see option `schemaResourceUri`). The `CamelXmlSignatureSchemaResourceUri` header replaces the schema for a message only when the option `allowSchemaFromHeader` is enabled. You specify a list of XPATH expressions pointing to attributes of type ID (see option `xpathsToIdAttributes`). These attributes determine the elements to be signed. The elements are signed by the same key given by the `keyAccessor` bean. Elements with higher (i.e., deeper) hierarchy level are signed first. In the example, the element `C` is signed before the element `A`.

**Java DSL Example**

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:detached")
  .to("xmlsecurity-sign://detached?keyAccessor=#keyAccessorBeant&xpathsToIdAttributes=#xpathsToIdAttributesBean&schemaResourceUri=Test.xsd")
  .to("xmlsecurity-verify://detached?keySelector=#keySelectorBean&schemaResourceUri=org/apache/camel/component/xmlsecurity/Test.xsd")
  .to("mock:result");
```

```xml
<route>
  <from uri="direct:detached"/>
  <to uri="xmlsecurity-sign://detached?keyAccessor=#keyAccessorBean&amp;xpathsToIdAttributes=#xpathsToIdAttributesBean&amp;schemaResourceUri=Test.xsd"/>
  <to uri="xmlsecurity-verify://detached?keySelector=#keySelectorBean&amp;schemaResourceUri=Test.xsd"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:detached
      steps:
        - to:
            uri: "xmlsecurity-sign://detached?keyAccessor=#keyAccessorBean&xpathsToIdAttributes=#xpathsToIdAttributesBean&schemaResourceUri=Test.xsd"
        - to:
            uri: "xmlsecurity-verify://detached?keySelector=#keySelectorBean&schemaResourceUri=Test.xsd"
        - to:
            uri: mock:result
```

**Spring Bean Configuration Example**

```xml
<bean id="xpathsToIdAttributesBean" class="java.util.ArrayList">
      <constructor-arg type="java.util.Collection">
          <list>
              <bean
                  class="org.apache.camel.component.xmlsecurity.api.XmlSignatureHelper"
                  factory-method="getXpathFilter">
                  <constructor-arg type="java.lang.String"
                      value="/ns:root/a/@ID" />
                  <constructor-arg>
                      <map key-type="java.lang.String" value-type="java.lang.String">
                          <entry key="ns" value="http://test" />
                      </map>
                  </constructor-arg>
              </bean>
          </list>
      </constructor-arg>
  </bean>
```

## XAdES-BES/EPES for the Signer Endpoint

**Since Camel 2.15.0**

[XML Advanced Electronic Signatures (XAdES)](http://www.etsi.org/deliver/etsi_ts/101900_101999/101903/01.04.02_60/ts_101903v010402p.pdf) defines extensions to XML Signature. This standard was defined by the [European Telecommunication Standards Institute](http://www.etsi.org/) and allows you to create signatures which are compliant to the [European Union Directive (1999/93/EC) on a Community framework for electronic signatures](http://eur-lex.europa.eu/LexUriServ/LexUriServ.do?uri=OJ:L:2000:013:0012:0020:EN:PDF). XAdES defines different sets of signature properties which are called signature forms. We support the signature forms **Basic Electronic Signature** (XAdES-BES) and **Explicit Policy Based Electronic Signature** (XAdES-EPES) for the Signer Endpoint. The forms **Electronic** **Signature with Validation Data** XAdES-T and XAdES-C are not supported.

We support the following properties of the XAdES-EPES form ("?" denotes zero or one occurrence):

**Supported XAdES-EPES Properties**

```xml
<QualifyingProperties Target>
    <SignedProperties>
        <SignedSignatureProperties>
            (SigningTime)?
            (SigningCertificate)?
            (SignaturePolicyIdentifier)
            (SignatureProductionPlace)?
            (SignerRole)?
        </SignedSignatureProperties>
        <SignedDataObjectProperties>
            (DataObjectFormat)?
            (CommitmentTypeIndication)?
        </SignedDataObjectProperties>
    </SignedProperties>
</QualifyingProperties>
```

The properties of the XAdES-BES form are the same except that the `SignaturePolicyIdentifier` property is not part of XAdES-BES.

You can configure the XAdES-BES/EPES properties via the bean `org.apache.camel.component.xmlsecurity.api.XAdESSignatureProperties` or `org.apache.camel.component.xmlsecurity.api.DefaultXAdESSignatureProperties. XAdESSignatureProperties` does support all properties mentioned above except the `SigningCertificate` property. To get the `SigningCertificate` property, you must overwrite either the method `XAdESSignatureProperties.getSigningCertificate()` or `XAdESSignatureProperties.getSigningCertificateChain()`. The class `DefaultXAdESSignatureProperties` overwrites the method `getSigningCertificate()` and allows you to specify the signing certificate via a keystore and alias. The following example shows all parameters you can specify. If you do not need certain parameters, you can just omit them.

**XAdES-BES/EPES Example in Java DSL**

_Java-only: programmatic XAdES signature properties configuration_

```java
Keystore keystore = ... // load a keystore
DefaultKeyAccessor accessor = new DefaultKeyAccessor();
accessor.setKeyStore(keystore);
accessor.setPassword("password");
accessor.setAlias("cert_alias"); // signer key alias

DefaultXAdESSignatureProperties props = new DefaultXAdESSignatureProperties();
props.setNamespace("http://uri.etsi.org/01903/v1.3.2#"); // sets the namespace for the XAdES elements; the namespace is related to the XAdES version, default value is "http://uri.etsi.org/01903/v1.3.2#", other possible values are "http://uri.etsi.org/01903/v1.1.1#" and "http://uri.etsi.org/01903/v1.2.2#"
props.setPrefix("etsi"); // sets the prefix for the XAdES elements, default value is "etsi"

// signing certificate
props.setKeystore(keystore));
props.setAlias("cert_alias"); // specify the alias of the signing certificate in the keystore = signer key alias
props.setDigestAlgorithmForSigningCertificate(DigestMethod.SHA256); // possible values for the algorithm are "http://www.w3.org/2000/09/xmldsig#sha1", "http://www.w3.org/2001/04/xmlenc#sha256", "http://www.w3.org/2001/04/xmldsig-more#sha384", "http://www.w3.org/2001/04/xmlenc#sha512", default value is "http://www.w3.org/2001/04/xmlenc#sha256"
props.setSigningCertificateURIs(Collections.singletonList("http://certuri"));

// signing time
props.setAddSigningTime(true);

// policy
props.setSignaturePolicy(XAdESSignatureProperties.SIG_POLICY_EXPLICIT_ID);
// also the values XAdESSignatureProperties.SIG_POLICY_NONE ("None"), and XAdESSignatureProperties.SIG_POLICY_IMPLIED ("Implied")are possible, default value is XAdESSignatureProperties.SIG_POLICY_EXPLICIT_ID ("ExplicitId")
// For "None" and "Implied" you must not specify any further policy parameters
props.setSigPolicyId("urn:oid:1.2.840.113549.1.9.16.6.1");
props.setSigPolicyIdQualifier("OIDAsURN"); //allowed values are empty string, "OIDAsURI", "OIDAsURN"; default value is empty string
props.setSigPolicyIdDescription("invoice version 3.1");
props.setSignaturePolicyDigestAlgorithm(DigestMethod.SHA256);// possible values for the algorithm are "http://www.w3.org/2000/09/xmldsig#sha1", http://www.w3.org/2001/04/xmlenc#sha256", "http://www.w3.org/2001/04/xmldsig-more#sha384", "http://www.w3.org/2001/04/xmlenc#sha512", default value is http://www.w3.org/2001/04/xmlenc#sha256"
props.setSignaturePolicyDigestValue("Ohixl6upD6av8N7pEvDABhEL6hM=");
// you can add  qualifiers for the signature policy either by specifying text or an XML fragment with the root element "SigPolicyQualifier"
props.setSigPolicyQualifiers(Arrays
    .asList(new String[] {
        "<SigPolicyQualifier xmlns=\"http://uri.etsi.org/01903/v1.3.2#\"><SPURI>http://test.com/sig.policy.pdf</SPURI><SPUserNotice><ExplicitText>display text</ExplicitText>"
            + "</SPUserNotice></SigPolicyQualifier>", "category B" }));
props.setSigPolicyIdDocumentationReferences(Arrays.asList(new String[] {"http://test.com/policy.doc.ref1.txt",
    "http://test.com/policy.doc.ref2.txt" }));

// production place
props.setSignatureProductionPlaceCity("Munich");
props.setSignatureProductionPlaceCountryName("Germany");
props.setSignatureProductionPlacePostalCode("80331");
props.setSignatureProductionPlaceStateOrProvince("Bavaria");

//role
// you can add claimed roles either by specifying text or an XML fragment with the root element "ClaimedRole"
props.setSignerClaimedRoles(Arrays.asList(new String[] {"test",
    "<a:ClaimedRole xmlns:a=\"http://uri.etsi.org/01903/v1.3.2#\"><TestRole>TestRole</TestRole></a:ClaimedRole>" }));
props.setSignerCertifiedRoles(Collections.singletonList(new XAdESEncapsulatedPKIData("Ahixl6upD6av8N7pEvDABhEL6hM=",
    "http://uri.etsi.org/01903/v1.2.2#DER", "IdCertifiedRole")));

// data object format
props.setDataObjectFormatDescription("invoice");
props.setDataObjectFormatMimeType("text/xml");
props.setDataObjectFormatIdentifier("urn:oid:1.2.840.113549.1.9.16.6.2");
props.setDataObjectFormatIdentifierQualifier("OIDAsURN"); //allowed values are empty string, "OIDAsURI", "OIDAsURN"; default value is empty string
props.setDataObjectFormatIdentifierDescription("identifier desc");
props.setDataObjectFormatIdentifierDocumentationReferences(Arrays.asList(new String[] {
    "http://test.com/dataobject.format.doc.ref1.txt", "http://test.com/dataobject.format.doc.ref2.txt" }));

//commitment
props.setCommitmentTypeId("urn:oid:1.2.840.113549.1.9.16.6.4");
props.setCommitmentTypeIdQualifier("OIDAsURN"); //allowed values are empty string, "OIDAsURI", "OIDAsURN"; default value is empty string
props.setCommitmentTypeIdDescription("description for commitment type ID");
props.setCommitmentTypeIdDocumentationReferences(Arrays.asList(new String[] {"http://test.com/commitment.ref1.txt",
    "http://test.com/commitment.ref2.txt" }));
// you can specify a commitment type qualifier either by simple text or an XML fragment with root element "CommitmentTypeQualifier"
props.setCommitmentTypeQualifiers(Arrays.asList(new String[] {"commitment qualifier",
    "<c:CommitmentTypeQualifier xmlns:c=\"http://uri.etsi.org/01903/v1.3.2#\"><C>c</C></c:CommitmentTypeQualifier>" }));

beanRegistry.bind("xmlSignatureProperties",props);
beanRegistry.bind("keyAccessorDefault",keyAccessor);

// you must reference the properties bean in the "xmlsecurity" URI
from("direct:xades").to("xmlsecurity-sign://xades?keyAccessor=#keyAccessorDefault&properties=#xmlSignatureProperties")
             .to("mock:result");
```

**XAdES-BES/EPES Example in Spring XML**

_XML-only: Spring bean configuration for XAdES signature properties_

```xml
...
<from uri="direct:xades" />
    <to
        uri="xmlsecurity-sign://xades?keyAccessor=#accessorRsa&amp;properties=#xadesProperties" />
    <to uri="mock:result" />
...
<bean id="xadesProperties"
    class="org.apache.camel.component.xmlsecurity.api.XAdESSignatureProperties">
    <!-- For more properties see the previous Java DSL example.
         If you want to have a signing certificate then use the bean class DefaultXAdESSignatureProperties (see the previous Java DSL example). -->
    <property name="signaturePolicy" value="ExplicitId" />
    <property name="sigPolicyId" value="http://www.test.com/policy.pdf" />
    <property name="sigPolicyIdDescription" value="factura" />
    <property name="signaturePolicyDigestAlgorithm" value="http://www.w3.org/2000/09/xmldsig#sha1" />
    <property name="signaturePolicyDigestValue" value="Ohixl6upD6av8N7pEvDABhEL1hM=" />
    <property name="signerClaimedRoles" ref="signerClaimedRoles_XMLSigner" />
    <property name="dataObjectFormatDescription" value="Factura electrónica" />
    <property name="dataObjectFormatMimeType" value="text/xml" />
</bean>
<bean class="java.util.ArrayList" id="signerClaimedRoles_XMLSigner">
    <constructor-arg>
        <list>
            <value>Emisor</value>
            <value>&lt;ClaimedRole
                xmlns=&quot;http://uri.etsi.org/01903/v1.3.2#&quot;&gt;&lt;test
                xmlns=&quot;http://test.com/&quot;&gt;test&lt;/test&gt;&lt;/ClaimedRole&gt;</value>
        </list>
    </constructor-arg>
</bean>
```

### Limitations with regard to XAdES version 1.4.2

-   No support for signature form XAdES-T and XAdES-C
    
-   Only signer part implemented. Verifier part currently not available.
    
-   No support for the `QualifyingPropertiesReference` element (see section 6.3.2 of spec).
    
-   No support for the `Transforms` element contained in the `SignaturePolicyId` element contained in the `SignaturePolicyIdentifier element`
    
-   No support of the `CounterSignature` element → no support for the `UnsignedProperties` element
    
-   At most one `DataObjectFormat` element. More than one `DataObjectFormat` element makes no sense because we have only one data object which is signed (this is the incoming message body to the XML signer endpoint).
    
-   At most one `CommitmentTypeIndication` element. More than one `CommitmentTypeIndication` element makes no sense because we have only one data object which is signed (this is the incoming message body to the XML signer endpoint).
    
-   A `CommitmentTypeIndication` element contains always the `AllSignedDataObjects` element. The `ObjectReference` element within `CommitmentTypeIndication` element is not supported.
    
-   The `AllDataObjectsTimeStamp` element is not supported
    
-   The `IndividualDataObjectsTimeStamp` element is not supported