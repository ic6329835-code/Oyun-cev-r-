main.py
from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.label import Label
from kivy.uix.button import Button
from kivy.uix.textinput import TextInput
from kivy.uix.slider import Slider
from kivy.core.window import Window
from kivy.clock import Clock
from deep_translator import GoogleTranslator, MyMemoryTranslator
from PIL import Image
import requests
import threading
import os
import io

Window.clearcolor = (0.06, 0.08, 0.14, 1)

class PS5CouchSubs(App):
    def build(self):
        self.son_dosya = ""
        self.tarama_aktif = False
        ana_duzen = BoxLayout(orientation='vertical', padding=20, spacing=10)

        baslik = Label(
            text="[b]PS5 Altyazi Cevirici Pro v6[/b]",
            markup=True,
            font_size='22sp',
            size_hint=(1, 0.09),
            color=(0.1, 0.6, 1, 1)
        )
        ana_duzen.add_widget(baslik)

        self.test_metni = TextInput(
            text="Keep your head down, they are coming for us!",
            multiline=False,
            font_size='15sp',
            size_hint=(1, 0.1),
            background_color=(0.18, 0.18, 0.28, 1),
            foreground_color=(0.8, 0.9, 1, 1)
        )
        ana_duzen.add_widget(self.test_metni)

        self.boyut_etiketi = Label(text="Altyazi Boyutu: 24 px", font_size='14sp', size_hint=(1, 0.05))
        ana_duzen.add_widget(self.boyut_etiketi)

        self.boyut_slider = Slider(min=16, max=46, value=24, size_hint=(1, 0.06))
        self.boyut_slider.bind(value=self.boyut_degisti)
        ana_duzen.add_widget(self.boyut_slider)

        self.durum_etiketi = Label(
            text="Durum: Hazir! Yesil butona basin.",
            font_size='14sp',
            color=(0.6, 0.8, 1, 1),
            size_hint=(1, 0.08)
        )
        ana_duzen.add_widget(self.durum_etiketi)

        self.altyazi_ekrani = Label(
            text="Cevrilen oyun altyazisi burada gorunecek...",
            font_size='24sp',
            color=(1, 0.92, 0.2, 1),
            halign='center',
            valign='middle',
            size_hint=(1, 0.38)
        )
        self.altyazi_ekrani.bind(size=self.altyazi_ekrani.setter('text_size'))
        ana_duzen.add_widget(self.altyazi_ekrani)
        cevir_btn = Button(
            text="MANUEL METNI TURKCEYE CEVIR",
            font_size='15sp',
            bold=True,
            background_color=(0.1, 0.5, 0.9, 1),
            size_hint=(1, 0.12)
        )
        cevir_btn.bind(on_press=self.ceviriyi_baslat)
        ana_duzen.add_widget(cevir_btn)

        self.ps5_btn = Button(
            text="OTOMATIK EKRAN ALTYAZI OKUMAYI BASLAT",
            font_size='15sp',
            bold=True,
            background_color=(0.1, 0.7, 0.35, 1),
            size_hint=(1, 0.12)
        )
        self.ps5_btn.bind(on_press=self.otomatik_tarama_ac_kapa)
        ana_duzen.add_widget(self.ps5_btn)

        return ana_duzen

    def boyut_degisti(self, instance, deger):
        boyut = int(deger)
        self.boyut_etiketi.text = f"Altyazi Boyutu: {boyut} px"
        self.altyazi_ekrani.font_size = f"{boyut}sp"

    def ceviriyi_baslat(self, instance):
        ingilizce_metin = self.test_metni.text
        self.durum_etiketi.text = "Durum: Metin cevriliyor..."
        threading.Thread(target=self.arka_planda_cevir, args=(ingilizce_metin,)).start()

    def arka_planda_cevir(self, metin):
        try:
            ceviri = GoogleTranslator(source='en', target='tr').translate(metin)
        except Exception:
            try:
                ceviri = MyMemoryTranslator(source='en-US', target='tr-TR').translate(metin)
            except Exception as e:
                ceviri = f"Ceviri hatasi: {str(e)}"
        Clock.schedule_once(lambda dt: self.ekrani_guncelle(ceviri, "Durum: Ceviri tamamlandi!"))

    def ekrani_guncelle(self, altyazi, durum):
        self.altyazi_ekrani.text = altyazi
        self.durum_etiketi.text = durum

    def en_son_resmi_bul(self):
        en_yeni_zaman = 0
        en_yeni_dosya = ""
        for kok in ["/storage/emulated/0/DCIM", "/storage/emulated/0/Pictures"]:
            if not os.path.exists(kok):
                continue
            for dizin, _, dosyalar in os.walk(kok):
                for d in dosyalar:
                    if d.lower().endswith((".png", ".jpg", ".jpeg")):
                        tam_yol = os.path.join(dizin, d)
                        zaman = os.path.getmtime(tam_yol)
                        if zaman > en_yeni_zaman:
                            en_yeni_zaman = zaman
                            en_yeni_dosya = tam_yol
        return en_yeni_dosya

    def otomatik_tarama_ac_kapa(self, instance):
        self.tarama_aktif = not self.tarama_aktif
        if self.tarama_aktif:
            self.son_dosya = self.en_son_resmi_bul()
            if not self.son_dosya:
                self.durum_etiketi.text = "UYARI: Ayarlardan Tum Dosyalara Erisim iznini acin!"
                self.tarama_aktif = False
                return
            self.ps5_btn.text = "OTOMATIK TARAMAYI DURDUR"
            self.ps5_btn.background_color = (0.85, 0.2, 0.2, 1)
            self.durum_etiketi.text = "Durum: Baglandi! Simdi ekran goruntusu alin."
            Clock.schedule_interval(self.yeni_goruntu_kontrol, 1.5)
        else:
            self.ps5_btn.text = "OTOMATIK EKRAN ALTYAZI OKUMAYI BASLAT"
            self.ps5_btn.background_color = (0.1, 0.7, 0.35, 1)
            self.durum_etiketi.text = "Durum: Tarama durduruldu."
            Clock.unschedule(self.yeni_goruntu_kontrol)

    def yeni_goruntu_kontrol(self, dt):
        guncel = self.en_son_resmi_bul()
        if guncel and guncel != self.son_dosya:
            self.son_dosya = guncel
            self.durum_etiketi.text = "Durum: Goruntu yakalandi! Yazi okunuyor..."
            threading.Thread(target=self.goruntuden_oku_ve_cevir, args=(guncel,)).start()

    def goruntuden_oku_ve_cevir(self, dosya_yolu):
        try:
            img = Image.open(dosya_yolu).convert("RGB")
            w, h = img.size
            altyazi_bolgesi = img.crop((0, int(h * 0.65), w, h))
            tampon = io.BytesIO()
            altyazi_bolgesi.save(tampon, format="JPEG", quality=85)
            tampon.seek(0)
            yanit = requests.post(
                "https://api.ocr." + "space/parse/image",
                files={"file": ("sub.jpg", tampon, "image/jpeg")},
                data={"apikey": "helloworld", "language": "eng", "OCREngine": 2},
                timeout=12
            ).json()
            sonuclar = yanit.get("ParsedResults")
            if sonuclar and sonuclar[0].get("ParsedText"):
                okunan = sonuclar[0]["ParsedText"].strip().replace("\r", " ").replace("\n", " ")
                Clock.schedule_once(lambda dt: setattr(self.test_metni, 'text', okunan))
                self.arka_planda_cevir(okunan)
            else:
                Clock.schedule_once(lambda dt: setattr(self.durum_etiketi, 'text', "Durum: Resimde yazi okunamadi."))
        except Exception as e:
            Clock.schedule_once(lambda dt: setattr(self.durum_etiketi, 'text', f"Hata: {str(e)}"))

if __name__ == '__main__':
    PS5CouchSubs().run()
