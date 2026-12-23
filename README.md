# Tohum

Hiçbir şey bilmeden doğan, Türkçe Vikipedi'de gezerek ve seninle konuşarak kendi kendine öğrenen küçük bir yapay zeka.

Hazır bir dil modeli kullanmaz: sıradaki harfi tahmin etmeyi öğrenen minicik bir transformer ağıyla, hiçbir şey bilmeden başlar. Tıkandıkça kendine yeni katman ekler ya da daha uzun geriye bakmaya başlar. Her şey tek bir dosyada (`index.html`) ve tarayıcının içinde çalışır; varsa ekran kartını kullanır. Sunucu, API ya da kurulum gerekmez; yalnızca hesaplama kütüphanesi (TensorFlow.js) ilk açılışta internetten yüklenir.

## Nasıl açılır?
GitHub Pages adresinden aç: https://dilberzalallllar-dev.github.io/tohum/

## Bilmen gerekenler
- Hafızası açtığın tarayıcıda saklanır. Tarayıcı verilerini silersen o da silinir; "Ölçüler" sekmesinden ara sıra yedeğini indir.
- Yalnızca sayfa açıkken öğrenir. Telefonda ekranı kapatınca ya da başka uygulamaya geçince durur.
- Telefonu yormamak için varsayılan olarak "Hafif" çalışır: zamanın dörtte birinde öğrenir, kalanında dinlenir. "Ölçüler" sekmesinden "Orta" ya da "Tam" seçebilirsin. Pil azalınca (şarjda değilse) ve sayfa arka plandayken dinlenir; "Uyut" düğmesi onu tamamen durdurur.
- Sohbetlerin bu depoya ya da başka bir sunucuya gitmez. Dışarıya giden tek şey Vikipedi'ye yaptığı sayfa istekleridir.
