# Deep Java Library

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Use a trained model for pictures, text, sound or series of numbers in your route. The [Deep Java Library](https://djl.ai/) (DJL) loads the model into your application, so you need no server, no account and no Python.

-   **Category**: AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.3
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/djl.md), [Quarkus](../../camel-quarkus/next/reference/extensions/djl.md) (JVM only)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-djl</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-djl-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-djl</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-djl` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

Each message of a customer goes into the folder `Positive` or `Negative`:

**Java**

```java
from("file:inbox")
    .toV("djl:nlp/sentiment_analysis"
        + "?artifactId=ai.djl.pytorch:distilbert",
        null, "mood")
    .toD("file:sorted/${variable.mood.best.className}");
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <to uri="djl:nlp/sentiment_analysis?artifactId=ai.djl.pytorch:distilbert"
      variableReceive="mood"/>
  <toD uri="file:sorted/${variable.mood.best.className}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - to:
            uri: djl:nlp/sentiment_analysis
            parameters:
              artifactId: ai.djl.pytorch:distilbert
            variableReceive: mood
        - toD:
            uri: file:sorted/${variable.mood.best.className}
```

The model needs two more dependencies, the engine that runs it, and the list of models:

```xml
<dependency>
    <groupId>ai.djl.pytorch</groupId>
    <artifactId>pytorch-engine</artifactId>
    <version>x.x.x</version>
</dependency>
<dependency>
    <groupId>ai.djl.pytorch</groupId>
    <artifactId>pytorch-model-zoo</artifactId>
    <version>x.x.x</version>
</dependency>
```

```bash
camel run route.camel.yaml \
  --dep=ai.djl.pytorch:pytorch-engine:0.41.0 \
  --dep=ai.djl.pytorch:pytorch-model-zoo:0.41.0
```

-   `djl:` is followed by the kind of task, and `artifactId` names the model. See [What It Can Do](#_supported_applications) and [Models](others/djl-models.md)
    
-   The answer goes into the variable `mood`, so the body is still the text. Without `variableReceive`, the answer is the body
    
-   `${variable.mood.best.probability}` tells how sure the model is, from 0 to 1
    
-   At the first start, DJL downloads the engine and the model. For this one, it takes about 700 MB
    

## Engines and Models

An engine runs the model. The start of `artifactId` says which one you need:

  
| Start of artifactId | Dependencies | Good to know |
| --- | --- | --- |
| `ai.djl.pytorch` | `ai.djl.pytorch:pytorch-engine` `ai.djl.pytorch:pytorch-model-zoo` | Take this one when you have no reason for another one. See [PyTorch engine](https://docs.djl.ai/master/engines/pytorch/pytorch-engine/index.html) |
| `ai.djl.huggingface​.pytorch` | `ai.djl.pytorch:pytorch-engine` `ai.djl.huggingface:tokenizers` | Many models from Hugging Face, made ready for DJL |
| `ai.djl.tensorflow` | `ai.djl.tensorflow:tensorflow-engine` `ai.djl.tensorflow:tensorflow-model-zoo` | See [TensorFlow engine](https://docs.djl.ai/master/engines/tensorflow/tensorflow-engine/index.html) |
| `ai.djl.mxnet` | `ai.djl.mxnet:mxnet-engine` `ai.djl.mxnet:mxnet-model-zoo` | Apache MXNet has ended, so do not begin something new with it |
| `ai.djl.zoo` | `ai.djl:model-zoo` and an engine | A few small models |

-   Use the same version as the DJL that comes with `camel-djl`. `mvn dependency:tree` shows it
    
-   Without the second dependency of a row, the route does not start: `No model matching the criteria is found`
    
-   DJL uses a graphics card (GPU) by itself when there is one
    

DJL keeps its files in the folder `.djl.ai` in your home folder. The environment variable `DJL_CACHE_DIR` sets another one. For a server without internet, start the application once on another machine, copy the folder, and start Java with `-Dai.djl.offline=true`.

## Find Things in a Picture

What is in each photo?

**Java**

```java
from("file:photos")
    .to("djl:cv/object_detection?artifactId=ai.djl.pytorch:yolov8n")
    .log("${header.CamelFileName}: ${body.numberOfObjects} things")
    .split(simple("${body.items}"))
        .log("${body.className} ${body.probability}")
    .end();
```

**XML**

```xml
<route>
  <from uri="file:photos"/>
  <to uri="djl:cv/object_detection?artifactId=ai.djl.pytorch:yolov8n"/>
  <log message="${header.CamelFileName}: ${body.numberOfObjects} things"/>
  <split>
    <simple>${body.items}</simple>
    <log message="${body.className} ${body.probability}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:photos
      steps:
        - to:
            uri: djl:cv/object_detection
            parameters:
              artifactId: ai.djl.pytorch:yolov8n
        - log:
            message: "${header.CamelFileName}: ${body.numberOfObjects} things"
        - split:
            expression:
              simple:
                expression: "${body.items}"
            steps:
              - log:
                  message: "${body.className} ${body.probability}"
```

For a photo of a street, this writes:

```text
dog_bike_car.jpg: 3 things
bicycle 0.8040656447410583
truck 0.6125455498695374
dog 0.8326967358589172
```

-   The model can be wrong, so look at the probability, and try it with your own pictures first
    
-   The header `CamelDjlInput` has the picture as a DJL `Image`
    
-   To know only what the whole picture shows, use `cv/image_classification`
    

## Ask a Question about a Text

This model from Hugging Face finds the answer in a text. It needs the dependencies in the second row above. The message body is an array with the question and the text:

**Java**

```java
from("file:manuals")
    .convertBodyTo(String.class)
    .setBody().groovy("['How long is the warranty?', body] as String[]")
    .to("djl:nlp/question_answer"
        + "?artifactId=ai.djl.huggingface.pytorch:distilbert-base-cased-distilled-squad")
    .log("${header.CamelFileName}: ${body}");
```

**XML**

```xml
<route>
  <from uri="file:manuals"/>
  <convertBodyTo type="String"/>
  <setBody>
    <groovy>['How long is the warranty?', body] as String[]</groovy>
  </setBody>
  <to uri="djl:nlp/question_answer?artifactId=ai.djl.huggingface.pytorch:distilbert-base-cased-distilled-squad"/>
  <log message="${header.CamelFileName}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:manuals
      steps:
        - convertBodyTo:
            type: String
        - setBody:
            expression:
              groovy:
                expression: "['How long is the warranty?', body] as String[]"
        - to:
            uri: djl:nlp/question_answer
            parameters:
              artifactId: ai.djl.huggingface.pytorch:distilbert-base-cased-distilled-squad
        - log:
            message: "${header.CamelFileName}: ${body}"
```

For `The warranty of this machine is three years.`, the answer is `three years`. The model only reads the text, and it does not write new sentences.

> **Caution**
> This model reads about 350 words. Of a longer text, it only reads the beginning. You get no error, but a wrong answer, so split a long text first.

For Hugging Face models that are not ready for DJL, see the [Hugging Face](huggingface-component.md) component, which needs Python.

## Your Own Model

When you have trained a model yourself, bind it and its translator in the registry of Camel. The translator turns the message body into the numbers that the model needs, and the result back into an object:

_Java-only: creating a custom DJL model with translator and binding to the registry_

```java
// the network, and the numbers that it learned
Model model = Model.newInstance("digits");
model.setBlock(new Mlp(28 * 28, 10, new int[] { 128, 64 }));
model.load(Path.of("models/digits"), "mlp");

// a picture goes in, and the digits 0 to 9 with their probability come out
Translator<Image, Classifications> translator =
    ImageClassificationTranslator.builder()
        .addTransform(new ToTensor())
        .optSynset(List.of("0", "1", "2", "3", "4", "5", "6", "7", "8", "9"))
        .optApplySoftmax(true)
        .build();

// Camel finds both by their names
context.getRegistry().bind("MyModel", model);
context.getRegistry().bind("MyTranslator", translator);

from("file:digits")
    .to("djl:cv/image_classification?model=MyModel&translator=MyTranslator");
```

The `model` and `translator` beans are looked up in the registry once, at the first message, and are kept until the route is stopped. A missing bean fails the message with a `NoSuchBeanException` that names the bean.

Add an engine, and for the class `Mlp` also `ai.djl:model-zoo`.

## The exact rules

The rest of the page is for looking up.

## What It Can Do

Currently, the component supports the following applications.

  
| Application | Input types | Output type |
| --- | --- | --- |
| `cv/image_classification` | `ai.djl.modality.cv.Image byte[] InputStream File` | `ai.djl.modality.Classifications` |
| `cv/object_detection` | `ai.djl.modality.cv.Image byte[] InputStream File` | `ai.djl.modality.cv.output.DetectedObjects` |
| `cv/semantic_segmentation` | `ai.djl.modality.cv.Image byte[] InputStream File` | `ai.djl.modality.cv.output.CategoryMask` |
| `cv/instance_segmentation` | `ai.djl.modality.cv.Image byte[] InputStream File` | `ai.djl.modality.cv.output.DetectedObjects` |
| `cv/pose_estimation` | `ai.djl.modality.cv.Image byte[] InputStream File` | `ai.djl.modality.cv.output.Joints` |
| `cv/action_recognition` | `ai.djl.modality.cv.Image byte[] InputStream File` | `ai.djl.modality.Classifications` |
| `cv/word_recognition` | `ai.djl.modality.cv.Image byte[] InputStream File` | `String` |
| `cv/image_generation` | `int[]` | `ai.djl.modality.cv.Image[]` |
| `cv/image_enhancement` | `ai.djl.modality.cv.Image byte[] InputStream File` | `ai.djl.modality.cv.Image` |
| `nlp/fill_mask` | `String byte[] InputStream` | `String[]` |
| `nlp/question_answer` | `ai.djl.modality.nlp.qa.QAInput String[]` | `String` |
| `nlp/text_classification` | `String byte[] InputStream` | `ai.djl.modality.Classifications` |
| `nlp/sentiment_analysis` | `String byte[] InputStream` | `ai.djl.modality.Classifications` |
| `nlp/token_classification` | `String byte[] InputStream` | `ai.djl.modality.Classifications` |
| `nlp/text_generation` | `String byte[] InputStream` | `String` |
| `nlp/machine_translation` | `String byte[] InputStream` | `String` |
| `nlp/multiple_choice` | `String byte[] InputStream` | `String` |
| `nlp/text_embedding` | `String byte[] InputStream` | `ai.djl.ndarray.NDArray` |
| `nlp/word_embedding` (custom model only) | `String byte[] InputStream` | `byte[]` (the encoded `ai.djl.ndarray.NDList`) |
| `audio` | `ai.djl.modality.audio.Audio byte[] InputStream File` | `String` |
| `timeseries/forecasting` | `ai.djl.timeseries.TimeSeriesData` | `ai.djl.timeseries.Forecast` |
| `tabular/linear_regression` (custom model only) | Any body: the input type of the translator | The output type of the translator |
| `tabular/softmax_regression` (custom model only) | Any body: the input type of the translator | The output type of the translator |

## URI format

```
djl:application
```

Jump to: [Endpoint Options](#_generated_endpoint) (6) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

Where `application` represents the [application](https://javadoc.io/doc/ai.djl/api/latest/ai/djl/Application.html) in the context of DJL, the common functional signature for a group of deep learning models.

## Models in the Model Zoos

The models for each kind of task are on the page [DJL - Models](others/djl-models.md).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Deep Java Library endpoint is configured using URI syntax:

```
djl:application
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **application** (producer) | **Required** The DJL application, the kind of task the model performs, as its path: cv/image\_classification, cv/object\_detection, cv/semantic\_segmentation, cv/instance\_segmentation, cv/pose\_estimation, cv/action\_recognition, cv/word\_recognition, cv/image\_generation, cv/image\_enhancement, nlp/fill\_mask, nlp/question\_answer, nlp/text\_classification, nlp/sentiment\_analysis, nlp/token\_classification, nlp/word\_embedding, nlp/text\_generation, nlp/machine\_translation, nlp/multiple\_choice, nlp/text\_embedding, audio, timeseries/forecasting, tabular/linear\_regression or tabular/softmax\_regression. It sets the input and output types of the prediction and, with a model zoo model, the application in the DJL Criteria. nlp/word\_embedding and the tabular applications need a custom model. Any other value fails when the producer is created. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **artifactId** (producer) | The artifact ID of a pre-trained model in a DJL model zoo, as artifactId or groupId:artifactId, such as ai.djl.pytorch:resnet. The groupId selects the model zoo (ai.djl.zoo, ai.djl.pytorch, ai.djl.tensorflow, ai.djl.mxnet and so on); without it all model zoos on the classpath are searched. A version after a second colon is ignored. The model zoo and its engine must be on the classpath. The model is found with a DJL Criteria of the application and this artifact ID, downloaded to the DJL cache if needed and loaded when the producer is created, and closed when the producer stops. When set, the model and translator options are ignored. |  | String |
| **model** (producer) | The name of the ai.djl.Model bean in the registry to use as a custom model, together with translator. Used, and required, when artifactId is not set. The bean is looked up at the first message, a new Predictor is created from it for each message, and Camel does not close the model. |  | String |
| **showProgress** (producer) | Whether to print a DJL progress bar to standard output while the model zoo model is downloaded. Only used with artifactId. The DJL\_DISABLE\_PROGRESS\_BAR environment variable or the disableProgressBar system property set to true hides it even when this option is true. | false | boolean |
| **translator** (producer) | The name of the ai.djl.translate.Translator bean in the registry that the Predictor of the custom model uses to turn the input into an NDList and the model output into the result. Its input and output types must match the application, such as Image and Classifications for cv/image\_classification, or String and NDList for nlp/word\_embedding. Used, and required, when artifactId is not set. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.djl.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Deep Java Library component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelDjlInput** (producer) Constant: [`INPUT`](https://javadoc.io/doc/org.apache.camel/camel-djl/latest/org/apache/camel/component/djl/DJLConstants.html#INPUT) | The input that the model took for the prediction, set by the producer: the DJL Image or Audio, the String, the QAInput, the int\[\] of seeds, the TimeSeriesData or, for the tabular applications, the body. The type converter that turns a DetectedObject into an Image crops it from the Image in this header. |  |  |
| **CamelDjlFileType** (producer) Constant: [`FILE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-djl/latest/org/apache/camel/component/djl/DJLConstants.html#FILE_TYPE) | The image format, such as png or jpg, that the type converter writes when it converts a DJL Image (such as the result of cv/image\_enhancement, or one element of the Image\[\] of cv/image\_generation) to bytes. The conversion fails without this header. With the DJL BufferedImageFactory (used when the DJL OpenCV extension is not on the classpath) it is a javax.imageio format name, and the conversion fails when no ImageIO writer can encode the image in that format. |  |  |

## Message Body

The message body at each side of the Deep Java Library component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `bytes`, `stream`, `file`, `pojo`, `text` or `list` | 
Depends on the application. The cv applications and audio take an image or audio clip as bytes, a stream, a File or a Path, or a DJL Image or Audio (a BufferedImage or a file name as text is not converted); cv/image\_generation an int\[\] of seeds. The nlp applications take text: a String, bytes or a stream, nlp/question\_answer a QAInput or a String\[\] of the question and the paragraph, timeseries/forecasting a TimeSeriesData. No body fails.

-   With `application=cv/image_classification`: `bytes`, `stream`, `file` or `pojo`
    
-   With `application=cv/object_detection`: `bytes`, `stream`, `file` or `pojo`
    
-   With `application=cv/semantic_segmentation`: `bytes`, `stream`, `file` or `pojo`
    
-   With `application=cv/instance_segmentation`: `bytes`, `stream`, `file` or `pojo`
    
-   With `application=cv/pose_estimation`: `bytes`, `stream`, `file` or `pojo`
    
-   With `application=cv/action_recognition`: `bytes`, `stream`, `file` or `pojo`
    
-   With `application=cv/word_recognition`: `bytes`, `stream`, `file` or `pojo`
    
-   With `application=cv/image_enhancement`: `bytes`, `stream`, `file` or `pojo`
    
-   With `application=cv/image_generation`: `list` (`int[]`)
    
-   With `application=nlp/fill_mask`: `text`, `bytes` or `stream`
    
-   With `application=nlp/text_classification`: `text`, `bytes` or `stream`
    
-   With `application=nlp/sentiment_analysis`: `text`, `bytes` or `stream`
    
-   With `application=nlp/token_classification`: `text`, `bytes` or `stream`
    
-   With `application=nlp/word_embedding`: `text`, `bytes` or `stream`
    
-   With `application=nlp/text_generation`: `text`, `bytes` or `stream`
    
-   With `application=nlp/machine_translation`: `text`, `bytes` or `stream`
    
-   With `application=nlp/multiple_choice`: `text`, `bytes` or `stream`
    
-   With `application=nlp/text_embedding`: `text`, `bytes` or `stream`
    
-   With `application=nlp/question_answer`: `pojo` or `list`
    
-   With `application=audio`: `bytes`, `stream`, `file` or `pojo`
    
-   With `application=timeseries/forecasting`: `pojo` (`ai.djl.timeseries.TimeSeriesData`)
    
-   With `application=tabular/linear_regression`: `any`
    
-   With `application=tabular/softmax_regression`: `any`
    





 |
| **Producer output** | `pojo`, `text`, `list` or `bytes` | 

The prediction of the model, as a DJL object: Classifications, DetectedObjects, CategoryMask, Joints, an Image, an NDArray or a Forecast, or text for word\_recognition, question\_answer, text\_generation, machine\_translation, multiple\_choice and audio; nlp/word\_embedding gives the encoded NDList as bytes. With a custom model, it is what its translator returns. The input the model took, such as the Image, is in the CamelDjlInput header.

-   With `application=cv/image_classification`: `pojo` (`ai.djl.modality.Classifications`)
    
-   With `application=cv/object_detection`: `pojo` (`ai.djl.modality.cv.output.DetectedObjects`)
    
-   With `application=cv/semantic_segmentation`: `pojo` (`ai.djl.modality.cv.output.CategoryMask`)
    
-   With `application=cv/instance_segmentation`: `pojo` (`ai.djl.modality.cv.output.DetectedObjects`)
    
-   With `application=cv/pose_estimation`: `pojo` (`ai.djl.modality.cv.output.Joints`)
    
-   With `application=cv/action_recognition`: `pojo` (`ai.djl.modality.Classifications`)
    
-   With `application=cv/word_recognition`: `text` (`java.lang.String`)
    
-   With `application=cv/image_generation`: `list` (`ai.djl.modality.cv.Image[]`)
    
-   With `application=cv/image_enhancement`: `pojo` (`ai.djl.modality.cv.Image`)
    
-   With `application=nlp/fill_mask`: `list` (`java.lang.String[]`)
    
-   With `application=nlp/question_answer`: `text` (`java.lang.String`)
    
-   With `application=nlp/text_classification`: `pojo` (`ai.djl.modality.Classifications`)
    
-   With `application=nlp/sentiment_analysis`: `pojo` (`ai.djl.modality.Classifications`)
    
-   With `application=nlp/token_classification`: `pojo` (`ai.djl.modality.Classifications`)
    
-   With `application=nlp/word_embedding`: `bytes` (`byte[]`)
    
-   With `application=nlp/text_generation`: `text` (`java.lang.String`)
    
-   With `application=nlp/machine_translation`: `text` (`java.lang.String`)
    
-   With `application=nlp/multiple_choice`: `text` (`java.lang.String`)
    
-   With `application=nlp/text_embedding`: `pojo` (`ai.djl.ndarray.NDArray`)
    
-   With `application=audio`: `text` (`java.lang.String`)
    
-   With `application=timeseries/forecasting`: `pojo` (`ai.djl.timeseries.Forecast`)
    
-   With `application=tabular/linear_regression`: `unknown`
    
-   With `application=tabular/softmax_regression`: `unknown`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).