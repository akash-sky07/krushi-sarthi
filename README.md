# કૃષિ સાર્થી — Krushi Sarthi

ખેડૂતો માટે પાક, ખાનગી કંપની અને કૃષિ લેખોની માહિતી બતાવતી વેબસાઈટ, સાથે એડમિન ડેટા-એન્ટ્રી પેનલ.

```
my-website/
├── frontend/                 (static — GitHub Pages પર હોસ્ટ કરી શકાય)
│   ├── index.html            (પબ્લિક હોમપેજ)
│   ├── admin/
│   │   ├── login.html
│   │   └── dashboard.html    (અપલોડ ફોર્મ / CRUD)
│   ├── css/
│   │   ├── style.css
│   │   └── admin.css
│   └── js/
│       ├── config.js         (backend API URL અહીં સેટ કરો)
│       ├── districts.js
│       ├── main.js
│       └── admin.js
├── backend/                  (Node.js + Express — અલગથી ડિપ્લોય કરો)
│   ├── server.js
│   ├── package.json
│   ├── .env.example
│   ├── data/
│   │   └── db.json           (બધો ડેટા અહીં JSON તરીકે સચવાય છે)
│   └── uploads/               (અપલોડ કરેલી ઈમેજ અહીં સચવાય છે)
├── .gitignore
└── README.md
```

## 1. Backend ચલાવો (તમારા કમ્પ્યુટર પર)

```bash
cd backend
npm install
cp .env.example .env
# .env ખોલીને ADMIN_PASSWORD અને JWT_SECRET બદલો
npm start
```

સર્વર `http://localhost:4000` પર ચાલુ થશે. Health check: `http://localhost:4000/api/health`

## 2. Frontend ખોલો

`frontend/js/config.js` ફાઈલમાં `API_BASE` ચેક કરો — લોકલ ટેસ્ટિંગ માટે `http://localhost:4000` બરાબર છે.

પછી `frontend/index.html` ને કોઈપણ લોકલ સર્વર (દા.ત. VS Code ના Live Server એક્સટેન્શન) થી ખોલો, અથવા સીધું બ્રાઉઝરમાં ડબલ-ક્લિક કરીને ખોલો.

**એડમિન લોગિન:** `frontend/admin/login.html` ખોલો. પાસવર્ડ એ છે જે તમે `backend/.env` માં `ADMIN_PASSWORD` તરીકે સેટ કર્યો છે (ડિફોલ્ટ: `krushi123`).

## 3. ડેટા ક્યાં સચવાય છે?

- પાક, કંપની, લેખો, જાહેરાત, સેટિંગ્સ અને ખેડૂત નોંધણી — બધું `backend/data/db.json` માં.
- અપલોડ કરેલી ઈમેજ `backend/uploads/` ફોલ્ડરમાં સચવાય છે અને `/uploads/<filename>` URL થી સર્વ થાય છે.
- આ ફાઈલ-આધારિત સ્ટોરેજ છે — નાની/મધ્યમ સાઈટ માટે પૂરતું છે. જો ટ્રાફિક ઘણો વધે તો ભવિષ્યમાં MongoDB/PostgreSQL માં બદલી શકાય (routes એ જ રહેશે, ફક્ત `readDB`/`writeDB` ફંક્શન બદલવા પડશે).

## 4. ડિપ્લોય કરવું (production)

### Backend (Node.js server)
Render, Railway, Fly.io, DigitalOcean, અથવા કોઈપણ VPS પર ડિપ્લોય કરો:
1. `backend/` ફોલ્ડર push કરો.
2. Environment variables સેટ કરો: `ADMIN_PASSWORD`, `JWT_SECRET`, `CORS_ORIGIN` (તમારા frontend ના ડોમેઈન સાથે, દા.ત. `https://yourname.github.io`).
3. Start command: `npm start`.
4. ⚠️ મોટા ભાગના hosting providers (Render free tier, વગેરે) પર ડિસ્ક કાયમી નથી હોતી — રિસ્ટાર્ટ થાય ત્યારે અપલોડ કરેલી ઈમેજ અને `db.json` ડિલીટ થઈ શકે છે. Production માટે persistent disk/volume ઉમેરો, અથવા object storage (દા.ત. S3/Cloudinary) અને real database વાપરો.

### Frontend (static site)
`frontend/` ફોલ્ડરને GitHub Pages, Netlify, અથવા Vercel પર push કરો.
ડિપ્લોય કરતાં પહેલાં `frontend/js/config.js` માં `API_BASE` ને તમારા deployed backend ના URL પર બદલવાનું ભૂલશો નહીં.

## 5. કસ્ટમાઈઝેશન

- સાઈટનું નામ, ફોન, ઈમેલ, લોગો — એડમિન → ⚙️ સાઈટ સેટિંગ્સ માંથી બદલી શકાય છે, કોડ બદલવાની જરૂર નથી.
- જાહેરાત (ads) ના slot કયા-કયા પેજ પર દેખાય છે તેની વિગત એડમિન → 📢 જાહેરાત પેજ પર જ સમજાવેલી છે.
