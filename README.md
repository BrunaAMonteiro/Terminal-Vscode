# Terminal fofo 🎀

## 1. Instalar (no PowerShell)
```powershell
winget install JanDeDobbeleer.OhMyPosh -s winget
```
Fechar e abrir o terminal, depois:
```powershell
oh-my-posh font install meslo
```

## 2. Tema
Baixar o `rosa.omp.json` deste repositório e colocar em `%USERPROFILE%`.

## 3. Perfil do PowerShell
```powershell
if (!(Test-Path $PROFILE)) { New-Item -Path $PROFILE -ItemType File -Force }
notepad $PROFILE
```
Colar e salvar:
```powershell
oh-my-posh init pwsh --config "$HOME\rosa.omp.json" | Invoke-Expression
```

## 4. VS Code
Ctrl + Shift + P > Open User Settings (JSON). Adicionar:
```json
"terminal.integrated.fontFamily": "MesloLGM Nerd Font",
"workbench.colorCustomizations": {
  "terminal.background": "#292D3E",
  "terminal.foreground": "#FFD6E7",
  "terminalCursor.foreground": "#FF8AC4",
  "terminal.selectionBackground": "#FF8AC455",
  "terminal.ansiYellow": "#FFB3D1",
  "terminal.ansiBrightYellow": "#FFC6DD",
  "terminal.ansiBlue": "#C7A6FF",
  "terminal.ansiBrightBlue": "#D9C2FF"
}
```
Fechar o VS Code inteiro e abrir de novo.

## Se der problema
- Quadradinhos: conferir a fonte.
- CONFIG NOT FOUND: conferir o caminho do tema e rodar `oh-my-posh cache clear`.
- Erro dizendo que a execução de scripts foi desabilitada: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`
