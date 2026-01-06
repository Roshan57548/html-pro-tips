# Use Structured Data (Schema Markup)

Use JSON-LD in the page <head> to describe entities like Product, Article, FAQPage, LocalBusiness.

## Example (Product)
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Pre-Workout Capsules",
  "description": "High-performance pre-workout with 200mg caffeine.",
  "brand": { "@type": "Brand", "name": "MyBrand" },
  "offers": { "@type": "Offer", "price": "29.99", "priceCurrency": "USD" }
}
</script>
