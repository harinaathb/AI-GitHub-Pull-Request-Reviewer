# AI Pull Request Reviewer

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![tRPC](https://img.shields.io/badge/tRPC-398CCB?style=flat-square&logo=trpc&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Inngest](https://img.shields.io/badge/Inngest-Background_Jobs-000000?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

## Overview

An AI-powered platform that integrates with GitHub to automatically review pull requests. It analyses code changes, flags potential bugs, security vulnerabilities and code quality issues, calculates a risk score, and generates actionable improvement suggestions.

When a pull request is opened or updated, the platform fetches its diff, runs it through an LLM with a structured review prompt, and turns the response into a clear, stored review that developers can act on.

---

## Features

- **GitHub integration:** connect your account and repositories
- **PR listing and diff analysis:** browse pull requests and inspect code changes
- **AI-powered reviews:** LLM-based analysis of every diff
- **Bug and security detection:** finds likely bugs and vulnerabilities
- **Quality and performance analysis:** highlights maintainability and performance issues
- **PR risk scoring:** a quantified risk level for each pull request
- **AI suggestions:** concrete code improvement recommendations
- **Review history:** every review is stored and can be revisited
- **Automatic reviews:** GitHub webhooks trigger reviews on PR events
- **Background processing:** long-running AI jobs run asynchronously with Inngest
