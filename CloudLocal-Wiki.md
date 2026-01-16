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

Screenshot:Shows the Table view with the 'Add Item' modal open, highlighting the JSON attribute editor.
### > Add Item:
1. Select a table from tables list
2. Click '+ Create Item' button to open new item view
3. Enter data in json format having partition key (and sort key). The dashboard automatically parses JSON to and from DynamoDb format.
4. Save item
<img width="608" height="432" alt="addItem" src="https://github.com/user-attachments/assets/c9879d62-3079-4bf1-b57c-9f41764844cb" />


### > List Items:
1. Select a table from tables list
2. Available record items will be displayed on the table view
<img width="1400" height="330" alt="listItems" src="https://github.com/user-attachments/assets/83bd762d-d8a2-4d9a-a40d-8b3dbd51ad16" />

### > Column details:
1. In some cases, the length of the contents of a column larger, so they will be truncated. In such case, clicking on the cell opens a details view.
<img width="516" height="293" alt="cellDetails" src="https://github.com/user-attachments/assets/d8f3eb56-cc51-405e-9346-9b834392084d" />

### > Filter records and Actions
1. Select column and comparison operator, then enter value to be filtered.
2. Select desired action for clone, edit and delete record.
3. Optionally live data loading can be enabled by Live switch. Data will be polled on every 10 seconds
<img width="990" height="273" alt="filters" src="https://github.com/user-attachments/assets/047cb59e-9825-4b51-af19-5041191880a0" />


## 📦 S3 Bucket Explorer

A simplified object storage browser to manage files, configurations, and mock assets.

Bucket Management: Create or delete buckets instantly to match your production environment.

File Operations: Upload files via drag-and-drop or delete old artifacts with a single click.

Path-Style Access: Built-in support for standard RESTful path-style requests.

Example: Upload a config.json to a bucket to verify your application's remote-config fetching logic.

Screenshot: Displays the two-pane S3 explorer with a list of buckets on the left and object keys/sizes on the right.


## ✉️ SQS Message Explorer

A visual interface for monitoring and interacting with Simple Queue Service message flows.

Queue Depth: Real-time visibility into ApproximateNumberOfMessages across all local queues.

Peeking: "Poll" messages to inspect their bodies without permanently removing them from the queue.

Manual Injection: Send test payloads directly from the dashboard to trigger background workers.

Example: Paste a JSON event into the "Send Message" box to test how your Lambda or Worker handles a specific error case.

Screenshot: The SQS workspace showing a list of polled messages with their unique IDs and JSON bodies.

## 🔐 Secrets Manager & KMS

Securely store sensitive configuration data and manage cryptographic keys locally.

Secret Storage: Create and retrieve Key/Value secrets that mirror your production environment.

Workspace Encryption: Dedicated KMS tool for manual Base64 string encryption and decryption.

Clipboard Integration: One-click copy for ciphertext strings to prevent manual selection errors.

Example: Store a DB_PASSWORD secret locally so your application code remains environment-agnostic.

Screenshot: The Secrets Manager list view and the KMS "Encrypt/Decrypt" workspace side-by-side.

## 📜 CloudWatch Logs (Mock)

A centralized console for viewing internal service activity and application logs.

Centralized Stream: Intercepts activity from DynamoDB, S3, and SQS into a single searchable view.

Drill-Down: Navigate from Log Groups (Services) to Log Streams (Dates/Instances) to specific Events.

Instant Search: Client-side filtering to find "ERROR" or specific "RequestIDs" in milliseconds.

Example: Click on the DynamoDB log group to verify that your PutItem call was received and processed correctly.

Screenshot: The dark-themed log terminal showing color-coded 'INFO' and 'ERROR' tags with the search bar active.