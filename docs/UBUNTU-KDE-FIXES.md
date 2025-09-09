# Ubuntu/KDE Neon Troubleshooting Guide

This guide addresses common issues when setting up WinApps on Ubuntu-based systems (including KDE Neon) and provides tested solutions.

## Common Issues and Solutions

### Issue 1: Applications Not Appearing in KDE Application Menu

**Problem**: Microsoft Office applications don't appear in the KDE Application Menu at all, or disappear after installation.

**Cause**: Desktop files may have an invalid "WinApps" category that isn't prefixed with "X-" as required by the Desktop Entry Specification.

**Solution**:
```bash
# Fix categories in desktop files
sed -i 's/Categories=WinApps;/Categories=X-WinApps;/g' ~/.local/share/applications/*.desktop

# Refresh desktop database
update-desktop-database ~/.local/share/applications
kbuildsycoca5 --noincremental

# Restart KDE Plasma shell (optional)
killall plasmashell; kstart5 plasmashell
```

### Issue 2: Missing Icons in KDE Application Menu

**Problem**: Microsoft Office applications appear in the KDE Application Menu but without icons.

**Cause**: Desktop files use relative paths (`~/`) which KDE doesn't always resolve correctly.

**Solution**:
```bash
# Fix icon paths in desktop files
for app in excel-o365 word-o365 powerpoint-o365 outlook-o365 onenote-o365 publisher-o365; do
  sed -i "s|Icon=~/.local/share/winapps/apps/$app/icon.svg|Icon=$HOME/.local/share/winapps/apps/$app/icon.svg|g" ~/.local/share/applications/$app.desktop
done

# Refresh desktop database
update-desktop-database ~/.local/share/applications
kbuildsycoca5 --noincremental
```

### Issue 2: All Office Apps Grouped in Taskbar

**Problem**: Multiple Office applications appear as a single icon in the KDE taskbar instead of separate icons.

**Cause**: Missing or incorrect `StartupWMClass` values in desktop files.

**Solution**:
Ensure each desktop file has the correct `StartupWMClass` based on the application's `FULL_NAME` from its `info` file:

```bash
# Example fix for Word
echo "StartupWMClass=Microsoft Word" >> ~/.local/share/applications/word-o365.desktop

# For all apps, use the proper FULL_NAME values:
# - Excel: Microsoft Excel
# - Word: Microsoft Word
# - PowerPoint: Microsoft PowerPoint
# - Outlook: Microsoft Outlook
# - OneNote: Microsoft OneNote
# - Publisher: Microsoft Publisher
```

### Issue 3: File Associations Not Working

**Problem**: Double-clicking `.docx`, `.xlsx`, or `.pptx` files doesn't open the corresponding Office application.

**Cause**: Missing MIME type associations and missing `%F` parameter in desktop files.

**Solution**:

1. **Fix Desktop Files** - Ensure the `Exec` line includes `%F`:
```bash
Exec=/home/user/.local/bin/winapps word-o365 %F
```

2. **Create MIME Associations**:
```bash
cat > ~/.config/mimeapps.list << 'EOF'
[Default Applications]
application/vnd.openxmlformats-officedocument.wordprocessingml.document=word-o365.desktop
application/msword=word-o365.desktop
application/vnd.openxmlformats-officedocument.spreadsheetml.sheet=excel-o365.desktop
application/vnd.ms-excel=excel-o365.desktop
application/vnd.openxmlformats-officedocument.presentationml.presentation=powerpoint-o365.desktop
application/vnd.ms-powerpoint=powerpoint-o365.desktop

[Added Associations]
application/vnd.openxmlformats-officedocument.wordprocessingml.document=word-o365.desktop;
application/msword=word-o365.desktop;
application/vnd.openxmlformats-officedocument.spreadsheetml.sheet=excel-o365.desktop;
application/vnd.ms-excel=excel-o365.desktop;
application/vnd.openxmlformats-officedocument.presentationml.presentation=powerpoint-o365.desktop;
application/vnd.ms-powerpoint=powerpoint-o365.desktop;
EOF
```

3. **Refresh MIME Database**:
```bash
update-desktop-database ~/.local/share/applications
update-mime-database ~/.local/share/mime 2>/dev/null || true
```

### Issue 4: FreeRDP Configuration Errors

**Problem**: Installation fails with FreeRDP configuration errors like `[/offscreen-cache]: Unexpected keyword`.

**Cause**: Invalid FreeRDP flags in WinApps configuration.

**Solution**:
Edit `~/.config/winapps/winapps.conf` and remove invalid flags:

```bash
# Change this:
RDP_FLAGS="/cert:tofu /sound /microphone +home-drive /offscreen-cache"

# To this:
RDP_FLAGS="/cert:tofu /sound /microphone +home-drive"
```

### Issue 5: Docker Compose Plugin Missing

**Problem**: `docker compose` command not found during setup.

**Solution**:
```bash
sudo apt update
sudo apt install -y docker-compose-plugin
```

### Issue 6: Insufficient RAM for Windows VM

**Problem**: Windows container fails to start with "RAM_SIZE too high" error or keeps restarting.

**Solution**:
Check available memory and reduce RAM allocation accordingly:

```bash
# Check available memory
free -h

# Edit compose.yaml to use appropriate RAM (example: 1GB for systems with limited RAM)
sed -i 's/RAM_SIZE: ".*"/RAM_SIZE: "1024M"/' ~/.config/winapps/compose.yaml
```

For very limited RAM systems (8GB or less), use:
```yaml
environment:
  RAM_SIZE: "1024M"  # 1GB for Windows VM
  CPU_CORES: "2"     # Reduce CPU cores
```

### Issue 7: Docker Not Starting After Reboot

**Problem**: Windows VM doesn't start automatically after system reboot.

**Solution**:
Enable Docker service to start automatically and configure container to always restart:

```bash
# Enable Docker service to start at boot
sudo systemctl enable docker

# Edit compose.yaml to always restart container
sed -i 's/restart: on-failure/restart: unless-stopped/' ~/.config/winapps/compose.yaml

# Restart container with new settings
docker compose --file ~/.config/winapps/compose.yaml down
docker compose --file ~/.config/winapps/compose.yaml up -d
```

### Issue 8: Microsoft Office Apps Not Launching

**Problem**: MS Office apps (including Access) appear in menu but don't launch when clicked.

**Cause**: Microsoft Office is not yet installed in the Windows VM. The default Windows container comes with basic Windows but Office must be installed separately.

**Solution**:

1. **Access Windows desktop via web browser**:
   ```bash
   # Open this URL in your web browser
   echo "Open in browser: http://127.0.0.1:8006/"
   ```

2. **Install Microsoft Office in Windows**:
   - Download Office 365 from Microsoft's website within the Windows VM
   - Or use any Office installer you have available
   - Install the complete Office suite including Access

3. **Verify installation paths** - After Office installation, Access should be available at one of these paths:
   - `C:\Program Files\Microsoft Office\Office16\MSACCESS.EXE`
   - `C:\Program Files\Microsoft Office\root\Office16\MSACCESS.EXE`
   - `C:\Program Files (x86)\Microsoft Office\root\Office16\MSACCESS.EXE`

4. **Create/Update desktop files** after Office installation:
   ```bash
   # Copy Access app configuration
   cp -r /path/to/winapps/apps/access-o365 ~/.local/share/winapps/apps/

   # Create desktop file with correct path after verifying Office installation
   cat > ~/.local/share/applications/access-o365.desktop << 'EOF'
   [Desktop Entry]
   Name=Access
   Exec=/home/$USER/.local/bin/winapps manual "C:\\Program Files\\Microsoft Office\\Office16\\MSACCESS.EXE" %F
   Terminal=false
   Type=Application
   Icon=/home/$USER/.local/share/winapps/apps/access-o365/icon.svg
   StartupWMClass=Microsoft Access
   Comment=Microsoft Access
   Categories=X-WinApps;Office
   MimeType=application/x-msaccess;
   EOF

   # Refresh desktop database
   update-desktop-database ~/.local/share/applications
   kbuildsycoca5 --noincremental
   ```

5. **Alternative: Use Office Web Apps** (if you have Office 365 subscription):
   - Install a web browser in Windows
   - Access office.com for web-based Access
   - This doesn't require local Office installation

## Complete Setup Script for Ubuntu/KDE

For a clean installation with all fixes applied:

```bash
#!/bin/bash

# Step 1: Install dependencies
sudo apt update
sudo apt install -y curl dialog freerdp3-x11 git iproute2 libnotify-bin netcat-openbsd docker-compose-plugin

# Step 2: Add user to docker group and enable Docker service
sudo usermod -a -G docker $USER
sudo systemctl enable docker
echo "Please log out and log back in, then run the script again"
exit 0

# Step 3: Clone and setup WinApps
git clone https://github.com/winapps-org/winapps.git
cd winapps

# Step 4: Create configuration (replace with your values)
mkdir -p ~/.config/winapps
cp compose.yaml ~/.config/winapps/

# Check available memory and set appropriate RAM
AVAIL_MEM=$(free -m | awk '/^Mem:/{print $7}')
if [ "$AVAIL_MEM" -lt 2500 ]; then
  RAM_SIZE="1024M"
else
  RAM_SIZE="1536M"
fi

# Edit compose.yaml for appropriate RAM and auto-restart
sed -i "s/RAM_SIZE: \".*\"/RAM_SIZE: \"$RAM_SIZE\"/" ~/.config/winapps/compose.yaml
sed -i 's/CPU_CORES: "4"/CPU_CORES: "2"/' ~/.config/winapps/compose.yaml
sed -i 's/restart: on-failure/restart: unless-stopped/' ~/.config/winapps/compose.yaml

# Create configuration file
cat > ~/.config/winapps/winapps.conf << 'EOF'
RDP_USER="MyWindowsUser"
RDP_PASS="MyWindowsPassword"
RDP_DOMAIN=""
RDP_IP="127.0.0.1"
WAFLAVOR="docker"
RDP_SCALE="100"
RDP_FLAGS="/cert:tofu /sound /microphone +home-drive"
DEBUG="true"
EOF

chmod 600 ~/.config/winapps/winapps.conf

# Step 5: Start Windows container
docker compose --file ~/.config/winapps/compose.yaml up -d

# Step 6: Install WinApps (after Windows is ready)
./setup.sh --user

# Step 7: Apply KDE fixes
for app in excel-o365 word-o365 powerpoint-o365 outlook-o365 onenote-o365 publisher-o365; do
  if [[ -f ~/.local/share/applications/$app.desktop ]]; then
    # Fix icon paths
    sed -i "s|Icon=~/|Icon=$HOME/|g" ~/.local/share/applications/$app.desktop

    # Fix categories (WinApps -> X-WinApps)
    sed -i 's/Categories=WinApps;/Categories=X-WinApps;/g' ~/.local/share/applications/$app.desktop

    # Ensure proper StartupWMClass
    source ~/.local/share/winapps/apps/$app/info 2>/dev/null && \
    sed -i "/StartupWMClass=/c\StartupWMClass=${FULL_NAME}" ~/.local/share/applications/$app.desktop
  fi
done

# Step 8: Setup file associations
cat > ~/.config/mimeapps.list << 'EOF'
[Default Applications]
application/vnd.openxmlformats-officedocument.wordprocessingml.document=word-o365.desktop
application/msword=word-o365.desktop
application/vnd.openxmlformats-officedocument.spreadsheetml.sheet=excel-o365.desktop
application/vnd.ms-excel=excel-o365.desktop
application/vnd.openxmlformats-officedocument.presentationml.presentation=powerpoint-o365.desktop
application/vnd.ms-powerpoint=powerpoint-o365.desktop

[Added Associations]
application/vnd.openxmlformats-officedocument.wordprocessingml.document=word-o365.desktop;
application/msword=word-o365.desktop;
application/vnd.openxmlformats-officedocument.spreadsheetml.sheet=excel-o365.desktop;
application/vnd.ms-excel=excel-o365.desktop;
application/vnd.openxmlformats-officedocument.presentationml.presentation=powerpoint-o365.desktop;
application/vnd.ms-powerpoint=powerpoint-o365.desktop;
EOF

# Step 9: Refresh desktop
update-desktop-database ~/.local/share/applications
kbuildsycoca5 --noincremental 2>/dev/null || kbuildsycoca6 --noincremental 2>/dev/null || true

echo "Setup complete! Microsoft Office should now appear properly in your KDE menu."
```

## Testing Your Installation

1. **Check Application Menu**: Look for Office apps in KDE Menu → Office category
2. **Test Icons**: Icons should display properly in the menu
3. **Test Taskbar**: Launch multiple Office apps - each should have separate taskbar icons
4. **Test File Associations**: Double-click a `.docx` file - it should open in Word
5. **Test Command Line**: Run `excel-o365`, `word-o365`, etc. from terminal

## Troubleshooting Tips

- **If apps don't appear**: Run `kbuildsycoca5 --noincremental` and restart KDE
- **If file associations don't work**: Check `~/.config/mimeapps.list` exists and has correct content
- **If icons are missing**: Verify icon files exist in `~/.local/share/winapps/apps/*/icon.svg`
- **If container won't start**: Check available RAM with `free -h` and reduce `RAM_SIZE` accordingly

## System Requirements

- **RAM**: Minimum 4GB total (allocate 1.5GB to Windows VM)
- **Disk**: ~20GB free space for Windows VM
- **CPU**: Virtualization support (Intel VT-x or AMD-V)
- **Network**: Internet connection for initial Windows installation

This guide has been tested on:
- KDE Neon 5.27
- Ubuntu 22.04 LTS with KDE Plasma
- Ubuntu 24.04 LTS with KDE Plasma
