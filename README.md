# Határidő figyelő – GitHub/Vercel-ready starter

Ez a csomag a Határidő figyelő **felhőre előkészített** változata.

Jelenleg még **mock adatokat** használ, ezért böngészős demo-módban is működik, de a szerkezet már úgy van rendezve, hogy a következő körben könnyen Supabase-re köthető legyen.

## Mit tud most?

- Next.js App Router projekt
- többoldalas felépítés
- demo login oldal
- 5 hibás próbálkozás utáni zárolási logika
- aktív ügyek, jóváhagyás, teljesített ügyek, riportok, felhasználók
- CSV export
- `.gitignore`, `.env.example`, `vercel.json`
- GitHub Actions CI workflow
- előkészítő Supabase séma és seed fájlok

## Mire jó ez a csomag most?

- **feltehető GitHubra**
- **importálható Vercelbe**
- preview vagy demo célra már telepíthető
- a következő körben ráépíthető a Supabase-alapú többfelhasználós működés

## Fontos állapotjelzés

Ez a verzió még **nem a végleges többfelhasználós felhős rendszer**, hanem a **GitHub/Vercel-ready előkészített csomag**.

A jelenlegi belépés és adatkezelés:
- mock adatokkal dolgozik
- kliensoldali böngészős tárolást használ
- nem szerveroldali auth
- nem közös adatbázisos állapot

Ez azért jó, mert így a projekt azonnal feltehető GitHubra és deployolható Vercelbe, miközben a következő körben át lehet kötni Supabase-re.

## Futtatás helyben

```bash
npm install
npm run dev
```

Belépés:

- `http://localhost:3000/login`
- e-mail: `mail.toth.laszlo@gmail.com`
- jelszó: `admin123`

## GitHub feltöltés

A projektgyökér a következő mappa:

```text
hatarido-figyelo-mvp-cloud-ready
```

Ezt a mappát tegye fel új GitHub repository-ba.

## Vercel deploy

1. Hozzon létre új repository-t GitHubon.
2. Töltse fel a projektet.
3. A Vercelben válassza az **Add New Project** lehetőséget.
4. Importálja a GitHub repository-t.
5. A framework-et a Vercel automatikusan fel fogja ismerni Next.js-ként.
6. Deploy.

Mivel ez a csomag még mock módú, a preview deploy már működhet Supabase nélkül is.

## Környezeti változók

Az `.env.example` fájl már tartalmazza a következő körhöz szükséges változókat:

- `NEXT_PUBLIC_APP_NAME`
- `NEXT_PUBLIC_DATA_MODE`
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`

A jelenlegi verzióban a `NEXT_PUBLIC_DATA_MODE=mock` az ajánlott.

## Supabase előkészítés

A `supabase/` mappában található:

- `schema.sql`
- `seed.sql`

Ezek a következő fejlesztési kör alapjai, amikor a mock adattárolást valódi adatbázisra cseréljük.

## CI ellenőrzés

A `.github/workflows/ci.yml` workflow futtatja:

- `npm install`
- `npm run typecheck`
- `npm run build`

így a GitHubon is lesz alapellenőrzés.

## Következő fejlesztési kör

A következő körben erre a csomagra jön rá:

- Supabase kliens bekötés
- valódi task tábla használat
- valódi auth folyamat
- többfelhasználós közös adatkezelés
- Vercel env beállítások
- domain alá kitelepítés
