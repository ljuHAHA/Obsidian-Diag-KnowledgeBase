<%*
const title = tp.file.title;
const ip = title.replace("IP - ", "").trim();

const type = await tp.system.suggester(
    ["DS", "PS", "iLO", "DUT", "Fixture", "Others"],
    ["DS", "PS", "iLO", "DUT", "Fixture", "Others"]
);

const region = await tp.system.prompt("Region (KH / VN / TJ / MX etc.)", "KH");
const port = await tp.system.prompt("Port", "22");
const user = await tp.system.prompt("User", "root");
const pwd = await tp.system.prompt("Password (optional)", "");
-%>

#ip #<%- type %> #<%- region %>

---

## 🧾 基本資訊

- 類型：**<%- type %>**
- 區域：**<%- region %>**
- IP：**<%- ip %>**
- Port：**<%- port %>**
- User：**<%- user %>**
- Password：**<%- pwd %>**

---

## 🔌 連線方式

### SSH
```bash
ssh <%- user %>@<%- ip %> -p <%- port %>
```

### Tunnel（DS / PS 常用）
```bash
ssh -L 3003:127.0.0.1:3003 <%- user %>@<%- ip %> -p <%- port %>
```

### iLO（如適用）
```text
https://<%- ip %>/
```

---

## 📁 路徑速查（依需要保留）

### DS
```text
/home/diag/YingLung/fii_ds/
/home/diag/YingLung/fii_ds/api/
/home/diag/YingLung/fii_ds/db/
```

### PS
```text
/home/diag/YingLung/fii_ps/web/
/home/diag/YingLung/fii_ps/api/
```

### iLO
```text
https://<%- ip %>/
```

### DUT
```text
/home/diag/dut/
/var/log/
/opt/test/
/opt/factory/
```

### Fixture
```text
/home/diag/YingLung/fii_diag_kh/fixture_service_utils/
/home/diag/YingLung/fii_diag_kh/log_files/
```

### Others
```text
(自行補充)
```

---

## 🔧 常用系統指令
```bash
systemctl status fii_ds.service
systemctl restart fii_ds.service
systemctl status fii_ps.service
systemctl restart fii_ps.service
systemctl restart mongodb
journalctl -u fii_ds.service -f
```

---

## 🛠 Host-Specific Commands
```text
(針對此主機專用的指令補充)
```

---

## 🔗 相關連結
- [[Common Commands]]
- [[IP Master List]]
- [[Project Overview]]

---

## 📝 備註
```text

```
