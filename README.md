from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import ApplicationBuilder, CommandHandler, MessageHandler, filters, ContextTypes, CallbackQueryHandler

TOKEN = " "  # Apna BotFather ka token yaha dalna

# /start command
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    keyboard = [
        [InlineKeyboardButton("About Bot 🤖", callback_data='about')],
        [InlineKeyboardButton("Contact Developer 📞", url="https://t.me/YOUR_USERNAME")]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    await update.message.reply_text(
        "👋 Namaste! Main aapka Telegram bot hoon.\nKya karna chahoge?",
        reply_markup=reply_markup
    )

# Button click ka response
async def button_click(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    
    if query.data == "about":
        await query.edit_message_text("Main ek sample bot hoon jo Python me banaya gaya hai 🐍")

# Normal text ka reply
async def reply_text(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_msg = update.message.text
    await update.message.reply_text(f"Tumne bola: {user_msg} 😄")

# Main function
app = ApplicationBuilder().token(TOKEN).build()
app.add_handler(CommandHandler("start", start))
app.add_handler(CallbackQueryHandler(button_click))
app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, reply_text))

print("✅ Bot chal raha hai...")
app.run_polling()
