# Fix PowerShell Execution Policy Issue

## Problem
PowerShell is blocking npm because script execution is disabled.

## Solution Options

### Option 1: Use Command Prompt (Easiest - No Admin Required)
1. Close PowerShell
2. Open **Command Prompt** (cmd.exe) - NOT PowerShell
3. Navigate to your project:
   ```
   cd C:\Users\sanga\OneDrive\Desktop\minipro
   ```
4. Run:
   ```
   npm install
   ```

### Option 2: Change PowerShell Policy (Requires Admin)
1. Open PowerShell as Administrator:
   - Right-click on PowerShell
   - Select "Run as Administrator"
2. Run this command:
   ```powershell
   Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```
3. Type `Y` when prompted
4. Close and reopen PowerShell
5. Navigate to your project and run `npm install`

### Option 3: Bypass for Current Session (Quick Fix)
In your current PowerShell window, run:
```powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
```
Then run `npm install`

---

**Recommended: Use Option 1 (Command Prompt) - It's the simplest!**
