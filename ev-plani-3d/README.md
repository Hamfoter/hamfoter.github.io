# Ev planı 3D

Referans bir kat planı görselinden yorumlanan 7,2 × 10 m'lik ev, iki versiyonda:

- **Plan A – Açık plan:** mutfak, yemek ve oturma alanı tek hacimde
- **Plan B – Bölümlü:** mutfak, yemek odası ve oturma odası duvar ve kapılarla ayrılmış

Her iki planda da merdiven, WC, giriş kapısı ve dış basamaklar var.

## İçerik

| Dosya | Açıklama |
|---|---|
| `index.html` | Döndürülebilir 3D model (three.js). Sürükleyerek döndür, iki parmakla yakınlaş. |
| `img/ev_plani_2D.png` | AutoCAD 2D planlar (A ve B) |
| `img/ev_plani_3D.png` | AutoCAD 3D model, Conceptual görünüm |
| `img/ev_render.png` | AutoCAD render |
| `img/ev_3D_SE/SW/NE/NW.png` | Dört köşeden izometrik görünümler |
| `img/ev_3D_UST.png` | Üstten görünüm |
| `autocad/ev_plani.lsp` | AutoCAD'de planı çizen AutoLISP: `EVPLAN` (2D), `EV3D` (3D) |
| `autocad/ev_goruntu.lsp` | Görünümleri PNG'ye aktaran AutoLISP: `EVPNG`, `EVRENDER` |

## AutoCAD'de kullanım

1. acadiso şablonuyla yeni bir çizim aç.
2. Komut satırına `(load "ev_plani.lsp")` yaz (dosyanın tam yolunu kullan).
3. `EVPLAN` → 2D planlar, `EV3D` → 3D model.

Birimler milimetre. Ölçüler görselden yaklaşık olarak alınmıştır.
