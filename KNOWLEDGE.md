# 🧠 dns_changer Mühendislik Hafızası (KNOWLEDGE.md)

Bu dosya, Apex DNS Changer projesinin mimari karar kayıtlarını (ADR) ve Windows ağ yapılandırması tuzaklarını (Gotchas) belgeler.

---

## 🏛️ Mimari Karar Kayıtları (ADR)

### [ADR-01] netsh ve PowerShell Kombinasyonu
- **Karar:** Ağ bağdaştırıcılarını tespit etmek için PowerShell `Get-NetAdapter`, DNS atamak için ise hızlı ve güvenilir `netsh interface ipv4/ipv6` komutları tercih edildi.
- **Gerekçe:** Üçüncü taraf C sürücülerine (WinPcap vb.) gerek kalmaksızın tüm Windows 10/11 sistemlerde yerel çalışabilmesi.

---

## ⚠️ Kritik Teknik Tuzaklar (Gotchas)

### [GOTCHA-01] Sanal Ağ Bağdaştırıcıları (VMware / VirtualBox / WSL)
- **Tuzak:** Bağdaştırıcı listesinde sanal vEthernet adaptörlerinin varsayılan olarak seçilmesi internet bağlantısını koparabilir.
- **Çözüm:** Yalnızca `Status == 'Up'` olan ve fiziksel donanım kimliği taşıyan ağ kartları filtrelenir.
