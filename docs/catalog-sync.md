# Đồng bộ catalog và đơn hàng

ShopSell và ShopEcommerce dùng hai database riêng. ShopSell là nguồn dữ liệu sản phẩm; ShopEcommerce giữ bản sao chỉ đọc để hiển thị. Đơn hàng thì ngược lại: lưu ở ShopEcommerce, ShopSell thao tác qua API nội bộ.

## Luồng sản phẩm

```text
ShopSell :3100                                ShopEcommerce :3000
/products (thêm, sửa, ẩn, xoá)
   │
   ├─ ghi bảng products
   ├─ ghi catalog_outbox (pending)
   └─ ký HMAC và POST ──────────────────────► /api/internal/catalog/upsert
                                              /api/internal/catalog/delete
                                                 │ kiểm tra chữ ký
                                                 └─ cập nhật bản sao products
```

- Payload ký bằng HMAC-SHA256 trên JSON đã sắp xếp key, dùng `CATALOG_SYNC_SECRET`. Secret này phải giống nhau trong `shop-sell/.env` và `shop-ecommerce/.env`.
- Cập nhật theo khoá `(sellerId, sku)`, nên gửi lại nhiều lần không tạo bản ghi trùng.
- Nếu gửi lỗi, dòng trong `catalog_outbox` chuyển sang `failed` và được gửi lại ở thao tác kế tiếp, hoặc khi chạy `npm --prefix shop-sell run catalog:flush`.

## Luồng đơn hàng

ShopSell `/orders` gọi hai API nội bộ của ShopEcommerce, cũng ký bằng `CATALOG_SYNC_SECRET`:

- `/api/internal/orders/list`: liệt kê đơn.
- `/api/internal/orders/status`: đổi trạng thái `pending` → `shipping` → `completed`.

`seller` chỉ thấy đơn của mình. `ecommerce_admin` và `admin` thấy tất cả.

## Quyết định thiết kế

- **Tồn kho do người bán quyết định.** Số lượng ShopEcommerce trừ khi bán sẽ bị ghi đè ở lần đồng bộ sau.
- **Xoá sản phẩm là xoá mềm** (`status='deleted'`) để đơn cũ vẫn trỏ đúng sản phẩm. Storefront chỉ hiện `active`.
- **ShopEcommerce không có trang quản lý cho người bán.** Mọi thao tác nằm ở ShopSell.

## Mã nguồn liên quan

| Phần | File |
| --- | --- |
| Ký và gửi | `shop-sell/lib/catalogSig.ts`, `shop-sell/lib/catalogSync.ts`, `shop-sell/lib/orderSync.ts` |
| Nhận và kiểm tra | `shop-ecommerce/lib/catalogSig.ts`, `shop-ecommerce/app/api/internal/` |
| Dữ liệu mẫu, đẩy lại | `shop-sell/db/seed.ts`, `shop-sell/db/backfill.ts`, `shop-sell/db/flush.ts` |

## Kiểm thử

1. Đăng nhập `seller1` tại ShopSell, thêm sản phẩm ở `/products`. ShopEcommerce hiển thị sản phẩm đó.
2. Sửa giá, ẩn, hiện lại rồi xoá. ShopEcommerce phản ánh từng thay đổi.
3. Dừng ShopEcommerce, thêm sản phẩm, bật lại rồi chạy `catalog:flush`. Sản phẩm xuất hiện.
4. Gửi chữ ký sai, kết quả phải là `401`:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:3000/api/internal/catalog/upsert \
  -H 'Content-Type: application/json' \
  -d '{"data":{"event":"upsert","sellerId":"x","sku":"y","name":"test","price":1,"stock":1,"status":"active","description":null,"imageUrl":null,"storeName":"x","ts":1},"sig":"deadbeef"}'
```
