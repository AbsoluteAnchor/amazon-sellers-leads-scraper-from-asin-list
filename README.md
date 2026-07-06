[Amazon Sellers Leads Scraper From Asin List](https://apify.com/xmiso_scrapers/amazon-sellers-leads-scraper-from-asin-list?fpr=data)

# Amazon Sellers Scraper (France & Germany)

This actor extracts detailed seller information from **Amazon France** (`amazon.fr`) and **Amazon Germany** (`amazon.de`) for a given list of ASINs.

It fetches product-level and seller-level data, including ratings, contact information, and registration details.

---

## 📥 Input

The actor accepts the following input fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `asins` | array | ✅ Yes | List of ASINs to scrape (max 100) |
| `marketplace` | string | ❌ No | Amazon domain (currently supports only `"FR"`) |

> ⚠️ Only the **first 100 ASINs** will be processed per run.

---

## 📤 Output

The actor returns one dataset item per ASIN with the following fields:

| Field | Description |
| --- | --- |
| `asin` | ASIN of the product |
| `product_name` | Title of the product |
| `category` | Product category path |
| `seller_id` | Amazon Seller ID |
| `seller_page_url` | Link to the seller's Amazon profile |
| `business_name` | Registered business name |
| `business_type` | Type of business (e.g., privately-owned) |
| `registration_number` | Official business registration number |
| `vat_number` | VAT ID |
| `phone_number` | Seller contact phone number |
| `email` | Seller contact email |
| `business_address` | Full address of the business |
| `country_code` | Country code of the business |
| `rating_lifetime` | Lifetime average rating |
| `reviews_lifetime` | Total number of lifetime reviews |
| `rating_1_year` | Average rating over the past year |
| `reviews_1_year` | Number of reviews in the past year |
| `rating_3_months` | Average rating over the past 3 months |
| `reviews_3_months` | Number of reviews in the past 3 months |

---

## ✅ Example Use Case

- Lead generation for B2B sellers
- Contact data enrichment based on known ASINs
- Marketplace research & seller profiling

---

## 🔧 Limitations

- ASIN input is limited to 100 per execution

---

## 📩 Need more?

Contact the developer to request support for additional Amazon domains or input types (keywords, categories, etc.).