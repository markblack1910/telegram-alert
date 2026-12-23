import os
import json
import urllib.request

# Recupera as credenciais protegidas no GitHub
TOKEN = os.environ["TELEGRAM_BOT_TOKEN"]
CHAT_ID = os.environ["TELEGRAM_CHAT_ID"]

# Mensagem de teste
mensagem = (
    "🤖 Bot LDO iniciado com sucesso!\n\n"
    "✅ GitHub Actions funcionando.\n"
    "✅ Telegram conectado.\n\n"
    "🚀 Em breve, começarei a monitorar a LDO!"
)

# Endereço da API do Telegram
url = f"https://api.telegram.org/bot{TOKEN}/sendMessage"

# Dados enviados para o Telegram
dados = {
    "chat_id": CHAT_ID,
    "text": mensagem
}

# Converte os dados para JSON
corpo = json.dumps(dados).encode("utf-8")

# Prepara a requisição HTTP
requisicao = urllib.request.Request(
    url,
    data=corpo,
    headers={"Content-Type": "application/json"},
    method="POST"
)

# Envia a mensagem
with urllib.request.urlopen(requisicao, timeout=15) as resposta:
    resultado = json.load(resposta)

    if not resultado.get("ok"):
        raise RuntimeError("O Telegram não confirmou o envio.")

print("Mensagem enviada com sucesso!")
