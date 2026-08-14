# 📢 Notas de Lançamento — Hermes Agent Hub v0.3.0-rc.2

Esta Release Candidate corrige o gate de privacidade e torna a validação clean-room reproduzível a partir de um checkout sem artefatos de distribuição.

## Correções

- removidos caminhos pessoais fixos do detector OpenManus e da documentação;
- exemplos de caminhos tornados portáveis com `$HOME`, `%USERPROFILE%` e `%TEMP%`;
- gate de privacidade generalizado para caminhos absolutos de perfis de usuário;
- dados e relatórios locais gerados excluídos corretamente da auditoria publicável;
- build de `dist/` e `dist_clean/` executado automaticamente pela suíte quando necessário;
- erro de parser em `scanner/scan.ps1` corrigido;
- validação de sintaxe adicionada para todos os PowerShell públicos, preservando fixtures negativas.

## Validação

- suíte principal: 95 sucessos, 0 falhas;
- ZIP extraído em clean-room: 76 sucessos, 0 falhas;
- manifesto e ZIP com SHA-256 coincidente;
- zero caminhos pessoais absolutos no conteúdo textual do pacote;
- PowerShell 7.6.4 no Windows 11.

## Compatibilidade e limites

- PowerShell mínimo: 7.0;
- Windows 10/11;
- sem telemetria ou dependências externas no núcleo;
- plugins aprovados continuam executando com os privilégios do usuário, sem sandbox de sistema operacional.
