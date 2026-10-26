# 📜 SKILLS.md — dns_changer Geliştirici & Ajan Standartları

Bu doküman, dns_changer projesinde çalışan ajanlar ve geliştiriciler için mimari standartları ve DoD kriterlerini tanımlar.

---

## 🎯 Temel İlkeler ve Sınırlar

- **Platform:** Windows 10/11 x64 ve Python 3.10+.
- **Güvenli Ağ İşlemleri:** Kullanıcının mevcut DNS yapılandırmasını bozacak yıkıcı işlemler yapılmadan önce daima geri dönüş noktası kaydedilmelidir.
- **200 Satır Kuralı:** Dokümantasyon 200 satırı aşamaz.

---

## ✅ Tamamlanma Kriteri (Definition of Done)

1. `pytest` testleri hatasız tamamlanmalı.
2. `TASKS.md` güncellenmeli.
3. Pre-Push kapısı doğrulanarak commit alınıp GitHub'a push edilmeli.
