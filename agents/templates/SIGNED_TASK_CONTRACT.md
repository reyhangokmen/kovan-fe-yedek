# 📜 İmzalı Task ve API Sözleşme Şablonu (Signed Contract)

Bu şablon, `frontend-orchestrator` tarafından üretilen her **Frontend Alt Task Modeli** için standart formattır. Backend, Web ve Mobil aynı imzalı nesneye bakar.

---

## 1. Task Kimliği ve Kapsam
* **Task ID:** `FE-[ISSUE-NO]` (Örn: `FE-BMS-144-01`)
* **Bağlı Ana Issue / Analiz:** `[GitHub Issue veya UseCase ID]`
* **Sözleşme Durumu:** `SIGNED` *(Backend/Swagger onaylı)* | `PENDING_SWAGGER_FIX` *(Backend düzeltmesi bekleniyor — kodlama başlatılmaz)*
* **Sorumlu Alanlar:** Frontend (`web`), Backend (`api`), Mobil (`flutter`)
* **Gerekli İzinler / Roller (`permissions`):** `[Örn: SITE.AYARLAR, rol kısıtı yoksa "Oturum açık tüm kullanıcılar"]`

---

## 2. İmzalı API Nesneleri (Signed Objects)

### Endpoint 1: `[METHOD] /endpoint/yolu`
* **Yetki / Auth:** `Bearer <in-memory-token>` + `credentials: "include"` (`kovan_refresh`)
* **Request Body (Kesin Şema):**
  ```json
  {
    "fieldOne": "string (zorunlu, max 100)",
    "fieldTwo": "string | null"
  }
  ```
* **Success Response (`200 OK`):**
  ```json
  {
    "id": "string",
    "fieldOne": "string"
  }
  ```
* **Error Responses (Zorunlu Yönetilecek Durumlar):**
  * `400 Bad Request`: `{ "detail": "...", "errors": [{ "field": "fieldOne", "message": "..." }] }`
  * `401 Unauthorized`: `{ "code": "ACCOUNT_LOCKED | SESSION_EXPIRED", "detail": "..." }`
  * `403 Forbidden`: Yetkisiz rol — ilgili aksiyon gizli/kilitli olmalı.

---

## 3. Ekran ve Kabul Kriterleri (Acceptance Criteria)
1. **UI Gereksinimleri:** [Hangi ekranda, hangi alanlar görünecek?]
2. **Durumlar:** Loading, Empty, Validation (`errors[].field` alan altında), Error (`detail`), Success (`200` sonrası).
3. **Kapsam Dışı (Yapılmayacaklar):** [Onaysız eklenmemesi gerekenler]

---

## 4. Ajan Teslim Zinciri
* [ ] `ui-designer` — Tasarım ve durum şartnamesi
* [ ] `react-ui-developer` — Bileşen implementasyonu (`npm run lint` + `npm run build` temiz)
* [ ] `ui-selenium-tester` — Selenium / UI test raporu
* [ ] `frontend-controller` — Eksik/fazla kontrolü + Postman paketi
* [ ] **Manuel Son Kontrol** — Postman + Tarayıcı / Roller doğrulaması
