# ![aws lambda sink](_images/kamelets/aws-lambda-sink.svg) AWS Lambda Sink

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Provided by: "Apache Software Foundation"**

**Support Level for this Kamelet is: "Stable"**

Calls an AWS Lambda function for each message, with the body as the event of the function, and waits for its result.

Use it to run your own serverless code on each message, such as enriching an order, checking a document or calling another API, without running a server for it.

Input: the body is the event given to the function, as JSON text, such as `{"orderId":"A-1"}`, or as a Map or a List, which is written as JSON. Other text is sent as a JSON string: `hello` becomes `"hello"`. A number fails: send it as text.

Output: when it is used inside a route, the body afterwards is what the function returned, as text (JSON text for most functions). The `CamelAwsLambdaStatusCode` header holds the status code of the call, and the `Content-Type` header is `application/json`.

Good to know: an error raised inside the function does not fail the message: the body is then the error that the function reported, and the `CamelAwsLambdaFunctionError` header is set, for example to `Unhandled`. A function that does not exist fails the message. Each call waits until the function ends, unless `invocationType` is `Event`: the function is then called asynchronously, and the call answers at once with status code 202 and an empty body. With `DryRun`, the function is not run; the call only checks that it can be (status code 204). With `logType` set to `Tail`, the `CamelAwsLambdaLogResult` header holds the last 4 KB of the log of the call, base64-encoded. Set `operation` to read the settings, versions or aliases of the function instead of calling it, or to publish a new version; the body afterwards is then the answer of AWS, an object of the AWS SDK for Java, such as a `GetFunctionConfigurationResponse` (not JSON text). To reach AWS through an HTTP proxy, set `proxyHost` and `proxyPort`, and set `proxyProtocol` to `HTTP` for a proxy that takes plain HTTP, such as Squid. Headers that start with `CamelAwsLambda` are removed from the message first, so they cannot change what the Kamelet does.

## Configuration Options

The following table summarizes the configuration options available for the `aws-lambda-sink` Kamelet:

     
| Property | Name | Description | Type | Default | Example |
| --- | --- | --- | --- | --- | --- |
| **function** | Function Name | **Required** The name of the Lambda function to call, as shown in the Lambda console. The ARN of the function also works. | string |  | my-function |
| **region** | AWS Region | **Required** The AWS region of the function, such as `eu-west-1`. Enum values: \* ap-south-1 \* eu-south-1 \* us-gov-east-1 \* me-central-1 \* ca-central-1 \* eu-central-1 \* us-iso-west-1 \* us-west-1 \* us-west-2 \* af-south-1 \* eu-north-1 \* eu-west-3 \* eu-west-2 \* eu-west-1 \* ap-northeast-3 \* ap-northeast-2 \* ap-northeast-1 \* me-south-1 \* sa-east-1 \* ap-east-1 \* cn-north-1 \* us-gov-west-1 \* ap-southeast-1 \* ap-southeast-2 \* us-iso-east-1 \* ap-southeast-3 \* us-east-1 \* us-east-2 \* cn-northwest-1 \* us-isob-east-1 \* aws-global \* aws-cn-global \* aws-us-gov-global \* aws-iso-global \* aws-iso-b-global | string |  | eu-west-1 |
| **accessKey** | Access Key | The access key ID of an IAM user, which AWS gives when you create an access key for the user (in the AWS console: IAM, Users, Security credentials). Use it together with `secretKey`, or leave both empty and set `useDefaultCredentialsProvider` or `useProfileCredentialsProvider` instead. | string |  |  |
| **invocationType** | Invocation Type | How the function is called: `RequestResponse` waits until the function ends and gives its result; `Event` calls it asynchronously and answers at once with status code 202 and an empty body; `DryRun` only checks that the function can be called (status code 204). When not set, `RequestResponse`. Enum values: \* RequestResponse \* Event \* DryRun | string |  |  |
| **logType** | Log Type | Set to `Tail` to get the last 4 KB of the log of a `RequestResponse` call in the `CamelAwsLambdaLogResult` header, base64-encoded. Enum values: \* None \* Tail | string |  |  |
| **operation** | Operation | What to do with each message: `invokeFunction` calls the function; `getFunction` and `getFunctionConfiguration` read the settings of the function, such as its runtime, memory and timeout (`getFunction` adds the location of its code and its tags); `listVersions` and `listAliases` list its published versions and aliases; `publishVersion` publishes the current code and settings as a new version; `listFunctions` lists all the functions of the region. Only `invokeFunction` uses the body. When it is not set, the function is called. Enum values: \* invokeFunction \* getFunction \* getFunctionConfiguration \* listVersions \* listAliases \* publishVersion \* listFunctions | string |  | getFunctionConfiguration |
| **overrideEndpoint** | Endpoint Overwrite | If true, it connects to the address in `uriEndpointOverride` instead of to AWS. Use it for a local stand-in of AWS such as LocalStack. | boolean | false |  |
| **profileCredentialsName** | Profile Credentials Name | The name of the profile to use from the AWS credentials file. Only used when `useProfileCredentialsProvider` is true. | string |  |  |
| **proxyHost** | Proxy Host | The host name or IP address of an HTTP proxy to send the calls to AWS through, such as the proxy of a company network. Used only together with `proxyPort`. When it is not set, the calls go straight to AWS. | string |  | proxy.example.com |
| **proxyPort** | Proxy Port | The port of the proxy in `proxyHost`, such as `3128` for Squid. Used only together with `proxyHost`. | integer |  | 3128 |
| **proxyProtocol** | Proxy Protocol | How to talk to the proxy itself: `HTTP` or `HTTPS`. It is not the protocol of the calls to AWS, which stay encrypted, as the proxy only passes them on. When it is not set, it is `HTTPS`, which needs a proxy that takes TLS connections. Most company proxies, such as Squid, take plain HTTP: set `HTTP` for them. With the wrong one, every call fails, for example with `Unsupported or unrecognized SSL message`. Enum values: \* HTTP \* HTTPS | string |  | HTTP |
| **secretKey** | Secret Key | The secret access key that goes with `accessKey`. AWS shows it only once, when the access key is created. | string |  |  |
| **sessionToken** | Session Token | The session token of temporary credentials, which AWS gives together with their access key and secret key. Only used when `useSessionCredentials` is true. | string |  |  |
| **uriEndpointOverride** | Overwrite Endpoint URI | The address to connect to instead of AWS, as a URL such as `[http://localhost:4566](http://localhost:4566)` for LocalStack. Only used when `overrideEndpoint` is true. | string |  | http://localhost:4566 |
| **useDefaultCredentialsProvider** | Default Credentials Provider | If true, the credentials are found the way the AWS SDK finds them: from the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` environment variables, the shared credentials file, or the IAM role of the machine, container or pod it runs on. Then `accessKey` and `secretKey` are not needed. | boolean | false |  |
| **useProfileCredentialsProvider** | Profile Credentials Provider | If true, the credentials are read from a profile of the AWS credentials file (`~/.aws/credentials`), the one named in `profileCredentialsName`. | boolean | false |  |
| **useSessionCredentials** | Session Credentials | If true, it logs in with temporary credentials, such as those of an assumed IAM role: `accessKey`, `secretKey` and `sessionToken` together. | boolean | false |  |

## Dependencies

At runtime, the `aws-lambda-sink` Kamelet relies upon the presence of the following dependencies:

-   camel:jackson3
    
-   camel:aws2-lambda
    
-   camel:kamelet
    

## Camel JBang usage

### **Prerequisites**

-   You’ve installed [JBang](https://www.jbang.dev/).
    
-   You have executed the following command:
    

```shell
jbang app install camel@apache/camel
```

Supposing you have a file named route.yaml with this content:

```yaml
- route:
    from:
      uri: "kamelet:timer-source"
      parameters:
        period: 10000
        message: 'test'
      steps:
        - to:
            uri: "kamelet:aws-lambda-sink"
```

You can now run it directly through the following command

```shell
camel run route.yaml
```

## AWS Lambda Sink Kamelet Description

### Authentication methods

In this Kamelet you can avoid using explicit static credentials by specifying the `useDefaultCredentialsProvider` option and set it to `true`.

The order of evaluation for Default Credentials Provider is the following:

-   Java system properties - `aws.accessKeyId` and `aws.secretKey`.
    
-   Environment variables - `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.
    
-   Web Identity Token from AWS STS.
    
-   The shared credentials and config files.
    
-   Amazon ECS container credentials - loaded from the Amazon ECS if the environment variable `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` is set.
    
-   Amazon EC2 Instance profile credentials.
    

You can also use the Profile Credentials Provider, by setting the `useProfileCredentialsProvider` option to `true` and `profileCredentialsName` to the profile name.

Only one of access key/secret key or default credentials provider could be used

For more information, see the [AWS credentials documentation](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html)

### Reading the Settings of a Function or Publishing a Version

By default, the Kamelet calls the function for each message and waits for its result. Set `operation` to do something else with the function named in `function`:

-   `getFunction` and `getFunctionConfiguration`: read the settings of the function, such as its runtime, memory and timeout; `getFunction` adds the location of its code and its tags.
    
-   `listVersions` and `listAliases`: list the published versions and the aliases of the function.
    
-   `publishVersion`: publish the current code and settings of the function as a new version.
    
-   `listFunctions`: list all the functions of the region.
    

These operations do not use the body. The body afterwards is the answer of AWS, an object of the AWS SDK for Java, such as a `GetFunctionConfigurationResponse`, not JSON text.

The function cannot be called asynchronously (invocation type `Event`): each call waits until the function ends.

The step that sends to the Kamelet, in a route, to publish a new version of the function:

```yaml
- to:
    uri: "kamelet:aws-lambda-sink"
    parameters:
      function: "my-function"
      region: "eu-west-1"
      useDefaultCredentialsProvider: true
      operation: "publishVersion"
```

### Through an HTTP Proxy

Where AWS can be reached only through an HTTP proxy, as in many company networks, set `proxyHost` and `proxyPort` to the proxy. `proxyProtocol` is how the Kamelet talks to the proxy itself, not to AWS: it is `HTTPS` when it is not set, so set it to `HTTP` for a proxy that takes plain HTTP, such as Squid. The calls to AWS stay encrypted, as the proxy only passes them on. The Kamelet has no option for a proxy user or password.

The step that sends to the Kamelet, in a route:

```yaml
- to:
    uri: "kamelet:aws-lambda-sink"
    parameters:
      function: "my-function"
      region: "eu-west-1"
      useDefaultCredentialsProvider: true
      proxyHost: "proxy.example.com"
      proxyPort: 3128
      proxyProtocol: "HTTP"
```

## Kamelet source file

[https://github.com/apache/camel-kamelets/blob/main/kamelets/aws-lambda-sink.kamelet.yaml](https://github.com/apache/camel-kamelets/blob/main/kamelets/aws-lambda-sink.kamelet.yaml)