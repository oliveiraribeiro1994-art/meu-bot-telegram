import os
import telebot
import openai
import logging
import time

# ===== CONFIGURAÇÃO =====
TELEGRAM_TOKEN = os.environ.get('TELEGRAM_TOKEN', '8360450717:AAFNzn_mU4usWXpmfUF1L1qQln7QRXEycTc')
OPENAI_API_KEY = os.environ.get('OPENAI_API_KEY')

if not OPENAI_API_KEY:
    raise ValueError("❌ OPENAI_API_KEY não configurada")

# Configurar APIs
bot = telebot.TeleBot(TELEGRAM_TOKEN)
client = openai.OpenAI(api_key=OPENAI_API_KEY)

# Histórico
user_sessions = {}

@bot.message_handler(commands=['start', 'help'])
def start(message):
    welcome = f"""
🤖 Olá {message.from_user.first_name}! 

Eu sou seu assistente de IA.

Comandos:
/start - Mensagem de boas-vindas
/clear - Limpar histórico

Digite qualquer mensagem para conversar!
    """
    bot.reply_to(message, welcome)

@bot.message_handler(commands=['clear'])
def clear(message):
    user_id = message.from_user.id
    if user_id in user_sessions:
        user_sessions[user_id] = []
    bot.reply_to(message, "✅ Histórico limpo!")

@bot.message_handler(commands=['image'])
def generate_image(message):
    try:
        prompt = message.text.split(' ', 1)[1]
        bot.send_chat_action(message.chat.id, 'upload_photo')
        
        response = client.images.generate(
            model="dall-e-2",
            prompt=prompt,
            size="512x512",
            n=1,
        )
        
        image_url = response.data[0].url
        bot.send_photo(message.chat.id, image_url, caption=f"🎨 {prompt}")
        
    except Exception as e:
        bot.reply_to(message, f"❌ Erro: {str(e)}")

@bot.message_handler(func=lambda message: True)
def chat(message):
    user_id = message.from_user.id
    
    # Inicializar histórico do usuário
    if user_id not in user_sessions:
        user_sessions[user_id] = []
    
    try:
        # Mostrar "digitando..."
        bot.send_chat_action(message.chat.id, 'typing')
        
        # Preparar mensagens para IA
        messages = [
            {"role": "system", "content": "Você é um assistente útil no Telegram."}
        ]
        
        # Adicionar histórico (últimas 4 conversas)
        messages.extend(user_sessions[user_id][-8:])
        messages.append({"role": "user", "content": message.text})
        
        # Gerar resposta
        response = client.chat.completions.create(
            model="gpt-3.5-turbo",
            messages=messages,
            max_tokens=500,
            temperature=0.7
        )
        
        resposta = response.choices[0].message.content
        
        # Atualizar histórico (máximo 10 mensagens)
        user_sessions[user_id].extend([
            {"role": "user", "content": message.text},
            {"role": "assistant", "content": resposta}
        ])
        
        # Manter histórico limitado
        if len(user_sessions[user_id]) > 10:
            user_sessions[user_id] = user_sessions[user_id][-10:]
        
        # Enviar resposta
        bot.reply_to(message, resposta)
        
    except Exception as e:
        bot.reply_to(message, f"❌ Erro: {str(e)}")

if __name__ == "__main__":
    print("✅ Bot iniciado no Railway!")
    while True:
        try:
            bot.polling(none_stop=True, interval=0, timeout=60)
        except Exception as e:
            print(f"❌ Erro: {e}. Reiniciando em 5s...")
            time.sleep(5)
