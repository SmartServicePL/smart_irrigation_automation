<div align="center">

<img src="assets/logo.png" alt="Smart Service" width="160">

# Inteligentne podlewanie ogrodu (Smart Service)

### Podlewa od 1 do 12 sekcji wtedy, gdy ogród naprawdę potrzebuje wody, z bilansem wody liczonym osobno dla każdej sekcji.

<br>

[![Importuj blueprint do Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSmartServicePL%2Fsmart_irrigation_automation%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsmart_irrigation_automation%2Fsmart_irrigation.yaml)

[![Wersja](https://img.shields.io/github/v/release/SmartServicePL/smart_irrigation_automation?style=flat-square&label=wersja&color=1f6feb)](CHANGELOG.md)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025.4%2B-41bdf5?style=flat-square&logo=homeassistant&logoColor=white)
![Blueprint](https://img.shields.io/badge/typ-blueprint-555?style=flat-square)

**Polski** · [English](README.en.md)

</div>

---

## Co robi

- **Trwały bilans wody dla każdej sekcji:** codziennie dolicza zużycie wody przez rośliny (`ETc = ETo × Kc`), odejmuje tylko nowy, zmierzony opad i wodę podaną przez podlewanie. Bilans przetrwa restart Home Assistant. Bez stałych dni podlewania: start następuje, gdy pierwsza sekcja osiągnie próg dla swojej gleby i roślin.
- **Czas podlewania osobno dla każdej sekcji** z profilu zraszaczy (Rain Bird, Hunter albo własne mm/h), rodzaju gleby, roślin i ręcznej korekty.
- **Sterowniki mieszane w jednej automatyzacji:** natywne sekcje Rain Bird RC2 razem z zaworami i przekaźnikami Sonoff, Shelly lub ESPHome. Sekcje działają po kolei.
- **Pogoda z dowolnej encji `weather`** z prognozą dzienną (np. Met.no). Stacja pogodowa jest opcjonalna: jej czujniki mają pierwszeństwo przed prognozą. Opcjonalnie ETo z promieniowania słonecznego.
- **Bezpieczeństwo zaworów:** start bez potwierdzenia w ciągu 60 s kończy się poleceniem zamknięcia, każde zamknięcie jest potwierdzane i ponawiane, po restarcie Home Assistant otwarte sekcje `switch`/`valve` są zamykane, a nadzór czasu pracy zamyka sekcję otwartą dłużej niż maksymalny czas + 5 minut.
- **Opcje:** priorytet źródeł opadu, pomocnik z powodem ostatniej decyzji, cisza nocna, brak podlewania podczas koszenia, termin następnego podlewania w pomocniku, wpisy w Dzienniku.

Pełny opis działania: [docs/smart-irrigation.md](docs/smart-irrigation.md).

## Wymagania

- Home Assistant **2025.4.0** lub nowszy.
- Jedna encja `valve` albo `switch` na każdą sekcję.
- Encja `weather` z prognozą dzienną.
- Pomocnik `input_text` o maksymalnej długości `255` na trwały bilans wody. Jest wymagany, gdy którakolwiek sekcja to zwykły `switch`/`valve`; bez niego działają tylko sekcje Rain Bird RC2, które raportują historię pracy.
- Opcjonalnie: czujniki stacji pogodowej (opad, czujnik deszczu, temperatura, wiatr, UV), czujnik ETo, czujnik wilgotności gleby.

> **Ważne przy zwykłych przekaźnikach:** ustaw w urządzeniu sprzętowy limit czasu (Shelly **Auto OFF**, Sonoff **Inching** albo w ESPHome `on_turn_on` z `delay` i `switch.turn_off`). Home Assistant może zamknąć zawór tylko wtedy, gdy sam działa.

## Instalacja

### Import jednym kliknięciem

Blueprint jest w trzech językach. Działają tak samo, różnią się tylko teksty w edytorze, w powiadomieniach i w Dzienniku.

| Język | Import |
| --- | --- |
| Polski | [![Importuj polski blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSmartServicePL%2Fsmart_irrigation_automation%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsmart_irrigation_automation%2Fsmart_irrigation.yaml) |
| English | [![Importuj angielski blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSmartServicePL%2Fsmart_irrigation_automation%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsmart_irrigation_automation%2Fsmart_irrigation_en.yaml) |
| Deutsch | [![Importuj niemiecki blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSmartServicePL%2Fsmart_irrigation_automation%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsmart_irrigation_automation%2Fsmart_irrigation_de.yaml) |

### Ręcznie

**Ustawienia** → **Automatyzacje i sceny** → **Blueprinty** → **Importuj blueprint**, a następnie wklej adres:

```text
https://github.com/SmartServicePL/smart_irrigation_automation/blob/main/blueprints/automation/smart_irrigation_automation/smart_irrigation.yaml
```

Zmiana języka później: zaimportuj drugi plik, otwórz automatyzację, wybierz **Edytuj w YAML** i zmień `use_blueprint.path` na nową nazwę pliku. Ustawienia zostają bez zmian.

## Konfiguracja

1. Utwórz pomocnik **Tekst** o maksymalnej długości `255` i wybierz go jako **Helper - trwały bilans wody**. Nie edytuj jego wartości ręcznie. Pierwsze uruchomienie zaczyna od bezpiecznego, zerowego bilansu.
2. Wybierz liczbę sekcji (1–12), a dla każdej sekcji: nazwę, encję, rodzaj gleby, rośliny, typ zraszaczy i korektę czasu.
3. Wybierz encję pogody z prognozą dzienną, a jeśli masz stację pogodową, jej czujniki.
4. Opcjonalnie wybierz pomocnik `input_datetime` na termin następnego podlewania.

Pełna instrukcja: [docs/smart-irrigation.md](docs/smart-irrigation.md). Opis pól w innych językach: [docs/i18n](docs/i18n/README.md).

## Wsparcie

- Błędy i pomysły: [zgłoszenia na GitHubie](https://github.com/SmartServicePL/smart_irrigation_automation/issues)
- Kontakt: [kontakt.smart.service@gmail.com](mailto:kontakt.smart.service@gmail.com)
- Jeśli projekt Ci pomaga, możesz wesprzeć Smart Service: [wpłata przez Revolut](https://revolut.me/smartserwis)

> **Prywatność:** nie publikuj plików `.storage` Home Assistant, tokenów dostępu, dokładnego adresu domu, surowych odpowiedzi API ani zrzutów z prywatnymi szczegółami ogrodu.

Historia wersji: [CHANGELOG.md](CHANGELOG.md). Tłumaczenia powstają z polskiego blueprintu i katalogu tekstów [i18n/smart_irrigation.yaml](i18n/smart_irrigation.yaml).

---

<div align="center">

**[smartservice.net.pl](https://smartservice.net.pl)** · [kontakt.smart.service@gmail.com](mailto:kontakt.smart.service@gmail.com)

<sub>Licencja MIT. Rain Bird, Hunter, Shelly i Sonoff są znakami towarowymi ich właścicieli. © Smart Service Tczew.</sub>

</div>
