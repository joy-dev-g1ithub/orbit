# orbit
# Orbit 🌍 — The Local-First Carbon Co-Pilot

[![Build Status](https://img.shields.io/github/actions/workflow/status/orbit-tech/orbit/deploy.yml?branch=main)](https://github.com/orbit-tech/orbit/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Next.js](https://img.shields.io/badge/Next.js-15.0-black)](https://nextjs.org/)
[![AWS CDK](https://img.shields.io/badge/AWS_CDK-v2-orange)](https://aws.amazon.com/cdk/)

Orbit is a mass-market, privacy-first climate-tech application designed to help individuals track and reduce their personal carbon footprints. 

Unlike traditional carbon trackers that centralize sensitive lifestyle and location data, Orbit utilizes a **zero-knowledge, local-first architecture**. All personal telemetry and financial data are processed and encrypted strictly on the user's device. Only anonymized, aggregated numerical vectors are synchronized to the AWS cloud.

---

## 🏛 Architecture Overview

Orbit is structured as a monorepo containing a Next.js 15 App Router frontend and an AWS CDK v2 backend infrastructure.

```mermaid
graph TD
    subgraph Client [User Device - Local Sandbox]
        UI[Next.js React Frontend]
        DB[(SQLCipher SQLite DB)]
        Engine[Local Ingestion & Footprint Engine]
        UI <--> Engine
        Engine <--> DB
    end

    subgraph AWS_Cloud [AWS Cloud Environment]
        WAF[AWS WAF v2]
        Cognito[Amazon Cognito]
        Amplify[AWS Amplify Hosting]
        AppSync[AppSync / API Gateway]
        DDB[(DynamoDB Single-Table)]
        DDB_Stream[DynamoDB Streams]
        Lambda_Agg[Lambda: Activity Aggregator]
        Lambda_Coach[Lambda: AI Coach Proxy]
        Bedrock[Amazon Bedrock Claude 3.5]
    end

    Client -->|HTTPS / Auth| WAF
    WAF --> Cognito
    WAF --> AppSync
    AppSync -->|Anonymized Metric Upserts| DDB
    DDB -->|Item Modifications| DDB_Stream
    DDB_Stream -->|Batch Events| Lambda_Agg
    Lambda_Agg -->|Update Streaks & Badges| DDB
    Client -->|Context Vectors| Lambda_Coach
    Lambda_Coach -->|Zero-Retention Inference| Bedrock
