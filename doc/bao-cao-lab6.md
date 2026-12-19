# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: HuynhGiaBao   MSSV: 77482503640

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua: Latch inferred for signal `mul16.tong`.
- Dong RTL sai va cach sua: Trong always_comb, tong chi duoc gan khi mplier[0] = 1. Bo dieu kien de tong luon bang acc + mcand.
- Vi sao smoke test va tb_mul16 van PASS voi ban loi: tong chi duoc su dung khi mplier[0] = 1, luc do tong da duoc gan dung.
- Sau khi sua - tong so cell (Number of cells): 364
- Sau khi sua - so flip-flop / so latch: 87 / 0

## Buoc 3 - Chay flow

- Ten thu muc run:
- Thoi gian chay (phut):
- Flow ket thuc voi dong nao:

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | |
| Dien tich cell (um^2) | |
| Dien tich die (um^2) | |
| Setup worst slack (ns) | |
| Hold worst slack (ns) | |
| So vi pham setup / hold | |

Thu chu ky ngan (CLOCK_PERIOD = .... ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | |
| So vi pham setup | |
| Goc PVT xau nhat (setup) | |

- Tan so toi da uoc luong (MHz):

## Buoc 5 - Layout

- Kich thuoc die (um x um):
- Mo ta ngan: cell dat o dau, duong nguon, cay clock:

## Buoc 6 - DRC va LVS

- So loi DRC Magic:
- So loi DRC KLayout:
- Dong ket luan cua Netgen LVS:
- So vi pham antenna:
