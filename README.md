[QUVAN](https://quvan.sk/) &nbsp; / &nbsp; **Slovenčina** &nbsp;·&nbsp; [English](./README.en.md)

# Sinq

**Zálohuj herné pozície a pokračuj na druhom počítači bez vytvárania účtu.**

Windows &nbsp; · &nbsp; Predbežné vydanie 0.2.29

[Poznámky k vydaniu a stiahnutie](https://github.com/QUVAN-Labs/Sinq/releases/tag/0.2.29) &nbsp;·&nbsp; [Nahlásiť problém](https://github.com/QUVAN-Labs/Sinq/issues)

> [!WARNING]
> **Pred preinštalovaním si odlož lokálne zálohy mimo priečinka Sinq.** Inštalátor 0.2.29 vymaže miestne zálohy Sinq, nastavenia a párovania. Pôvodné pozície v hrách zostanú zachované. Údaje v cloude sa automaticky nevymažú. Inštalátor je bez digitálneho podpisu.

## Čo dokáže

- **Zálohy na pozadí.** Sinq sleduje priečinky vybraných hier aj po zatvorení okna. Lokálne zálohy fungujú aj bez internetu.
- **Prepojenie počítačov.** Sinq Pair používa jednorazový šesťmiestny kód. Prenos cez Sinq Cloud sa po výpadku spojenia skúsi znova.
- **História verzií.** V časti **Settings** môžeš zálohu spustiť ručne alebo obnoviť staršiu verziu do nového priečinka.

![Knižnica hier, zariadenia, nastavenia a párovanie v štyroch témach Sinq](./prehlad.png)

*Štyri témy Sinq s ukážkovými údajmi.*

## Ako začať

1. V časti **Assets** otvor súbor `Sinq-Setup-0.2.29.exe`. Po preinštalovaní treba znova pridať hry a prepojiť počítače.
2. Vyber hru z katalógu alebo ukáž na priečinok s uloženými pozíciami. Na oboch počítačoch použi rovnaký názov hry aj verziu Sinq.
3. Na prvom PC otvor **Devices → Show code**. Na druhom vyber **Enter code** a zadaj kód do 20 minút. Počas párovania nechaj obe okná otvorené.
4. Po hraní hru zatvor. Pred spustením na druhom PC počkaj na dokončenie synchronizácie.

## Požiadavky a obmedzenia

Na párovanie a synchronizáciu potrebuješ internet a dostupnú službu Sinq Cloud. Pri vydaní 0.2.29 prebehli lokálne testy protokolu. Živá cloudová služba v tejto verzii nebola overená.

<details>
<summary>Ako Sinq vyberá verziu a chráni údaje</summary>

Pri rozdielnych verziách rozhoduje najnovší čas úpravy súborov. Sinq prenáša celý priečinok a staršiu miestnu kópiu zachová v histórii. Ak sa čas zhoduje a obsah líši, uloží obe verzie ako konflikt. Skontroluj hodiny na oboch PC. Otvorený súbor môže prenos pozdržať.

Podľa dokumentácie Sinq šifruje zálohy pred odoslaním. Súkromné kľúče zostávajú v počítači. Odobratie zariadenia zastaví jeho ďalší prístup k službe, lokálne kópie mu zostanú. Pri vyčerpaní kapacity cloudu ďalší zápis zlyhá.

</details>

[Archív technických poznámok](https://github.com/QUVAN-Labs/Sinq/blob/14bab61a15d7fb153dc009ae714edef56ca5eb12/README.md)

## Podpora

Uveď verziu Sinq a Windowsu, názov hry a postup, pri ktorom sa problém objaví. Zo záznamov odstráň párovacie kódy, kľúče a osobné údaje.

[GitHub Issues](https://github.com/QUVAN-Labs/Sinq/issues) &nbsp;·&nbsp; [support@quvan.sk](mailto:support@quvan.sk)

---

<sub>[QUVAN](https://github.com/QUVAN-Labs) &nbsp; / &nbsp; [Všetky aplikácie](https://quvan.sk/)</sub>
