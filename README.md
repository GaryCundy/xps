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
