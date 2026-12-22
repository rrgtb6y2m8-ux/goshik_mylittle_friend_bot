# goshik_mylittle_friend_bot
import asyncio
import os
import random

from aiohttp import web
from aiogram import Bot, Dispatcher, F
from aiogram.filters import CommandStart, Command
from aiogram.types import Message, CallbackQuery, InlineKeyboardMarkup, InlineKeyboardButton
from aiogram.webhook.aiohttp_server import SimpleRequestHandler, setup_application

TOKEN = os.getenv("BOT_TOKEN")
if not TOKEN:
    raise ValueError("Не задана переменная окружения BOT_TOKEN")

bot = Bot(token=TOKEN)
dp = Dispatcher()

BOT_ID = None
BOT_USERNAME = None

pets = {}

def get_state(user_id: int):
    if user_id not in pets:
        pets[user_id] = {
            "affection": 50,
            "hunger": 50,
            "energy": 80,
        }
    return pets[user_id]

def keyboard():
    return InlineKeyboardMarkup(
        inline_keyboard=[
            [
                InlineKeyboardButton(text="Погладить 🐾", callback_data="pet"),
                InlineKeyboardButton(text="Покормить 🐟", callback_data="feed"),
            ],
            [
                InlineKeyboardButton(text="Поиграть 🧶", callback_data="play"),
                InlineKeyboardButton(text="Настроение ❤️", callback_data="status"),
            ],
        ]
    )

MEOWS = [
    "Мур-мур! 😽",
    "Мяу! 🐾",
    "Мррр... 🐱",
    "Мяу-мяу! ❤️",
    "Прррр... 😻",
]

def pet_action(st):
    st["affection"] = min(100, st["affection"] + 10)
    st["energy"] = max(0, st["energy"] - 2)
    return f"{random.choice(MEOWS)}\n❤️ Любовь: {st['affection']}/100"

def status_text(st):
    return (
        "🐱 Настроение питомца:\n"
        f"❤️ Любовь: {st['affection']}/100\n"
        f"🍽 Голод: {st['hunger']}/100\n"
        f"⚡ Энергия: {st['energy']}/100\n"
        "Напиши /pet или нажми «Погладить»."
    )

@dp.message(CommandStart())
async def start(message: Message):
    st = get_state(message.from_user.id)
    await message.answer(
        f"Привет! Я твой домашний котик 🐱\n\n{status_text(st)}",
        reply_markup=keyboard(),
    )

@dp.message(Command("pet"))
async def cmd_pet(message: Message):
    st = get_state(message.from_user.id)
    await message.answer(pet_action(st), reply_markup=keyboard())

@dp.message(Command("feed"))
async def cmd_feed(message: Message):
    st = get_state(message.from_user.id)
    st["hunger"] = max(0, st["hunger"] - 30)
    st["affection"] = min(100, st["affection"] + 5)
    await message.answer(
        "Ням-ням! 🐟 Котик поел и довольно мурчит.\n\n" + status_text(st),
        reply_markup=keyboard(),
    )

@dp.message(Command("play"))
async def cmd_play(message: Message):
    st = get_state(message.from_user.id)
    st["energy"] = max(0, st["energy"] - 15)
    st["hunger"] = min(100, st["hunger"] + 10)
    st["affection"] = min(100, st["affection"] + 5)
    await message.answer(
        "Котик погонялся за клубочком 🧶 " + random.choice(MEOWS),
        reply_markup=keyboard(),
    )

@dp.message(Command("status"))
async def cmd_status(message: Message):
    st = get_state(message.from_user.id)
    await message.answer(status_text(st), reply_markup=keyboard())

@dp.callback_query()
async def buttons(callback: CallbackQuery):
    if callback.data not in {"pet", "feed", "play", "status"}:
        await callback.answer()
        return

    st = get_state(callback.from_user.id)

    if callback.data == "pet":
        text = pet_action(st)
    elif callback.data == "feed":
        st["hunger"] = max(0, st["hunger"] - 30)
        st["affection"] = min(100, st["affection"] + 5)
        text = "Ням-ням! 🐟 Котик поел.\n\n" + status_text(st)
    elif callback.data == "play":
        st["energy"] = max(0, st["energy"] - 15)
        st["hunger"] = min(100, st["hunger"] + 10)
        st["affection"] = min(100, st["affection"] + 5)
        text = "Котик поиграл 🧶 " + random.choice(MEOWS)
    else:
        text = status_text(st)

    await callback.message.answer(text, reply_markup=keyboard())
    await callback.answer()

@dp.message(F.text)
async def text_message(message: Message):
    text = message.text.lower()

    # В группах реагируем только на упоминание или ответ на сообщение бота
    if message.chat.type in ("group", "supergroup"):
        mention = f"@{BOT_USERNAME}".lower() if BOT_USERNAME else ""
        is_mentioned = mention and mention in text
        is_reply_to_bot = (
            message.reply_to_message is not None
            and message.reply_to_message.from_user.id == BOT_ID
        )
        if not (is_mentioned or is_reply_to_bot):
            return

    st = get_state(message.from_user.id)

    if "поглад" in text or "глаж" in text or "глажу" in text:
        await message.answer(pet_action(st), reply_markup=keyboard())
    elif "мяу" in text:
        await message.answer(random.choice(MEOWS), reply_markup=keyboard())
    elif "корм" in text or "покорм" in text:
        st["hunger"] = max(0, st["hunger"] - 30)
        await message.answer("Ням! 🐟", reply_markup=keyboard())
    else:
        await message.answer(
            "Мяу? 😺 Напиши /pet, чтобы погладить, или нажми кнопку.",
            reply_markup=keyboard(),
        )

async def main():
    global BOT_ID, BOT_USERNAME

    me = await bot.get_me()
    BOT_ID = me.id
    BOT_USERNAME = me.username

    render_url = os.getenv("RENDER_EXTERNAL_URL")

    if render_url:
        # Режим для Render (Webhook): открывает порт и принимает сообщения
        webhook_path = "/webhook"
        webhook_url = f"{render_url.rstrip('/')}{webhook_path}"

        await bot.set_webhook(webhook_url)

        app = web.Application()
        SimpleRequestHandler(dispatcher=dp, bot=bot).register(app, path=webhook_path)
        setup_application(app, dp, bot=bot)

        runner = web.AppRunner(app)
        await runner.setup()

        port = int(os.getenv("PORT", 8080))
        site = web.TCPSite(runner, "0.0.0.0", port)
        await site.start()

        await asyncio.Event().wait()
    else:
        # Обычный запуск (локально или на другом хостинге)
        await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())