An error log plus your settings data will help us resolve the issue. Below is how to include those files in your GitHub issue.

> [!NOTE]
> There are three types of logs:
> - config.json
> - error.log
> - process.log

# Where to find them
By default, the logs live under:

`C:\Users\{YourUsername}\AppData\Local\VRCT`

Copy bellow line and paste it to explorer address bar.
```text
%LOCALAPPDATA%\VRCT
```

—or wherever the folder containing VRCT.exe is located.
If you can launch VRCT and open Settings, you can also click the “Open Config File” button (see image below).

<img width="auto" height="300" alt="スクリーンショット 2025-07-18 112048" src="https://github.com/user-attachments/assets/a613d391-d7c8-40c1-815b-72b5c622b75a" />
<img width="auto" height="300" alt="スクリーンショット 2025-07-18 112002" src="https://github.com/user-attachments/assets/0eb7eb9a-4f79-4e6b-b71d-8b727cec4d94" />

# How to attach
Simply drag & drop the three log files (`config.json`, `error.log`, `process.log`) into the GitHub issue’s edit area.

---

# Using a DeepL Auth Key (DeepL API)?
> [!WARNING]
> Your `config.json` (and `process.log`) may contain personal information—specifically your DeepL API key.
> Anyone with access to the issue can view these logs. Please regenerate your API key afterward.


### 1. Access to DeepL API key settings web page. https://www.deepl.com/en/your-account/keys
<img width="1184" height="372" alt="スクリーンショット 2025-07-18 123120" src="https://github.com/user-attachments/assets/819f8650-efba-4abc-a670-19a82fea27e1" />

### 2. Deactivate using the key for VRCT.
<img width="473" height="219" alt="スクリーンショット 2025-07-18 123134" src="https://github.com/user-attachments/assets/c7745cbc-435b-4e13-9b7b-92d65368161e" />

### 3. Create new key.
<img width="532" height="308" alt="スクリーンショット 2025-07-18 123202" src="https://github.com/user-attachments/assets/e9f28e2b-ef55-4875-8121-e6d664ce6598" />