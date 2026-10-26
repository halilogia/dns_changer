# 🏛️ Apex DNS Changer Mimarisi (ARCHITECTURE.md)

Apex DNS Changer, Windows üzerinde DNS ayarlarını yöneten, DoH ve IPv6 teşhisi yapan hafif bir Python masaüstü aracıdır.

---

## 🧩 Katmanlar

```
dns_changer/
├── ui/                 # CustomTkinter / Tkinter grafik arayüz bileşenleri
├── core/               # DNS profilleri, ağ bağdaştırıcısı tespiti, netsh komut yürütücü
├── diagnostics/        # DoH gecikme ölçümü, ping, DNS sızıntı testi ve IPv6 teşhisi
├── i18n/               # Türkçe ve İngilizce dil paketleri
└── packaging/          # PyInstaller tek dosya (.exe) paketleme konfigürasyonları
```

---

## ⚡ Veri Akışı ve Yürütme

```mermaid
flowchart LR
    UI[Arayüz Seçimi] --> Core[Core Engine: DNS Profile]
    Core --> Admin[UAC / Yönetici Yetkisi Kontrolü]
    Admin --> Netsh[Win32 netsh / WMI API]
    Diag[Teşhis Modülü] --> Ping[ICMP Ping / DoH Query]
    Ping --> Telemetry[Gecikme & Sağlık Raporu]
```

---

## 🛡️ Dokunulmaz Kurallar
1. **Yedeklilik ve Geri Alma:** DNS değiştirilmeden önce aktif bağdaştırıcının mevcut DNS adresi hafızaya alınır; hata anında DHCP'ye veya eski DNS'e dönülür.
2. **Yönetici Ayrımı:** Ağ ayarlarını değiştirmek için Windows UAC doğrulaması zorunludur.
