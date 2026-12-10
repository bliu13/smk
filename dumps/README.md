# Stock firmware dumps

Vendor firmware captures, kept on this branch so the source branches stay
free of binaries. The images are the vendors' own firmware, kept as-is for
recovery and reference; nothing here is built or modified.

## ciy-zhuque-plus_stock_full.bin

- Board: CIY TeamWolf Zhuque+, TKL 87 hot-swap, USB `258a:1006`, MCU SH68F89.
  The full analysis lives in `docs/keyboards/ciy-zhuque-plus.md` on the
  `ciy-zhuque-plus` branch.
- Layout: 64 KiB flash — firmware `0x0000`–`0xEFFF`, stock ISP bootloader
  `0xF000`–`0xFFFF`.
- Captured 2026-12-09 over USB ISP with
  [sinowisp](https://github.com/karstx/sinowisp); the stock bootloader allows
  reads of its own region, so this is a complete flash image:

  ```sh
  sinowisp read --format bin -s full -p sh68f89 --vendor_id 0x258a --product_id 0x1006 \
      --firmware_size 61440 --bootloader_size 4096 --page_size 2048 dumps/ciy-zhuque-plus_stock_full.bin
  ```

- 65536 bytes, SHA-256:
  `be9ed4bd58c2dc87d0e2acbe54122dad4327c78250234128a3ed3ed11a9d8787`.