# xps

## 1. Tools (Ubuntu)

```
sudo apt update && sudo apt upgrade -y
```

```
sudo apt install -y git gh python3-venv python3-pip tmux bubblewrap socat ripgrep curl
```

## 2. Cut Ubuntu off from Windows (Ubuntu, run once)

```
printf '\n[automount]\nenabled=false\n\n[interop]\nenabled=false\nappendWindowsPath=false\n' | sudo tee -a /etc/wsl.conf
```

## 3. Restart Ubuntu (PowerShell)

```
wsl --shutdown
```

```
wsl --cd ~
```

## 4. Agents (Ubuntu)

```
curl -fsSL https://claude.ai/install.sh | bash
```

```
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

## 5. Check (new Ubuntu window)

```
claude --version
```

```
codex --version
```

```
powercfg /setacvalueindex SCHEME_CURRENT 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226 0
```

```
manage-bde -protectors -add C: -recoverypassword
manage-bde -protectors -add C: -tpm
manage-bde -protectors -enable C:
manage-bde -status C:
```

