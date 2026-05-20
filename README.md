# PHC Performance Dashboard

ເວັບແອັບວິເຄາະ Excel ສະແດງເປັນ Dashboard ສຳລັບການຕິດຕາມຜົນງານ PHC Account
ໂດຍບໍ່ຕ້ອງມີ backend — ທຸກຢ່າງເຮັດວຽກໃນ browser.

A single-page web app that analyzes Excel pivot data and renders an interactive PHC performance dashboard. No build step. No backend. Ready to deploy to GitHub Pages as-is.

---

## ✨ Features

- 📂 **Import Excel** (.xlsx / .xlsm) ດ້ວຍການກົດ ຫຼື drag-and-drop
- 📊 **KPI Cards** ສະແດງ Universe & Visited (Active / Pending / Done) + ການແບ່ງ Micro A/B/C
- 🎯 **Performance Overview** donut chart + progress bar ສະແດງ Achievement %
- 📋 **3 ຕາຕະລາງລະອຽດ** (Micro A, B, C) ສະແດງ Universe, Actual, Ach%, Reco, Conv Tel, Conv Acc, Cogs, Link
- 🔍 **ກອງຂໍ້ມູນ** ໂດຍພະນັກງານ (HNA 401-405) ແລະ Section (Universe / Visited / Micro A / B / C)
- 💾 **Export** ຂໍ້ມູນທີ່ກອງແລ້ວກັບໄປເປັນ Excel ໄຟລ໌ໃໝ່
- 🎨 ການອອກແບບ "Candy" theme — DM Sans, pill buttons, tinted shadows, bouncy microinteractions
- 📱 Responsive — ໃຊ້ໄດ້ໃນທັງ desktop ແລະ mobile

---

## 📁 ໂຄງສ້າງໄຟລ໌ທີ່ຕ້ອງການ (Required Excel Structure)

ໄຟລ໌ Excel ຕ້ອງມີ sheets ດັ່ງຕໍ່ໄປນີ້:

| Sheet Name              | Columns                                                                |
|-------------------------|------------------------------------------------------------------------|
| `Universe`              | Row Labels, Count, BR (Hospital), Penta 1 (IF), MR1 (FO), MR2 (FDB)    |
| `Visit`                 | (ໂຄງສ້າງດຽວກັນ)                                                        |
| `Done`                  | (ໂຄງສ້າງດຽວກັນ)                                                        |
| `Conversion Close Tel`  | Row Labels, Count, Value                                               |
| `Conversion Acc call`   | Row Labels, Count, Value                                               |
| `Gogs`                  | Row Labels, Count, Value                                               |
| `Link`                  | Row Labels, Count, Value                                               |

ໂດຍແຕ່ລະ sheet ໃຊ້ pivot layout: `HNA 401` → `Micro A`, `Micro B`, `Micro C`, `Total` → `HNA 402` ... → `Grand Total`

---

## 🚀 Deploy ໄປ GitHub Pages

### ວິທີງ່າຍທີ່ສຸດ (Manual):

1. ສ້າງ repository ໃໝ່ໃນ GitHub
2. Upload ໄຟລ໌ `index.html` (ແລະ README ນີ້) ໄປໃສ່ repository
3. ໄປທີ່ **Settings → Pages**
4. ໃນ "Source" ເລືອກ **Deploy from a branch** → ເລືອກ `main` / `(root)`
5. ກົດ **Save** — ລໍຖ້າ 1-2 ນາທີ
6. ເຂົ້າເບິ່ງທີ່ `https://<username>.github.io/<repo-name>/`

### ໃຊ້ GitHub Actions (ອັດຕະໂນມັດ):

ໄຟລ໌ `.github/workflows/deploy.yml` ໄດ້ຖືກສ້າງໄວ້ໃຫ້ແລ້ວ. ມັນຈະ deploy ອັດຕະໂນມັດທຸກຄັ້ງທີ່ push ໄປ `main` branch. ໃນ Settings → Pages, ໃຫ້ເລືອກ **Source: GitHub Actions** ແທນ.

---

## 🏃 ໃຊ້ Local

ບໍ່ຕ້ອງມີ build. ເປີດ `index.html` ໃນ browser ໄດ້ເລີຍ ຫຼື ໃຊ້ Python:

```bash
cd phc-dashboard
python3 -m http.server 8000
# ເປີດ http://localhost:8000 ໃນ browser
```

---

## 🛠️ Tech Stack

- **Tailwind CSS** (CDN, JIT) — utility-first styling
- **SheetJS / xlsx** (CDN) — Excel parsing ໃນ browser
- **DM Sans** — typeface
- **Material Symbols** — icons
- Vanilla JavaScript — no framework dependencies

---

## 📐 ການວິເຄາະຂໍ້ມູນ

ເວັບແອັບອ່ານ pivot tables ດ້ວຍ algorithm ດັ່ງນີ້:
1. ສະແກນແຕ່ລະ row ໃນ sheet
2. ກວດແມ່ນແບບ `HNA 4xx` → ບັນທຶກເປັນພະນັກງານປັດຈຸບັນ
3. ກວດແມ່ນ `Micro A/B/C` → ບັນທຶກຄ່າ KPI ໃຫ້ກັບພະນັກງານ + Micro ນັ້ນ
4. ກວດແມ່ນ `Total` → ບັນທຶກເປັນ subtotal ຂອງພະນັກງານ
5. ກວດແມ່ນ `Grand Total` → ບັນທຶກເປັນ overall total

ເມື່ອກອງ ມັນຈະຄຳນວນ aggregation ໃໝ່ໃນ memory ໂດຍບໍ່ຕ້ອງໂຫຼດໄຟລ໌ໃໝ່.

---

## 📝 License

MIT — free to use, modify, distribute.
