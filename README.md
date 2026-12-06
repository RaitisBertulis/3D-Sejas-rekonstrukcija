# 3D sejas rekonstrukcija

## Darba mērķis
Iegūt 3D sejas modeli no viena 2D fotoattēla, izmantojot gatavu rekonstrukcijas metodi.

## Izvēlētā metode
Izmantota **MICA** metode, jo tā rekonstruē individuālo sejas 3D ģeometriju.

Oriģinālais projekts: https://github.com/Zielon/MICA

## Ievades dati
Uzņemti divi fotoattēli:
- `frontal.jpg` — pretskats.
- `profile.jpg` — profils.

Attēli uzņemti ar neitrālu sejas izteiksmi un bez skaistuma filtriem. Pirms apstrādes pārbaudīta kvalitāte un orientācija, sākotnējie attēli ir apgriezti, atstājot pēc iespējas lielāku galvas daļu attēlā. Abu atjaunoto attēlu izmērs ir identisks. Sākotnējie fotoattēli saglabāti atsevišķi, bet MICA automātiski veica nepieciešamo sejas noteikšanu un izlīdzināšanu.

## Izmantotā vide
- Windows 11, WSL2, Ubuntu 22.04
- NVIDIA RTX 5070 Ti (16 GB)
- Python 3.10.12
- PyTorch 2.7.1, CUDA 12.8
- NumPy 1.26.4
- InsightFace 0.7.3
- ONNX Runtime 1.22.1

## Instalēšana
MICA lejupielādēta no GitHub un instalēta atsevišķā Python virtuālajā vidē.

Nepieciešami arī MICA apmācītie svari, FLAME2020 modelis un InsightFace modeļi `antelopev2` un `buffalo_l`. Tos iegūst atbilstoši [MICA instrukcijām](https://github.com/Zielon/MICA) un [FLAME vietnei](https://flame.is.tue.mpg.de/). Instalēšana un uzstādīšana veikta atbilstoši dokumentācijā norādītājai.

Lai nodrošinātu saderību ar RTX 5070 Ti, izmantota jaunāka PyTorch versija un labota `chumpy` bibliotēka. Divos MICA koda failos `torch.load()` izsaukumiem pievienots `weights_only=False` (tikai uzticamiem modeļu failiem). Vairāk nekas cits mainīts / labots netika no koda.

### Instalēšanas komandas

Ubuntu 22.04 (WSL2) vidē:

```bash
git clone https://github.com/Zielon/MICA.git
cd MICA

python3 -m venv ../mica-venv
source ../mica-venv/bin/activate

python -m pip install --upgrade pip
python -m pip install torch==2.7.1 torchvision==0.22.1 --index-url https://download.pytorch.org/whl/cu128

python -m pip install --extra-index-url https://download.pytorch.org/whl/cu128 -r ../requirements-installed.txt
git apply ../mica-changes.patch
```

Komandas paredz, ka MICA mape atrodas blakus failiem `requirements-installed.txt` un `mica-changes.patch`.

Nepieciešamie modeļi jāievieto šādās vietās:

- `MICA/data/pretrained/mica.tar` — MICA apmācītais modelis.
- `MICA/data/FLAME2020/` — FLAME2020 modeļa faili.
- `~/.insightface/models/` — `antelopev2` un `buffalo_l`.

Modeļus iegūst no oriģinālā MICA projekta instrukcijās norādītajiem avotiem. Rekonstrukcijas palaišanas komandas norādītas nākamajā README sadaļā.

## Papildu instalēšanas informācija

Projekts lejupielādēts ar git clone https://github.com/Zielon/MICA.git. Izveidota Python virtuālā vide (venv), kurā instalētas nepieciešamās bibliotēkas. Izmantoto atkarību versijas saglabātas failā requirements-installed.txt.

Nepieciešamo modeļu lejupielāde un izvietošana aprakstīta sākotnējā MICA GitHub projektā (minēts arī sadaļā Instalēšana).

## Programmas palaišana

Pretskata rekonstrukcija:

```bash
python demo.py -i demo/my_frontal -o demo/output_frontal -a demo/arcface_frontal
```

Profila rekonstrukcija:

```bash
python demo.py -i demo/my_profile -o demo/output_profile -a demo/arcface_profile
```

Izmantoti MICA noklusējuma modeļa parametri. Abas rekonstrukcijas izdevās, un rezultāti saglabāti atsevišķi `.obj` un `.ply` formātā.

## Rezultāti un analīze

Iegūtie 3D modeļi apskatīti Blender programmā.

| Ievade | Pretskats | Sānskats |
|---|---|---|
| Pretskats | ![](screenshots/frontal_front.png) | ![](screenshots/frontal_side.png) |
| Profils | ![](screenshots/profile_front.png) | ![](screenshots/profile_side.png) |

Abos modeļos skaidri redzama galvas pamatforma, deguns, lūpas, zods, žokļa līnija un ausis. Sejas proporcijas izskatās vizuāli ticamas, tomēr virsma ir vienkāršota — redzami poligoni, un smalkas detaļas, piemēram, ādas struktūra un acu apgabali, nav precīzi attēlotas.

Pretskata un profila rekonstrukcijas ir diezgan līdzīgas. Pretskata attēlā modelim ir pieejama informācija par abām sejas pusēm, savukārt profilā viena puse nav redzama. Tāpēc profila rekonstrukcijā lielāka daļa sejas ģeometrijas ir atkarīga no modeļa prognozēm.

Salīdzinot abu attēlu frontālos skatus, var redzēt, ka modelī, kurš tika veidots no priekšējā skata, galvas izmērs ir mazāks, kamēr no sānskata - tas ir lielāks (platāka galvas augšējā daļa). Atšķirību varētu ietekmēt ievades poza, attēlu mērogs un modeļa prognozētā ģeometrija.

Arī galvas aizmugure nevienā ievades attēlā nav pilnībā novērojama, tāpēc tās forma tiek prognozēta, izmantojot iepriekš apmācīto modeli.

Jāņem vērā, ka vizuāli ticams rezultāts vēl nepierāda ģeometrisko precizitāti. To varētu neatkarīgi pārbaudīt, salīdzinot iegūto modeli ar kalibrētu 3D sejas skenējumu.

## Secinājumi
Praktiskajā darbā tika veiksmīgi izmantota MICA metode 3D sejas rekonstrukcijai no diviem atsevišķiem 2D fotoattēliem. Abos gadījumos izdevās iegūt 3D modeļus, kurus iespējams apskatīt no dažādiem skatpunktiem.

Rezultāti parāda, ka ar vienu fotoattēlu iespējams rekonstruēt vizuāli ticamu sejas pamatformu, taču smalkākas ģeometriskās detaļas netiek pilnībā atjaunotas. Īpaši būtisks ierobežojums ir tas, ka neredzamās sejas un galvas daļas modelim jāprognozē un jāpielāgo.

Šeit gan papildus jāmin, ka ļoti precīzi salīdzināt sākotnējo attēlu iespaidu uz modeli nevar, ņemot vērā, ka, lai gan tika censts attēlus uzņemt vienādā attālumā un novietojumā, tomēr pie attēlu apstrādes jau bija manāms, ka vienā attēlā galva bija tuvāk kamerai (lielāka proporcija attēlā), ka ir redzama arī ēna, kas varētu ietekmēt modeļa iespējas noteikt dziļumu 3D attēlam.

## Informācijai
Tika izmantots mākslīgā intelekta rīks ChatGPT, kas tika izmantots, lai saprastu, kur radās problēma ar nedaudz novecojušām bibliotēkām, lai sekmīgi uzstādītu un palaistu WSL vidi, kurā palaist attēlu apstrādi.

3D rekonstrukcijai tika izmantots gatavais MICA projekts.