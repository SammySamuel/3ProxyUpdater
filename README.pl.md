[English](README.md) | **Polski**

# 3ProxyUpdater

Wydania instalatora **3proxy-panel**, panelu dla Windows, który konfiguruje i nadzoruje lokalne
[3proxy](https://github.com/3proxy/3proxy). W tym repozytorium są tylko wydania oraz `latest.json`, plik, z którego
zainstalowany panel dowiaduje się o nowej wersji.

**[Pobierz najnowsze wydanie](https://github.com/SammySamuel/3ProxyUpdater/releases/latest)**

## Wymagania

- Windows 10 lub 11, 64-bit
- uprawnienia administratora

## Instalacja

1. Pobierz `3proxy-panel-setup-<wersja>.exe` z najnowszego wydania.
2. Uruchom go i przejdź przez kreator (po angielsku lub po polsku).

Instalator jest podpisany własnym certyfikatem autora, dlatego Windows może pokazać „nieznany wydawca”.

## Aktualizacje

Od wersji 2.5.0.0 panel sprawdza nowe wydanie przy otwarciu. Można też wybrać **Pomoc → Sprawdź aktualizacje**.
Bez Twojej zgody nic się nie instaluje. Pobrany plik jest sprawdzany (SHA-256 i podpis), zanim zostanie uruchomiony.

**Zainstaluj ręcznie** (uruchom nowy instalator na istniejącej instalacji, bez odinstalowywania), gdy:

- masz wersję starszą niż 2.5.0.0: nie ma aktualizatora. Nie odinstalowuj jej najpierw, deinstalator wersji do
  2.4.1.0 nie działa;
- sprawdzanie aktualizacji zawodzi na komputerze, który łączy się z GitHubem tylko przez 3proxy panelu
  (poprawione w 2.5.0.4).

Ustawienia, zapisane hasło i logi zostają.

## Dostęp do sieci

Aktualizacja wymaga dostępu HTTPS do `github.com`, `objects.githubusercontent.com` i
`release-assets.githubusercontent.com`.

## Komponenty zewnętrzne

Paczka zawiera [3proxy](https://github.com/3proxy/3proxy), Qt / PySide6 (LGPL) i inne komponenty, każdy na własnej
licencji.
