# Nemesis Farmer (Multi-Wallet, Sepolia Testnet)

Framework Node.js untuk menjalankan task on-chain berulang di **Nemesis.trade testnet** dari banyak wallet sekaligus, dengan delay random antar wallet & antar task.

## ⚠️ Disclaimer & Risiko

- **Multi-wallet farming = sybil.** Tim Nemesis (atau jasa pihak ketiga seperti Nansen) bisa mendeteksi dan men-disqualify wallet Anda dari airdrop saat snapshot.
- Pola yang gampang ke-detect: funding semua wallet dari 1 sumber, jam aktivitas mirip, jumlah tx identik per wallet, balance setelah farming sama persis.
- **Tidak ada jaminan airdrop**. Banyak project akhirnya kasih reward kecil ke testnet farmer.
- Bot ini hanya melakukan task umum (swap, add liquidity, transfer). **Saya tidak menambahkan fitur evade detection** (rotasi IP, fake fingerprint, dsb).
- Gunakan dengan kesadaran penuh atas risiko di atas.

## Setup

```powershell
cd C:\Users\WINDOWS\CascadeProjects\nemesis-farmer
npm install

copy .env.example .env
copy wallets.example.txt wallets.txt
notepad .env           # isi RPC, MASTER_PRIVATE_KEY, alamat kontrak
notepad wallets.txt    # isi private key wallet farming, satu per baris
```

## Cara Dapat Alamat Kontrak Nemesis

Sayangnya alamat kontrak Nemesis V1 testnet tidak saya temukan di dokumentasi publik. Cara dapat manual:

1. Buka https://nemesis.trade/trade, connect wallet (Sepolia).
2. Lakukan **1 transaksi swap** secara manual (jumlah kecil saja).
3. Buka MetaMask → Activity → klik tx → "View on Block Explorer".
4. Di [Sepolia Etherscan](https://sepolia.etherscan.io):
   - **To address** = `NEMESIS_ROUTER`
   - Klik tab **"Input Data"** → **"Decode Input Data"** → catat function name + parameter
5. Lakukan 1 transaksi **add liquidity** manual, ulangi langkah 4 untuk dapat `NEMESIS_LIQUIDITY_MANAGER`.
6. Token A & B yang dipakai Nemesis testnet bisa Anda lihat di tab "Tokens Transferred" pada tx swap tadi → catat address-nya ke `TOKEN_A` & `TOKEN_B`.
7. Update file `src/tasks/swap.js` & `src/tasks/addLiquidity.js`: ganti baris `SWAP_ABI` / `LP_ABI` dengan **function signature yang BENAR** sesuai hasil decode.

## Workflow

### 1. Faucet Sepolia ETH ke wallet master
Ambil ~0.1 SepoliaETH gratis dari https://cloud.google.com/application/web3/faucet/ethereum/sepolia ke wallet master Anda.

### 2. Distribusi ke wallet farming
```powershell
npm run fund
```
Akan kirim `FUND_AMOUNT_ETH` (default 0.005 ETH) ke setiap wallet di `wallets.txt`.

### 3. Cek saldo
```powershell
npm run balances
```

### 4. Jalankan farmer
```powershell
npm start
```

Output akan di-print ke terminal & disimpan ke `logs/run-<timestamp>.log`.

## Struktur

```
src/
├── config.js          # load .env + wallets.txt
├── utils.js           # sleep, retry, ERC20 helper, approval
├── runner.js          # orchestrator: pilih random task per wallet
├── balances.js        # cek saldo semua wallet
├── fund.js            # kirim ETH dari master ke semua wallet
└── tasks/
    ├── swap.js          # template swap di Nemesis (LENGKAPI ABI)
    ├── addLiquidity.js  # template add liquidity (LENGKAPI ABI)
    └── sendNative.js    # kirim ETH kecil ke address random
```

## Tips Mengurangi Risiko Sybil (tanpa garansi)

- **Funding**: jangan kirim ETH dari 1 wallet master ke semua wallet. Lebih baik faucet manual ke setiap wallet (tapi makan waktu).
- **Variasi jumlah**: bot sudah pakai pct random 5-15% balance. Kalau mau lebih variatif, edit `randFloat(...)` di tasks.
- **Variasi waktu**: jangan run semua wallet di hari yang sama. Pisah per minggu, jalankan sebagian saja per hari.
- **Variasi task**: jangan semua wallet pakai task identik. Edit `pickTasks()` atau set `weight`/`enabled` per task.
- **Jangan farm dari 1 IP**: ini bot tidak handle IP rotation. Kalau Anda perlu, jalankan via VPS terpisah / proxy — tapi ini bukan area yang saya bantu set up.
- **Real volume > artificial volume**: project sering value real users yang juga aktif di Discord/Twitter, bukan cuma on-chain.

## Pengembangan

- Tambah task baru: bikin file di `src/tasks/`, ekspor function `(wallet, log)`, register di `runner.js` `TASKS`.
- Listen event tertentu untuk trigger task.
- Daily scheduler: pakai `node-cron`.
- Notifikasi Telegram saat selesai/gagal.

Kalau ada error spesifik atau butuh bantu decode fungsi Nemesis dari tx hash, kirim tx hashnya — saya bantu lihat.
