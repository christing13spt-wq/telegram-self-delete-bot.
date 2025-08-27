from telegram import Update
from telegram.ext import Application, CommandHandler, ContextTypes
import asyncio, os

TOKEN = os.getenv("BOT_TOKEN")

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    sent = await update.message.reply_text("Hello! This message will self-destruct in 10 seconds...")
    await asyncio.sleep(10)
    try:
        await context.bot.delete_message(chat_id=update.message.chat_id, message_id=update.message.message_id)
        await context.bot.delete_message(chat_id=sent.chat_id, message_id=sent.message_id)
    except:
        pass

async def main():
    app = Application.builder().token(TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    await app.run_polling()

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
