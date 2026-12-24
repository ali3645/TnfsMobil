# 3. Kullanıcı Senaryoları (User Stories)

**Öğrenci Numarası:** `2030250025`

---

## 3.1 Temel Kullanıcı Senaryoları

| ID | Rol | Senaryo (User Story) | Kabul Kriteri (Acceptance Criteria) |
| --- | --- | --- | --- |
| **US-01** | Spectranet Kullanıcısı | Sunucunun `ONLINE` durumunu görmek ve `%mount 0,"zx.tr"` / `%load""` komutlarını tek dokunuşla kopyalamak istiyorum. | Connect kartında yeşil `ONLINE` rozeti görünür; kopyala ikonuna basıldığında `ClipboardManager` komutları panoya alır ve `Snackbar` ile onay gösterir. |
| **US-02** | Retro Meraklısı | Günlük sunulan dosya sayısını (`182`), trendi (`+4 today`) ve NVMe disk doluluğunu (`91%`) görmek istiyorum. | İstatistik kartında büyük metrik, `CircularProgressIndicator` halkası ve alt kısımda `1.4 TB Free / 2.0 TB NVMe` `LinearProgressIndicator` yer alır. |
| **US-03** | Arşiv Takipçisi | Sunucuya bağlanan son 10 mount işleminin tarih ve saatini listelemek ve yenilemek istiyorum. | "Last 10 mounts" kartında `18 Dec 2026` tarihli son 10 kayıt kronolojik listelenir; yenile ikonu listeyi günceller. |
| **US-04** | Geliştirici / Kullanıcı | Cihazımdaki `.tap` veya `.sna` dosyasını ZX Vault'a yüklemek istiyorum. | `+` FAB butonuna basıldığında 4 katmanlı swirling portal yükleme ekranı açılır; Android Dosya Seçici (SAF) üzerinden yalnızca `.tap`/`.sna` seçilir ve yükleme bildirimi gösterilir. |
| **US-05** | Kayıtlı Kullanıcı | ZX Vault içindeki dosyaları adına göre arayıp filtrelemek ve kalan saklama süresini görmek istiyorum. | Vault ekranında arama çubuğu ve `.TAP`/`.SNA` filtresi bulunur; her dosya kartında kalan gün (`Removed in 28 days`) ve dairesel ilerleme halkası yer alır. |
| **US-06** | Yönetici (Admin) | Yönetici hesabımla giriş yaparak sunucu ayarlarına ve tam Vault yönetimine erişmek istiyorum. | Admin Giriş ekranında e-posta/şifre veya Google ile kimlik doğrulama yapılır; hatalı girişte net hata mesajı gösterilir. |
