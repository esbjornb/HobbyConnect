# HobbyConnect

Egen ersättning för det nedlagda 2G/3G-modemet (Hobby Connect) i en Hobby 660 KFU av 2023 års modell.
En ESP32 pratar Bluetooth med husvagnens manöverpanel (Toptron CI-BUS) och gör ljus, Truma-värme,
varmvatten, kyl och givare tillgängliga i Home Assistant. Därifrån nås husvagnen från iPhone, även på distans.

Protokollet hanteras av communitykomponenten
[lukx/esphome-fendt-caravan](https://github.com/lukx/esphome-fendt-caravan), som hämtas vid bygget
(fäst på en känd commit). Den är testad på andra Hobby- och Fendt-vagnar men ännu inte på 660 KFU.

## Det här behövs

- Ett ESP32-S3-kort, t.ex. ESP32-S3-DevKitC-1 (ca 150 kr), och en USB-kabel.
- En dator med [ESPHome](https://esphome.io/guides/installing_esphome/) (`pip install esphome`).
- Wi-Fi i husvagnen (senare 4G-routern) eller telefonens surfzon för första testet.

## Kom igång

1. **Hemligheter.** `cd esphome && cp secrets.example.yaml secrets.yaml` och fyll i Wi-Fi och lösenord.
   Generera API-nyckeln med kommandot som står i filen. `secrets.yaml` checkas aldrig in.
2. **Hitta husvagnens adress.** Anslut ESP32:n med USB nära husvagnen och kör
   `esphome run discovery.yaml`. Loggen visar en rad som börjar med `TRÄFF`, till exempel
   `DE:00:24:50:64:61 ... 'MyHobby Data'`. Skriv in adressen som `caravan_mac` i `secrets.yaml`.
3. **Flasha bryggan.** Stäng Hobby-appen på telefonen och kör `esphome run hobby-660kfu.yaml`.
   I loggen ska du se `Notified value: ...` när panelen svarar.
4. **Testa utan Home Assistant.** Öppna `http://hobby-caravan.local` (eller ESP32:ns IP-adress)
   i webbläsaren, logga in som `admin` med `web_password` och prova att tända en lampa.
5. **Anpassa ljuset.** Tryck på knappen *Läs alla variabler* och leta efter `LIGHT_` i loggen.
   Lägg till eller ta bort lampor under `light:` i `hobby-660kfu.yaml` så att de matchar er vagn.
6. **Home Assistant.** När Home Assistant finns på plats hittas enheten automatiskt.
   Ange API-nyckeln från `secrets.yaml` när den läggs till.

## Heartbeat-lysdiod

Kortets inbyggda RGB-lysdiod blinkar långsamt grönt (cirka fyra sekunder per blink) så länge bryggan
är ansluten till manöverpanelen via Bluetooth. Den är släckt när anslutningen saknas.
Blinkningen visar att Bluetooth-länken är uppe, inte att panelen har godkänt handskakningen.

Lysdioden sitter på GPIO48 eller GPIO38 beroende på kortversion, och båda styrs. Sitter den på ett
annat stift ändrar du `heartbeat_pin_a` i `hobby-660kfu.yaml`. På vissa kortkopior måste en
lödbygel märkt `RGB` slutas innan lysdioden fungerar.

## Kända begränsningar

- Panelen tar troligen bara emot en Bluetooth-anslutning åt gången, så Hobby-appen kan bli utelåst
  medan ESP32:n är ansluten.
- Komponenten skickar ett fast enhets-ID i handskakningen. Svarar panelen med `BT_STOP` behöver det
  undersökas vidare.
- AC (t.ex. Truma Aventa) stöds inte av komponenten i dag.
- Lampornas namn i protokollet stämmer inte alltid med vilken lampa som faktiskt tänds.

## Bygg i CI

GitHub Actions kompilerar båda konfigurationerna med påhittade hemligheter vid varje ändring
i `esphome/`, så att fel syns innan något flashas.
