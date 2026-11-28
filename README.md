# JAGA ART

Strona Jagi: murale, malowanie ścian, obrazy i ilustracje na zamówienie. Statyczny HTML/CSS/JS, bez kroku budowania, hostowany na GitHub Pages.

## Wersje

| Ścieżka | Co to jest |
|---|---|
| [`/`](index.html) | Wybór wersji |
| [`/klasyczna/`](klasyczna/index.html) | Przewijana strona: murale, galeria obrazów, „Dlaczego warto?”, o mnie, kontakt |
| [`/3d/`](3d/index.html) | Wirtualna sala w three.js (z CDN jsDelivr). Gdy nie może wystartować (brak WebGL, zablokowany CDN, błąd wczytania), pokazuje komunikat z linkiem do wersji klasycznej |

## Struktura

```
index.html          wybór wersji
klasyczna/          wersja przewijana
3d/                 galeria 3D
assets/img/         zdjęcia do strony: <nazwa>-800.jpg i <nazwa>-1600.jpg (srcset), podglądy do strony wyboru
materialy/          oryginały zdjęć i teksty — lokalnie, poza repo (.gitignore)
```

## Podgląd lokalny

Galeria 3D przekazuje zdjęcia do WebGL, a przeglądarki blokują to przy otwieraniu pliku z dysku (`file://`). Uruchom serwer w katalogu repo:

```
python -m http.server
```

i otwórz <http://localhost:8000>.

## Edycja treści

- **Wersja klasyczna:** treść bezpośrednio w [`klasyczna/index.html`](klasyczna/index.html).
- **Galeria 3D:** obiekty `WORKS`, `ABOUT`, `WHY`, `CONTACT` na początku skryptu w [`3d/index.html`](3d/index.html).
- **Nowe zdjęcie:** zmniejsz do szerokości 800 i 1600 px (JPEG, jakość ~80), wrzuć do `assets/img/` i podepnij w obu wersjach.

## Do uzupełnienia

- e-mail, telefon, Instagram (obecnie `adres@email.pl` i placeholdery),
- prawdziwe tytuły obrazów (obecne są robocze),
- podłączenie formularza kontaktowego (teraz tylko waliduje pola i niczego nie wysyła).
