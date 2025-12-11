<%*
const defaultName = tp.file.folder(true).split("/").pop();
const project = await tp.system.prompt("Project name", defaultName);
const sites = await tp.system.prompt("Factories (e.g. KH / VN / TJ / MX)", "KH");
-%>

# 📦 Project – <%- project %>

## 1️⃣ Project Overview
- 專案名稱：<%- project %>
- 工廠 / 區域：<%- sites %>
- 建立日期：<%- tp.date.now("YYYY-MM-DD") %>
- 負責人：
- 狀態：Planning / Active / Hold / Done

---

## 2️⃣ Quick Links
- 📂 IP List → `IP/`
- 🐞 Errors → `Errors/`
- 🔧 Commands → `Commands/`
- 🛠 Troubleshooting → `Troubleshooting/`

（可以用雙向連結補上：之後在各資料夾內建立頁面再用 [[...]] 連回來）

---

## 3️⃣ 專案目標
- 

---

## 4️⃣ 架構 / 流程 / 備註
- 

---

## 5️⃣ History Log
- <%- tp.date.now("YYYY-MM-DD") %> – 專案建立
