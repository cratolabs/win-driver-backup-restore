# 🛡️ Windows Driver Backup & Restore

A collection of commands to backup and restore Windows drivers.

> [!IMPORTANT]
> **Run as Administrator.**
> Open your terminal inside the folder where you want to perform these operations.
> Using folder `driver_backups` (or any name you prefer).

---

## 🚀 Recommended Workflow

### 1. Backup Drivers (using DISM)
```cmd
dism /online /export-driver /destination:"driver_backups"
```

### 2. Restore Drivers (using pnputil)
```cmd
pnputil /add-driver "driver_backups\*.inf" /subdirs /install /reboot
```

---

## 📂 Other Backup Commands
**Using pnputil:**
```cmd
pnputil /export-driver * "driver_backups"
```

**Using PowerShell:**
```powershell
Export-WindowsDriver -Online -Destination "driver_backups"
```

---

## 📂 Other Restore Commands
**Using DISM:**
```cmd
dism /online /Add-Driver /Driver:"driver_backups" /Recurse
```

---

## 💡 Quick Summary
- **Backup Folder**: `driver_backups`
- **Restore Source**: `driver_backups`
- **Recommended Tools**: DISM for backup, pnputil for restore.
