# 🚀 KOVAN AI Agent Geliştirme Fabrikası (Frontend Paketi)

Bu dokümantasyon, **Oğuz Hoca**'nın talep ettiği yapay zeka ajan mimarisinin **Frontend & Test Otomasyonu (UI/UX, React ve E2E QA)** bacağını temsil eder.

---

## 👥 Frontend Agent Ailesi

| Ajan Adı | `.claude/agents` Adı | Rolü | Girdi (Input) | Çıktı (Output) |
| :--- | :--- | :--- | :--- | :--- |
| **00-orchestrator** | `frontend-orchestrator` | Şef / İş Dağıtım & Final Karar Ajanı | Ana Analiz, Issue, Swagger Sözleşmesi | İmzalı Nesneli Alt Task'lar + Issue Final Raporu |
| **01-ui-designer** | `ui-designer` | UI/UX & Wireframe Ajanı | İmzalı Task Modeli (Analiz + Endpoint) | ASCII Layout Çizimi, Renk/İkon Paleti, Durum Haritası |
| **02-react-ui-agent** | `react-ui-developer` | React Geliştirme Ajanı | Wireframe + İmzalı API Nesnesi | KOVAN State/In-Memory Token Standartlarında `.jsx` Kodları |
| **03-selenium-tester** | `ui-selenium-tester` | E2E & Selenium Test Ajanı | React Ekranı + Kabul Kriterleri | Selenium / Playwright Testleri & Koşum Raporu |
| **04-controller-agent** | `frontend-controller` | Kalite Denetim & Kontrol Ajanı | Analiz + Sözleşme + Kod + Test Raporu | Eksik/Fazla Raporu + Postman & Manuel Kontrol Listesi |

---

## 🔄 Uçtan Uca Çalışma Akışı (Pipeline)

1. **Adım 0 (Orkestrasyon & İmzalı Sözleşme):** Ana analiz veya güncellenmiş Swagger şeması `frontend-orchestrator` ajanına verilir. Ajan, işi Frontend alt task'larına böler ve `templates/SIGNED_TASK_CONTRACT.md` formatında "imzalı API nesneleri" çıkarır (Swagger henüz düzeltilmediyse `PENDING_SWAGGER_FIX` olarak durdurur).
2. **Adım 1 (Tasarım):** İmzalı task `ui-designer` ajanına iletilir; KOVAN Design System (`#CDA65B`, `Outfit`, `lucide-react`) kurallarına uygun ASCII wireframe ve durum haritası üretilir.
3. **Adım 2 (Kodlama):** Çıkan tasarım ve imzalı API nesnesi `react-ui-developer` ajanına verilir; token'ları sadece bellekte tutan, `src/api/client.js` üzerinden konuşan ve rol/izin denetimi yapan React bileşeni yazılır.
4. **Adım 3 (Otomasyon Testi):** Yazılan bileşen `ui-selenium-tester` ajanına devredilir; başarı, validation ve yetki senaryolarını test eden scriptler koşulup raporlanır.
5. **Adım 4 (Kontrol & Geri Bildirim Döngüsü):** `frontend-controller`, üretilen ekranı ve testleri analiz + imzalı sözleşme ile kıyaslar. **Eksik veya fazla** bulursa ilgili ajana geri gönderir. Ayrıca **Postman örnek istekleri** ve **manuel kontrol adımları** (özellikle Roller/Yetkiler) üretir.
6. **Adım 5 (Manuel Kontrol & Issue Raporu):** Geliştirici Postman ve tarayıcıyla son manuel kontrolü yapar; `frontend-orchestrator` son çıktıyı onaylayıp `templates/ISSUE_FINAL_REPORT.md` formatında GitHub Issue altına rapor olarak koyar.

---

## 📂 Dosya Yapısı

```text
agents/
├── README.md                          <-- Genel Mimari ve Yönetici Özeti
├── DEMO_RUN.md                        <-- Uçtan Uca Örnek Simülasyon
├── 00-orchestrator/
│   └── SYSTEM_PROMPT.md               <-- Frontend Orkestratör Talimatları
├── 01-ui-designer/
│   └── SYSTEM_PROMPT.md               <-- Tasarım ve Wireframe Ajanı Talimatları
├── 02-react-ui-agent/
│   ├── SYSTEM_PROMPT.md               <-- React Kodlama Ajanı Talimatları
│   ├── STATE_STANDARDS.md             <-- KOVAN State ve Token Güvenlik Rehberi
│   └── EXAMPLE_TASK.md                <-- Örnek Çalışma Çıktısı
├── 03-selenium-tester/
│   └── SYSTEM_PROMPT.md               <-- Selenium ve Playwright Test Ajanı Talimatları
├── 04-controller-agent/
│   └── SYSTEM_PROMPT.md               <-- Kontrol, Eksik/Fazla ve Postman Denetim Talimatları
└── templates/
    ├── SIGNED_TASK_CONTRACT.md        <-- İmzalı API Nesneli Frontend Task Şablonu
    └── ISSUE_FINAL_REPORT.md          <-- GitHub Issue Altı Final Rapor Şablonu
```

> **Not:** Tüm ajanların doğrudan çağrılabilir tanımları ayrıca `.claude/agents/` klasöründe de senkronize tutulur.

---

> **Ekip İçi İş Bölümü Notu:**
> * **Frontend Ekibi (Reyhan):** 5. (Tasarım), 6. (React UI) ve 7. (Selenium/QA) maddelerdeki agent standartlarını hazırlamış ve projenin mevcut oturum/güvenlik mimarisine entegre etmiştir.
> * **Backend & Mobil Ekibi:** 1-4. (Analiz, DTO, Spring Boot, BE Test) ve 8. (Flutter) maddeleri hazırlamaktadır.
