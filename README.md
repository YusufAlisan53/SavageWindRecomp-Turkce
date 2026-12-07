# SavageWindRecomp — Türkçe Arayüz Katkıları (Upstream Fork)

Bu depo, [**Revivedx/SavageWindRecomp**](https://github.com/Revivedx/SavageWindRecomp) projesinin resmi arayüzüne **Türkçe dil desteği** kazandırmak için açılmış geliştirme fork'udur.

* **Ana Oyun Türkçe Yaması (PC 1.9.0 & Switch 1.6.0):** [**YusufAlisan53/BotW-SavageWind-Turkce**](https://github.com/YusufAlisan53/BotW-SavageWind-Turkce)

---

## Bu Forkta Neler Var?

1. **Yerleşik Türkçe Menü Çevirisi (`main` dalı) — ✅ Resmi `test` Dalına Kabul Edildi**
   * [**PR #1396**](https://github.com/Revivedx/SavageWindRecomp/pull/1396): Savage Wind başlatıcı, Yapılandırma penceresi ve oyun içi F1 ayar menüleri için **1.714** satırlık eksiksiz Türkçe çeviri tablosu (`runtime/ui/i18n/tr.inc`), doküman güncellemeleri ve kayıt kaydı ([commit `bf2ceae`](https://github.com/Revivedx/SavageWindRecomp/commit/bf2ceae169279aeefe14fde00b0799497429e4d0)).
2. **Otomatik Sistem Dili Algılama (`auto-menu-lang` dalı) — 🟡 İncelemede**
   * [**PR #1529**](https://github.com/Revivedx/SavageWindRecomp/pull/1529): `Language > Text` ayarı `Auto (system)` iken Türkçe (`tr`), İbranice (`he`) ve Tayca (`th`) sistemlerde menülerin ek `SAVAGEWIND_MENU_LANG` ayarı olmadan otomatik kendi dilinde açılmasını sağlayan `language_menu_code()` geliştirmesi.

---

*Not: Bu depo yalnızca yukarıdaki upstream PR'lar için tutulmaktadır; oyun içi %100 Türkçe yama ve kurulum paketleri için [**BotW-SavageWind-Turkce**](https://github.com/YusufAlisan53/BotW-SavageWind-Turkce) deposunu ziyaret edin.*
