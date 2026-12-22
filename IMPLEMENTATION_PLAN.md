# Truncgil Hackathon Yönetim Sistemi — Katkı & Uygulama Planı

## 1. Bağımlılık Sırasına Göre Katkı Planı
Önceki taslakta Sprint 3 ilk sıradaydı; ekip bağımlılıklarını doğru yansıtmak için sıra şu şekilde güncellenmiştir:

1. **Sprint 1 — Çekirdek Şema & Ortam (Hafta 1–2):**
   - `github_repositories`, `repo_commits`, `repo_releases`, `hackathon_mentors`, `teams` ve `submissions` tablolarının migration, index ve unique kısıtlamalarının hazırlanması.
   - Docker (Laravel 12, MySQL 8, Redis) ortamının ayağa kaldırılması ve CI pipeline (PHPStan, Pint, PHPUnit) kurulumu.
2. **Sprint 2 — 1:1 Mentör Kontenjan Kilidi (`FR-05`) (Hafta 3–4):**
   - `MentorCapacityGuard` servisi ile `accepted_teams <= approved_mentors` kuralının eşzamanlılık güvenli (race-condition safe) uygulanması.
   - Kontenjan dolduğunda başvuruların otomatik `waitlisted` durumuna alınması.
3. **Sprint 3 — GitHub Webhook, Cutoff Kilidi & Snapshot (`FR-07`, `FR-08`) (Hafta 5–6):**
   - Güvenli ve idempotent webhook alıcısı, Redis Queue tabanlı commit/release senkronizasyonu.
   - `CommitDeadlineValidator` ve `ReleaseCutoffLockService` ile `ends_at` cutoff kontrolü ve `submissions` tablosunda değişmez (immutable) snapshot kilitleme.
4. **Sprint 4 — Jüri COI Bağlantısı & Test/Kalite (`FR-09`) (Hafta 7–8):**
   - `FR-05` kapsamında mentör-takım eşleşmesinin, `FR-09` (Jüri Kabul & COI) ve Sprint 4 puanlama akışına bağlanması (mentörün kendi takımını puanlamasını engelleyen otomatik COI kontrolü).
   - Opsiyonel Frontend desteği: `src/features/github-tracker` ve `src/features/transparency` altında 250–300 satır sınırına uygun UXIGL/React bileşenleri.

---

## 2. Veri Akışı (Mermaid)

```mermaid
flowchart TD
    GH["GitHub Webhook (Push / Release)"] --> SIG["HMAC-SHA256 Doğrulama (hash_equals)"]
    SIG --> IDEM["X-GitHub-Delivery UUID Kontrolü (Idempotency)"]
    IDEM --> Q["Redis Queue Job (Asenkron İşleme)"]
    Q --> UTC["Zaman Normalizasyonu (UTC)"]
    UTC --> VAL["CommitDeadlineValidator (committed_at & pushed_at <= ends_at)"]
    VAL -->|Geçerli| SAVE["repo_commits / repo_releases (is_valid=true)"]
    VAL -->|Geçersiz / Backdated| INV["repo_commits / repo_releases (is_valid=false)"]
    SAVE --> LOCK["ends_at Anında ReleaseCutoffLockService"]
    LOCK --> SNAP["submissions (Immutable Snapshot: sha, tag, locked_at)"]
    SNAP --> JURY["Jüri Puanlama (FR-09 COI Kontrollü)"]