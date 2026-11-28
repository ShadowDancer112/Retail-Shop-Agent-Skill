# Retail-Shop-Agent-Skill

# Asisten Stok & Untung / Stock & Profit Assistant

🇮🇩 [Bahasa Indonesia](#-bahasa-indonesia) | 🇬🇧 [English](#-english)

---

## 🇮🇩 Bahasa Indonesia

Skill agen untuk **Muse (Meta AI)** yang membantu pemilik toko ritel kecil-menengah mencatat stok dan menghitung keuntungan harian. Cukup ketik seperti biasa, tanpa pajak dan istilah akuntansi yang rumit.

### Fitur
- **Barang masuk:** ketik nama, jumlah, dan harga total dari kuitansi. Agen menghitung modal per unit dan menawarkan 3 pilihan harga jual (untung 10%, 20%, 30%), atau Anda bisa menentukan harga sendiri.
- **Harga beli naik:** agen memberi tahu modal baru (dirata-rata dengan stok lama) dan menawarkan harga jual baru setelah Anda konfirmasi.
- **Barang keluar:** catat jumlah dan harga jual yang sebenarnya, termasuk diskon untuk langganan atau pembeli besar. Balasan singkat satu baris berisi sisa stok dan laba.
- **Rekap akhir hari:** omzet, laba, barang terlaris, stok menipis, dan penjualan di bawah modal, siap dibaca besok.
- **Cek hitungan 3 langkah:** agen memeriksa angka uang dengan cara berbeda sebelum mencatat, supaya tidak salah hitung.

### Cara memakai
1. Pilih file sesuai bahasa:
   - Indonesia: [`skill-ID.md`](skill-ID.md)
   - Inggris: [`skill-EN.md`](skill-EN.md)
2. Buka file di GitHub, klik tombol **Raw**, lalu salin URL-nya. Bentuknya seperti:
   `https://raw.githubusercontent.com/USERNAME/REPO/main/skill-ID.md`
3. Tempel link itu di Muse dan minta Muse membaca dan memakai skill tersebut.
4. Mulai mencatat.

### Contoh perintah
```
gula 1kg 50 700000          → barang masuk
jual gula 10 @16000         → barang keluar dengan harga kesepakatan
stok gula                   → cek stok
koreksi                     → batalkan atau ubah catatan terakhir
rekap                       → rekap laba hari ini
```

### Catatan penting
- Skill ini bergantung pada **memori Muse** untuk menyimpan stok. Uji dulu: catat beberapa barang, tutup percakapan, buka lagi, lalu cek stok.
- Muse tidak bisa mengirim pesan sendiri. Rekap berjalan saat Anda mengetik "rekap" atau "tutup hari".
- Ini alat bantu pencatatan, bukan laporan keuangan atau pajak resmi. Tetap bandingkan dengan stok fisik secara berkala.

---

## 🇬🇧 English

An agent skill for **Muse (Meta AI)** that helps owners of small to mid-size retail shops track stock and calculate daily profit. Just type as usual, with no taxes or complicated accounting terms.

### Features
- **Incoming goods:** type the name, quantity, and total price from a receipt. The agent calculates cost per unit and offers 3 selling price options (10%, 20%, 30% profit), or you can set your own price.
- **Purchase price increases:** the agent tells you the new cost (averaged with old stock) and offers a new selling price once you confirm.
- **Outgoing goods:** record the quantity and the actual selling price, including discounts for regulars or bulk buyers. Replies are one short line with remaining stock and profit.
- **End-of-day summary:** revenue, profit, best sellers, low stock, and sales below cost, ready to read the next day.
- **3-step calculation check:** the agent verifies money figures using a different method before recording, to avoid miscalculation.

### How to use
1. Pick the file for your language:
   - Indonesian: [`skill-ID.md`](skill-ID.md)
   - English: [`skill-EN.md`](skill-EN.md)
2. Open the file on GitHub, click **Raw**, and copy the URL. It looks like:
   `https://raw.githubusercontent.com/USERNAME/REPO/main/skill-EN.md`
3. Paste the link into Muse and ask it to read and use the skill.
4. Start recording.

### Example commands
```
sugar 1kg 50 700000         → incoming goods
sold sugar 10 @16000        → outgoing goods at the agreed price
stock sugar                 → check stock
undo                        → cancel or edit the last entry
summary                     → today's profit summary
```

### Important notes
- This skill relies on **Muse's memory** to store stock. Test first: record a few products, close the conversation, reopen it, then check stock.
- Muse cannot send messages on its own. The summary runs when you type "summary" or "close day".
- This is a record-keeping aid, not an official financial or tax report. Compare against physical stock regularly.

---

## Files

| File | Description |
|---|---|
| `skill-ID.md` | Skill dalam Bahasa Indonesia |
| `skill-EN.md` | Skill in English |
| `README.md` | This file |
