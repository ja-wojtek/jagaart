# JAGA ART

Strona Jagi: murale, malowanie ścian, obrazy i ilustracje na zamówienie. Statyczny HTML/CSS/JS, bez kroku budowania, hostowany na GitHub Pages.

Na żywo: <https://ja-wojtek.github.io/jagaart/>

| Ścieżka | Co to jest |
|---|---|
| [`/`](index.html) | Strona główna: murale, galeria obrazów, „Dlaczego warto?”, o mnie, kontakt. Linkuje do galerii 3D (nawigacja, sekcja obrazów, stopka) |
| [`/3d/`](3d/index.html) | Wirtualna sala w three.js (z CDN jsDelivr), z powrotem na stronę główną. Gdy nie może wystartować (brak WebGL, zablokowany CDN, błąd wczytania), pokazuje komunikat z linkiem do strony głównej |
| [`/klasyczna/`](klasyczna/index.html) | Przekierowanie na `/` — stary adres z czasów wyboru wersji |

## Struktura

```
index.html          strona główna
3d/                 galeria 3D
klasyczna/          przekierowanie na stronę główną
assets/img/         zdjęcia do strony: <nazwa>-800.jpg i <nazwa>-1600.jpg (srcset)
materialy/          oryginały zdjęć i teksty — lokalnie, poza repo (.gitignore)
```

## Podgląd lokalny

Galeria 3D przekazuje zdjęcia do WebGL, a przeglądarki blokują to przy otwieraniu pliku z dysku (`file://`). Uruchom serwer w katalogu repo:

```
python -m http.server
```

i otwórz <http://localhost:8000>.

## Edycja treści

- **Strona główna:** treść bezpośrednio w [`index.html`](index.html).
- **Galeria 3D:** obiekty `WORKS`, `ABOUT`, `WHY`, `CONTACT` na początku skryptu w [`3d/index.html`](3d/index.html).
- **Nowe zdjęcie:** zmniejsz do szerokości 800 i 1600 px (JPEG, jakość ~80), wrzuć do `assets/img/` i podepnij w obu wersjach.

## Do uzupełnienia

- telefon, Instagram, adres pracowni: na razie ukryte, dopisz w sekcji kontaktu (`.contact__alt`) i dodaj link Instagram w stopce,
- prawdziwe tytuły obrazów (obecne są robocze),
- klucz Web3Forms: po założeniu skrzynki `kontakt@jagaart.com` wygeneruj klucz na web3forms.com i wpisz go w `W3F_KEY` w [`index.html`](index.html). Do tego czasu formularz waliduje pola i niczego nie wysyła.
