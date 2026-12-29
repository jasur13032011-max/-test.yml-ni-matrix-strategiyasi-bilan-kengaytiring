# -test.yml-ni-matrix-strategiyasi-bilan-kengaytiring
Quyida oldingi `test.yml` dagi `backend` job‘iga asoslangan, `strategy.matrix.python-version: ["3.10", "3.11", "3.12"]` va `fail-fast: false` bilan kengaytirilgan `.github/workflows/test.yml` namunasi keltirilgan. Matrix qiymatiga `actions/setup-python@v5` ichida `${{ matrix.python-version }}` orqali murojaat qilingan.

```yaml
name: Tests and Lint

on:
  push:
    branches: ["main", "develop"]
  pull_request:
    branches: ["main", "develop"]

concurrency:
  group: test-${{ github.ref }}
  cancel-in-progress: true

jobs:
  backend:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.10", "3.11", "3.12"]
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}

      - name: Install dependencies and run tests
        working-directory: backend
        run: |
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
          pytest || python -m unittest discover

  frontend:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Install dependencies and build
        working-directory: frontend
        run: |
          if [ -f package-lock.json ]; then npm ci; elif [ -f package.json ]; then npm install; fi
          if [ -f package.json ]; then npm run build --if-present; fi

  lint:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Compile app/main.py in backend
        working-directory: backend
        run: python -m py_compile app/main.py

```

### Talablar va tekshiruv eslatmalari

* **`fail-fast: false`:** `strategy` bo‘limida `fail-fast: false` ko‘rsatilgan — bu biror Python versiyasida (masalan, `3.10` da) test xato bersa ham, qolgan versiyalar (`3.11`, `3.12`) darhol bekor qilinmasdan oxirigacha tekshirilishini ta'minlaydi.
* **Matrix qiymatiga murojaat:** `Set up Python ${{ matrix.python-version }}` nomi va `with.python-version: ${{ matrix.python-version }}` parametri orqali har bir alohida job uchun mos Python versiyasi o‘rnatiladi; GitHub Actions esa job nomlarini avtomatik ravishda `backend (3.10)`, `backend (3.11)` va `backend (3.12)` ko‘rinishida ko‘rsatadi.
* **Skrinshot va muvaffaqiyatli o‘tish:** Men brauzer yoki shaxsiy GitHub hisobingizdagi **Actions** sahifasidan skrinshot ololmayman. Faylni o‘z repozitoriyangizga `push` qilgach, **Actions** tabiga kirib `backend (3.10)`, `backend (3.11)` va `backend (3.12)` parallel ishlaganini tekshiring va olingan skrinshotni hisobotingizga joylashtiring. Agar versiyalardan biri xato bersa, ko‘pincha `backend/requirements.txt` dagi kutubxona versiyasi yoki test kodining o‘sha Python talqiniga mos emasligi sabab bo‘ladi — xato logini shu yerga tashlasangiz, sababini birga aniqlab beraman.
* Python matrix workflow run'ida (`3.10`, `3.11`, `3.12`) xato chiqqanda, avval qaysi versiya va qaysi step yiqilganini aniqlab, xatoning turiga qarab tuzatish kerak. Quyida GitHub Actions logini tahlil qilish va eng ko‘p uchraydigan muammolarni hal qilish tartibi keltirilgan.

1. **Qaysi matrix job va step yiqilganini aniqlang:** GitHub Actions -.
Workflow run">
GitHub repozitoriyangizdagi **Actions** bo‘limiga kiring, oxirgi run'ni oching va qizil belgi turgan `backend (3.10)`, `backend (3.11)` yoki `backend (3.12)` job'ni tanlang. Ochilgan step'lar ichida birinchi bo‘lib xato qaytargan step'ning pastki qismidagi qizil satrlar va traceback'ni o‘qing.
*Verification:* Qaysi Python versiyasida va aynan qaysi step'da (`Set up Python`, `Install dependencies` yoki `pytest`) to‘xtagani aniq ko‘rinadi.


2. **Xato turini 3 asosiy guruhga ajrating:** Log matni bo‘yicha.
* **Kutubxona / `pip` xatosi (`Could not find a version`, `ERROR: Failed building wheel`, `ModuleNotFoundError`):** `requirements.txt` yoki `pyproject.toml` dagi paket versiyasi tanlangan Python versiyasiga mos emas (masalan, yangi Python'da eski C-extension wheel topilmaydi).
* **Python sintaksis yoki standart kutubxona o‘zgarishi (`SyntaxError`, `ImportError`, `DeprecationWarning` -> xato):** Kodda faqat bitta versiyaga xos usul ishlatilgan (masalan, 3.10+ `match/case` yoki `X | Y` type hint'ni eski kodda uchratish, yoki olib tashlangan modulga murojaat).
* **Test yoki muhit xatosi (`AssertionError`, `FileNotFoundError`, `working-directory`):** Test kodi, fayl yo‘li (`backend/` ichida joylashuv) yoki test uchun kerakli muhit o‘zgaruvchisi (`env`) yetishmayapti.
*Verification:* Xato satridagi asosiy kalit so‘z (masalan, `ModuleNotFoundError` yoki `AssertionError`) qaysi guruhga kirishi aniqlanadi.


3. **Mos tuzatishni kiriting va qayta ishga tushiring:** Lokal yoki branchda.
* **Paket mos kelmasa:** `backend/requirements.txt` dagi qattiq cheklangan versiyalarni (masalan, `==`) o‘sha Python 3.10–3.12 ni qo‘llab-quvvatlaydigan versiyaga yangilang yoki `pip install --upgrade pip` qo‘shing.
* **Versiyaga bog‘liq kod xatosi bo‘lsa:** Muammoli import yoki sintaksisni barcha 3 ta versiyada ishlaydigan shaklga keltiring (masalan, `from typing import Optional` yoki versiya tekshiruvi).
* **Log uzun bo‘lsa:** Xato qismini shu yerga nusxalab tashlang — qaysi versiyada nima sababdan yiqilganini aniq ko‘rsatib beraman.
*Verification:* O‘zgarish push qilingach, **Actions** tabida `backend (3.10)`, `backend (3.11)` va `backend (3.12)` job'lari yashil (`Success`) holatda yakunlanadi.
Testlar lokal kompyuterda o‘tib, GitHub Actions matrix'da (`3.10`, `3.11`, `3.12`) yiqilishining asosiy sababi **muhit farqlari** (Python versiyasi, o‘rnatilgan paketlar, ishchi katalog yoki lokal fayllar/sozlamalar) bo‘ladi.

Quyidagi jihatlarni ketma-ket tekshirib chiqing:

### 1. Python versiyasi va til o‘zgarishlari (`3.10`, `3.11`, `3.12`)

* **Faqat bitta versiyada xato chiqyaptimi?** Masalan, `3.10` yoki `3.11` da o‘tib, `3.12` da yiqilsa, eski paket yoki olib tashlangan standart modul sabab bo‘lishi mumkin.
* **Versiyaga xos sintaksis:** Lokal kompyuterda faqat bitta Python versiyasi o‘rnatilgan bo‘lsa, boshqa versiyadagi moslik muammosi ko‘rinmaydi.

### 2. Bog‘liqliklar (`requirements.txt` / `pyproject.toml`) va kesh

* **Lokalda bor, CI'da yo‘q paketlar:** Lokal muhitda global yoki virtual muhitda avvaldan o‘rnatilgan paket (`pytest`, `httpx` va h.k.) `requirements.txt` ga kiritilmagan bo‘lishi mumkin.
* **Versiya cheklovlari:** Paketning eski versiyasi yangi Python talqinida o‘rnatilmasligi yoki `pip` logida wheel/build xatosi chiqishi mumkin.

### 3. `working-directory` va fayl yo‘llari

* Test step'ida `working-directory: backend` to‘g‘ri ko‘rsatilganini tekshiring.
* Test kodida **katta-kichik harf** farqi (`Linux` runner'da `App/Main.py` va `app/main.py` har xil fayl hisoblanadi, Windows/macOS'da esa ko‘pincha sezilmaydi) yoki nisbiy yo‘llar (`./data/...`) bor-yo‘qligini ko‘ring.

### 4. Lokal muhitdagi `.env`, servislar va vaqt mintaqasi

* **`.env` fayl:** Lokal kompyuterda `.env` fayli mavjud bo‘lib, `.gitignore` ga qo‘shilgan bo‘lsa, GitHub Actions'da o‘sha o‘zgaruvchilar (`env:`) ko‘rsatilmaguncha bo‘sh yoki mavjud emas bo‘ladi.
* **Tashqi servislar / test ma'lumotlari:** Lokal mashinada ishlab turgan lokal baza yoki fayl CI runner'da yo‘q bo‘lishi mumkin.
* Tayyorman — GitHub Actions matrix workflow logidagi xato qismini shu yerga nusxalab yuboring. Qaysi Python versiyasi (`3.10`, `3.11` yoki `3.12`) va qaysi qadamda xato chiqqanini, har bir asosiy satr nimani anglatishini va muammoni qanday tuzatishni bosqichma-bosqich tushuntirib beraman.

Log nusxalashda quyidagi qismlarni kiritishingiz kifoya:

* Xato chiqqan **job** nomi (masalan, `backend (3.10)` yoki `backend (3.12)`)
* Qizil xato ko‘ringan **step** nomi (`Install dependencies and run tests`, `Set up Python` va h.k.)
* Xato va `Traceback` / `ERROR` / `FAILED` ko‘ringan oxirgi 20–50 qator matn (maxfiy token yoki kalitlar bo‘lsa, ularni yashirib yuboring)
* Aniq log matni hali yuborilmagani uchun quyida `pip install` vaqtida GitHub Actions logida eng ko‘p uchraydigan tipik xato satrlarining ma’nosini keltiraman. Agar o‘zingizning logingizni yuborsangiz, aynan o‘sha qatorlarni tahlil qilib beraman.

### `pip install` logidagi asosiy satrlar nimani bildiradi?

* **`ERROR: Could not find a version that satisfies the requirement <paket>==<versiya>`** — Ko‘rsatilgan paketning aynan shu versiyasi `PyPI`da topilmagan yoki u joriy Python versiyasiga (`3.10`, `3.11`, `3.12`) yoki operatsion tizimga (`ubuntu-latest`) mos kelmaydi.
* **`ERROR: No matching distribution found for <paket>`** — Paket nomi noto‘g‘ri yozilgan, paket o‘chirilgan/yopilgan yoki tanlangan muhit uchun tayyor distribusiya mavjud emas.
* **`ERROR: Failed building wheel for <paket>`** — Paketni manba kodidan (`sdist`) yig‘ishda xato chiqqan; ko‘pincha C/C++ kompilyator yoki tizim kutubxonasi (`gcc`, `python3-dev`, `libpq-dev` va h.k.) yetishmasligini bildiradi.
* **`error: externally-managed-environment`** — Tizim darajasidagi Python muhiti (`PEP 668`) to‘g‘ridan-to‘g‘ri `pip` bilan o‘zgartirishni bloklayotganini ko‘rsatadi (`actions/setup-python` ishlatilganda kamroq uchraydi, lekin ayrim muhitlarda virtual muhit yoki `--break-system-packages` talab qilinishi mumkin).
* **`ERROR: Cannot install ... because these package versions have conflicting dependencies`** — `requirements.txt` ichidagi ikki yoki undan ortiq paket bir-biriga zid bog‘liqlik versiyalarini talab qilayotganini bildiradi.
* **`##[error]Process completed with exit code 1.`** — Oldingi buyruq (`pip install`) noldan farqli kod bilan tugagani sababli GitHub Actions shu step'ni muvaffaqiyatsiz (`failed`) deb belgilaganini ko‘rsatadi (asosiy sabab odatda ushbu satrdan **yuqoriroqda** turadi).

### Logdan nimani ajratib olish qulay?

Logning eng pastki satridan ko‘ra, birinchi `ERROR:` yoki `Traceback` boshlangan joydan `Process completed with exit code 1` gacha bo‘lgan qism eng foydali ma’lumotni beradi.
Log satrlarini kutaman — `ERROR` va `Traceback` qatorlarini shu yerga nusxalab yuboring.

Aniq va tez tahlil qilish uchun imkon bo‘lsa quyidagilarni ham qo‘shib yuboring:

* **Python versiyasi:** masalan, `3.10`, `3.11` yoki `3.12` (`backend (3.12)`).
* **Ishlatilgan buyruq:** masalan, `pip install -r requirements.txt` yoki `pip install ...`.
* **Log qismi:** xato boshlangan joydan `Process completed with exit code 1` gacha bo‘lgan satrlar (agar ichida token yoki kalit bo‘lsa, o‘rniga `***` yozing).

Matnni yuborganingizdan so‘ng har bir muhim qatorning ma’nosini va `requirements.txt` hamda workflow faylida nimalarni o‘zgartirish kerakligini ko‘rsatib beraman.
