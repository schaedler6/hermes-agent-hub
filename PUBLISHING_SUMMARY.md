# 📦 Resumo de Preparação para Publicação — Hermes Agent Hub v0.3.0-rc.2

Este documento consolida o estado de empacotamento da Release Candidate.

---

## 🚀 Informações de Lançamento
*   **Nome:** Hermes Agent Hub
*   **Versão:** `v0.3.0-rc.2`
*   **PowerShell Mínimo:** 7.0
*   **Sistema Suportado:** Windows 10/11 (Plataforma oficialmente validada)
*   **Licença:** MIT (Livre de telemetria ou chamadas externas)

---

## 🔒 Auditoria de Segurança e Privacidade
*   **Finais de Linha:** Normalizados para LF (`.gitattributes`) eliminando discrepâncias de checkout.
*   **Caminhos Pessoais:** Excluídos do código-fonte público. Configurações locais isoladas em `config.local.json`.
*   **Segredos:** Varredura estática limpa, sem tokens ou chaves expostas.

---

## 📁 Detalhes do Pacote ZIP
*   **Caminho do Arquivo:** `dist/hermes-agent-hub-v0.3.0-rc.2.zip`
*   **Checksum:** `dist/hermes-agent-hub-v0.3.0-rc.2.zip.sha256`
*   **Status de Validação:** 95/0 na suíte principal e 76/0 no ZIP extraído em clean-room.
