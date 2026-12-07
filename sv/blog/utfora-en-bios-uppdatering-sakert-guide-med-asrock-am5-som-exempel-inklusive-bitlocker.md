---
title: "Utför en BIOS-uppdatering säkert: guide med ASRock AM5 som exempel, inklusive BitLocker-förberedelser"
navTitle: "BIOS-uppdatering"
description: "Det kompletta förloppet för en BIOS-uppdatering med ett ASRock AM5-kort som exempel: fastställ versionen, verifiera nedladdningen med hash, pausa BitLocker korrekt, starta till UEFI (även om F2 inte fungerar), uppdatera med Instant Flash och konfigurera inställningarna förnuftigt efter uppdateringen."
date: "2026-08-26"
kategorie: "PC & hårdvara"
timeToRead: "8 min läsning"
themen:
  - pc-hardware
produkte:
  - "windows-client"
protokolle:
  - "troubleshooting"
  - "releases"
slug: "utfora-en-bios-uppdatering-sakert-guide-med-asrock-am5-som-exempel-inklusive-bitlocker"
translationId: "article-82840b2d159b9367"
translationOf: bios-update-asrock-am5-sicher-durchfuehren
translationSourceHash: 693d7d55af58fea2ae7ba9895836705e3410320ba2712113d29ab25ae6c1a213
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T03:23:41.838Z
translationReview: automatic
url: https://rafaelpfister.ch/sv/blog/utfora-en-bios-uppdatering-sakert-guide-med-asrock-am5-som-exempel-inklusive-bitlocker
---

En BIOS-uppdatering är en av de underhållsåtgärder som sällan behövs och därför väcker frågor varje gång: Vilken version är rätt, hur får man den säkert till moderkortet, och vad behöver göras före och efter? Den här guiden dokumenterar hela förloppet med ett ASRock A620I Lightning WiFi (AM5-sockel) och tillverkarens egen metod Instant Flash som exempel. Stegen kan tillämpas på alla moderna moderkort, medan de kritiska punkterna (BitLocker, Fast Boot, återställning av inställningar) är oberoende av tillverkare.

## När en BIOS-uppdatering är motiverad

Tre skäl motiverar ingreppet. För det första säkerhetsfixar: Firmware-sårbarheter kan endast åtgärdas genom en BIOS-uppdatering, och tillverkarnas ändringsloggar beskriver dem oftast bara kortfattat. För det andra kompatibilitet: Stöd för nya CPU-generationer och förbättrad minneskompatibilitet kommer enbart via nya firmware-versioner, på AM5 via AMD:s AGESA-referensfirmware, som korttillverkarna bäddar in i sina BIOS-versioner. För det tredje stabilitet: Om ett system startar om spontant och händelseloggen bara registrerar Kernel-Power 41 med `BugcheckCode=0`, har kraschen skett på hårdvaru- eller firmwarenivå utan Windows inblandning; vanliga orsaker är instabila spänningar och minnesträning, och det är just denna nivå som AGESA-utgåvor underhåller. Poster som "Improve memory compatibility and system stability" eller omarbetad EXPO-hantering i ändringsloggarna signalerar att en uppdatering hanterar sådana problem. Om ett system däremot är stabilt och inte påverkas av de åtgärdade sårbarheterna är det rimligt att avvakta; en BIOS-uppdatering utan anledning är en risk utan motvärde.

## Steg 1: Fastställ aktuellt läge

Innan du laddar ner något behöver du två uppgifter: exakt moderkortsmodell och installerad BIOS-version. PowerShell ger båda utan omstart:

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Manufacturer, Model
Get-CimInstance Win32_BIOS | Select-Object SMBIOSBIOSVersion, ReleaseDate
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `Win32_ComputerSystem` | Positionsargumentet ClassName: CIM-klass med systemets tillverkare och modell |
| `Win32_BIOS` | CIM-klass med firmware-information, inklusive version och datum |
| `Select-Object <eigenschaften>` | begränsar utdata till de angivna egenskaperna |

</details>

Anteckna versionen. Du behöver den senare för att kontrollera resultatet, och när du läser ändringsloggarna vill du veta vilka versioner du hoppar över.

## Steg 2: Ladda ner BIOS och verifiera kontrollsumman

Ladda endast ner BIOS från tillverkarens produktsida, aldrig från tredjepartsportaler. ASRock publicerar SHA256-kontrollsumman för varje version; jämför den efter nedladdningen innan filen ens kommer i närheten av ett USB-minne:

```powershell
Get-FileHash .\A620I_Lightning_WiFi_4.43.zip -Algorithm SHA256
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `.\A620I_…_4.43.zip` | Positionsargumentet Path: filen som ska kontrolleras |
| `-Algorithm SHA256` | Hash-algoritm; måste motsvara den kontrollsumstyp som tillverkaren har publicerat |

</details>

Om värdet inte stämmer med tillverkarens uppgift är nedladdningen skadad eller manipulerad: flasha inte. Efter uppackning återstår en enda ROM-fil, i exemplet `A62IRW_4.43.ROM` med 32 MB.

## Steg 3: Förbered USB-minnet

Flash-mekanismen i UEFI (hos ASRock "Instant Flash", hos andra tillverkare Q-Flash, EZ Flash eller M-Flash) läser USB-minnet direkt från firmware. Det innebär att endast FAT32 identifieras tillförlitligt, inte NTFS eller exFAT. Nästan alla färdigköpta USB-minnen är redan FAT32; du kan kontrollera det så här:

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=2" |
  Select-Object DeviceID, FileSystem, VolumeName
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `Win32_LogicalDisk` | CIM-klass för logiska enheter |
| `-Filter "DriveType=2"` | WQL-filter för flyttbara datamedia; döljer hårddiskar och CD-enheter |
| `Select-Object DeviceID, FileSystem, VolumeName` | visar enhetsbokstav, filsystem och volymnamn |

</details>

Kopiera ROM-filen till USB-minnets rotkatalog. Omformatering behövs bara om filsystemet inte passar. USB-minnets storlek är oväsentlig; filen är mindre än alla vanliga kapaciteter i dag.

En anmärkning om metodvalet: Många kort erbjuder dessutom en BIOS Flashback-knapp, som flashar utan CPU och utan fungerande system. Det är räddningsvägen för ett kort som inte längre startar. För ett fungerande system är Instant Flash i UEFI den rätta och enklare vägen. Windows-baserade flashverktyg behövs varken eller rekommenderas på aktuella plattformar.

## Steg 4: Pausa BitLocker, annars riskerar du att behöva återställningsnyckeln

Detta är punkten som saknas i många guider. Om systemdisken är krypterad med BitLocker (i Windows 11 ofta automatiskt aktiverat med Microsoft-konto) kopplar BitLocker nyckeln till TPM:s mätvärden. En BIOS-uppdatering ändrar dessa mätvärden, och vid nästa start begär Windows den 48-siffriga återställningsnyckeln. Den som inte har den tillgänglig står inför ett oåtkomligt system.

BitLocker har en egen mekanism för detta scenario. I PowerShell med administratörsbehörighet:

```powershell
Suspend-BitLocker -MountPoint C: -RebootCount 2
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `-MountPoint C:` | den berörda volymen, här systemdisken |
| `-RebootCount 2` | antal omstarter som skyddet förblir pausat (0 till 15; 0 = tills det återaktiveras manuellt) |

</details>

Värdet 2 täcker båda kommande omstarterna (en gång till UEFI, en gång efter flashningen); därefter återaktiveras skyddet automatiskt och förseglar nyckeln mot de nya mätvärdena. Kontrollera oavsett detta i förväg att återställningsnyckeln går att hitta, exempelvis i Microsoft-kontot på aka.ms/myrecoverykey eller via `manage-bde -protectors -get C:`.

## Steg 5: Kom in i UEFI, även om F2 inte reagerar

Den klassiska vägen via F2 eller Del vid uppstart misslyckas ofta på moderna system: När Fast Boot är aktiverat initierar firmware USB-tangentbordet först efter POST, så tangenttryckningen registreras inte. Du är dock inte beroende av tangenten: Windows kan styra nästa omstart direkt till UEFI-inställningarna. I PowerShell med administratörsbehörighet:

```powershell
shutdown /r /fw /t 5
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `/r` | startar om i stället för att stänga av |
| `/fw` | ställer in firmware-variabeln som leder nästa start direkt till UEFI-inställningarna; endast tillsammans med ett avstängningsalternativ som `/r`, kräver administratörsbehörighet |
| `/t 5` | väntetid i sekunder före körning |

</details>

Om kommandot rapporterar fel 203 ("The system could not find the environment option that was entered") saknas nästan alltid administratörsbehörighet: Utan höjda behörigheter får processen inte ställa in den nödvändiga firmware-variabeln, och felmeddelandet anger inte denna orsak. En andra möjlig väg utan firmware-variabel går via återställningsmiljön: `shutdown /r /o`, sedan Felsökning, Avancerade alternativ, UEFI-firmwareinställningar.

## Steg 6: Flasha med Instant Flash

I UEFI hittar du Instant Flash i verktygsmenyn. Verktyget listar alla ROM-filer på USB-minnet; efter valet kontrollerar det filen, flashar och startar om automatiskt. Under dessa få minuter gäller den enda strikta regeln i hela processen: Avbryt inte strömförsörjningen och stäng inte av datorn. En avbruten flashning är det enda steget i denna guide som faktiskt kan göra kortet obootbart (och då kräver den nämnda Flashback-räddningsvägen).

## Steg 7: Efterarbete, eftersom uppdateringen återställer allt

Efter flashningen återställs samtliga BIOS-inställningar till fabriksinställningar. Det är avsiktligt och ger en diagnostisk möjlighet: RAM-minnet körs nu utan EXPO-profil i JEDEC:s grundhastighet. Om du flashade på grund av stabilitetsproblem bör du medvetet låta det vara så i en till två veckor. Om krascherna uteblir var minnesprofilen inblandad, och du kan testa EXPO igen med den nya firmwaren. Skillnaden i vardagsbruk mellan 4800 och 6000 MT/s märks knappt utanför riktmärken; en stabil dator är värd varje benchmark-poäng.

Två inställningar är ändå värda ett besök i UEFI: Den som haft omstarter vid tomgång kan under Advanced, AMD CBS ställa alternativet "Power Supply Idle Control" till "Typical Current Idle"; det mildrar en känd inkompatibilitet mellan vissa nätaggregat och Ryzen-processornas djupa tomgångslägen. Och den som framöver vill öppna inställningarna med F2 igen kan stänga av Fast Boot.

Kontroll av resultatet tillbaka i Windows:

```powershell
Get-CimInstance Win32_BIOS | Select-Object SMBIOSBIOSVersion
Get-CimInstance Win32_PhysicalMemory |
  Select-Object PartNumber, ConfiguredClockSpeed
manage-bde -status C:
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `Win32_BIOS` | CIM-klass med firmware-versionen; `SMBIOSBIOSVersion` måste nu visa den nya versionen |
| `Win32_PhysicalMemory` | CIM-klass för minnesmodulerna; `ConfiguredClockSpeed` visar den faktiska hastigheten i MT/s |
| `-status` | manage-bde: visar volymens krypterings- och skyddsstatus |
| `C:` | positionsargument: volymen som ska kontrolleras |

</details>

Den första raden måste visa den nya versionen, den andra den förväntade minneshastigheten, och BitLocker måste åter rapportera "Skydd aktiverat". Därmed är uppdateringen genomförd och dokumenterad. Om flashningen gjordes på grund av stabilitetsproblem visar först observation under de följande veckorna om de har åtgärdats, enklast genom att kontrollera nya Kernel-Power-41-poster i systemets händelselogg.

## Källor

1.  [ASRock A620I Lightning WiFi, BIOS-nedladdningar](https://pg.asrock.com/mb/AMD/A620I%20Lightning%20WiFi/index.asp#BIOS): Versionslista med ändringsloggar, SHA256-kontrollsummor och de uppdateringsmetoder som stöds av exempelkortet.

2.  [Microsoft Learn: Suspend-BitLocker](https://learn.microsoft.com/en-us/powershell/module/bitlocker/suspend-bitlocker): Referens för att pausa BitLocker-skyddet, inklusive parametern RebootCount.

3.  [Microsoft Learn: Advanced troubleshooting for Event ID 41](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/event-id-41-restart): Förklaring av Kernel-Power 41 och betydelsen av BugcheckCode 0.

4.  [Microsoft Learn: shutdown-kommandot](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/shutdown): Dokumentation av parametrarna /fw och /o för omstart till UEFI respektive återställningsmiljön.
