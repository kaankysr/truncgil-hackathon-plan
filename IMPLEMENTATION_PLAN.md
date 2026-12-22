# Truncgil Hackathon Yönetim Sistemi — Katkı & Uygulama Planı

## 1. Önerilen Katkı Alanları
PRD'deki teknik mimari ve 8 haftalık sprint planına göre öncelikli katkı verebileceğim modüller:

1. **GitHub Repo Takibi & Cutoff Kilit Motoru (Sprint 3 - FR-07, FR-08)**
   - Webhook imza doğrulaması ve `repo_commits` / `repo_releases` senkronizasyonu.
   - `CommitDeadlineValidator` (`committed_at <= ends_at` kontrolü) ve `ReleaseCutoffLockService` ile bitiş anı sonrası kayıtların otomatik `invalid` işaretlenmesi.
2. **1:1 Mentör Kontenjan Kilidi & COI Kontrolü (Sprint 2 - FR-05)**
   - `MentorCapacityGuard` servisi ile `accepted_teams <= approved_mentors` kuralının zorlanması ve kontenjan dolduğunda başvuruların `waitlisted` durumuna alınması.
   - Mentör = Jüri durumunda kendi takımını puanlamayı engelleyen otomatik çıkar çatışması (COI) kontrolü.
3. **Test & Kod Kalitesi (Sprint 1–4)**
   - `CommitDeadlineValidator` ve `MentorCapacityGuard` için sınır (edge-case) testlerinin PHPUnit/Pest ile yazılması (hedef: Domain/Application katmanında ≥%80 kapsama).
   - GitHub Actions CI hattına test ve statik analiz kontrollerinin eklenmesi.
4. **Opsiyonel Frontend Desteği (UXIGL)**
   - `src/features/github-tracker` veya `src/features/transparency` altında 250–300 satır sınırına uygun React/TypeScript bileşenleri.

## 2. Önerilen Mimari Yaklaşım (Clean Architecture + SOLID)
- **Domain (`app/Domain/`):** `CommitValidityStatus`, `ApplicationStatus` enum'ları, `HackathonWindow` Value Object'i ve `GitProviderInterface` / `ReleaseValidatorInterface` arayüzleri.
- **Application (`app/Application/`):** `SyncRepositoryCommitsAction` ve `LockHackathonSubmissionsAction` use-case sınıfları.
- **Infrastructure (`app/Infrastructure/`):** GitHub API/Webhook adaptörü ve Eloquent repository implementasyonları.

## 3. İlk Adımlar (Kod Öncesi)
- [ ] Gönüllü staj süreciyle paralel olarak, repo oluşturulduğunda geliştirme ortamının (Docker + Laravel 12 + MySQL + Redis) ayağa kaldırılması.
- [ ] `repo_commits`, `repo_releases` ve `hackathon_mentors` tablolarının migration & şema doğrulaması.
- [ ] `ends_at` cutoff kuralı için birim test senaryolarının (1 saniye önce geçerli / 1 saniye sonra `invalid`) hazırlanması.