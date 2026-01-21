## Introduction

CloudLocal is a lightweight, high-performance mock of core AWS services designed for local development and CI/CD pipelines. Unlike heavier alternatives, CloudLocal is built for engineers who value speed and system resources.

**Near-Instant Boot:** Services are ready in milliseconds, not minutes.

**Low Footprint:** Engineered in Go to ensure minimal CPU and RAM usage, leaving plenty of overhead for your actual IDE and applications.


## 🏗️ DynamoDB

A high-performance NoSQL database mock that allows you to model data without the overhead of a real AWS connection.

**Create & Manage:** Easily spin up tables and define partition and sort keys via the Dashboard.

**Data Explorer:** Browse and edit items in real-time with a clean, tabular interface.

**KMS Integration:** Supports transparent encryption/decryption of attributes.

**Example:** Use the dashboard to manually insert a Car record to test the flow.

### - Add Item:
1. Select a table from tables list
2. Click `+ Create Item` button to open new item view
3. Enter data in json format having partition key (and sort key). The dashboard automatically parses JSON to and from DynamoDb format.
4. Save item
<img width="420" height="350" alt="addItem" src="https://github.com/user-attachments/assets/c9879d62-3079-4bf1-b57c-9f41764844cb" />

### - List Items:
1. Select a table from tables list
2. Available record items will be displayed on the table view
<img width="1400" height="210" alt="listItems" src="https://github.com/user-attachments/assets/83bd762d-d8a2-4d9a-a40d-8b3dbd51ad16" />

### - Column details:
1. In some cases, the length of the contents of a column larger, so they will be truncated. In such case, clicking on the cell opens a details view.
<img width="420" height="257" alt="cellDetails" src="https://github.com/user-attachments/assets/d8f3eb56-cc51-405e-9346-9b834392084d" />

### - Filter records and Actions
1. Select column and comparison operator, then enter value to be filtered.
2. Select desired action for clone, edit and delete record.
3. Optionally live data loading can be enabled by Live switch. Data will be polled on every 10 seconds
<img width="990" height="243" alt="filters" src="https://github.com/user-attachments/assets/047cb59e-9825-4b51-af19-5041191880a0" />


## 📦 S3 Bucket Explorer

A simplified object storage browser to manage files, configurations, and mock assets.

Bucket Management: Create or delete buckets instantly to match your production environment.

File Operations: Upload files via drag-and-drop or delete old artifacts with a single click.

Path-Style Access: Built-in support for standard RESTful path-style requests.

Example: Upload a config.json to a bucket to verify your application's remote-config fetching logic.

### - Create S3 Bucket
1. Select S3 from sidebar menu. If present, all existing S3 buckets will be listed in a list view.
2. Click `Create` button to create a new s3 bucket.
3. Enter the bucket name in the input box based on AWS S3 bucket naming guidelines.
<img width="350" height="237" alt="createBucket" src="https://github.com/user-attachments/assets/592c2ea9-2e14-4f1b-9309-2ab965e12c62" />

### - Upload S3 Object
1. Click `Upload File` button to open a pop up.
2. Enter object key name.
3. Enter object contents, either text or base64 of an image.
4. Click `Upload Object`.
<img width="407" height="367" alt="uploadObject" src="https://github.com/user-attachments/assets/1cbcefc5-0e1c-4a3d-89b0-caa510bc79d1" />

### - List S3 Buckets and Objects
1. Select an S3 bucket from list view.
2. All the objects associated with the bucket will be loaded in a table view.
<img width="1420" height="170" alt="s3ListObjects" src="https://github.com/user-attachments/assets/c5f4d6c5-6b43-4a9c-bf0f-1c8aa55d3d40" />


## ✉️ SQS Message Explorer

A visual interface for monitoring and interacting with Simple Queue Service message flows.

Queue Depth: Real-time visibility into ApproximateNumberOfMessages across all local queues.

Peeking: "Poll" messages to inspect their bodies without permanently removing them from the queue.

Manual Injection: Send test payloads directly from the dashboard to trigger background workers.

Example: Paste a JSON event into the "Send Message" box to test how your Lambda or Worker handles a specific error case.

### - Create SQS Queue
1. Select SQS from sidebar menu. If present, all existing sqs queues will be listed in a list view.
2. Click `Create` button to create a new SQS queue.
3. Enter the queue name in the input box based on AWS SQS queue naming guidelines.
<img width="350" height="200" alt="createQueue" src="https://github.com/user-attachments/assets/4842da35-d3b8-4c0c-bc07-ebfbdf4742a1" />

### - Send SQS Message
1. Select the desired queue.
2. Enter message body in the text area.
3. Click `Send to Queue` button
<img width="980" height="280" alt="draftSqsMessage" src="https://github.com/user-attachments/assets/ec70bcf5-585d-4a72-865a-c8f4af9bbbaa" />

### - Peek Messages in a Queue
1. Select the desired queue.
2. Click `Poll Messages` button
<img width="980" height="350" alt="pollMessages" src="https://github.com/user-attachments/assets/5f0fac8b-bac0-4d02-9d15-c0ec69e1053f" />


## 🔐 Secrets Manager

Secret Storage: Create and retrieve Key/Value secrets that mirror your production environment.

Clipboard Integration: One-click copy for ciphertext strings to prevent manual selection errors.

Example: Store a DB_PASSWORD secret locally so your application code remains environment-agnostic.

### - Create Secret
1. Select SecretsManager from sidebar menu. If present, all existing secrets will be listed in a list view.
2. Click `Create` button to create a new secret.
3. Enter the secret name and secret value in the input boxes.
<img width="498" height="437" alt="createSecret" src="https://github.com/user-attachments/assets/1c3cedc1-753b-43be-8a75-9f9aad91255f" />

### - Get Secret Value
1. Select desired secret from list view.
2. Secret value will be loaded in blurred view.
3. Click `Reveal` to view secret value.
<img width="1420" height="265" alt="getSecretValue" src="https://github.com/user-attachments/assets/489a84de-b0aa-4250-b86d-f3398df9286e" />


## 🔐 KMS

Securely store sensitive configuration data and manage cryptographic keys locally.

Workspace Encryption: Dedicated KMS tool for manual Base64 string encryption and decryption.

Clipboard Integration: One-click copy for ciphertext strings to prevent manual selection errors.

### - Create KMS Key
1. Select KMS from sidebar menu. If present, all existing KMS keys will be listed in a list view.
2. Click `Create` button to create a new secret.
> Note: Considering KMS is intended to be used on local environment, most of the required information auto filled during creation.
> Therefore no user input is accepted for creation of a new KMS key.
<img width="536" height="264" alt="kmsKeys" src="https://github.com/user-attachments/assets/588194cd-9388-4c70-b0e9-360837316d3b" />

### - KMS Key Alias
1. Select KMS key from list
2. Click `Create Alias` button
3. Enter alias for the KMS key. KMS key alias starts with `alias/`, if not provided it will auto prepended to the alias.
<img width="456" height="254" alt="createKmsAlias" src="https://github.com/user-attachments/assets/3521ea04-7d2b-4e94-8053-a06db18a302a" />

### - KMS Operations
1. Enter contents to be encrypted in the encrypt text area
2. Click `Encrypt`
3. Copy encrypted contents
4. Enter encrypted contents in the decrypt text area
5. Click `Decrypt`
6. Copy decrypted contents
<img width="1428" height="488" alt="kmsOperations" src="https://github.com/user-attachments/assets/2ceadc9b-305d-49dd-a708-73168317b5d0" />


## 📜 CloudWatch Logs (Mock)

A centralized console for viewing internal service activity and application logs.

Centralized Stream: Intercepts activity from DynamoDB, S3, and SQS into a single searchable view.

Drill-Down: Navigate from Log Groups (Services) to Log Streams (Dates/Instances) to specific Events.

Instant Search: Client-side filtering to find "ERROR" or specific "RequestIDs" in milliseconds.

Example: Click on the DynamoDB log group to verify that your PutItem call was received and processed correctly.

### - Log Group
1. Select Cloudwatch from sidebar menu. If present, all existing groups will be listed in a list view.
2. Click group, this will open log streams.
<img width="925" height="308" alt="cloudwatchGroup" src="https://github.com/user-attachments/assets/bfb46258-f41e-457d-9c47-5b56a28a0a96" />

## - Log Stream Events
1. Click one of the log streams from list to view logs
2. Logs levels will be color coded in log view
3. Enter search query to filter logs 
<img width="1431" height="509" alt="logStream" src="https://github.com/user-attachments/assets/68a768f8-5a9a-4a10-aa1a-4a305f639d51" />

