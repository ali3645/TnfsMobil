# 1. Wireframe ve Kullanıcı Akışı (User Flow)

**Öğrenci Numarası:** `2030250025`  
**Hedef Platform:** Android 14 (API 34+)

---

## 1.1 Ekran Wireframe Taslakları (Kaba Yerleşim)

### A. Ana Sayfa / Gösterge Paneli (Home / Dashboard)

```text
+---------------------------------------+
|  [ZX.TR]  TNFS Mobil       [Admin]    |  <- TopAppBar (#F7F6F4)
+---------------------------------------+
|  +---------------------------------+  |
|  | Connect              [● ONLINE] |  |  <- MaterialCardView (#151823)
|  | %mount 0,"zx.tr"         [Copy] |  |
|  | %load""                         |  |
|  | Protocol: TNFS · 16384          |  |
|  +---------------------------------+  |
|  +---------------------------------+  |
|  | 18 Dec 2026 Statistics          |  |  <- MaterialCardView (#CCD6C1)
|  | [↗ +4 today]        (  91%  )   |  |
|  |  182 FILES SERVED   Storage     |  |
|  | [=======--------] 1.4 TB Free   |  |
|  +---------------------------------+  |
|  +---------------------------------+  |
|  | Last 10 Mounts           [Sync] |  |  <- MaterialCardView (#F7F6F4)
|  | 18 Dec 2026          06:30:39   |  |
|  | 18 Dec 2026          06:00:39   |  |
|  +---------------------------------+  |
|                              ( + )    |  <- FloatingActionButton (#8A6D82)
+---------------------------------------+
|   [Home]      [Vault]      [Admin]    |  <- BottomNavigationBar
+---------------------------------------+
```

### B. ZX Vault Ekranı

```text
+---------------------------------------+
|  ZX Vault                 [5 Files]   |  <- TopAppBar
+---------------------------------------+
|  [ Q  Search .tap or .sna...       ]  |  <- SearchBar
|  [All]  [.TAP]  [.SNA]                |  <- FilterChip Grubu
+---------------------------------------+
|  +---------------------------------+  |
|  | [.TAP] agony-04Asmp48... ( 56%) |  |  <- RecyclerView Item
|  |        Removed in 28 days       |  |
|  +---------------------------------+  |
|  +---------------------------------+  |
|  | [.TAP] HILTSWALsolitaire ( 60%) |  |
|  |        Removed in 30 days       |  |
|  +---------------------------------+  |
|                              ( + )    |  <- FAB (+)
+---------------------------------------+
|   [Home]      [Vault]      [Admin]    |
+---------------------------------------+
```

### C. Yükleme Portalı Overlay (Upload Portal)

```text
+---------------------------------------+
|  [Frosted Glass Backdrop]        [X]  |
|                                       |
|             . - ~ ~ ~ - .             |
|          /   (  ( + )  )   \          |  <- 4 Katmanlı Swirling Portal
|         |   Aura + 2 Rings  |         |     (#8A6D82 / #CCD6C1 / #151823)
|          \                 /          |
|             ' - . _ . - '             |
|                                       |
|        Release to mount tape          |
|   Add your .tap or .sna to ZX Vault   |
|            [.TAP]   [.SNA]            |
+---------------------------------------+
```

### D. Yönetici Girişi (Admin Login)

```text
+---------------------------------------+
|  <-   Admin Access                    |  <- TopAppBar
+---------------------------------------+
|          [ZX.TR Logo Mark]            |
|      ZX Network Spectranet Server     |
|                                       |
|  +---------------------------------+  |
|  | Admin Identifier / Email        |  |  <- OutlinedTextField
|  +---------------------------------+  |
|  +---------------------------------+  |
|  | Password / Token                |  |  <- OutlinedTextField
|  +---------------------------------+  |
|  [      Sign in with Google        ]  |  <- Dusty Plum Button (#8A6D82)
|  [       Sign in as Admin          ]  |  <- Dark Navy Button (#151823)
+---------------------------------------+
```

---

## 1.2 Kullanıcı Akış Diyagramı (User Flow)

```mermaid
flowchart TD
    A["Uygulama Açılışı (Splash -> Home)"] --> B{"Önbellek / Ağ Verisi"}
    B --> C["Home Dashboard: Connect + Stats + Last 10 Mounts"]
    C --> D["Copy Butonuna Bas"]
    D --> E["ClipboardManager: %mount 0,'zx.tr' Kopyalandı + Snackbar"]
    C --> F["BottomNav: Vault Sekmesi"]
    F --> G["ZX Vault Listesi (RecyclerView) & Arama"]
    C --> H["FAB (+) Butonuna Bas"]
    G --> H
    H --> I["4 Katmanlı Swirling Portal Overlay Açılır"]
    I --> J["Android SAF Dosya Seçici (.tap / .sna)"]
    J --> K{"Dosya Geçerli mi?"}
    K -- Evet --> L["Yükleme Başlar -> Progress & Bildirim"]
    L --> M["ZX Vault Güncellenir + Sayac (+1)"]
    K -- Hayır --> N["Hata Snackbar: Yalnızca .tap / .sna"]
    C --> O["Admin Sekmesi / Üst Admin İkonu"]
    O --> P["Admin Login Ekranı"]
    P --> Q["Doğrulama Başarılı -> Yönetim Modu"]
```
