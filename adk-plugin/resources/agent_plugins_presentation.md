# Agent Plugins กับ Google ADK

## Presentation Slides

> เข้าใจความแตกต่างระหว่าง Packaging Layer และ Runtime Plugin
> พร้อมแนวทางเชื่อมต่อเข้ากับ ADK

------------------------------------------------------------------------

# Slide 1 --- Agent Plugins กับ Google ADK

**Technical Presentation**

เข้าใจความแตกต่างระหว่าง Packaging Layer และ Runtime Plugin
พร้อมแนวทางเชื่อมต่อเข้ากับ ADK

หัวข้อหลัก: - Agent Plugins Specification - Model Context Protocol (MCP) -
Google Agent Development Kit (ADK)

------------------------------------------------------------------------

# Slide 2 --- ประเด็นสำคัญที่ต้องแยกให้ออก

คำว่า Plugin เหมือนกัน แต่ทำงานคนละชั้นของระบบ

-   **Agent Plugins (`agent-plugins.org`)** คือรูปแบบแพ็กเกจแบบเปิด
    สำหรับแจกจ่าย Skills และ MCP configuration
-   **Google ADK `BasePlugin`** คือกลไกภายใน Runtime
    สำหรับแทรกการทำงานตลอดวงจร `Runner` / `App`
-   แพ็กเกจ Agent Plugin ไม่ใช่สิ่งที่นำมาแทน `BasePlugin` ได้โดยตรง
-   แนวทางที่เหมาะสมคือใช้ร่วมกัน:
    -   Packaging Layer สำหรับการกระจายความสามารถ
    -   Runtime Layer สำหรับพฤติกรรมขณะรัน

------------------------------------------------------------------------

# Slide 3 --- Agent Plugins คืออะไร?

**Agent Plugins** คือ Portable Packaging Format
หรือรูปแบบไดเรกทอรีมาตรฐานแบบเปิดและไม่ผูกกับผู้ให้บริการรายใดรายหนึ่ง
ใช้รวมส่วนประกอบที่เกี่ยวข้องกัน เพื่อให้ Agent Client ที่รองรับสามารถค้นพบและโหลดได้

โครงสร้างไดเรกทอรี:

``` text
my-plugin/
├── plugin.json          # Required manifest
├── skills/              # Optional Agent Skills
│   └── <skill-name>/
│       └── SKILL.md
├── mcp.json             # Optional MCP server definitions
└── com.example.client/  # Optional client-specific extensions
```

องค์ประกอบสำคัญ: - `plugin.json` --- Manifest ที่จำเป็น เช่น ชื่อ เวอร์ชัน คำอธิบาย
และ Schema - `skills/` --- Agent Skills ซึ่งอาจประกอบด้วย `SKILL.md`,
scripts และ references - `mcp.json` --- การกำหนดค่า MCP Servers -
`com.example.client/` --- ส่วนขยายเฉพาะ Client ในรูปแบบ reverse-domain
namespace

------------------------------------------------------------------------

# Slide 4 --- กติกาหลักของโครงสร้างแพ็กเกจ

ข้อกำหนดเหล่านี้ช่วยให้ Client ต่างค่ายตีความแพ็กเกจได้สอดคล้องกัน

-   **Fixed locations ---** ใช้ตำแหน่งมาตรฐาน เช่น `plugin.json`, `skills/`
    และ `mcp.json` โดยไม่กำหนด path mapping เอง
-   **Fault isolation ---** หาก MCP Server บางรายการเริ่มทำงานไม่ได้ Skills
    ใน `skills/` ยังสามารถโหลดแยกจากกันได้
-   **Client escape hatch ---** ส่วนขยายเฉพาะ Client อยู่ในโฟลเดอร์
    reverse-domain เช่น `com.example.client/`
-   Client ที่ไม่รู้จักส่วนขยายดังกล่าวสามารถละเว้นโฟลเดอร์นั้นได้

------------------------------------------------------------------------

# Slide 5 --- Agent Plugin Package ≠ ADK Runtime Plugin

ทั้งสองแนวคิดใช้คำว่า Plugin เหมือนกัน แต่มีหน้าที่และรูปแบบการทำงานต่างกัน

## Agent Plugins Package

**Packaging & Distribution**

-   เป็นโฟลเดอร์บนดิสก์หรือใน Repository
-   ประกอบด้วย `plugin.json`, `skills/` และ `mcp.json`
-   โหลดโดย Agent Client, CLI หรือ IDE ที่รองรับ
-   เน้นความสามารถที่พกพาและนำกลับมาใช้ซ้ำได้

## Google ADK Runtime Plugin (`BasePlugin`)

**Runtime Interception**

-   เป็นคลาสในโค้ดที่สืบทอดจาก `BasePlugin`
-   ลงทะเบียนกับ `Runner` หรือ `App`
-   ทำงานผ่าน lifecycle hooks
-   เน้น Observability, Guardrails และการควบคุม Runtime

------------------------------------------------------------------------

# Slide 6 --- บทบาทของ Agent Plugins ในงาน ADK

ใช้แพ็กเกจในขั้นตอนพัฒนา ไม่ใช่แทนที่กลไก Runtime

-   ใช้แพ็กเกจที่มุ่งเน้น ADK เช่น `google-agents-cli` เพื่อให้ Coding Agent
    มีแนวทางสำหรับสร้าง ประเมิน และ Deploy ADK Agents
-   Client หรือ CLI ที่รองรับสามารถนำ Skills และ MCP configuration ไปใช้ใน
    Workflow การพัฒนา
-   ภายใน ADK Application ให้ใช้ `BasePlugin` hooks สำหรับพฤติกรรมข้ามระบบ
    เช่น:
    -   Logging
    -   Caching
    -   Guardrails
    -   Retries
    -   Analytics
-   แยกความรับผิดชอบให้ชัด:
    -   เครื่องมือช่วยพัฒนาอยู่ที่ Packaging Layer
    -   การทำงานของแอปอยู่ที่ Runtime Layer

------------------------------------------------------------------------

# Slide 7 --- แนวทาง Bridge เข้าสู่ ADK App

เนื่องจาก Agent Plugin เป็นไดเรกทอรีที่มี Agent Skills และ MCP configuration
จึงสามารถนำองค์ประกอบเหล่านี้มาใช้ใน ADK ได้

## ขั้นตอนการเชื่อมต่อ

1.  **อ่าน Manifest** --- ตรวจสอบ `plugin.json` และข้อมูลแพ็กเกจ
2.  **โหลด Skills** --- อ่าน `skills/*/SKILL.md` เข้าสู่ Workflow ของ Agent
3.  **แปลง MCP Config** --- แปลงรายการใน `mcp.json` เป็น ADK `McpToolset`
4.  **แยกข้อผิดพลาด** --- หาก Server ใดตั้งค่าไม่สำเร็จ ให้ข้ามเฉพาะรายการนั้น

**ผลลัพธ์:** ADK Agent ที่นำ Skills และ MCP Servers จากแพ็กเกจมาตรฐานมาใช้ได้

------------------------------------------------------------------------

# Slide 8 --- ตัวอย่างแพ็กเกจ: release-notes-plugin

โครงสร้างตัวอย่างของ Plugin สำหรับสร้าง Release Notes จากกิจกรรมใน Repository

``` text
release-notes-plugin/
├── plugin.json
├── mcp.json
└── skills/
    └── changelog-writer/
        └── SKILL.md
```

องค์ประกอบแต่ละส่วน:

-   **`plugin.json`** --- ระบุชื่อ เวอร์ชัน คำอธิบาย และ Schema
-   **`SKILL.md`** --- กำหนดวิธีจัดกลุ่ม Features, Fixes และ Breaking Changes
-   **`mcp.json`** --- ระบุ MCP Servers และ Transport ที่ใช้เชื่อมต่อ

------------------------------------------------------------------------

# Slide 9 --- ตัวอย่าง Manifest และ Skill

## `plugin.json`

``` json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "release-notes-plugin",
  "version": "1.0.0",
  "description": "Generates structured release notes."
}
```

## `skills/changelog-writer/SKILL.md`

``` markdown
---
name: changelog-writer
description: Draft concise release notes.
---

# Changelog Writer

1. Group changes: Features, Fixes, Breaking Changes.
2. Focus each bullet on user impact.
3. Use repository MCP tools first.
```

Skill นี้กำหนดแนวทางให้ Agent สร้าง Release Notes โดยใช้ข้อมูลจาก Repository
Tools แทนการคาดเดารายละเอียดของ Commit

------------------------------------------------------------------------

# Slide 10 --- ตัวอย่าง mcp.json

กำหนด MCP Servers ได้หลาย Transport เช่น `stdio` และ `streamable-http`

``` json
{
  "mcpServers": {
    "git-inspector": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "mcp-server-git",
        "--repository",
        "${PLUGIN_DATA}/repo"
      ],
      "cwd": "${PLUGIN_ROOT}"
    },
    "docs-api": {
      "type": "streamable-http",
      "url": "https://mcp.example.internal/docs"
    }
  }
}
```

Transport ที่แสดง:

-   **`stdio`** --- เรียกโปรเซสในเครื่องผ่าน `command` และ `args`
-   **`streamable-http`** --- เชื่อมต่อ MCP Server ผ่าน URL

------------------------------------------------------------------------

# Slide 11 --- Loader ใน ADK: ลำดับการทำงาน

ตัวอย่างการเชื่อมต่อใช้ Python และ ADK `McpToolset`

1.  อ่าน `plugin.json` เพื่อระบุตัวตนของแพ็กเกจ
2.  อ่าน `SKILL.md` จาก `skills/*/SKILL.md` แล้วประกอบเป็นข้อความคำสั่งของ
    Agent
3.  อ่าน `mcp.json` และวนตรวจสอบ `mcpServers` ทีละรายการ
4.  แปลง `stdio` เป็น `StdioConnectionParams` และ `StdioServerParameters`
5.  แปลง `streamable-http` เป็น `StreamableHTTPConnectionParams`
6.  สร้าง `LlmAgent` โดยรวม `instruction` และ MCP toolsets ที่ตั้งค่าได้

------------------------------------------------------------------------

# Slide 12 --- โครงสร้าง Loader: แบ่งเป็น 3 ฟังก์ชัน

แบ่งความรับผิดชอบของ Loader ออกเป็น 3 ฟังก์ชันหลัก

## `load_skills(plugin_dir)`

ค้นหาและอ่าน `SKILL.md` แล้วรวมเนื้อหาเป็น Instruction Text

## `load_mcp_toolsets(plugin_dir, plugin_data_dir)`

อ่าน `mcp.json`, ขยาย Placeholders และสร้าง `McpToolset`

## `build_agent_from_plugin(plugin_dir, plugin_data_dir)`

อ่าน Manifest รวม Skills และ Toolsets แล้วสร้าง `LlmAgent`

------------------------------------------------------------------------

# Slide 13 --- ข้อควรระวังและแนวปฏิบัติ

## Placeholder Scope

`${PLUGIN_ROOT}` และ `${PLUGIN_DATA}` ใช้กับ `stdio` `args`, `env` และ
`cwd` ตามขอบเขตที่ระบุ ไม่ใช่ `command`, Remote URL หรือ HTTP Headers

## Secrets & Authentication

`mcp.json` ไม่ได้กำหนดรูปแบบ OAuth หรือ Secret แบบพกพา ควรส่ง Token หรือ API
Key ผ่าน Environment Variables หรือ Application Configuration

## Progressive Skill Loading

ตัวอย่างรวม `SKILL.md` ทั้งหมดเข้า `instruction` เพื่อความง่าย
แต่แพ็กเกจขนาดใหญ่ควรโหลด Summary ก่อน และอ่านรายละเอียดเมื่อจำเป็น

## Fault Isolation

จัดการข้อผิดพลาดแยกตาม MCP Server เพื่อไม่ให้รายการที่ล้มเหลวขัดขวางรายการอื่น

------------------------------------------------------------------------

# สรุป

-   **Agent Plugins** เป็น Packaging Layer สำหรับแจกจ่าย Agent Skills และ
    MCP Server Configuration ระหว่าง Client ที่รองรับ
-   **ADK `BasePlugin`** เป็น Runtime Layer สำหรับ Interception,
    Observability และการควบคุม Lifecycle ของ ADK Application
-   สามารถ Bridge Agent Plugin เข้าสู่ ADK ได้ด้วยการอ่าน Skills และแปลง MCP
    Configuration เป็น ADK Toolsets
-   ควรแยกความรับผิดชอบระหว่างเครื่องมือสำหรับพัฒนาและกลไกที่ทำงานภายใน
    Application Runtime
