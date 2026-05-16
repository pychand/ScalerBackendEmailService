
# ScalerBackendEmailService

An asynchronous Email Service built using **Java**, **Spring Boot**, and **Apache Kafka**. This service listens to Kafka topics for incoming email events and processes them to send emails via SMTP using the standard JavaMail API (`javax.mail`). 

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [Installation](#installation)
  - [Configuration](#configuration)
  - [Running the Application](#running-the-application)
- [How It Works](#how-it-works)
- [Kafka Topic Details](#kafka-topic-details)
- [License](#license)

---

## Overview

The **ScalerBackendEmailService** acts as a standalone microservice responsible solely for email notification delivery. It acts as a Kafka consumer that listens to the `sendEmail` topic. Upon receiving a message containing recipient details, a subject, and an email body, it uses SMTP (configured by default for Gmail) to dispatch the email.

## Features

- **Asynchronous Processing**: Uses Apache Kafka to handle incoming email requests without blocking other services.
- **Spring Boot & Spring Kafka integration**: Built on top of Spring Boot 3.5.x for robust event consumption.
- **JavaMail API Integration**: Uses standard `javax.mail` for flexible and reliable SMTP transmission.
- **JSON Deserialization**: Uses Jackson ObjectMapper to map Kafka JSON messages into Java DTOs.

## Tech Stack

- **Java**: Version 23
- **Framework**: Spring Boot 3.5.14
- **Messaging Broker**: Apache Kafka (`spring-kafka`)
- **Email Service**: JavaMail API (`javax.mail` 1.5.5)
- **Utilities**: Lombok, Jackson (ObjectMapper)
- **Build Tool**: Maven

## Prerequisites

Before setting up the project locally, ensure you have the following installed:

- **Java Development Kit (JDK) 23**
- **Maven** (A Maven wrapper is included in the project)
- **Apache Kafka & Zookeeper** (Running locally or via a Docker container)
- A valid email account configured for SMTP sending (e.g., Gmail with an App Password).

## Getting Started

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/pychand/ScalerBackendEmailService.git
   cd ScalerBackendEmailService
```

2. Clean and install dependencies using the Maven Wrapper:

```bash
./mvnw clean install
```


### Configuration

The application uses standard Spring configuration properties. You need to verify/update the SMTP credentials inside `SendEmailEventConsumer.java` (Note: It is highly recommended to move these hardcoded credentials into an `application.properties` or environment variables for security).

Currently, the configuration inside the consumer is:

- **SMTP Host**: `smtp.gmail.com`
- **TLS Port**: `587`
- **Username/Password**: Update the `PasswordAuthentication` logic with your active sender email and App Password.

Make sure your Kafka broker is running on the default `localhost:9092` or update the spring-kafka configuration in your `application.properties`.

### Running the Application

You can start the Spring Boot application using Maven:

```bash
./mvnw spring-boot:run
```


## How It Works

1. A producer service (e.g., a User Registration service) publishes a JSON message to the `sendEmail` Kafka topic.
2. The `SendEmailEventConsumer` class, annotated with `@KafkaListener(topics = "sendEmail", groupId = "emailService")`, picks up the message.
3. The JSON string is deserialized into a `SendEmailDto` using Jackson's `ObjectMapper`.
4. The extracted `to`, `subject`, and `body` fields are passed to `EmailUtil.sendEmail(...)`.
5. The `EmailUtil` class builds a `MimeMessage` and pushes the email to the SMTP server.

## Kafka Topic Details

- **Topic Name**: `sendEmail`
- **Consumer Group ID**: `emailService`
- **Expected Message Payload (JSON)**:

```json
{
  "email": "recipient@example.com",
  "subject": "Welcome to Scaler!",
  "body": "Hello, thank you for signing up."
}
```


*(Note: Ensure your `SendEmailDto` structure exactly matches the JSON keys produced by your publisher).*

## License

This project is created for educational/demonstration purposes.

---
*Created by [pychand](https://github.com/pychand).*

```



