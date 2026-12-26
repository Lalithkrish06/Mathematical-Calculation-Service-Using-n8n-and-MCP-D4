# 🧮 MCP Calculator Server — Mathematical Calculation Service Using n8n & MCP

<p align="center">
  <img src="https://img.shields.io/badge/Project-Day%2004-6366F1?style=for-the-badge" alt="Day 04">
  <img src="https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/Protocol-MCP-8B5CF6?style=for-the-badge" alt="MCP">
  <img src="https://img.shields.io/badge/Role-MCP%20Server-0EA5E9?style=for-the-badge" alt="MCP Server">
  <img src="https://img.shields.io/badge/Nodes-2-F59E0B?style=for-the-badge" alt="2 Nodes">
  <img src="https://img.shields.io/badge/Status-Tested-22C55E?style=for-the-badge" alt="Status">
</p>

<p align="center">
  <b>Connect. Calculate. Simplify.</b>
</p>

---

## 📌 Project Introduction

**MCP Calculator Server** is a lightweight mathematical calculation service built with **n8n** and the **Model Context Protocol (MCP)**.

It exposes n8n's built-in **Calculator** tool through an **MCP Server Trigger**. Compatible MCP clients can connect to the server and use the calculation functionality through tool calls.

The project shows how an existing n8n tool can be exposed through MCP and made available to external AI applications.

### 🔎 Quick Facts

| | |
|---|---|
| 📦 **Project** | MCP Calculator Server |
| ⚙️ **Platform** | n8n |
| 🔌 **Protocol** | Model Context Protocol (MCP) |
| 🖥️ **Role** | MCP Server (exposes a tool) |
| 🧰 **Exposed Tool** | Calculator |
| 🧩 **Workflow Size** | 2 nodes |
| 🛣️ **Server Path** | `calculator-info` |
| 📅 **Training Stage** | Day 4 — MCP Server Development |

---

## 🎯 Problem Definition

AI applications are more useful when they can call external tools. But connecting each tool to each application with custom code does not scale.

MCP offers a standard way for tools to be discovered and called by any compatible client.

> **Core problem:** How can an existing n8n tool be made available to external AI applications without writing custom integration code?
>
> **Proposed approach:** Connect the Calculator tool to an MCP Server Trigger, so any compatible MCP client can discover and call it.

---

## 💡 Project Goals

1. Create an MCP server using n8n
2. Configure an MCP Server Trigger
3. Connect a built-in n8n tool to the server
4. Expose the tool to compatible MCP clients
5. Test MCP connectivity and tool execution

---

## ✨ Key Features

- 🔌 MCP-based calculator server
- 🧮 Built-in mathematical calculation tool
- 🌐 MCP client connectivity
- 🧰 Tool execution through MCP requests
- ⚡ Lightweight two-node n8n workflow
- ✅ Successful tool-call testing through an MCP interface

---

## 📸 Project Showcase

### 🧩 Workflow Overview

<div align="center">

<img width="1631" height="701" alt="image" src="https://github.com/user-attachments/assets/b5460233-439c-49bd-a7fb-7ff9d3be5a15" />

</div>

<br>

### 🧪 MCP Testing Live

The Calculator tool is discovered and called successfully in an MCP testing interface.


https://github.com/user-attachments/assets/a2e8b32f-5621-417f-9fe9-c21568b35e28

---

## 🏗️ Workflow Architecture

Here the workflow is the **server**. An external MCP client connects to the MCP Server Trigger, which exposes the Calculator tool.

```mermaid
flowchart TD
    A["MCP Client"]
    B["Calculator-Info<br/>MCP Server Trigger"]
    C["Calculator Tool"]
    D["Evaluate Expression"]
    E["Return Result"]

    A <-->|MCP Communication| B
    B <-.->|AI Tool Connection| C
    C --> D
    D --> E
    E --> A

    classDef client fill:#172554,stroke:#1e3a8a,color:#ffffff
    classDef server fill:#6D28D9,stroke:#4c1d95,color:#ffffff
    classDef tool fill:#B45309,stroke:#78350f,color:#ffffff
    classDef output fill:#0F766E,stroke:#115e59,color:#ffffff

    class A client
    class B server
    class C,D tool
    class E output
```

> The dotted line is an AI tool connection, not ordinary sequential execution.

### Architecture Layers

| Layer | Responsibility |
|---|---|
| 🖥️ **Client** | A compatible MCP client connects and sends calculation requests |
| 🔌 **Server** | The MCP Server Trigger exposes connected tools and handles MCP communication |
| 🧮 **Tool** | The Calculator tool evaluates the mathematical expression |

---

## 🔗 Workflow Connections

| From | To | Connection Type |
|---|---|---|
| Calculator | Calculator-Info (MCP Server Trigger) | AI Tool |

---

## ⚙️ Workflow Components

### 1️⃣ Calculator-Info — MCP Server Trigger

**Category:** MCP Server Entry Point

**Configuration:**

| Parameter | Configuration |
|---|---|
| Node Type | MCP Server Trigger |
| Path | `calculator-info` |
| Node Version | 2.1 |

**Purpose:** Acts as the entry point for MCP client connections and exposes the tools connected to it.

**Responsibilities:**

- Establish the MCP server endpoint
- Make connected tools available to MCP clients
- Handle MCP communication between client and server

---

### 2️⃣ Calculator — Mathematical Calculation Tool

**Category:** Tool

**Configuration:**

| Parameter | Configuration |
|---|---|
| Node Type | Calculator |
| Node Version | 1 |
| Connection | Calculator-Info (AI Tool) |

**Purpose:** Provides mathematical calculation through n8n's built-in Calculator tool.

**Responsibilities:**

- Accept valid mathematical expressions
- Evaluate supported calculations
- Return results through the MCP tool interface

---

## 🔄 How It Works

| Stage | Component | Operation |
|---|---|---|
| 01 | MCP Client | Connects to the Calculator-Info server |
| 02 | MCP Server Trigger | Exposes the connected Calculator tool |
| 03 | MCP Client | Sends a calculation request |
| 04 | Calculator | Evaluates the expression |
| 05 | MCP Server Trigger | Returns the result to the client |

### 💬 Example Interaction

**Request:**

```text
3 + 3
```

**Expected behaviour:**

1. The client discovers the Calculator tool.
2. The client calls it with the expression.
3. The Calculator evaluates `3 + 3`.
4. The result is returned to the client with an OK status.

---

## 🧪 Practical Testing

The server was tested using an MCP testing interface.

| Test | Result |
|---|---|
| 🔌 MCP server connection | ✅ Successful |
| 🔎 Calculator tool discovery | ✅ Successful |
| ▶️ Calculator tool invocation | ✅ Successful |
| 📡 Tool response status | ✅ OK |

**Test expression:** `3 + 3`

The testing screenshot shows the Calculator tool listed in the MCP interface along with successful tool-call messages.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| ⚡ **n8n** | Workflow automation |
| 🔌 **Model Context Protocol** | Standardized tool communication |
| 🖥️ **MCP Server Trigger** | Exposes the calculator service |
| 🧮 **Calculator Tool** | Evaluates mathematical expressions |
| 📄 **JSON** | Workflow export and configuration |


---

## 🚀 Setup Instructions

### 📋 Prerequisites

- An n8n instance (local or cloud)
- A compatible MCP client or MCP testing interface

### Step 1 — Open n8n

Start your n8n instance and open the workflow editor.

### Step 2 — Import the Workflow

1. Select the workflow import option.
2. Import `calculator-info.json`.
3. Verify that both nodes are present.
4. Check that **Calculator** is connected to **Calculator-Info** through the AI Tool connection.

### Step 3 — Activate the Workflow

Save and activate the workflow.

### Step 4 — Connect an MCP Client

1. Open the **MCP Server Trigger** node.
2. Copy the MCP connection URL provided by n8n.
3. Configure a compatible MCP client with that URL.
4. Connect to the server.
5. Verify that the Calculator tool appears in the client's tool list.

### Step 5 — Test the Calculator

Try expressions such as:

```text
3 + 3
250 * 48
1250 / 25
(100 + 50) * 2
```

Check the returned results and the tool execution status.

---

## 🔐 Security Note

Once the workflow is active, anyone who has the MCP connection URL can call the exposed tool.

- Treat the MCP URL as private
- Do not post the production URL in screenshots or the README
- Add authentication in the MCP Server Trigger settings before exposing more sensitive tools

> The Calculator only evaluates expressions, so the risk is low. The same setup becomes risky if you later connect tools that read data or take actions.

---

## ⚠️ Current Scope and Limitations

This implementation exposes **one tool: Calculator**.

| Area | Current Implementation |
|---|---|
| 🧰 Exposed tools | Calculator only |
| 🤖 AI Agent | Not included |
| 🗄️ Database | Not included |
| 🕘 Calculation history | Not persisted |
| ⚙️ Math engine | n8n's built-in Calculator (no custom engine) |

---

## 🔮 Future Enhancements

- [ ] Add scientific calculation tools
- [ ] Introduce unit conversion capabilities
- [ ] Add advanced mathematical operations
- [ ] Integrate additional tools through MCP
- [ ] Build a multi-tool mathematical assistant
- [ ] Add authentication to the MCP Server Trigger

---

## 🧠 Technical Concepts Demonstrated

| Concept | Description |
|---|---|
| 🖥️ **MCP Server Creation** | Building an MCP server with n8n |
| 🔌 **MCP Server Trigger** | Exposing connected tools to MCP clients |
| 🧰 **Tool Exposure** | Making a built-in n8n tool available externally |
| 🧪 **MCP Testing** | Verifying discovery, connection, and tool calls |

---

## 🎓 Training Journey and Acknowledgement

This implementation is part of a **Four-Day Hands-on Agentic AI and n8n Training Journey** (**Day 4 — MCP Server Development**).

| Contribution | Name |
|---|---|
| 🎓 **Trainer and Technical Guidance** | Santhosh NC |
| 🤖 **AI Learning Assistant** | Sam |

---

## 💭 Project Philosophy

> *Building practical AI integrations through workflow automation and Model Context Protocol.*

---

## 👨‍💻 Developer

<div align="center">

### ⚡ Lalith Krish

**AI & Data Science Engineer**

*Building intelligent systems • AI applications • Geospatial intelligence • Data-driven solutions*

<br>

<a href="mailto:lalithkrish2006@gmail.com">
  <img src="https://img.shields.io/badge/📧%20Email-lalithkrish2006%40gmail.com-EA4335?style=for-the-badge" alt="Email">
</a>
<a href="https://www.linkedin.com/in/lalithkrish-data/">
  <img src="https://img.shields.io/badge/LinkedIn-Lalith%20Krish-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
</a>
<a href="https://github.com/Lalithkrish06">
  <img src="https://img.shields.io/badge/GitHub-Lalithkrish06-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
</a>
<a href="https://lalithkrish.dev/">
  <img src="https://img.shields.io/badge/🌐%20Portfolio-lalithkrish.dev-000000?style=for-the-badge" alt="Portfolio">
</a>

</div>

---

## ⭐ Support the Project

If you find this project useful or inspiring:

⭐ Star the repository<br>
🍴 Fork the project<br>
🐛 Report issues<br>
💡 Suggest improvements<br>
📢 Share the project

Your support helps the project grow. 🚀

---

<div align="center">

### 🧮 MCP Calculator Server

**Connect. Calculate. Simplify.**

Built with ❤️ using n8n & Model Context Protocol.

⭐ **Thanks for visiting!** ⭐

</div>
