# Adaptive Horror Entity — Geliştirici Rehberi (horrormod.md)

> Bu dosya, projeyi devralan bir sonraki yapay zekânın (veya geliştiricinin) **neyin nerede
> olduğunu** hızlıca anlayıp doğrudan istenen değişiklikleri yapabilmesi için yazılmıştır.
> Kullanıcıya gösterilen tanıtım metni `README.md` içindedir; **bu dosya mimari/harita
> odaklıdır.** Bir özellik eklemek/değiştirmek istediğinde önce buradaki "Sık yapılan görevler"
> bölümüne bak.

---

## 1. Proje özeti

- **Ne:** Minecraft için "akıllı doğaüstü varlık" (`null`) korku modu. Amaç ucuz jumpscare
  değil; oyuncuya **izleniyormuş** hissi vermek (gerilim, şüphe, paranoya).
- **Minecraft sürümü:** 1.21.1 (Java 21).
- **Loader:** **NeoForge + Fabric**, tek kod tabanı — **Architectury** çok-loader yapısı.
- **Dil:** Tüm oyun içi metinler **Türkçe** (`tr_tr.json`), ayrıca `en_us.json` mevcut.
- **Sürüm:** `gradle.properties` → `mod_version` ve `Constants.VERSION` (şu an **2.19.1**).
  Her sürümde **ikisini birlikte** güncelle.

### Temel tasarım kuralları (bunları bozma)
1. **`common/` modülü asla bir Forge/Fabric tipi import etmez.** Loader'a özgü her şey
   `com.adaptivehorror.platform` arayüzleri üzerinden çağrılır (`Services.PLATFORM`,
   `Services.REGISTRY`, `Services.NETWORK`).
2. **Hiçbir zamanlayıcı/olasılık kodda gömülü (hardcoded) değildir.** Her ayar
   `HorrorConfig` içinde alanlı ve varsayılan değerlidir; mantık `ConfigManager.get()`'ten okur.
3. **Sunucu tarafı tek giriş noktası `HorrorScheduler`'dır.** Per-tick iş O(oyuncu) sayısıdır;
   polling thread'i, global tarama veya per-entity tick yoktur.
4. **İki kapı (gate):** (a) oyuncu disclaimer'ı kabul etmeden, (b) `null` "katılmadan" hiçbir
   şey tetiklenmez. (İstisna: `state.scheduled` kuyruğu her zaman boşaltılır — aşağıya bak.)

---

## 2. Dizin haritası

```
common/                          # Loader-bağımsız çekirdek — TÜM mantık burada
  src/main/java/com/adaptivehorror/
    AdaptiveHorror.java           # Ortak entrypoint: init() — config + kayıtlar + dispatcher
    Constants.java                # MOD_ID, VERSION, id(path) fabrikası
    ai/                           # "Beyin" — oyuncuyu okuma ve baskı (pressure) eğrisi
    client/                       # İstemci sunumu (jumpscare, CRT, render, model, disclaimer ekranı)
    command/                      # /ahe (/adaptivehorror) operatör komutları
    config/                       # HorrorConfig (model) + ConfigManager (JSON yükle/yaz)
    entity/                       # Sahte oyuncu / stalker / null boss varlık sınıfları
    event/                        # Sunucu-global YÖNETİCİLER (set-piece'ler): assault, moblock, kan ay...
    events/                       # Tekil HorrorEvent uygulamaları (ağırlıklı havuzdan seçilenler)
    network/                      # Tek S2C fx kanalı + C2S kontrol; payload'lar; handler'lar
    npc/                          # NullManager — null'ın katıl/ayrıl yaşam döngüsü + tab listesi
    platform/                     # IPlatformHelper / IRegistryHelper / INetworkHelper + Services
    registry/                     # ModEntities, ModSounds — içerik kaydı
    scheduler/                    # HorrorScheduler (kalp atışı), EventRegistry, DayProgression, dispatcher'lar
    spawn/                        # Stalker yerleştirme/yaşam döngüsü, watcher grubu, konum bulucu
    util/                         # Jumpscares, Locations (yer altı mı?), IP-geo konum servisi
    world/                        # DisclaimerState (dünya başına SavedData kapısı)
  src/main/resources/assets/adaptivehorror/
    lang/{en_us,tr_tr}.json       # Oyun içi metinler (TÜM görünür string burada)
    sounds.json                   # Ses olayı tanımları
    sounds/*.ogg, textures/...    # convert-assets.ps1 ile üretilir (git'te olmayabilir)

neoforge/                        # NeoForge entrypoint + platform/registry/network impl + mixin'ler
fabric/                          # Fabric entrypoint + platform/registry/network impl + mixin'ler
tools/convert-assets.ps1         # mp3/jpg/jfif -> ogg/png dönüştürücü (ffmpeg gerekir)
build.ps1                        # JDK/Gradle bulup temiz build yapan yardımcı (NOT: başlığı eski)
gradle.properties                # Sürümler, mod metadata, loader versiyonları
```

> **Uyarı — `build.ps1` başlığı yanıltıcı:** İçindeki yorum "Forge 1.16.5 / JDK 8"den bahseder;
> bu **eski bir kalıntı**. Gerçek hedef 1.21.1 / JDK 21'dir (bkz. `gradle.properties` ve
> `README.md`). Build sorunu yaşarsan `gradle build` ile JDK 21 kullan.

---

## 3. Çalışma akışı (bir oturum nasıl ilerler)

1. Oyuncu dünyaya girer → `HorrorScheduler.onPlayerJoin` disclaimer'ı gönderir
   (`DisclaimerState` kabul etmemişse) ve `null` tab girişini senkronlar.
2. Disclaimer kabul edilince (`DisclaimerScreen` → `HorrorNet.sendDisclaimerAccepted` →
   `ServerFxHandler` → `DisclaimerState`), zamanlayıcı silahlanır.
3. **1–3 dk sonra `null` "katılır"** (`NullManager`): sarı sohbet satırı + tab listesi girişi.
   **Yalnız bundan sonra** stalker ve olaylar tetiklenebilir.
4. `null` gelip gider (gündüz "ayrılır", dakikalar sonra döner). **5. geceden** sonra watcher
   grubu belirir; **10. günden** sonra kalıcı saldırgan olur. (`HorrorConfig.Null`,
   `Watchers`, `Assault`).

### Tick zinciri (sunucu)
- Her loader'ın "server tick" hook'u → `HorrorScheduler.tickServer(server)`:
  `NullManager`, `MobLockManager`, `AssaultManager`, `BloodMoonManager` tikler.
- Her loader'ın "server player tick" hook'u → `HorrorScheduler.tickPlayer(player)`:
  1. **Gate 1:** disclaimer kabul edilmiş mi?
  2. `drainScheduled(...)` — `state.scheduled` kuyruğunu boşaltır. **Bu, iki gate'ten de
     öncedir/bağımsızdır** (totem ritüeli şimşeği, çok adımlı olaylar, null hücumu vb. null
     katılmadan/yenildikten sonra bile akmalı).
  3. **Gate 2:** `null` katıldı mı?
  4. `BehaviorSampler.sample` → AI sinyalleri.
  5. `StalkerManager`, `WatcherManager`, travel-sound, `PeriodicAudioScheduler`,
     `InventoryDropManager`, `PetTransformManager`, `Day6AssaultManager`, **ana olay rulosu**
     (`tickEventRoll`), **garanti çevre olayı** (`tickEnvEvent`).

> **`drainScheduled` kritik notu:** Due action'lar **önce toplanır ve listeden çıkarılır,
> sonra** çalıştırılır. Aksi halde bir action yeni action eklerken
> `ConcurrentModificationException` atıp sunucu tick döngüsünü çökertir (bu, v2.19.1'de
> düzeltilen gerçek bir bug'tı). Kuyruğu döngü içinde mutate eden kod yazma.

---

## 4. Olay (event) sistemi — en sık dokunulan yer

İki ayrı mekanizma var:

### a) Ağırlıklı olay havuzu — `scheduler/EventRegistry.java`
- `events/` altındaki her sınıf `HorrorEvent` arayüzünü uygular:
  - `id()` — komut/tab-complete ve loglama için kararlı kimlik.
  - `minDay()` — kaçıncı oyun gününden itibaren uygun (escalation eğrisi).
  - `isEnabled(config)` — ilgili `features.*` toggle'ı.
  - `weight(ctx)` — yoğunlukla ölçeklenmeden önceki göreli seçim ağırlığı (olasılık değil).
  - `execute(ctx)` — olayı sahnele (sunucu thread'inde çalışır).
- `maybeRunOne(ctx)`: uygun olanları toplar, **vigilance** (oyuncunun arkasını ne sıklıkla
  kontrol ettiği) sinyaliyle damping uygular, ağırlıklı rastgele bir tane seçip çalıştırır.
- `tickEventRoll` (HorrorScheduler): sabit ritim — her `scheduler.eventIntervalSeconds`'te
  `scheduler.eventChance` (%25) ile bir ruloya bakar. Yer altında interval yarıya iner.

### b) Garanti çevre olayı — `tickEnvEvent`
- Ağırlıklı havuzdan **bağımsız**, sabit saatte fiziksel kurcalama (`world_manipulation`):
  kapı açılır, blok ufalanır, meşale söner, kafatası belirir. `scheduler.envEventInterval*`.

### ➕ YENİ BİR OLAY EKLEMEK (tarif)
1. `events/YeniOlayEvent.java` oluştur, `HorrorEvent` uygula.
2. Sunum gerektiriyorsa `EffectDispatcher.ACTIVE.get()` veya doğrudan `HorrorNet.send*` ile
   istemciye efekt gönder (bkz. §6).
3. **`EventRegistry` statik bloğunda `register(new YeniOlayEvent())` ile kaydet** (tek
   düzenlenecek yer — zamanlayıcıya dokunmana gerek yok).
4. Görünür metin varsa `lang/tr_tr.json` (+ `en_us.json`) ekle. **Asla string'i koda gömme.**
5. Yeni bir toggle gerekiyorsa `HorrorConfig.Features`'a alan ekle ve `isEnabled`'da kullan.
6. `/ahe event <id>` ile test et (`HorrorCommands` id'leri `EventRegistry.ids()`'ten çeker).

> Mevcut olaylar (`events/`): footsteps, countdown, fake_join, whisper, chat, sign,
> world_manipulation, shadow_ghost, fake_player, global, jumpscare, screen_effect,
> music_distort, sound_illusion, forced_look, aim_lock, heartbeat, cold_presence,
> circling_footsteps, distant_scream, lights_flicker, null_peek, phantom_mining, mob_rename,
> sudden_silence, creeping_darkness, blood_screen, surround_whispers, null_breathing,
> phantom_explosion, trapped_feeling, unseen_hunter, footsteps_above, phantom_arrow,
> breath_fog, ominous_item, inventory_shuffle, phantom_bite, forest_fire.
> Tam liste ve `minDay` değerleri için `EventRegistry` statik bloğuna bak.

---

## 5. Set-piece YÖNETİCİLERİ — `event/` paketi

`events/` = tekil olaylar; `event/` (tekil) = sunucu-global, durumlu **yöneticiler**:

| Sınıf | Görev | Tetik |
| --- | --- | --- |
| `AssaultManager` | Gece mob hücumu (mob'lar düşman olur); öldürürse jumpscare | `tickServer` |
| `Day6AssaultManager` | Gün 6+ arkadan aim-lock + felç ritüeli | `tickPlayer` |
| `MobLockManager` | "Her şey bakıyor" kilit sahnesi (mob'lar donar + bozuk sohbet) | `tickServer` |
| `BloodMoonManager` | Gün 6+ kan ayı; gündüz tetikler, geceyi zorlar | `tickServer` |
| `PetTransformManager` | Gece evcil hayvan (kurt/kedi) → null dönüşümü | `tickPlayer` |
| `InventoryDropManager` | Gün 3+ envanter düşürme (lav/derinlik yakınında daha sık) | `tickPlayer` |
| `MobDeathHorror` | Mob öldürünce cesetten siyah null doğma şansı | mob ölüm event'i |
| `TotemManager` | Redstone/elmas totem ritüeli (şimşek → boss) | `state.scheduled` |
| `NullAssault` | null hücum sekansları | scheduled |
| `TargetingManager`, `MobLockManager` | hedefleme/kilit yardımcıları | — |

Ayarları `HorrorConfig` içindeki `Assault`, `Aggression`, `MobLock`, `InventoryDrop`,
`mobDeathChance*` alanlarında.

---

## 6. Ağ (network) ve istemci sunumu — `network/` + `client/`

- **Tek S2C kanalı:** `HorrorNet` (kanal `adaptivehorror:fx`). Sınıf-başına-paket yerine tek
  kanal: lider `FxType` ordinali + tipe özel alanlar.
  - **`FxType` ordinalleri WIRE TAG'idir — yalnızca SONA EKLE, asla yeniden sırala/silme.**
  - Senderlar: `sendJumpscare`, `sendSound2D/At`, `sendBlackout`, `sendVignettePulse`,
    `sendGlitch`, `sendMusicDistort`, `sendDisclaimer`, `sendCameraShake`, `sendForcedLook`,
    `sendAimLock`, `sendBloodMoon` + `broadcast*` (tüm sunucuya, paylaşımlı set-piece'ler).
- **C2S:** `C2SType.DISCLAIMER_ACCEPTED` (oyuncu disclaimer'ı kabul edince).
- **Akış:** sunucuda `HorrorNet.send*` → loader `INetworkHelper` (NeoForge `PacketDistributor`
  / Fabric `ServerPlayNetworking`) → `ClientFxHandler` paketi çözer →
  `ClientHorrorManager`'daki metodu çağırır.
- **`ClientHorrorManager`:** tüm geçici sunumun tek istemci sahibi — aktif jumpscare, blackout,
  vignette, glitch, müzik bozma, kamera sarsıntısı, forced-look, aim-lock, kan ayı, pencere
  işkencesi (jumpscare'lerin %10'u), CRT atmosferi. `tick()` sayaçları ilerletir,
  `renderOverlay(GuiGraphics)` overlay'leri çizer. Boştayken hiçbir şey tiklemez.
- **CRT atmosferi (`CrtAmbienceSound` + overlay):** her zaman açık; pillarbox bar'lar,
  scanline'lar, vignette, flicker, statik, `background.ogg` çıtırtısı. Tasarım gereği
  kapatılamaz.
- **Render/model:** `StalkerRenderer/Model`, `NullBossRenderer/Model`, `FakePlayerRenderer`,
  `NullSkin`, `ModModelLayers`. Tab listesi kafası siyah null → her iki loader'da
  `PlayerInfoMixin` UUID'yi `stalker_black.png`'ye eşler.
- **Kamera sarsıntısı:** NeoForge `ViewportEvent.ComputeCameraAngles`, Fabric `CameraMixin`.

### Mixin'ler
- `fabric/.../mixin/`: `CameraMixin`, `FogMixin`, `PlayerInfoMixin`
  (`adaptivehorror.mixins.json`).
- `neoforge/.../mixin/`: `FogMixin`, `PlayerInfoMixin`
  (`adaptivehorror.neoforge.mixins.json`).

---

## 7. Yapay zekâ — `ai/` paketi

- **`AdaptiveAI`** ("beyin"):
  - `attackBase(day)` — güne göre temel saldırı şansı (gün 1 ≈ %5 → 2. hafta ≈ %0.9).
    **İlk günler kasıtlı yumuşak** (gerilim, dakikada bir jumpscare değil).
  - `pressure(state)` — hayatta kalınan her karşılaşmada baskı 1.0 → ~1.5 yükselir.
  - `strikeChance(level, state, cave, black)` — beyaz gündüz biçimi çok yumuşak (×0.3); siyah
    gece/mağara biçimleri saldırgan; mağara en ölümcül.
  - `killChance(day, configBase)` — vuruş öldürür mü (gün 10+ çok ölümcül).
  - `chooseSurfacePlacement(...)` — oyuncuyu okuyup yerleşim seçer: gece içerideyse pencereden,
    AFK ise arkadan, sürekli arkasını kontrol ediyorsa uzaktan.
- **`BehaviorTracker` / `BehaviorSampler`** — oyuncu davranışını örnekler; `vigilance()`
  (arkasını kontrol etme), `afkTicks` gibi sinyaller üretir. `PlayerHorrorState` per-oyuncu
  durumu tutar (`scheduled` kuyruğu, sayaçlar, `encounters`, son jumpscare tick'i vb.).

---

## 8. Yapılandırma (config)

- **Model:** `config/HorrorConfig.java` — iç içe statik kategoriler (`Features`, `Entity`,
  `Scheduler`, `Audio`, `Intensity`, `Null`, `Aggression`, `Assault`, `Watchers`,
  `InventoryDrop`, `MobLock`). Her alan adlandırılmış + varsayılanlı.
- **G/Ç:** `config/ConfigManager.java` — ilk çalıştırmada `config/adaptivehorror.json` yazar;
  `get()` ile okunur; `/ahe reload` diskten yeniden yükler.
- **Yeni ayar eklemek:** ilgili kategoriye alan ekle (varsayılan ver) → mantıkta
  `ConfigManager.get().kategori.alan` ile oku. Eski configlerle uyum için varsayılan şart.

---

## 9. Komutlar — `command/HorrorCommands.java`

Temel komut `/adaptivehorror`, alias `/ahe`. Hepsi permission level 2 (tek oyunculuda cheat).
`spawn`, `jumpscare [1-8]`, `event <id>`, `sound <name>`, `nulljoin`, `moblock`, `assault`,
`status`, `day`, `disclaimer`, `reload`. Bunlar **doğrulama/gösterim** içindir; mod onlarsız da
otomatik çalışır. Hızlı duman testi:
`nulljoin → spawn → jumpscare → event sign`.

---

## 10. Loader entrypoint'leri ve platform katmanı

- **Ortak:** `AdaptiveHorror.init()` (config → `ModSounds` → `ModEntities` → gerçek
  `NetworkEffectDispatcher`'ı tak → IP-geo servisini ısıt).
- **NeoForge:** `neoforge/.../AdaptiveHorrorNeoForge.java` + `NeoForgeClientGameEvents`,
  `NeoForgeClientModEvents`; `platform/NeoForge*Helper`.
- **Fabric:** `fabric/.../AdaptiveHorrorFabric.java` + `AdaptiveHorrorFabricClient`;
  `platform/Fabric*Helper`.
- **Service locator:** `platform/Services` — `ServiceLoader` ile loader impl'ini bulur. Her
  loader `META-INF/services` girişi sağlar. Common bu üç arayüzü (`IPlatformHelper`,
  `IRegistryHelper`, `INetworkHelper`) **soyut** kullanır.

---

## 11. Varlıklar (assets)

- Minecraft **yalnızca `.ogg` ses ve `.png` doku** yükler. Kaynak medya `.mp3/.jpg/.jfif`.
  Bir kez dönüştür: `./tools/convert-assets.ps1` (PATH'te `ffmpeg` gerekir).
- Çıktı: ses → `.../sounds/*.ogg`, jumpscare görselleri → `.../textures/gui/jumpscare/*.png`.
- Ses tanımları `sounds.json`'da; yeni ses için `ModSounds`'a kaydet + `sounds.json`'a ekle.
- Hâlâ gereken sanat: entity dokuları `stalker_white.png`, `stalker_black.png`.
- **Önemli:** repo kökünde `jumpscare9.jpg`, `jumpscare10-12.png` gibi dönüştürülmemiş kaynaklar
  duruyor (git'te untracked). Bunlar dönüştürülüp `assets/.../textures/gui/jumpscare/` altına
  taşınmalı; kökte bırakılmamalı.

---

## 12. Build ve sürüm

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-21.x-hotspot"
gradle build        # Gradle 8.10.x; iki loader jar'ı üretir
# veya: ./build.ps1  (JDK/Gradle bulur — ama başlığındaki Forge/JDK8 yorumu eskimiş)
```

- Çıktı jar'ları: `neoforge/build/libs/adaptive-horror-entity-<ver>.jar` ve
  `fabric/build/libs/adaptive-horror-entity-<ver>.jar` (Fabric ayrıca Fabric API ister).
  `-sources.jar` / `-dev*.jar` dosyalarını yoksay.
- **Sürüm bump'larken:** `gradle.properties` `mod_version` **ve** `Constants.VERSION`'u
  birlikte güncelle; commit mesajını mevcut `vX.Y.Z: ...` formatında yaz (git log'a bak).

---

## 13. Sık yapılan görevler — hızlı index

| İstenen | Nereye dokun |
| --- | --- |
| Yeni korku olayı ekle | `events/YeniEvent.java` + `EventRegistry` register + lang + (gerekirse) `Features` toggle |
| Bir olayın olasılığı/ritmi | `HorrorConfig.Scheduler` veya ilgili kategori; **kodda sabit aramа** |
| Görünür bir metni değiştir | `lang/tr_tr.json` (+ `en_us.json`) — koda gömme |
| Yeni istemci görsel/ses efekti | `HorrorNet` (yeni `FxType`, **sona ekle**) + `ClientFxHandler` + `ClientHorrorManager` |
| Saldırı/öldürme dengesini ayarla | `ai/AdaptiveAI` (`attackBase`, `strikeChance`, `killChance`, `pressure`) |
| null'ın katıl/ayrıl zamanlaması | `HorrorConfig.Null` + `npc/NullManager` |
| Stalker yerleşimi/davranışı | `ai/AdaptiveAI.chooseSurfacePlacement` + `spawn/StalkerManager`, `StalkerBehavior`, `SpawnLocator` |
| Watcher grubu | `HorrorConfig.Watchers` + `spawn/WatcherManager` |
| Set-piece (assault/moblock/kan ayı) | `event/*Manager` + ilgili `HorrorConfig` kategorisi |
| Yeni ses/varlık kaydı | `registry/ModSounds` / `ModEntities` + `sounds.json` |
| Yeni komut | `command/HorrorCommands` |
| Loader'a özgü hook | `neoforge/` veya `fabric/` entrypoint; ortak mantığı **common'da** tut |
| Çok adımlı/gecikmeli beat | `state.scheduled`'a `ScheduledAction` ekle (drainScheduled döngü-mutasyon kuralına dikkat) |

---

## 14. Tuzaklar / dikkat edilecekler

- **`FxType` / `C2SType` ordinalleri wire tag** — yeniden sıralama wire formatını bozar.
- **`drainScheduled` döngü içinde kuyruğu mutate etme** — CME → sunucu çökmesi.
- **Common'da Forge/Fabric tipi import etme** — derleme/portabilite bozulur.
- **String'leri koda gömme** — hepsi `lang/` içinde olmalı (TR birincil).
- **Sabit zamanlayıcı/olasılık yazma** — hepsi `HorrorConfig`'te.
- **`build.ps1` yorumu eski** (Forge 1.16.5/JDK8 der) — gerçek hedef 1.21.1/JDK21.
- **Sürüm iki yerde** — `gradle.properties` + `Constants.VERSION`.
- IP-geo (kişisel tabela şehir/ülke) best-effort, daemon thread'te, çevrimdışı sessizce `?`'e
  düşer ve yalnız ilgili oyuncuya gösterilir.
```
