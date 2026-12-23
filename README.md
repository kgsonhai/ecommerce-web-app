# Footwear Store

A full-stack e-commerce application for a Vietnamese shoe store, built with PHP, MySQL and JavaScript. Customers can filter shoes by size, place an order and track it. Staff use a separate dashboard to manage inventory, discounts, orders and customer accounts.

| Product catalog | Admin dashboard |
| --- | --- |
| ![Product cards with prices and shopping actions](docs/images/catalog.png) | ![Sales chart and summary cards in the admin area](docs/images/dashboard.png) |

*Screenshots from the project report, figures 16 and 18. Click either image to enlarge it.*

## Customer and staff workflows

| Task | Where it happens |
| --- | --- |
| Browse and filter shoes by size, category, origin or sale status | [Catalog](products.php), [filters](layout/filter.php) and [pagination](layout/pagination.php) |
| Create an account and sign in | [Registration](admin/register.php) and [login](admin/login.php) |
| Review the cart, check available coupons and place an order | [Cart](giohang.php), [coupons](coupon.php) and [checkout](muahang.php) |
| Follow an order after checkout | [Order history](donhang.php) and [status tracker](layout/stepper.php) |
| Maintain the catalog and run promotions | [Products](admin/dssanpham.php), [categories](admin/phanloaigiay.php) and [coupon management](admin/maCoupon.php) |
| Process orders and handle customer feedback | [Orders](admin/donhang.php), [print view](admin/indon.php) and [comments](admin/managerComment.php) |
| Manage accounts and access | [Customers](admin/khachhang.php) and [permissions](admin/phanquyen.php) |

## How an order is stored

The [admin](admin/) directory contains both dashboard pages and PHP handlers used by the storefront. If you move it, check the JavaScript request paths as well as the admin links.

1. [Cart updates](admin/pushGioHang.php) replace the signed-in customer's rows in `giohang`. [Cart reads](admin/getGioHang.php) join them with `sanpham` for current product details.
2. [Order creation](admin/postDonHang.php) writes the delivery details, customer ID, total and initial status to `dat_hang`.
3. [Line-item processing](admin/postChiTietDonHang.php) records the product, quantity and unit price in `dat_hang_details` and updates stock in `sanpham`.
4. The [order tracker](layout/stepper.php) reads the customer's orders and the status definitions in `tinhtrang_donhang`.

<details>
<summary>Database relationships from the project report (figure 9)</summary>

![Store database tables and their relationships](docs/images/database.png)

</details>

## Run locally

**You need a compatible MySQL database.** The repository contains neither an SQL dump nor a migration script. The diagram above is a schema reference. Check the PHP queries for the exact column names and seed data your installation needs.

1. Start MySQL and enable the MySQLi extension in PHP. Check it with `php --ri mysqli`.
2. Restore the store database or recreate its tables. Add categories and products for the catalog, order statuses for tracking, and a test account with the appropriate permissions for the dashboard. The login query uses the original table spellings `privillege` and `user_privillege`.
3. Point [config/connect.php](config/connect.php) and [admin/connect.php](admin/connect.php) at the same local database. Use local credentials and keep them out of commits.
4. From the repository root, start the PHP development server.

```bash
php -S 127.0.0.1:8000
```

Open the [storefront](http://127.0.0.1:8000/) or [sign in](http://127.0.0.1:8000/admin/login.php) with a staff account to access the [dashboard](http://127.0.0.1:8000/admin/). To check the order flow, buy one test item and verify that the order appears in both views and stock decreases by one.

**Optional email setup.** The [order email](admin/guidonhang.php) and [feedback reply](admin/guiPhanHoi.php) handlers use PHPMailer. Configure a test SMTP account before sending mail.

## Development notes

Shared page components live in [layout](layout/), permission and comment helpers in [function](function/), and the contact controller in [mvc](mvc/controller/ContactController.php). The storefront uses PHP pages directly.

Keep this academic project on an isolated development machine. Before any public deployment, replace MD5 password checks with PHP password hashing, use parameterized SQL, and move credentials out of the source tree.
