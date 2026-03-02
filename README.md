# systemctl_cheat_sheet
# systemctl Command Cheat Sheet

## 🔹 Service Management
```bash
# Start a service immediately
systemctl start <service_name>

# Stop a service immediately
systemctl stop <service_name>

# Restart a service (stop + start)
systemctl restart <service_name>

# Reload config without stopping
systemctl reload <service_name>

# Enable service to auto-start on boot
systemctl enable <service_name>

# Disable service from auto-starting
systemctl disable <service_name>

# Check if enabled/disabled
systemctl is-enabled <service_name>
```

---

## 🔹 Status & Logs
```bash
# Show current status + recent logs
systemctl status <service_name>

# View live logs (press Ctrl+C to exit)
journalctl -u <service_name> -f

# View all logs since boot
journalctl -u <service_name>

# Show logs since 1 hour ago
journalctl -u <service_name> --since "1 hour ago"
```

---

## 🔹 User vs System Services
```bash
# Manage system services (root/system-wide)
sudo systemctl start <service_name>

# Manage user services (current login only)
systemctl --user start <service_name>

# Show all user services
systemctl --user list-units --type=service
```

---

## 🔹 Listing & Searching
```bash
# List all running services
systemctl list-units --type=service

# List all services (running + stopped + failed)
systemctl list-unit-files --type=service

# List only failed services
systemctl --failed
```

---

## 🔹 Misc Useful
```bash
# Reload systemd after editing .service files
sudo systemctl daemon-reload

# Reboot system using systemctl
sudo systemctl reboot

# Shutdown system using systemctl
sudo systemctl poweroff
```

---

## ⚡ Example for your case
```bash
systemctl --user status third-umpire.service
systemctl --user enable third-umpire.service
systemctl --user restart third-umpire.service
journalctl --user -u third-umpire.service -f
```
