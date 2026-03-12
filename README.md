# 🎡 Roleta de Prêmios – APVS Brasil

Aplicativo web mobile-first de captura de leads com roleta de prêmios para o **Mês do Consumidor APVS Brasil**.

---

## 🚀 Deploy na Vercel via GitHub

### 1. Configurar o projeto antes de subir

Abra o `index.html` e preencha as duas variáveis no topo do `<script>`:

```js
const GOOGLE_SHEETS_WEBHOOK_URL = "https://script.google.com/..."; // ← sua URL do Apps Script / Make
```

> O número de WhatsApp já está configurado: `5511947228991`

---

### 2. Subir no GitHub

```bash
# Na pasta do projeto
git init
git add .
git commit -m "feat: roleta de prêmios APVS"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/apvs-roleta.git
git push -u origin main
```

---

### 3. Deploy na Vercel

1. Acesse [vercel.com](https://vercel.com) e faça login
2. Clique em **"Add New Project"**
3. Importe o repositório `apvs-roleta` do GitHub
4. **Framework Preset:** deixe como `Other`
5. Clique em **Deploy** ✅

A Vercel detecta o `vercel.json` automaticamente e publica o site estático.

---

## 📁 Estrutura do projeto

```
apvs-roleta/
├── index.html      ← Aplicação completa (HTML + CSS + JS)
├── vercel.json     ← Configuração de deploy estático
└── README.md       ← Este arquivo
```

---

## ⚙️ Funcionalidades

| Feature | Descrição |
|---|---|
| 🔒 Formulário de captura | Nome, E-mail e WhatsApp antes de liberar a roleta |
| 🎡 Roleta animada | 6 fatias, animação suave com easeOutQuart |
| 🛡️ Trava anti-spam | `localStorage` impede múltiplos giros |
| 📊 Envio invisível | Dados enviados ao Google Sheets via webhook no-cors |
| 💬 WhatsApp automático | Mensagem pré-preenchida com nome e prêmio do usuário |
| ↩️ Reset discreto | Botão oculto para voltar ao início (com confirmação) |

---

## 🎨 Identidade Visual

| Token | Valor |
|---|---|
| Azul Corporativo | `#033086` |
| Amarelo Ouro | `#FBB03B` |
| Azul Médio | `#1A4B9E` |
| Fonte | Montserrat (Google Fonts) |

---

## 📞 Contato

WhatsApp do consultor: **(11) 94722-8991**
