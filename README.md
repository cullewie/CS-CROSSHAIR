```
 ██████╗███████╗██████╗ 
██╔════╝██╔════╝╚════██╗
██║     ███████╗ █████╔╝
██║     ╚════██║██╔═══╝ 
╚██████╗███████║███████╗
 ╚═════╝╚══════╝╚══════╝
 ██████╗██████╗  ██████╗ ███████╗███████╗██╗  ██╗ █████╗ ██╗██████╗ 
██╔════╝██╔══██╗██╔═══██╗██╔════╝██╔════╝██║  ██║██╔══██╗██║██╔══██╗
██║     ██████╔╝██║   ██║███████╗███████╗███████║███████║██║██████╔╝
██║     ██╔══██╗██║   ██║╚════██║╚════██║██╔══██║██╔══██║██║██╔══██╗
╚██████╗██║  ██║╚██████╔╝███████║███████║██║  ██║██║  ██║██║██║  ██║
 ╚═════╝╚═╝  ╚═╝ ╚═════╝ ╚══════╝╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝╚═╝╚═╝  ╚═╝
```

CS2 için tek dosyada iki crosshair. Farenin yan tuşu `MOUSE5`, nokta ile artı arasında geçiş yapar.

<p align="center"><img src="img/crosshair.webp" width="840" alt="Oyun içi görünüm: solda siyah çizgili beyaz nokta, sağda ortası boş camgöbeği artı, arada MOUSE5 tuşu"></p>

| | Nokta (DOT) | Artı (DONK) |
|---|---|---|
| Ne zaman | Oyun açılınca | `MOUSE5`'e basınca, tekrar basınca nokta döner |
| Şekil | 2 piksellik nokta | 2 × 2 piksellik dört kol, ortası boş |
| Renk | Beyaz | Camgöbeği |
| Dış çizgi | Siyah | Yok |

İkisi de statiktir: yürürken veya ateş ederken açılmaz.

## Kurulum

1. [`crosshair.cfg`](https://github.com/cullewie/CS-CROSSHAIR/releases/latest/download/crosshair.cfg) dosyasını indir.
2. Dosyayı CS2'nin `cfg` klasörüne kopyala:

   ```
   C:\Program Files (x86)\Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg
   ```

3. Steam'de CS2'ye sağ tıkla, **Özellikler**'i aç ve başlatma seçeneklerine ekle:

   ```
   +exec crosshair.cfg
   ```

Dosya, oyundaki crosshair'inin ve `MOUSE5` tuşuna atanmış komutun yerine geçer. Başka bir tuş için dosyadaki `MOUSE5` yazısını değiştir.
