# 📋 GitHub Issue Final Rapor Şablonu

Bu rapor, tüm süreç tamamlandığında `frontend-orchestrator` tarafından derlenir ve ilgili **GitHub Issue altına yorum olarak** eklenir.

---

## Özet
* **Task / Issue:** `[ISSUE-ID] — [Kısa Başlık]`
* **Branch / PR:** `[branch-adi]` / `[PR #...]`
* **Sözleşme Durumu:** `SIGNED` (Swagger / Backend referansı: `[sürüm/commit]`)
* **Son Çıktı Kararı (Orchestrator):** `ONAYLANDI (Canlıya/Merge'e Hazır)` | `DÜZELTME BEKLİYOR`

---

## 1. Ajan Pipeline Sonuçları

| Aşama | Ajan | Durum | Özet / Çıktı |
| :--- | :--- | :--- | :--- |
| **1. Analiz & Task Bölme** | `frontend-orchestrator` | ✅ / ❌ | Alt task ve imzalı API nesnesi üretildi |
| **2. UI Tasarım** | `ui-designer` | ✅ / ❌ | Ekran akışı ve durum haritası hazır |
| **3. React Geliştirme** | `react-ui-developer` | ✅ / ❌ | Değişen dosyalar + `lint` (0 hata) + `build` |
| **4. Otomasyon Testi** | `ui-selenium-tester` | ✅ / ❌ | Geçen / Kalan / Atlanan senaryo sayısı |
| **5. Kontrol & Denetim** | `frontend-controller` | ✅ / ❌ | Eksik/fazla kontrolü (`PASS` / `NEEDS_FIX`) |

---

## 2. Postman & Manuel Kontrol Kanıtı
* **Postman İstek Doğrulaması:**
  * `[METHOD /path]` — `200 OK` doğrulandı: [ ] Evet / [ ] Bekliyor
  * `[METHOD /path]` — `400 / 401 / 403` hata yanıtı doğrulandı: [ ] Evet / [ ] Bekliyor
* **Manuel Tarayıcı & Rol Kontrolü:**
  * [ ] Roller ve izin görünürlüğü elle denendi
  * [ ] Sayfa yenileme (`F5`) sonrası veri kalıcılığı ve oturum teyit edildi
  * [ ] Demo/Mock alanlarda `DemoBanner` görünüyor

---

## 3. Açık Kalan Maddeler / Eskalasyon (Varsa)
* **Backend / Swagger Notu:** [Yok / varsa açık madde]
* **Mobil Notu:** [Yok / varsa açık madde]
