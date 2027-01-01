# Google

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel has components for two families of Google services. **Google Cloud** has storage, messages, databases and AI for your applications. **Google Workspace** has the mails, files, sheets and calendars of people. The login is different for the two.

## Which One

 
| You want to | Component |
| --- | --- |
| **Google Cloud** |
| Read and write files in a bucket | [Google Storage](google-storage-component.md) |
| Send and receive messages | [Google Pubsub](google-pubsub-component.md) |
| Read, write and watch documents | [Google Firestore](google-firestore-component.md) |
| Add rows to a BigQuery table | [Google BigQuery](google-bigquery-component.md) |
| Run a query in BigQuery | [Google BigQuery Standard SQL](google-bigquery-sql-component.md) |
| Ask Gemini or Claude, and make pictures or embeddings | [Google Vertex AI](google-vertexai-component.md) |
| Find text, faces or things in a picture | [Google Cloud Vision](google-vision-component.md) |
| Turn speech into text | [Google Cloud Speech To Text](google-speech-to-text-component.md) |
| Turn text into speech | [Google Cloud Text To Speech](google-text-to-speech-component.md) |
| Call a function | [Google Cloud Functions](google-functions-component.md) |
| Keep passwords out of your routes | [Google Secret Manager](google-secret-manager-component.md) |
| **Google Workspace** |
| Read new mails | [Google Mail Stream](google-mail-stream-component.md) |
| Send mails, and work with drafts and labels | [Google Mail](google-mail-component.md) |
| Read new or changed events | [Google Calendar Stream](google-calendar-stream-component.md) |
| Add and change events | [Google Calendar](google-calendar-component.md) |
| Read the rows of a sheet, one by one | [Google Sheets Stream](google-sheets-stream-component.md) |
| Write to a sheet | [Google Sheets](google-sheets-component.md) |
| Upload and download files | [Google Drive](google-drive-component.md) |

## Login to Google Cloud

When an endpoint has the option `serviceAccountKey`, Camel uses this key. Without it, Camel looks for a login in its environment. Google calls this the [Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials).

 
| Where it runs | What to do |
| --- | --- |
| On your machine | Run `gcloud auth application-default login` once |
| On Cloud Run or Compute Engine | Nothing. Camel uses the service account of the machine. Give it the rights that your route needs |
| On GKE | Turn on [Workload Identity](https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity), and give the Kubernetes service account of the pod the rights. Camel needs no setting |
| On AWS, Azure or another place | Use [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation). Let the environment variable `GOOGLE_APPLICATION_CREDENTIALS` point to the file from `gcloud iam workload-identity-pools create-cred-config`. So there is no secret in the file |
| None of these | Use the key file of a service account, as below |

A key file works everywhere, but it is a secret that does not expire. Everybody who has the file can log in. So prefer one of the other ways in production.

There are two ways to use a key file. For all components together, set an environment variable:

```bash
export GOOGLE_APPLICATION_CREDENTIALS=/etc/camel/google-key.json
```

Or set it for one component in `application.properties`. BigQuery, Secret Manager, Text To Speech and Vision do not have this option there, so set `serviceAccountKey` on their endpoints:

```properties
camel.component.google-storage.service-account-key = file:/etc/camel/google-key.json
```

 
| Value of the key option | Where Camel finds the key |
| --- | --- |
| `file:/etc/camel/google-key.json` | In this file |
| `classpath:google-key.json` | In your application |
| `base64:{{env:GOOGLE_KEY_BASE64}}` | In the value itself, encoded as Base64 on one line. This is good for an environment variable |
| Without a prefix | In your application, and then on the disk |

Use only one of the two. The environment variable `GOOGLE_APPLICATION_CREDENTIALS` is stronger than the service account of the machine, so remove it on GKE and Cloud Run.

## Login to Google Workspace

Mails, files, sheets and calendars belong to a person. This person must allow your application to use them:

1.  In the [Google Cloud console](https://console.cloud.google.com/apis/credentials), turn on the API, such as the Gmail API, and create an **OAuth client ID**. You get a client ID and a client secret.
    
2.  Get a refresh token with the [OAuth playground](https://developers.google.com/oauthplayground). In its settings, use your own client ID and secret. Log in as the person, and choose what your application may do.
    
3.  Set the three values on the component:
    

```properties
camel.component.google-mail-stream.client-id = {{env:GOOGLE_CLIENT_ID}}
camel.component.google-mail-stream.client-secret = {{env:GOOGLE_CLIENT_SECRET}}
camel.component.google-mail-stream.refresh-token = {{env:GOOGLE_REFRESH_TOKEN}}
camel.component.google-mail-stream.application-name = my-app
```

While your OAuth client is in the state _Testing_, Google ends the refresh token after 7 days. Publish it in the console to keep it.

For a whole company, use a service account in place of the three values. The administrator of your Workspace must allow it with [domain-wide delegation](https://developers.google.com/identity/protocols/oauth2/service-account#delegatingauthority). It can then work for each person:

```properties
camel.component.google-mail-stream.service-account-key = file:/etc/camel/google-key.json
camel.component.google-mail-stream.delegate = ann@example.com
camel.component.google-mail-stream.scopes = https://www.googleapis.com/auth/gmail.modify
```

A service account can also work without `delegate`, for a file or a calendar that somebody shared with its email address.

## Try It Without an Account

For five of the services, the Camel CLI starts a server on your machine that behaves like the one of Google. It needs Docker:

```bash
camel infra run google storage
camel infra run google pub-sub
camel infra run google firestore
camel infra run google bigquery
camel infra run google secret-manager
```

They all use the port 4588, so start one at a time. The page of each component shows how to connect to it.

## Google components

All Google components of Camel:

[Google BigQuery](google-bigquery-component.md)

Insert rows into Google BigQuery tables.

[Google BigQuery Standard SQL](google-bigquery-sql-component.md)

Run SQL queries and statements in Google BigQuery.

[Google Calendar](google-calendar-component.md)

Manage calendars, events and access control rules in Google Calendar through the Google Calendar API.

[Google Calendar Stream](google-calendar-stream-component.md)

Receive the events of a Google Calendar by polling the Google Calendar API.

[Google Cloud Functions](google-functions-component.md)

Manage and call functions in Google Cloud Functions.

[Google Cloud Speech To Text](google-speech-to-text-component.md)

Transcribe audio to text with the Google Cloud Speech-to-Text API.

[Google Cloud Text To Speech](google-text-to-speech-component.md)

Synthesize speech audio from text and list the available voices with Google Cloud Text-to-Speech.

[Google Cloud Vision](google-vision-component.md)

Detect labels, text, faces, logos, objects and more in images with the Google Cloud Vision API.

[Google Drive](google-drive-component.md)

Manage files in Google Drive.

[Google Firestore](google-firestore-component.md)

Store, retrieve and query documents in Google Cloud Firestore collections.

[Google Mail](google-mail-component.md)

Send, read and manage the messages, drafts, threads and labels of a Google Mail (Gmail) mailbox with the Gmail API.

[Google Mail Stream](google-mail-stream-component.md)

Receive the mails of a Google Mail (Gmail) mailbox that match a search query, by polling the Gmail API.

[Google Pubsub](google-pubsub-component.md)

Send messages to Google Cloud Pub/Sub topics and receive messages from Pub/Sub subscriptions.

[Google Secret Manager](google-secret-manager-component.md)

Create, access, list and delete secrets in Google Cloud Secret Manager.

[Google Sheets](google-sheets-component.md)

Manage spreadsheets in Google Sheets.

[Google Sheets Stream](google-sheets-stream-component.md)

Receive the values of ranges of a Google Sheets spreadsheet, or the whole spreadsheet, on every poll.

[Google Storage](google-storage-component.md)

Store and retrieve objects from Google Cloud Storage Service using the google-cloud-storage library.

[Google Vertex AI](google-vertexai-component.md)

Generate text, images and embeddings with Gemini, Imagen and partner models, such as Claude, on Google Cloud Vertex AI.