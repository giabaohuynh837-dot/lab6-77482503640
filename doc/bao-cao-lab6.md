# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: HuynhGiaBao   MSSV: 77482503640

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua: Latch inferred for signal `mul16.tong`.
- Dong RTL sai va cach sua: Trong always_comb, tong chi duoc gan khi mplier[0] = 1. Bo dieu kien de tong luon bang acc + mcand.
- Vi sao smoke test va tb_mul16 van PASS voi ban loi: tong chi duoc su dung khi mplier[0] = 1, luc do tong da duoc gan dung.
- Sau khi sua - tong so cell (Number of cells): 364
- Sau khi sua - so flip-flop / so latch: 87 / 0

## Buoc 3 - Chay flow

- Ten thu muc run: RUN_2026-12-19_08-48-06
- Thoi gian chay (phut): 1.33
- Flow ket thuc voi dong nao: Flow complete.

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) |735 |
| Dien tich cell (um^2) |5793.06 µm² |
| Dien tich die (um^2) |14202.6 µm² |
| Setup worst slack (ns) |13.283 ns |
| Hold worst slack (ns) |0.1033 ns |
| So vi pham setup / hold |0/0 |

Thu chu ky ngan (CLOCK_PERIOD = 3  ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) |−2.7164 ns |
| So vi pham setup |256 |
| Goc PVT xau nhat (setup) |max_ss_100C_1v60 |

- Tan so toi da uoc luong (MHz):148.88 MHz
- Khi giam clock tu 20 ns xuong 3 ns, so cell tang tu 735 len 840,
  dien tich cell tang tu 5793.06 len 7100.56 um^2. Setup slack am
  cho thay thiet ke chua dat timing 3 ns.
## Buoc 5 - Layout

- Kich thuoc die (um x um): 113.935 x 124.655
- Mo ta ngan: Cac standard cell duoc xep thanh hang ngang.
  Day kim loai chay theo chieu ngang va doc, ket noi qua cac via.
  Khi phong to trong KLayout co the thay cac cell nhu or2, xnor2,
  fill va decap. Luoi nguon va cay clock chua duoc tach rieng
  de quan sat trong anh nay.

## Buoc 6 - DRC va LVS

- So loi DRC Magic: 0
- So loi DRC KLayout: 0
- Dong ket luan cua Netgen LVS: Circuits match uniquely.
- So vi pham antenna: 0
