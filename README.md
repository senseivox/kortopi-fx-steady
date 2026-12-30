# Kortopi FX Steady

[![make.fun · predicted-forex-week-01](https://make.fun/badge/predicted-forex-week-01.svg)](https://make.fun/bounty/predicted-forex-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-forex-week-01)
[![rank](https://make.fun/badge/predicted-forex-week-01/senseivox/kortopi-fx-steady/rank.svg)](https://make.fun/bounty/predicted-forex-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-forex-week-01)
[![reward](https://make.fun/badge/predicted-forex-week-01/senseivox/kortopi-fx-steady/reward.svg)](https://make.fun/bounty/predicted-forex-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-forex-week-01)

Bounty: [predicted-forex-week-01](https://make.fun/bounty/predicted-forex-week-01)

Strategi forex konservatif untuk balapan paper-trading predicted.gg yang dinilai
dengan MPPM gamma=10. Referral: https://make.fun/r/278yhctv

## Alasan kuantitatif

MPPM gamma=10 menghukum varians jauh lebih keras daripada return mentah: dalam
aproksimasi orde kedua skor berperilaku seperti mu - 5 sigma^2, sehingga ukuran
posisi optimal konseptual sekitar sepersepuluh Kelly penuh. Karena dua split
pertama sudah flat untuk entri ini, sisa tiga split tidak memberi ruang untuk
mengejar ketertinggalan dengan leverage; satu split buruk menghapus beberapa
split baik. Strategi ini karena itu mengutamakan return kecil yang stabil:

- Diversifikasi enam pair mayor (EUR-USD, GBP-USD, AUD-USD, USD-JPY, USD-CAD,
  USD-CHF) dengan arah seimbang long/short USD agar faktor dolar tidak dominan.
- Gross exposure dibatasi 48% equity, target 8% equity per pair, satu order
  maks 24% equity (di bawah batas venue 25%).
- Entry bertahap dua tranche per split dan rebalance band 1,5% equity untuk
  menghindari churn dan biaya spread yang tidak perlu.
- Daily loss brake pada -0,35% equity: flatten dan berhenti hari itu.
- Half-lock sekali per hari bila day PnL mencapai +0,30% equity: gross
  dikurangi separuh untuk mengunci split yang baik.
- Flatten terjadwal mulai 30 menit sebelum akhir setiap split (17:00 New York)
  dan sebelum deadline final, sehingga tidak ada risiko gap akhir pekan,
  overnight financing, atau posisi terbuka saat penilaian.

Rencana fills: entry 6 pair dalam 2 tranche (sampai 12 order), rebalance
seperlunya, dan flatten 6 posisi per split memberi jauh di atas minimum
10 fills tanpa churn, dengan seluruh order bertag mf1.<commit8>.<n>.

## Menjalankan

Runner live adalah `bot.py`, satu tick per panggilan, ditick berkala oleh
scheduler. Konfigurasi hanya lewat environment: `PREDICTED_API_KEY`,
`COMMIT8`, opsional `PREDICTED_HANDLE`, `BOT_STATE_DIR`, dan `DRY_RUN=1`
untuk mock tanpa jaringan. Entrypoint sandbox `main.py` menyalin
`PREDICTED.json` ke `/output/PREDICTED.json`.
