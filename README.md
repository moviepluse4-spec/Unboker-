# Unboker-
# --- Advanced Telegram Feedback Bot with Inline Keyboards ---
# Requirements: aiogram, flask
# Install packages: aiogram, flask

import os
import asyncio
from threading import Thread
from flask import Flask
from aiogram import Bot, Dispatcher, types, F
from aiogram.filters import Command
from aiogram.types import InlineKeyboardButton, InlineKeyboardMarkup
from aiogram.fsm.context import FSMContext
from aiogram.fsm.state import State, StatesGroup
from aiogram.fsm.storage.memory import MemoryStorage

# ---------------- CONFIG ----------------
API_TOKEN = os.getenv("BOT_TOKEN")
if not API_TOKEN:
    raise ValueError("BOT_TOKEN not found in environment variables!")

ADMIN_CHAT_ID = 5557682282  # Aapka Telegram ID

# Store last user messages for reply buttons
user_messages = {}

# FSM States for reply flow
class ReplyStates(StatesGroup):
    waiting_for_message = State()

# Bot with FSM storage
storage = MemoryStorage()
bot = Bot(token=API_TOKEN)
dp = Dispatcher(storage=storage)

# ---------------- FLASK WEB SERVER (24x7 Uptime) ----------------
app = Flask('')

@app.route('/')
def home():
    return "OK"

def run():
    app.run(host='0.0.0.0', port=8080)

t = Thread(target=run)
t.start()

# ---------------- START COMMAND ----------------
@dp.message(Command("start"))
async def start_cmd(msg: types.Message):
    await msg.answer("Namaste! Apna feedback ya photo bhejo 🙂")

# ---------------- INLINE BUTTON REPLY ----------------
@dp.message(Command("reply"))
async def show_reply_menu(msg: types.Message):
    # Only admin allowed
    if msg.from_user.id != ADMIN_CHAT_ID:
        return

    if not user_messages:
        await msg.answer("❌ Abhi tak koi message nahi aaya hai.")
        return

    # Create buttons for all recent users
    buttons = []
    for user_id, last_msg in user_messages.items():
        # Show user ID and preview of last message
        preview = last_msg[:30] + "..." if len(last_msg) > 30 else last_msg
        buttons.append([
            InlineKeyboardButton(
                text=f"👤 {user_id} - {preview}", 
                callback_data=f"reply_{user_id}"
            )
        ])

    keyboard = InlineKeyboardMarkup(inline_keyboard=buttons)
    await msg.answer("📋 Select user to reply:", reply_markup=keyboard)

# ---------------- HANDLE BUTTON CALLBACK ----------------
@dp.callback_query(F.data.startswith("reply_"))
async def handle_reply_button(query: types.CallbackQuery, state: FSMContext):
    user_id = int(query.data.replace("reply_", ""))
    
    # Save the target user in FSM state
    await state.update_data(reply_target=user_id)
    await state.set_state(ReplyStates.waiting_for_message)
    
    # Acknowledge button press
    await query.answer()
    
    # Ask admin for message
    await query.message.answer(
        f"✍️ Ab apna reply message bhejo for user {user_id}:\n\n"
        f"(Cancel karne ke liye /cancel bhejo)"
    )

# ---------------- SEND ADMIN REPLY ----------------
@dp.message(ReplyStates.waiting_for_message)
async def send_admin_reply(msg: types.Message, state: FSMContext):
    # Get the target user from state
    data = await state.get_data()
    user_id = data.get("reply_target")
    
    if not user_id:
        await msg.answer("❌ Error: Target user not found")
        await state.clear()
        return
    
    try:
        # Send message to user
        await bot.send_message(user_id, msg.text)
        await msg.answer(f"✅ Reply sent successfully to user {user_id}!")
    except Exception as e:
        await msg.answer(f"❌ Error sending message: {str(e)}")
    
    # Clear state
    await state.clear()

# ---------------- CANCEL REPLY ----------------
@dp.message(Command("cancel"))
async def cancel_reply(msg: types.Message, state: FSMContext):
    current_state = await state.get_state()
    if current_state is not None:
        await state.clear()
        await msg.answer("❌ Reply cancelled")
    else:
        await msg.answer("No active reply to cancel")

# ---------------- AUTO FORWARD (User Messages) ----------------
@dp.message()
async def handle_message(msg: types.Message):
    # Skip if this is admin in reply mode
    if msg.from_user.id == ADMIN_CHAT_ID:
        return
    
    # Get user info with ID clearly displayed
    username = msg.from_user.username if msg.from_user.username else "No username"
    user_id = msg.from_user.id
    user_info = f"@{username} (ID: {user_id})"
    
    # Forward text
    if msg.text:
        msg_preview = msg.text
        await bot.send_message(
            ADMIN_CHAT_ID, 
            f"💬 Feedback from {user_info}:\n\n{msg.text}\n\n"
            f"📝 Reply: /reply"
        )
        await msg.answer("Shukriya! Hum aapke feedback ka dhyan rakhenge 👍")
        user_messages[user_id] = msg_preview
    
    # Forward photo
    elif msg.photo:
        await bot.send_message(ADMIN_CHAT_ID, f"📸 Image from {user_info}")
        await bot.send_photo(ADMIN_CHAT_ID, msg.photo[-1].file_id)
        await bot.send_message(ADMIN_CHAT_ID, f"📝 Reply: /reply")
        await msg.answer("Dhanyavaad! Humne aapka photo receive kar liya 😊")
        user_messages[user_id] = "📸 Image"
    
    else:
        await msg.answer("Sirf text ya photo bhejo 🙂")

# ---------------- BOT POLLING ----------------
async def main():
    try:
        print("🤖 Bot started...")
        await dp.start_polling(bot)
    finally:
        await bot.session.close()

if __name__ == "__main__":
    asyncio.run(main())
