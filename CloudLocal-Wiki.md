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