# Telegram-Youtube-Bot
Telegram-Youtube-Bot
Import telebot
import yt_dlp
import os
from telebot.types import InputFile 

# التوكن الخاص بك (استخدامه مباشرةً يعمل، والأفضل نقله إلى متغير بيئة للأمان)
TOKEN = '8568883990:AAENWxT5qwyLYmUeZILSEnk1MjQ0tV3iLWQ' 
bot = telebot.TeleBot(TOKEN)

# مسار التخزين المؤقت - يستخدم المسار الحالي لتخزين الفيديوهات مؤقتاً
DOWNLOAD_PATH = os.getcwd() 

# دالة لتشغيل عملية التحميل باستخدام yt-dlp
def download_video_with_ytdlp(url, output_path):
    # نستخدم تنسيق (format) مدمج لتجنب خطأ ffmpeg في بيئة الاستضافة
    ydl_opts = {
        'format': 'best[ext=mp4][vcodec!=none][acodec!=none]/best', 
        'outtmpl': os.path.join(output_path, '%(title)s.%(ext)s'),       
        'noplaylist': True,
        'quiet': True,
        'retries': 5, 
    }
    
    with yt_dlp.YoutubeDL(ydl_opts) as ydl:
        # إعدادات لضمان عدم وجود مسافات أو رموز غير مسموحة في اسم الملف
        info_dict = ydl.extract_info(url, download=True)
        return ydl.prepare_filename(info_dict)

# 3. معالج الأمر /start
@bot.message_handler(commands=['start', 'help'])
def send_welcome(message):
    bot.reply_to(message, "مرحباً! البوت يعمل الآن على الاستضافة السحابية. أرسل لي رابط فيديو يوتيوب أو مواقع التواصل الأخرى وسأحاول تحميله.")

# 4. معالج الرسائل النصية: يبحث عن الروابط
@bot.message_handler(func=lambda message: 'http' in message.text)
def handle_download_link(message):
    chat_id = message.chat.id
    url = message.text.strip().split()[0]
    
    processing_msg = bot.send_message(chat_id, "⏳ جاري محاولة تحليل وتحميل الفيديو بأفضل جودة مدمجة...")
    
    output_file_path = None
    try:
        bot.edit_message_text(f"📥 جاري التحميل... الرجاء الانتظار.", chat_id, processing_msg.message_id)
        
        output_file_path = download_video_with_ytdlp(url, DOWNLOAD_PATH)
        
        # 4.3. إرسال الملف إلى تيليجرام
        if output_file_path and os.path.exists(output_file_path):
            file_size = os.path.getsize(output_file_path) / (1024 * 1024) 
            
            # يرسل كـ "مستند" إذا تجاوز 50 ميجابايت تقريباً
            if file_size > 50: 
                 bot.send_document(chat_id, InputFile(output_file_path), caption=f"✅ تم تحميل الملف بحجم: {file_size:.2f} ميجابايت (جودة مدمجة)")
            else:
                 bot.send_video(chat_id, InputFile(output_file_path), caption=f"✅ تم تحميل الفيديو بنجاح (جودة مدمجة).", supports_streaming=True)
            
            # 4.4. حذف الملف بعد الإرسال
            os.remove(output_file_path)
            bot.delete_message(chat_id, processing_msg.message_id)
        else:
            raise Exception("فشل في تحديد مسار الملف بعد التحميل.")

    except Exception as e:
        error_message = f"❌ فشل التحميل الكلي! يرجى التأكد من أن الرابط صحيح وأن الفيديو متاح. الخطأ: {e}"
        bot.edit_message_text(error_message, chat_id, processing_msg.message_id)
        
        if output_file_path and os.path.exists(output_file_path):
            os.remove(output_file_path)

# 5. تشغيل البوت
print("البوت بدأ العمل...")
bot.polling(non_stop=True)
