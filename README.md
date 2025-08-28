import os
import logging
import sqlite3
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import (
    ApplicationBuilder, CommandHandler, MessageHandler, ConversationHandler,
    ContextTypes, CallbackQueryHandler, filters
)

# ================= CONFIG =================
BOT_TOKEN = os.getenv("BOT_TOKEN")
ADMIN_PASSWORD = os.getenv("ADMIN_PASSWORD")
DB_FILE = "delat_bot.db"

if not BOT_TOKEN or not ADMIN_PASSWORD:
    raise Exception("يجب ضبط متغيرات البيئة BOT_TOKEN و ADMIN_PASSWORD قبل تشغيل البوت.")

# ================= LOGGING =================
logging.basicConfig(
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s", level=logging.INFO
)
logger = logging.getLogger(__name__)

# ================= DATABASE =================
def init_db():
    conn = sqlite3.connect(DB_FILE)
    c = conn.cursor()
    c.execute('''CREATE TABLE IF NOT EXISTS logins (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        tg_user_id TEXT,
        login_id TEXT,
        password TEXT,
        status TEXT,
        attempt_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    )''')
    conn.commit()
    conn.close()

def get_all_logins():
    conn = sqlite3.connect(DB_FILE)
    c = conn.cursor()
    c.execute("SELECT id, tg_user_id, login_id, status, attempt_time FROM logins ORDER BY id DESC")
    rows = c.fetchall()
    conn.close()
    return rows

def clear_logins():
    conn = sqlite3.connect(DB_FILE)
    c = conn.cursor()
    c.execute("DELETE FROM logins")
    conn.commit()
    conn.close()

# ================= BOT STATES =================
ADMIN_AUTH = 0

# ================= BOT FUNCTIONS =================
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    keyboard = [
        [InlineKeyboardButton("🗑 حذف الريبوست", callback_data='delete_repost'),
         InlineKeyboardButton("🛠 إدارة البوت", callback_data='admin')]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    await update.message.reply_text("👋 أهلاً! استخدم الأزرار التالية:", reply_markup=reply_markup)

async def handle_buttons(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    if query.data == 'delete_repost':
        await query.message.reply_text("🗑 سيتم حذف الريبوست... (محاكاة)")
        return ConversationHandler.END
    elif query.data == 'admin':
        await query.message.reply_text("🔐 أدخل كلمة مرور المشرف:")
        return ADMIN_AUTH

async def admin_auth(update: Update, context: ContextTypes.DEFAULT_TYPE):
    pw = update.message.text.strip()
    if pw == ADMIN_PASSWORD:
        keyboard = [
            [InlineKeyboardButton("📄 أميلات / الحسابات المسجلة", callback_data='view_accounts')],
            [InlineKeyboardButton("📊 الإحصائيات", callback_data='stats')],
            [InlineKeyboardButton("🧹 تنظيف الحسابات", callback_data='clear_accounts')]
        ]
        reply_markup = InlineKeyboardMarkup(keyboard)
        await update.message.reply_text("🛠 لوحة الإدارة:", reply_markup=reply_markup)
        return ConversationHandler.END
    else:
        await update.message.reply_text("⚠️ كلمة المرور خاطئة.")
        return ConversationHandler.END

async def admin_panel_buttons(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()

    if query.data == 'view_accounts':
        rows = get_all_logins()
        if rows:
            text = "📄 أميلات / الحسابات المسجلة:\n" + '\n'.join([f"{r[0]} - {r[2]} ({r[3]})" for r in rows])
        else:
            text = "لا توجد حسابات."
        await query.message.reply_text(text)
    elif query.data == 'stats':
        rows = get_all_logins()
        total = len(rows)
        success = len([r for r in rows if r[3] == 'success'])
        failed = len([r for r in rows if r[3] == 'failed'])
        await query.message.reply_text(f"📊 الإحصائيات:\nإجمالي: {total}\nنجاح: {success}\nفشل: {failed}")
    elif query.data == 'clear_accounts':
        clear_logins()
        await query.message.reply_text("🧹 تم تنظيف الحسابات.")

# ================= MAIN =================
def main():
    init_db()
    app_bot = ApplicationBuilder().token(BOT_TOKEN).build()

    app_bot.add_handler(CommandHandler("start", start))

    conv_admin = ConversationHandler(
        entry_points=[CallbackQueryHandler(handle_buttons, pattern='^(admin|delete_repost)$')],
        states={
            ADMIN_AUTH: [MessageHandler(filters.TEXT & ~filters.COMMAND, admin_auth)],
        },
        fallbacks=[]
    )
    app_bot.add_handler(conv_admin)

    # إدارة لوحة الإدارة
    app_bot.add_handler(CallbackQueryHandler(admin_panel_buttons, pattern='^(view_accounts|stats|clear_accounts)$'))

    logger.info("🤖 البوت يعمل الآن...")
    app_bot.run_polling()

if __name__ == "__main__":
    main()
    
