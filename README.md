# Kamera Avı

Telefonun arka kamerasıyla oynanan AR düşman vurma oyunu. Telefonu çevirerek nişan al, ekrana dokunarak ateş et.

## 3D asker modeli

Oyun `models/soldier.glb` dosyasını yükler. Kendi modelini kullanmak için bu dosyayı aynı adla değiştir.

- Biçim: **GLB** (glTF 2.0, tek dosya, dokular içinde).
- Rigli (iskeletli) olmalı. Animasyon adlarında `idle`, `walk`/`run`, isteğe bağlı `shoot`/`fire` ve `death`/`die` geçerse oyun bunları otomatik kullanır.
- Boyut ve yön önemli değil: oyun modeli 1,8 m boya ölçekler ve oyuncuya çevirir. Model +Z yönüne bakmalı (Mixamo varsayılanı).
- Dosya birkaç MB'ı geçmesin, telefonda hızlı açılsın.

Düşman modeli ve birinci şahıs Desert Eagle modeli (`models/deagle.glb`) Meshy ile üretildi. Draco sıkıştırmalı GLB desteklenir.
