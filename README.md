# ortobella-botfrom flask import Flask, request
import requests

app = Flask(_name_)
ID_INSTANCE = "7105419044"
API_TOKEN = "9e55c3b9065b44cd97e6e5ea249ef74f49dd3618722d4a92b1"

# Mesaj gönderme fonksiyonu
def send_message(phone, message):
    url = f"https://api.green-api.com/waInstance{ID_INSTANCE}/SendMessage/{API_TOKEN}"
    payload = {
        "chatId": f"{phone}@c.us",
        "message": message
    }
    requests.post(url, json=payload)

@app.route('/webhook', methods=['POST'])
def webhook():
    data = request.json
    incoming = (data.get("message") or "").lower()
    phone = data.get("phone")

    if not phone:
        return {"status": "no phone"}, 400

    # Basit WhatsApp Bot Mantığı
    if "merhaba" in incoming:
        reply = "Merhaba! Ortobella’ya hoş geldiniz 😊 Size nasıl yardımcı olabilirim?"
    elif "fiyat" in incoming:
        reply = "Hangi ürünün fiyatını öğrenmek istersiniz?"
    elif "tabanlık" in incoming:
        reply = "Tabanlıklarımız kişiye özel üretilip tüm ayak yapısına uyum sağlar. Detay verebilirim."
    else:
        reply = "Anlayamadım ama yardımcı olmaktan memnuniyet duyarım 😊"

    send_message(phone, reply)
    return {"status": "ok"}

@app.route('/')
def home():
    return "Ortobella WhatsApp Bot Çalışıyor!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
