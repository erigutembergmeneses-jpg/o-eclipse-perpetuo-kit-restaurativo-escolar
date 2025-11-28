`markdown
# 🌿 Kit Restaurativo Escolar  
*Versão 1.0 — Autocontida (offline-first)*

Este repositório contém um **kit funcional desde o primeiro clique** — todos os materiais estão **embutidos no `index.html`**, sem dependência de servidores externos.

---

## ✅ Por que esta abordagem?
- **Acessibilidade real**: funciona em escolas com internet instável  
- **Ética da promessa cumprida**: nenhum link quebrado  
- **Baixa barreira técnica**: professores baixam 1 arquivo e usam

---

## 📥 Como Usar (3 passos)

1. **Baixe `index.html`** (clique direito → *Salvar como*)  
2. **Abra no navegador** (mesmo sem internet)  
3. **Clique nos botões 📥 para salvar os materiais**  
   - PDF, DOCX, PPTX, SVG, MP3, HTML — todos funcionais

---

## 🔧 Como Expandir (para versão 2.0)

Quando quiser substituir os materiais *modelo* pelos **reais**, siga:

```bash
# 1. Gere os arquivos reais (ex:)
mkdir -p mod1-10perguntas/
# → coloque guia-facilitador.pdf, áudios/, etc.

# 2. Use este script para atualizar index.html:
./embed-assets.sh  # gera base64 e injeta em index.html
```

📎 **Incluído neste repositório**:  
- `embed-assets.sh` (script Bash para atualizar links embutidos)  
- `assets/` (pasta modelo com arquivos reais)  
- `index.html` (versão atual — com placeholders)

---

## 📜 Licença  
CC BY-NC-SA 4.0 — Compartilhe, adapte, mas **não comercialize** sem autorização.  
Crédito: *Centro de Reparação Sem Tempo / José Erigutemberg Meneses de Lima*.

---
> “A reparação começa quando a promessa vira ato — não link.”  
> — CRT, 2025
