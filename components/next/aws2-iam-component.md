# AWS Identity and Access Management (IAM)

The AWS2 IAM component supports create, run, start, stop and terminate [AWS IAM](https://aws.amazon.com/iam/) instances.

Prerequisites

You must have a valid Amazon Web Services developer account, and be signed up to use Amazon IAM. More information is available at [Amazon IAM](https://aws.amazon.com/iam/).

-   **Category**: Cloud, Management
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-iam.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-iam.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws iam` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-iam</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-iam-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-iam</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-iam` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

```
aws2-iam://label[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (30) | [Message Body](#_generated_body)

> **Note**
> The AWS2 IAM component works on the aws-global region, and it has aws-global as the default region

Required IAM component options

You have to provide the amazonKmsClient in the Registry or your accessKey and secretKey to access the [Amazon IAM](https://aws.amazon.com/iam/) service.

## Usage

### Static credentials, Default Credential Provider and Profile Credentials Provider

You have the possibility of avoiding the usage of explicit static credentials by specifying the useDefaultCredentialsProvider option and set it to true.

The order of evaluation for Default Credentials Provider is the following:

-   Java system properties - `aws.accessKeyId` and `aws.secretAccessKey`.
    
-   Environment variables - `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.
    
-   Web Identity Token from AWS STS.
    
-   The shared credentials and config files.
    
-   Amazon ECS container credentials - loaded from the Amazon ECS if the environment variable `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` is set.
    
-   Amazon EC2 Instance profile credentials.
    

You have also the possibility of using Profile Credentials Provider, by specifying the useProfileCredentialsProvider option to true and profileCredentialsName to the profile name.

Only one of static, default and profile credentials could be used at the same time.

For more information about this you can look at [AWS credentials documentation](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html)

### IAM Producer operations

Camel-AWS2 IAM component provides the following operation on the producer side:

-   listAccessKeys
    
-   createUser
    
-   deleteUser
    
-   listUsers
    
-   getUser
    
-   createAccessKey
    
-   deleteAccessKey
    
-   updateAccessKey
    
-   createGroup
    
-   deleteGroup
    
-   listGroups
    
-   addUserToGroup
    
-   removeUserFromGroup
    
-   createRole
    
-   deleteRole
    
-   getRole
    
-   listRoles
    
-   createPolicy
    
-   deletePolicy
    
-   getPolicy
    
-   listPolicies
    
-   attachUserPolicy
    
-   detachUserPolicy
    
-   attachGroupPolicy
    
-   detachGroupPolicy
    
-   attachRolePolicy
    
-   detachRolePolicy
    
-   createInstanceProfile
    
-   deleteInstanceProfile
    
-   getInstanceProfile
    
-   listInstanceProfiles
    
-   addRoleToInstanceProfile
    
-   removeRoleFromInstanceProfile
    

## Examples

### Producer Examples

-   createUser: this operation will create a user in IAM
    

**Java**

```java
from("direct:createUser")
    .setHeader("CamelAwsIAMUsername", constant("camel"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=createUser");
```

**XML**

```xml
<route>
    <from uri="direct:createUser"/>
    <setHeader name="CamelAwsIAMUsername">
        <constant>camel</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=createUser"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:createUser
      steps:
        - setHeader:
            name: CamelAwsIAMUsername
            expression:
              constant:
                expression: camel
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: createUser
```

-   deleteUser: this operation will delete a user in IAM
    

**Java**

```java
from("direct:deleteUser")
    .setHeader("CamelAwsIAMUsername", constant("camel"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=deleteUser");
```

**XML**

```xml
<route>
    <from uri="direct:deleteUser"/>
    <setHeader name="CamelAwsIAMUsername">
        <constant>camel</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=deleteUser"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:deleteUser
      steps:
        - setHeader:
            name: CamelAwsIAMUsername
            expression:
              constant:
                expression: camel
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: deleteUser
```

-   listUsers: this operation will list the users in IAM
    

**Java**

```java
from("direct:listUsers")
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=listUsers");
```

**XML**

```xml
<route>
    <from uri="direct:listUsers"/>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=listUsers"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:listUsers
      steps:
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: listUsers
```

-   createGroup: this operation will add a group in IAM
    

**Java**

```java
from("direct:createGroup")
    .setHeader("CamelAwsIAMGroupName", constant("camel"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=createGroup");
```

**XML**

```xml
<route>
    <from uri="direct:createGroup"/>
    <setHeader name="CamelAwsIAMGroupName">
        <constant>camel</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=createGroup"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:createGroup
      steps:
        - setHeader:
            name: CamelAwsIAMGroupName
            expression:
              constant:
                expression: camel
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: createGroup
```

-   deleteGroup: this operation will delete a group in IAM
    

**Java**

```java
from("direct:deleteGroup")
    .setHeader("CamelAwsIAMGroupName", constant("camel"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=deleteGroup");
```

**XML**

```xml
<route>
    <from uri="direct:deleteGroup"/>
    <setHeader name="CamelAwsIAMGroupName">
        <constant>camel</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=deleteGroup"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:deleteGroup
      steps:
        - setHeader:
            name: CamelAwsIAMGroupName
            expression:
              constant:
                expression: camel
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: deleteGroup
```

-   listGroups: this operation will list the groups in IAM
    

**Java**

```java
from("direct:listGroups")
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=listGroups");
```

**XML**

```xml
<route>
    <from uri="direct:listGroups"/>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=listGroups"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:listGroups
      steps:
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: listGroups
```

#### Role Operations

-   createRole: this operation will create a role in IAM
    

**Java**

```java
from("direct:createRole")
    .setHeader("CamelAwsIAMRoleName", constant("myRole"))
    .setHeader("CamelAwsIAMAssumeRolePolicyDocument", constant("{...}"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=createRole");
```

**XML**

```xml
<route>
    <from uri="direct:createRole"/>
    <setHeader name="CamelAwsIAMRoleName">
        <constant>myRole</constant>
    </setHeader>
    <setHeader name="CamelAwsIAMAssumeRolePolicyDocument">
        <constant>{...}</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=createRole"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:createRole
      steps:
        - setHeader:
            name: CamelAwsIAMRoleName
            expression:
              constant:
                expression: myRole
        - setHeader:
            name: CamelAwsIAMAssumeRolePolicyDocument
            expression:
              constant:
                expression: "{...}"
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: createRole
```

-   deleteRole: this operation will delete a role in IAM
    

**Java**

```java
from("direct:deleteRole")
    .setHeader("CamelAwsIAMRoleName", constant("myRole"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=deleteRole");
```

**XML**

```xml
<route>
    <from uri="direct:deleteRole"/>
    <setHeader name="CamelAwsIAMRoleName">
        <constant>myRole</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=deleteRole"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:deleteRole
      steps:
        - setHeader:
            name: CamelAwsIAMRoleName
            expression:
              constant:
                expression: myRole
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: deleteRole
```

-   getRole: this operation will get a role in IAM
    

**Java**

```java
from("direct:getRole")
    .setHeader("CamelAwsIAMRoleName", constant("myRole"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=getRole");
```

**XML**

```xml
<route>
    <from uri="direct:getRole"/>
    <setHeader name="CamelAwsIAMRoleName">
        <constant>myRole</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=getRole"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:getRole
      steps:
        - setHeader:
            name: CamelAwsIAMRoleName
            expression:
              constant:
                expression: myRole
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: getRole
```

-   listRoles: this operation will list the roles in IAM
    

**Java**

```java
from("direct:listRoles")
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=listRoles");
```

**XML**

```xml
<route>
    <from uri="direct:listRoles"/>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=listRoles"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:listRoles
      steps:
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: listRoles
```

#### Policy Operations

-   createPolicy: this operation will create a policy in IAM
    

**Java**

```java
from("direct:createPolicy")
    .setHeader("CamelAwsIAMPolicyName", constant("myPolicy"))
    .setHeader("CamelAwsIAMPolicyDocument", constant("{...}"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=createPolicy");
```

**XML**

```xml
<route>
    <from uri="direct:createPolicy"/>
    <setHeader name="CamelAwsIAMPolicyName">
        <constant>myPolicy</constant>
    </setHeader>
    <setHeader name="CamelAwsIAMPolicyDocument">
        <constant>{...}</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=createPolicy"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:createPolicy
      steps:
        - setHeader:
            name: CamelAwsIAMPolicyName
            expression:
              constant:
                expression: myPolicy
        - setHeader:
            name: CamelAwsIAMPolicyDocument
            expression:
              constant:
                expression: "{...}"
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: createPolicy
```

-   deletePolicy: this operation will delete a policy in IAM
    

**Java**

```java
from("direct:deletePolicy")
    .setHeader("CamelAwsIAMPolicyArn", constant("arn:aws:iam::123456789012:policy/myPolicy"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=deletePolicy");
```

**XML**

```xml
<route>
    <from uri="direct:deletePolicy"/>
    <setHeader name="CamelAwsIAMPolicyArn">
        <constant>arn:aws:iam::123456789012:policy/myPolicy</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=deletePolicy"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:deletePolicy
      steps:
        - setHeader:
            name: CamelAwsIAMPolicyArn
            expression:
              constant:
                expression: "arn:aws:iam::123456789012:policy/myPolicy"
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: deletePolicy
```

-   getPolicy: this operation will get a policy in IAM
    

**Java**

```java
from("direct:getPolicy")
    .setHeader("CamelAwsIAMPolicyArn", constant("arn:aws:iam::123456789012:policy/myPolicy"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=getPolicy");
```

**XML**

```xml
<route>
    <from uri="direct:getPolicy"/>
    <setHeader name="CamelAwsIAMPolicyArn">
        <constant>arn:aws:iam::123456789012:policy/myPolicy</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=getPolicy"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:getPolicy
      steps:
        - setHeader:
            name: CamelAwsIAMPolicyArn
            expression:
              constant:
                expression: "arn:aws:iam::123456789012:policy/myPolicy"
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: getPolicy
```

-   listPolicies: this operation will list the policies in IAM
    

**Java**

```java
from("direct:listPolicies")
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=listPolicies");
```

**XML**

```xml
<route>
    <from uri="direct:listPolicies"/>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=listPolicies"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:listPolicies
      steps:
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: listPolicies
```

#### Policy Attachment Operations

-   attachUserPolicy: this operation will attach a policy to a user
    

**Java**

```java
from("direct:attachUserPolicy")
    .setHeader("CamelAwsIAMUsername", constant("camel"))
    .setHeader("CamelAwsIAMPolicyArn", constant("arn:aws:iam::123456789012:policy/myPolicy"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=attachUserPolicy");
```

**XML**

```xml
<route>
    <from uri="direct:attachUserPolicy"/>
    <setHeader name="CamelAwsIAMUsername">
        <constant>camel</constant>
    </setHeader>
    <setHeader name="CamelAwsIAMPolicyArn">
        <constant>arn:aws:iam::123456789012:policy/myPolicy</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=attachUserPolicy"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:attachUserPolicy
      steps:
        - setHeader:
            name: CamelAwsIAMUsername
            expression:
              constant:
                expression: camel
        - setHeader:
            name: CamelAwsIAMPolicyArn
            expression:
              constant:
                expression: "arn:aws:iam::123456789012:policy/myPolicy"
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: attachUserPolicy
```

-   detachUserPolicy: this operation will detach a policy from a user
    

**Java**

```java
from("direct:detachUserPolicy")
    .setHeader("CamelAwsIAMUsername", constant("camel"))
    .setHeader("CamelAwsIAMPolicyArn", constant("arn:aws:iam::123456789012:policy/myPolicy"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=detachUserPolicy");
```

**XML**

```xml
<route>
    <from uri="direct:detachUserPolicy"/>
    <setHeader name="CamelAwsIAMUsername">
        <constant>camel</constant>
    </setHeader>
    <setHeader name="CamelAwsIAMPolicyArn">
        <constant>arn:aws:iam::123456789012:policy/myPolicy</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=detachUserPolicy"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:detachUserPolicy
      steps:
        - setHeader:
            name: CamelAwsIAMUsername
            expression:
              constant:
                expression: camel
        - setHeader:
            name: CamelAwsIAMPolicyArn
            expression:
              constant:
                expression: "arn:aws:iam::123456789012:policy/myPolicy"
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: detachUserPolicy
```

-   attachGroupPolicy: this operation will attach a policy to a group
    

**Java**

```java
from("direct:attachGroupPolicy")
    .setHeader("CamelAwsIAMGroupName", constant("myGroup"))
    .setHeader("CamelAwsIAMPolicyArn", constant("arn:aws:iam::123456789012:policy/myPolicy"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=attachGroupPolicy");
```

**XML**

```xml
<route>
    <from uri="direct:attachGroupPolicy"/>
    <setHeader name="CamelAwsIAMGroupName">
        <constant>myGroup</constant>
    </setHeader>
    <setHeader name="CamelAwsIAMPolicyArn">
        <constant>arn:aws:iam::123456789012:policy/myPolicy</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=attachGroupPolicy"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:attachGroupPolicy
      steps:
        - setHeader:
            name: CamelAwsIAMGroupName
            expression:
              constant:
                expression: myGroup
        - setHeader:
            name: CamelAwsIAMPolicyArn
            expression:
              constant:
                expression: "arn:aws:iam::123456789012:policy/myPolicy"
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: attachGroupPolicy
```

-   detachGroupPolicy: this operation will detach a policy from a group
    

**Java**

```java
from("direct:detachGroupPolicy")
    .setHeader("CamelAwsIAMGroupName", constant("myGroup"))
    .setHeader("CamelAwsIAMPolicyArn", constant("arn:aws:iam::123456789012:policy/myPolicy"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=detachGroupPolicy");
```

**XML**

```xml
<route>
    <from uri="direct:detachGroupPolicy"/>
    <setHeader name="CamelAwsIAMGroupName">
        <constant>myGroup</constant>
    </setHeader>
    <setHeader name="CamelAwsIAMPolicyArn">
        <constant>arn:aws:iam::123456789012:policy/myPolicy</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=detachGroupPolicy"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:detachGroupPolicy
      steps:
        - setHeader:
            name: CamelAwsIAMGroupName
            expression:
              constant:
                expression: myGroup
        - setHeader:
            name: CamelAwsIAMPolicyArn
            expression:
              constant:
                expression: "arn:aws:iam::123456789012:policy/myPolicy"
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: detachGroupPolicy
```

-   attachRolePolicy: this operation will attach a policy to a role
    

**Java**

```java
from("direct:attachRolePolicy")
    .setHeader("CamelAwsIAMRoleName", constant("myRole"))
    .setHeader("CamelAwsIAMPolicyArn", constant("arn:aws:iam::123456789012:policy/myPolicy"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=attachRolePolicy");
```

**XML**

```xml
<route>
    <from uri="direct:attachRolePolicy"/>
    <setHeader name="CamelAwsIAMRoleName">
        <constant>myRole</constant>
    </setHeader>
    <setHeader name="CamelAwsIAMPolicyArn">
        <constant>arn:aws:iam::123456789012:policy/myPolicy</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=attachRolePolicy"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:attachRolePolicy
      steps:
        - setHeader:
            name: CamelAwsIAMRoleName
            expression:
              constant:
                expression: myRole
        - setHeader:
            name: CamelAwsIAMPolicyArn
            expression:
              constant:
                expression: "arn:aws:iam::123456789012:policy/myPolicy"
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: attachRolePolicy
```

-   detachRolePolicy: this operation will detach a policy from a role
    

**Java**

```java
from("direct:detachRolePolicy")
    .setHeader("CamelAwsIAMRoleName", constant("myRole"))
    .setHeader("CamelAwsIAMPolicyArn", constant("arn:aws:iam::123456789012:policy/myPolicy"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=detachRolePolicy");
```

**XML**

```xml
<route>
    <from uri="direct:detachRolePolicy"/>
    <setHeader name="CamelAwsIAMRoleName">
        <constant>myRole</constant>
    </setHeader>
    <setHeader name="CamelAwsIAMPolicyArn">
        <constant>arn:aws:iam::123456789012:policy/myPolicy</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=detachRolePolicy"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:detachRolePolicy
      steps:
        - setHeader:
            name: CamelAwsIAMRoleName
            expression:
              constant:
                expression: myRole
        - setHeader:
            name: CamelAwsIAMPolicyArn
            expression:
              constant:
                expression: "arn:aws:iam::123456789012:policy/myPolicy"
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: detachRolePolicy
```

#### Instance Profile Operations

-   createInstanceProfile: this operation will create an instance profile in IAM
    

**Java**

```java
from("direct:createInstanceProfile")
    .setHeader("CamelAwsIAMInstanceProfileName", constant("myInstanceProfile"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=createInstanceProfile");
```

**XML**

```xml
<route>
    <from uri="direct:createInstanceProfile"/>
    <setHeader name="CamelAwsIAMInstanceProfileName">
        <constant>myInstanceProfile</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=createInstanceProfile"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:createInstanceProfile
      steps:
        - setHeader:
            name: CamelAwsIAMInstanceProfileName
            expression:
              constant:
                expression: myInstanceProfile
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: createInstanceProfile
```

-   deleteInstanceProfile: this operation will delete an instance profile in IAM
    

**Java**

```java
from("direct:deleteInstanceProfile")
    .setHeader("CamelAwsIAMInstanceProfileName", constant("myInstanceProfile"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=deleteInstanceProfile");
```

**XML**

```xml
<route>
    <from uri="direct:deleteInstanceProfile"/>
    <setHeader name="CamelAwsIAMInstanceProfileName">
        <constant>myInstanceProfile</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=deleteInstanceProfile"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:deleteInstanceProfile
      steps:
        - setHeader:
            name: CamelAwsIAMInstanceProfileName
            expression:
              constant:
                expression: myInstanceProfile
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: deleteInstanceProfile
```

-   getInstanceProfile: this operation will get an instance profile in IAM
    

**Java**

```java
from("direct:getInstanceProfile")
    .setHeader("CamelAwsIAMInstanceProfileName", constant("myInstanceProfile"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=getInstanceProfile");
```

**XML**

```xml
<route>
    <from uri="direct:getInstanceProfile"/>
    <setHeader name="CamelAwsIAMInstanceProfileName">
        <constant>myInstanceProfile</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=getInstanceProfile"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:getInstanceProfile
      steps:
        - setHeader:
            name: CamelAwsIAMInstanceProfileName
            expression:
              constant:
                expression: myInstanceProfile
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: getInstanceProfile
```

-   listInstanceProfiles: this operation will list the instance profiles in IAM
    

**Java**

```java
from("direct:listInstanceProfiles")
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=listInstanceProfiles");
```

**XML**

```xml
<route>
    <from uri="direct:listInstanceProfiles"/>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=listInstanceProfiles"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:listInstanceProfiles
      steps:
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: listInstanceProfiles
```

-   addRoleToInstanceProfile: this operation will add a role to an instance profile
    

**Java**

```java
from("direct:addRoleToInstanceProfile")
    .setHeader("CamelAwsIAMInstanceProfileName", constant("myInstanceProfile"))
    .setHeader("CamelAwsIAMRoleName", constant("myRole"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=addRoleToInstanceProfile");
```

**XML**

```xml
<route>
    <from uri="direct:addRoleToInstanceProfile"/>
    <setHeader name="CamelAwsIAMInstanceProfileName">
        <constant>myInstanceProfile</constant>
    </setHeader>
    <setHeader name="CamelAwsIAMRoleName">
        <constant>myRole</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=addRoleToInstanceProfile"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:addRoleToInstanceProfile
      steps:
        - setHeader:
            name: CamelAwsIAMInstanceProfileName
            expression:
              constant:
                expression: myInstanceProfile
        - setHeader:
            name: CamelAwsIAMRoleName
            expression:
              constant:
                expression: myRole
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: addRoleToInstanceProfile
```

-   removeRoleFromInstanceProfile: this operation will remove a role from an instance profile
    

**Java**

```java
from("direct:removeRoleFromInstanceProfile")
    .setHeader("CamelAwsIAMInstanceProfileName", constant("myInstanceProfile"))
    .setHeader("CamelAwsIAMRoleName", constant("myRole"))
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=removeRoleFromInstanceProfile");
```

**XML**

```xml
<route>
    <from uri="direct:removeRoleFromInstanceProfile"/>
    <setHeader name="CamelAwsIAMInstanceProfileName">
        <constant>myInstanceProfile</constant>
    </setHeader>
    <setHeader name="CamelAwsIAMRoleName">
        <constant>myRole</constant>
    </setHeader>
    <to uri="aws2-iam://test?iamClient=#amazonIAMClient&amp;operation=removeRoleFromInstanceProfile"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:removeRoleFromInstanceProfile
      steps:
        - setHeader:
            name: CamelAwsIAMInstanceProfileName
            expression:
              constant:
                expression: myInstanceProfile
        - setHeader:
            name: CamelAwsIAMRoleName
            expression:
              constant:
                expression: myRole
        - to:
            uri: aws2-iam://test
            parameters:
              iamClient: "#amazonIAMClient"
              operation: removeRoleFromInstanceProfile
```

### Using a POJO as body

Sometimes building an AWS Request can be complex because of multiple options. We introduce the possibility to use a POJO as a body. In AWS IAM, there are multiple operations you can submit, as an example for Create User request, you can do something like:

_Java-only: requires AWS SDK builder_

```java
from("direct:createUser")
     .setBody(CreateUserRequest.builder().userName("camel").build())
    .to("aws2-iam://test?iamClient=#amazonIAMClient&operation=createUser&pojoRequest=true")
```

In this way, you’ll pass the request directly without the need of passing headers and options specifically related to this operation.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Identity and Access Management (IAM) endpoint is configured using URI syntax:

```
aws2-iam:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of your choice for the endpoint. The producer does not send it to IAM. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsIAMOperation header replaces this option. If neither is set, the exchange fails.

Enum values:

-   listAccessKeys
    
-   createUser
    
-   deleteUser
    
-   getUser
    
-   listUsers
    
-   createAccessKey
    
-   deleteAccessKey
    
-   updateAccessKey
    
-   createGroup
    
-   deleteGroup
    
-   listGroups
    
-   addUserToGroup
    
-   removeUserFromGroup
    
-   createRole
    
-   deleteRole
    
-   getRole
    
-   listRoles
    
-   createPolicy
    
-   deletePolicy
    
-   getPolicy
    
-   listPolicies
    
-   attachUserPolicy
    
-   detachUserPolicy
    
-   attachGroupPolicy
    
-   detachGroupPolicy
    
-   attachRolePolicy
    
-   detachRolePolicy
    
-   createInstanceProfile
    
-   deleteInstanceProfile
    
-   getInstanceProfile
    
-   listInstanceProfiles
    
-   addRoleToInstanceProfile
    
-   removeRoleFromInstanceProfile
    





 |  | IAM2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a CreateUserRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and an empty body or a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of the IAM client, as a region ID such as aws-global, which is the value of Region.AWS\_GLOBAL.id(). IAM is a global service: the default aws-global is for the standard AWS partition, and aws-cn-global and aws-us-gov-global are for the China and AWS GovCloud (US) partitions.

Enum values:

-   ap-south-2
    
-   ap-south-1
    
-   eu-south-1
    
-   eu-south-2
    
-   us-gov-east-1
    
-   me-central-1
    
-   il-central-1
    
-   ca-central-1
    
-   eu-central-1
    
-   us-iso-west-1
    
-   eu-central-2
    
-   us-west-1
    
-   us-west-2
    
-   af-south-1
    
-   eu-north-1
    
-   eu-west-3
    
-   eu-west-2
    
-   eu-west-1
    
-   ap-northeast-3
    
-   ap-northeast-2
    
-   ap-northeast-1
    
-   me-south-1
    
-   sa-east-1
    
-   ap-east-1
    
-   cn-north-1
    
-   us-gov-west-1
    
-   ap-southeast-1
    
-   ap-southeast-2
    
-   us-iso-east-1
    
-   ap-southeast-3
    
-   ap-southeast-4
    
-   us-east-1
    
-   us-east-2
    
-   cn-northwest-1
    
-   us-isob-east-1
    
-   aws-global
    
-   aws-cn-global
    
-   aws-us-gov-global
    
-   aws-iso-global
    
-   aws-iso-b-global
    





 | aws-global | String |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **iamClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.iam.IamClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used to build a client. The Camel endpoint does not close a client that is set or autowired. |  | IamClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of IAM connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of IAM connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of IAM uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of IAM trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-iam.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, in which its own URI options replace the values. |  | IAM2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsIAMOperation header replaces this option. If neither is set, the exchange fails.

Enum values:

-   listAccessKeys
    
-   createUser
    
-   deleteUser
    
-   getUser
    
-   listUsers
    
-   createAccessKey
    
-   deleteAccessKey
    
-   updateAccessKey
    
-   createGroup
    
-   deleteGroup
    
-   listGroups
    
-   addUserToGroup
    
-   removeUserFromGroup
    
-   createRole
    
-   deleteRole
    
-   getRole
    
-   listRoles
    
-   createPolicy
    
-   deletePolicy
    
-   getPolicy
    
-   listPolicies
    
-   attachUserPolicy
    
-   detachUserPolicy
    
-   attachGroupPolicy
    
-   detachGroupPolicy
    
-   attachRolePolicy
    
-   detachRolePolicy
    
-   createInstanceProfile
    
-   deleteInstanceProfile
    
-   getInstanceProfile
    
-   listInstanceProfiles
    
-   addRoleToInstanceProfile
    
-   removeRoleFromInstanceProfile
    





 |  | IAM2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a CreateUserRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and an empty body or a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of the IAM client, as a region ID such as aws-global, which is the value of Region.AWS\_GLOBAL.id(). IAM is a global service: the default aws-global is for the standard AWS partition, and aws-cn-global and aws-us-gov-global are for the China and AWS GovCloud (US) partitions.

Enum values:

-   ap-south-2
    
-   ap-south-1
    
-   eu-south-1
    
-   eu-south-2
    
-   us-gov-east-1
    
-   me-central-1
    
-   il-central-1
    
-   ca-central-1
    
-   eu-central-1
    
-   us-iso-west-1
    
-   eu-central-2
    
-   us-west-1
    
-   us-west-2
    
-   af-south-1
    
-   eu-north-1
    
-   eu-west-3
    
-   eu-west-2
    
-   eu-west-1
    
-   ap-northeast-3
    
-   ap-northeast-2
    
-   ap-northeast-1
    
-   me-south-1
    
-   sa-east-1
    
-   ap-east-1
    
-   cn-north-1
    
-   us-gov-west-1
    
-   ap-southeast-1
    
-   ap-southeast-2
    
-   us-iso-east-1
    
-   ap-southeast-3
    
-   ap-southeast-4
    
-   us-east-1
    
-   us-east-2
    
-   cn-northwest-1
    
-   us-isob-east-1
    
-   aws-global
    
-   aws-cn-global
    
-   aws-us-gov-global
    
-   aws-iso-global
    
-   aws-iso-b-global
    





 | aws-global | String |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **iamClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.iam.IamClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used to build a client. The Camel endpoint does not close a client that is set or autowired. |  | IamClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of IAM connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of IAM connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of IAM uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of IAM trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Identity and Access Management (IAM) component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsIAMOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   listAccessKeys
    
-   createUser
    
-   deleteUser
    
-   getUser
    
-   listUsers
    
-   createAccessKey
    
-   deleteAccessKey
    
-   updateAccessKey
    
-   createGroup
    
-   deleteGroup
    
-   listGroups
    
-   addUserToGroup
    
-   removeUserFromGroup
    
-   createRole
    
-   deleteRole
    
-   getRole
    
-   listRoles
    
-   createPolicy
    
-   deletePolicy
    
-   getPolicy
    
-   listPolicies
    
-   attachUserPolicy
    
-   detachUserPolicy
    
-   attachGroupPolicy
    
-   detachGroupPolicy
    
-   attachRolePolicy
    
-   detachRolePolicy
    
-   createInstanceProfile
    
-   deleteInstanceProfile
    
-   getInstanceProfile
    
-   listInstanceProfiles
    
-   addRoleToInstanceProfile
    
-   removeRoleFromInstanceProfile
    





 |  | IAM2Operations |
| **CamelAwsIAMUsername** (producer) Constant: [`USERNAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#USERNAME) | The name of the IAM user. createUser, deleteUser, getUser, addUserToGroup, removeUserFromGroup, attachUserPolicy and detachUserPolicy require it. listAccessKeys, createAccessKey, deleteAccessKey and updateAccessKey use it to select the user of the access key; when not set, IAM takes the user of the access key that signs the request. |  | String |
| **CamelAwsIAMAccessKeyID** (producer) Constant: [`ACCESS_KEY_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ACCESS_KEY_ID) | The ID of the access key that deleteAccessKey deletes or updateAccessKey updates. Both operations require it. |  | String |
| **CamelAwsIAMAccessKeyStatus** (producer) Constant: [`ACCESS_KEY_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ACCESS_KEY_STATUS) | The status that updateAccessKey sets on the access key: Active or Inactive, in any case. updateAccessKey requires it, and another value fails the exchange. |  | String |
| **CamelAwsIAMGroupName** (producer) Constant: [`GROUP_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#GROUP_NAME) | The name of the IAM group. createGroup, deleteGroup, addUserToGroup, removeUserFromGroup, attachGroupPolicy and detachGroupPolicy require it. |  | String |
| **CamelAwsIAMGroupPath** (producer) Constant: [`GROUP_PATH`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#GROUP_PATH) | The path of the group that createGroup creates, such as /division\_abc/. When not set, IAM uses the path /. |  | String |
| **CamelAwsIAMMarker** (producer) Constant: [`MARKER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#MARKER) | The marker of the CamelAwsIAMNextMarker header of the previous response, to get the next page of results of a list operation: listAccessKeys, listUsers, listGroups, listRoles, listPolicies or listInstanceProfiles. |  | String |
| **CamelAwsIAMMaxItems** (producer) Constant: [`MAX_ITEMS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#MAX_ITEMS) | The maximum number of items in one page of results of a list operation: listAccessKeys, listUsers, listGroups, listRoles, listPolicies or listInstanceProfiles. IAM accepts 1 to 1000, and returns at most 100 items when not set. |  | Integer |
| **CamelAwsIAMIsTruncated** (producer) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#IS_TRUNCATED) | Whether a list operation has more results than it returned. When true, the CamelAwsIAMNextMarker header gives the marker of the next page. |  | Boolean |
| **CamelAwsIAMNextMarker** (producer) Constant: [`NEXT_MARKER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#NEXT_MARKER) | The marker that a list operation sets when it has more results. Send it in the CamelAwsIAMMarker header to get the next page. |  | String |
| **CamelAwsIAMUserArn** (producer) Constant: [`USER_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#USER_ARN) | The ARN of the user that createUser created or getUser returned. |  | String |
| **CamelAwsIAMUserId** (producer) Constant: [`USER_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#USER_ID) | The unique ID that IAM gave to the user that createUser created or getUser returned. |  | String |
| **CamelAwsIAMGroupArn** (producer) Constant: [`GROUP_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#GROUP_ARN) | The ARN of the group that createGroup created. |  | String |
| **CamelAwsIAMGroupId** (producer) Constant: [`GROUP_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#GROUP_ID) | The unique ID that IAM gave to the group that createGroup created. |  | String |
| **CamelAwsIAMRoleName** (producer) Constant: [`ROLE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ROLE_NAME) | The name of the IAM role. createRole, deleteRole, getRole, attachRolePolicy, detachRolePolicy, addRoleToInstanceProfile and removeRoleFromInstanceProfile require it. |  | String |
| **CamelAwsIAMRolePath** (producer) Constant: [`ROLE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ROLE_PATH) | The path of the role that createRole creates. When not set, IAM uses the path /. |  | String |
| **CamelAwsIAMAssumeRolePolicyDocument** (producer) Constant: [`ASSUME_ROLE_POLICY_DOCUMENT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ASSUME_ROLE_POLICY_DOCUMENT) | The trust policy of the role that createRole creates, as a JSON policy document that says which principals can assume the role. createRole requires it. |  | String |
| **CamelAwsIAMRoleArn** (producer) Constant: [`ROLE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ROLE_ARN) | The ARN of the role that createRole created or getRole returned. |  | String |
| **CamelAwsIAMRoleId** (producer) Constant: [`ROLE_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ROLE_ID) | The unique ID that IAM gave to the role that createRole created or getRole returned. |  | String |
| **CamelAwsIAMRoleDescription** (producer) Constant: [`ROLE_DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ROLE_DESCRIPTION) | The description of the role that createRole creates. |  | String |
| **CamelAwsIAMPolicyName** (producer) Constant: [`POLICY_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#POLICY_NAME) | The name of the managed policy that createPolicy creates. createPolicy requires it. |  | String |
| **CamelAwsIAMPolicyPath** (producer) Constant: [`POLICY_PATH`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#POLICY_PATH) | The path of the managed policy that createPolicy creates. When not set, IAM uses the path /. |  | String |
| **CamelAwsIAMPolicyDocument** (producer) Constant: [`POLICY_DOCUMENT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#POLICY_DOCUMENT) | The JSON policy document of the managed policy that createPolicy creates, with the permissions of the policy. createPolicy requires it. |  | String |
| **CamelAwsIAMPolicyArn** (producer) Constant: [`POLICY_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#POLICY_ARN) | The ARN of the managed policy. deletePolicy, getPolicy and the operations that attach a policy to or detach it from a user, group or role require it. createPolicy and getPolicy set it to the ARN of the created or returned policy. |  | String |
| **CamelAwsIAMPolicyId** (producer) Constant: [`POLICY_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#POLICY_ID) | The unique ID that IAM gave to the managed policy that createPolicy created or getPolicy returned. |  | String |
| **CamelAwsIAMPolicyDescription** (producer) Constant: [`POLICY_DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#POLICY_DESCRIPTION) | The description of the managed policy that createPolicy creates. |  | String |
| **CamelAwsIAMInstanceProfileName** (producer) Constant: [`INSTANCE_PROFILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#INSTANCE_PROFILE_NAME) | The name of the instance profile. createInstanceProfile, deleteInstanceProfile, getInstanceProfile, addRoleToInstanceProfile and removeRoleFromInstanceProfile require it. |  | String |
| **CamelAwsIAMInstanceProfilePath** (producer) Constant: [`INSTANCE_PROFILE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#INSTANCE_PROFILE_PATH) | The path of the instance profile that createInstanceProfile creates. When not set, IAM uses the path /. |  | String |
| **CamelAwsIAMInstanceProfileArn** (producer) Constant: [`INSTANCE_PROFILE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#INSTANCE_PROFILE_ARN) | The ARN of the instance profile that createInstanceProfile created or getInstanceProfile returned. |  | String |
| **CamelAwsIAMInstanceProfileId** (producer) Constant: [`INSTANCE_PROFILE_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#INSTANCE_PROFILE_ID) | The unique ID that IAM gave to the instance profile that createInstanceProfile created or getInstanceProfile returned. |  | String |

## Message Body

The message body at each side of the AWS Identity and Access Management (IAM) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
Not used: the names, the ARNs and the policy documents come from headers, such as CamelAwsIAMUsername. With pojoRequest=true the request of the AWS SDK for the operation, such as a CreateUserRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the CreateUserResponse of createUser; the create and get operations put the ARN and the id in headers too. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).