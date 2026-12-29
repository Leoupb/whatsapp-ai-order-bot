# WhatsApp AI Order Bot

An AI assistant on WhatsApp for a restaurant. It answers customers, takes their orders and checks their payment receipts with AI. When it can't solve something, a person takes over the chat.

It is a freelance project that is **running in production** with real customers. The source code belongs to the client, so this repository explains how the system is built and what I learned building it, without any private code or keys.

## What it does

- **Answers customers 24/7** on the restaurant's WhatsApp number: menu, prices, opening hours and common questions.
- **Takes orders** in a normal conversation and stores them in a database.
- **Validates payment receipts with AI:** the customer sends a photo of the bank transfer, the AI reads it (amount, date and reference) and checks it against the order.
- **Hands off to a person:** if the bot can't solve something, the conversation goes to a person. I answer those chats myself.

## Architecture

```
Customer (WhatsApp)
      │
      ▼
Evolution API  ──►  n8n (workflows)  ──►  Claude (Anthropic API)
 (WhatsApp           │                     - understands the message
  connection)        │                     - reads receipt photos
                     ▼
                PostgreSQL
           (orders, customers,
            receipts)
```

- **n8n:** handles all the logic. A message comes in, the workflow decides what to do, calls the AI, saves to the database and sends the reply.
- **Evolution API:** connects the restaurant's WhatsApp number to the workflows.
- **Claude (Haiku):** understands what the customer writes and reads the receipt images.
- **PostgreSQL:** stores orders, customers and receipts.
- **Cloud server:** n8n, Evolution API and PostgreSQL all run on my own cloud server.

## Problems I solved

**1. The WhatsApp QR code didn't appear.**
To connect the restaurant's WhatsApp, Evolution API has to show a QR code, and it wasn't appearing. The installed version of Evolution API didn't work with n8n. I updated Evolution API to a version that works with it, and the QR code came back.

**2. The database migrations failed.**
After the update, Evolution API's Prisma migrations to PostgreSQL kept failing. I installed PostgreSQL natively on the server instead, and the migrations ran correctly.

**3. The same receipt was approved twice.**
The AI could approve the same payment receipt more than once: for example, when a customer sent the same photo again. I added a table with a unique ID for each receipt, so a receipt that is already in the system gets rejected.

The project was done when the restaurant's WhatsApp was connected and the bot was answering real customers.

## Skills used

n8n · Evolution API · WhatsApp · Claude API (text and vision) · PostgreSQL · Prisma · Linux cloud server · Prompt design · Human handoff

---

**Leonardo Fiallo Pinilla**, Bucaramanga, Colombia · [LinkedIn](https://www.linkedin.com/in/leonardo-fiallo-pinilla)
