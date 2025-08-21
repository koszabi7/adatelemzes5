# Autoencoder és anomáliadetektálás a MNIST adathalmazon

# Projekt áttekintés

Ebben a feladatban egy autoencoder neurális háló került implementálásra és betanításra az MNIST kézírásos számjegy adathalmazon.
A cél az volt, hogy az autoencoder képes legyen a számjegyek tömör reprezentációját megtanulni, majd ezt a képességet felhasználva anomáliák detektálására (pl. outlier minták azonosítására).

# Adatok

MNIST dataset (0–9 kézírt számok)

Train set: 60 000 kép (28x28 szürkeárnyalatos)

Test set: 10 000 kép

# Modell

Autoencoder architektúra:

Encoder: több teljesen kapcsolt réteg (pl. 128 → 64 → 32 dimenzió)

Bottleneck (latent space): kis dimenziós reprezentáció (~16–32)

Decoder: szimmetrikus teljesen kapcsolt rétegek a képek visszaállítására

Aktivációk: ReLU (rejtett rétegek), Sigmoid (kimeneti réteg)

Loss függvény: Binary Cross Entropy (rekonstrukciós hiba)

Optimizer: Adam

# Tanítás

Epoch: 10–20

Batch size: 128

Train loss fokozatos csökkenése, jó rekonstrukció a tipikus számjegyek esetében

# Anomáliadetektálás

Az anomáliák meghatározása a rekonstrukciós hiba alapján történt:

Normál minta → alacsony rekonstrukciós hiba

Anomália → magas rekonstrukciós hiba

Küszöbérték meghatározása a hibák eloszlása alapján

Vizualizáció: jól rekonstruált és gyengén rekonstruált példák összehasonlítása

# Eredmények

Az autoencoder képes volt a legtöbb MNIST számjegyet jól visszaállítani

Az anomáliaként azonosított minták valóban zajosak, torzak vagy nehezebben felismerhetők voltak

A rekonstrukciós hibán alapuló detektálás működőképes, de nem tökéletes – a küszöb érzékenysége befolyásolja az eredményt

Használt technológiák

Python 3

Könyvtárak: torch, torchvision, numpy, matplotlib

# Következtetések

Az autoencoder hatékonyan tanulja meg a MNIST számjegyek kompakt reprezentációját.

A rekonstrukciós hibán alapuló megközelítés alkalmas anomáliák detektálására.

A módszer továbbfejleszthető például variációs autoencoder (VAE) vagy mélyebb architektúrák alkalmazásával.
