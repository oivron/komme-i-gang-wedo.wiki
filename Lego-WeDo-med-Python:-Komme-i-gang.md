# Lego WeDo med Python: Komme i gang
 
## Innledning

I denne veilederen forklarer vi hvordan du kommer i gang med å programmere Lego WeDo 2.0 med Python i Visual Studio Code for Windows. Visual Studio Code er en kildekode-editor, det vil si et program som brukes til å skrive tekstbasert programkode. Dette er en løsning som er godt egnet for elever som bruker skjermleser. For veldig mange elever med synsnedsettelse, er tekstbasert programmering det eneste som fungerer. Men løsningen passer også fint for andre elever som har nytte av å bruke tekstbasert programmering.

Lego WeDo 2.0 er et Lego-sett som kan brukes til å bygge mange forskjellige figurer. Du finner en oversikt her: [https://education.lego.com/en-us/product-resources/wedo-2/downloads/building-instructions](https://education.lego.com/en-us/product-resources/wedo-2/downloads/building-instructions).

For å komme i gang må du først gå gjennom kapittelet om installasjon.

Husk at denne veilederen ikke gir noen innføring i bruk av Python. Grunnleggende kunnskap om tekstprogrammering eller Python anbefales. Det finnes mange ressurser som kan gi deg en god introduksjon til dette programmeringsspråket. Det finnes også tilbud om videreutdanning flere steder. Et eksempel er Universitetet i Oslos tilbud ProFag. ProFag tilbyr etterutdanning i programmering med kursrekke for henholdsvis ungdomsskolen og videregående skole. Alle ressursene til kursene ligger åpne på universitetets nettsider.

## Installasjon

Det første du trenger er selve Python-systemet. Det er en verktøykasse som inneholder forskjellige standard Python-verktøy. Uten den kan ikke datamaskinen forstå Python. Når Python er på plass, kan du installere Visual Studio Code som brukes til å skrive programmene dine. Deretter må du opprette en mappe i Visual Studio Code der programmene dine skal ligge. Du må deretter installere en extensions som danner en kobling mellom Visual Studio Code og Python-systemet. Extensions er utvidelser til Visual Studio Code som gir deg funksjonalitet som programmet ikke har som standard. Til slutt trenger du Python-modulen som gjør at du kan skrive WeDo-instruksjoner med Python-kode.

### Python

![Installasjonsveiviser for Python](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/python.png)

1. Last ned Python 3 fra [python.org/downloads](https://python.org/downloads).
2. Kryss av for **Add Python to PATH**.
3. Kjør installasjonen ved å velge **Install Now**.
4. Velg **Close** når installasjonen er ferdig.

### Visual Studio Code

![Startskjerm for Visual Studio Code](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/Visual%20Studio%20Code.png)

#### Installasjon
1. Last ned Visual Studio Code fra [code.visualstudio.com](https://code.visualstudio.com).
2. Kjør installasjonen.
3. Velg **I accept the agreement** og behold standardvalgene gjennom hele veiviseren.
4. Åpne programmet.

![Knappen Open Folder i Visual Studio Code](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/VSCode%20Open.png)

#### Legg til mappe
5. Åpne Explorer (**Ctrl+Shift+E**) og legg merke til at du får fram et nytt felt til venstre i programvinduet.
6. I Explorer-feltet vil det stå: «You have not yet opened a folder».
7. Velg knappen **Open Folder** eller bruk **Ctrl+K** etterfulgt av **Ctrl+O**.

![Åpne-dialog i Visual Studio Code](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/Open%20dialog.png)

8. Du får fram en dialogboks. Opprett en ny mappe og gi den et beskrivende navn. Gå inn i den nye mappen og velg deretter knappen **Velg mappe**.

![Explorer-feltet i Visual Studio Code](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/VSCode%20Explorer.png)

9. Mappen du valgte åpnes nå i Explorer-feltet i Visual Studio Code. Alle filer du oppretter blir lagret i denne mappen.

![Extension-feltet i Visual Studio Code](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/VSCode%20Extension.png)

#### Legg til extensions
10. Åpne nå Extensions (**Ctrl+Shift+X**). Dette gir deg et nytt felt til venstre i programvinduet.
11. Søk etter «python» fra søkefeltet øverst i dette feltet. Installer utvidelsen **Python** fra **Microsoft** ved å velge den grønne Install-knappen.
12. Start Visual Studio Code på nytt.

### Installer WeDo 2.0-modulen
1.	For å kunne programmere WeDo med Python, trenger du en WeDo-modul som gir deg de Python-instruksjonene du trenger. Gå til terminal i Visual Studio Code (**Ctrl+Ø**). Først kan det være lurt å oppgradere verktøyet setuptools. Skriv følgende etterfulgt av Enter:

    ```
    pip install --upgrade setuptools
    ```
 
2.	Installer så WeDo 2.0-modulen for Python fra samme terminal med:

    ```
    pip install wedo2
    ```

## Tilkobling med Bluetooth
![Bluetooth-innstillinger](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/Visual%20Studio%20Code.png)

Datamaskinen kommuniserer med WeDo 2.0 via Bluetooth. Men å bruke WeDo med Python fungerer ikke på samme måte som når du bruker WeDo-appen. Du er nødt til å bruke en USB Bluetooth-dongle eller adapter som kalles BLE112. Denne selges som tilbehør til WeDo 2.0-settet.

### Koble til BLE112

1.	Gå inn på Innstillinger (**Win+I**) > Enheter > Bluetooth og andre enheter.
2.	Koble BLE112 til en USB-inngang på datamaskinen.
3.	Donglen vil typisk komme fram som «Seriell USB-enhet (COM 6)» eller tilsvarende.
4.	Deaktiver Bluetooth! BLE112 vil ikke fungere så lenge Bluetooth er aktiv.

## Komme i gang med programmering
[Her finner du oppgaver for Lego WeDo med Python](https://github.com/oivron/Oppgaver-og-undervisningsopplegg/blob/main/WeDo/Komme%20i%20gang%20med%20Lego%20WeDo.md).
 
## Tillegg A: Hurtigtaster
<details>
<summary>Klikk for å utvide.</summary>

Visual Studio Code har mange hurtigtaster, men strengt tatt trenger man ikke så mange for å bruke programmet.

### Generelle

| Kommando | Hurtigtast |
| ----------- | ----------- |
| Ny fil | **Ctrl+N** |
| Lagre fil | **Ctrl+S** |
| Åpne fil | **Ctrl+O** |
| Overføre program til WeDo | **Ctrl+F5** |
| Problems (feil og advarsler) | **Ctrl+Shift+M** |
| Gå til terminal | **Ctrl+Ø** |
| Gå til editor (fil) | **Ctrl+1** |

### Tillegg for elever som leser visuelt

| Kommando | Hurtigtast |
| ----------- | ----------- |
| Color Theme (fargeoppsett) | **Ctrl+K, Ctrl+T** |
| File Icon Theme (visning av ikoner) | **Ctrl+Shift+P**, søk etter “file icon theme” |
| Zoom | **Ctrl++/Ctrl+-** |
| Zen mode (enkelt oppsett) | **Ctrl+K, Z** |
| Sidebar vis/skjul | **Ctrl+B** |
| Panel vis/skjul | **Ctrl+J** |

Visual Studio Code hurtigtaster: [code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf).
</details>

## Tillegg B: Dokumentasjon
<details>
<summary>Klikk for å utvide.</summary>

Dette omfatter det meste av dokumentasjonen. Men det finnes noen flere muligheter med tiltsensor og avstandssensor som ikke er tatt med her.

### Påkrevde instruksjoner
```
from wedo2.smarthub import Smarthub

hub = Smarthub()
```

Først trenger vi en import-setning som gir oss tilgang til alle wedo-sakene. Den andre setningen er litt vanskelig å forklare, men betyr på en måte at vi tar i bruk Smarthub i koden vår. Og vi kaller den bare hub.

### turn_motor

```
# power: -100..100
turn_motor(power)
```

Hastighet bestemmes av et tall mellom 0 og 100. Negative verdier kjører motoren mot klokka, positive med klokka.

### motor_brake

```
motor_brake()
```

Stopper motoren umiddelbart.

### motor_drift

```
motor_drift()
```

Stopper motoren, men ikke umiddelbart. Treghet kan medføre at motoren fortsetter å gå en kort stund.

### play_note

```
# number of note (1 = C, 2 = C#, 3 = D, ..., 12 = B)
# number of octave (1..6)
# duration (0..65536 milliseconds)
play_note(note, octave, duration)
```

Eksempel: for å spille en firestrøken E i 2 sekunder, må du bruke følgende kommando: play_note(5, 4, 2000).

### play_frequency

```
# frequency (0..1500 Hz)
# duration (0..65536 milliseconds)
play_frequency(frequency, duration)
```

### stop_playing

```
stop_playing()
```

Hvis Smarthub spiller en tone, vil denne kommandoen stoppe avspillingen.

### get_object_distance

```
get_object_distance()
```

Avstandssensoren må først monteres på roboten. Sensoren angir avstanden til hindringen foran. Avstanden angis i verdier mellom 0 og 9. Verdien 10 betyr at det ikke er noen hindring.

#### Eksempel
```
if hub.get_object_distance() == 10: # Ingen hindring foran.
    hub.turn_motor(50) # Kjør forover med 50% hastighet.
elif hub.get_object_distance() < 10: # Hindring foran.
    hub.turn_motor(-20) # Kjør bakover med 20% hastighet.
```

### get_tilt

```
get_tilt()
```

Tiltsensoren (eller vippesensoren) må først monteres på roboten. Verdiene som brukes:
- 0 - Ikke vippet
- 3 - Vippet bakover
- 5 - Vippet mot høyre
- 7 - Vippet mot venstre
- 9 - Vippet forover
- 10 - Tilt Ukjent

#### Eksempel

Når man endrer stilling på tiltsensoren, vil get_tilt() returnere forskjellig verdier (se lite over). Dette kan vi utnytte. Stillingen sensoren har, kan brukes til å bestemme hva som skal skje.

```
if hub.get_tilt() == 9:
    hub.turn_motor(40) # Kjør forover
elif hub.get_tilt() == 3:
    hub.turn_motor(-40) # Kjør bakover
```

### disconnect

```
disconnect()
```

Kobler fra Smarthub.
</details>

## Tillegg C: Ressurser
<details>
<summary>Klikk for å utvide.</summary>

- Visual Studio Code hurtigtaster: [https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf)
</details>