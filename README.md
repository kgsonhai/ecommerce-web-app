# Footwear Store · PHP and MySQL

A Vietnamese storefront for browsing footwear, managing a shopping cart and placing orders. The PHP site includes a separate administration area for product and order management.

![Storefront banner used on the home page](images/slide1.png)

## Explore the storefront

| Customer task | PHP entry point |
| --- | --- |
| Browse the home page and catalog | [index.php](index.php) and [products.php](products.php) |
| Review the cart and available offers | [giohang.php](giohang.php) and [coupon.php](coupon.php) |
| Place and review orders | [muahang.php](muahang.php) and [donhang.php](donhang.php) |
| Manage products and orders | [Admin area](admin) |

## Local setup

1. Install PHP with the MySQLi extension and start a local MySQL server.
2. Import a compatible store database. The repository does not include a SQL dump. Check the queries in [the storefront](layout) and [admin pages](admin) if you need to reconstruct the schema.
3. Set local database credentials in [config/connect.php](config/connect.php) and [admin/connect.php](admin/connect.php).
4. Start the PHP development server from the repository root.

```bash
php -S 127.0.0.1:8000
```

Open [the storefront](http://127.0.0.1:8000/). The banner and other static assets can load independently of the database. Product listings, accounts and orders require matching tables and records.
