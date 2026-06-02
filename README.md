# Discord Bot 24/7 — Logger Completo

Bot que fica na call 24/7 e registra tudo que acontece no servidor.

## Funcionalidades

| Evento | Descrição |
|--------|-----------|
| 📞 Entrou na call | Loga quando alguém entra em um canal de voz |
| 📴 Saiu da call | Loga quando alguém sai de um canal de voz |
| 🔀 Mudou de canal | Loga quando alguém troca de canal de voz |
| 🟢 Online | Loga quando alguém fica online |
| 🟡 Ausente | Loga quando alguém fica ausente (idle) |
| ⚫ Offline | Loga quando alguém fica offline/invisível |
| 🔴 Não Perturbe | **Ignorado** — não gera log |
| 💬 Mensagem | Loga toda mensagem enviada no servidor |
| 🖼️ Foto de perfil | Loga troca de foto global e de servidor |
| ✏️ Apelido | Loga mudança de apelido no servidor |
| 📝 Username | Loga mudança de username/display name |

## Instalação

### 1. Instalar dependências
```bash
npm install
```

### 2. Configurar o .env
Copie o arquivo `.env.example` para `.env` e preencha:

```env
BOT_TOKEN=seu_token_aqui
GUILD_ID=id_do_servidor_aqui
VOICE_CHANNEL_ID=id_do_canal_de_voz_aqui
LOG_CHANNEL_ID=id_do_canal_de_logs_aqui
```

### 3. Configurar o bot no Discord Developer Portal

Acesse https://discord.com/developers/applications e:

1. Crie uma aplicação e vá em **Bot**
2. Ative os **Privileged Gateway Intents**:
   - ✅ Server Members Intent
   - ✅ Message Content Intent
   - ✅ Presence Intent
3. Copie o token e cole no `.env`

### 4. Convidar o bot para o servidor

Use esta URL (substitua `CLIENT_ID` pelo ID da sua aplicação):
```
https://discord.com/oauth2/authorize?client_id=CLIENT_ID&permissions=8&scope=bot
```

### 5. Iniciar o bot
```bash
npm start
```

## Como pegar os IDs

No Discord, ative o **Modo Desenvolvedor** em:
`Configurações → Avançado → Modo Desenvolvedor`

Depois clique com o botão direito em qualquer servidor, canal ou usuário para copiar o ID.

## Logs em arquivo

Os logs ficam salvos na pasta `logs/` com rotação diária (mantém 30 dias).
