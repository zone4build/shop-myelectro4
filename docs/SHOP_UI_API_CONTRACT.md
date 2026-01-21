# Shop UI API Contract

This document outlines the expected data structures and API endpoints required by the Shop UI to correctly display Images, Sliders, Banners, Product Cards, and handle Languages.

## 1. Images (Attachment)

Almost all visual assets (banners, sliders, product images) follow the `Attachment` structure.

**Data Structure:**

```json
{
  "id": 1,
  "original": "https://example.com/image.jpg",
  "thumbnail": "https://example.com/image-thumb.jpg",
  "slug": "image-slug",
  "__typename": "Attachment"
}
```

## 2. Banners & Promotional Sliders

These elements are logically grouped under "Types" (which correspond to shop categories/layouts like 'Grocery', 'Makeup', etc.).

**Endpoint:** `GET /types` (or `GET /types/{slug}`)
**Query Parameters:**
- `language`: (string) e.g., `en`, `ar` (Locale code)

**Data Structure (Type):**

```json
{
  "id": "1",
  "name": "Grocery",
  "slug": "grocery",
  "icon": "icon-class",
  
  // BANNERS
  "banners": [
    {
      "id": "1",
      "title": "Banner Title",
      "description": "Banner Description",
      "image": {
        "id": 1,
        "original": "https://example.com/banner.jpg",
        "thumbnail": "https://example.com/banner-thumb.jpg"
      }
    }
  ],

  // PROMOTIONAL SLIDERS
  // Array of Attachments (Images)
  "promotional_sliders": [
    {
      "id": 1,
      "original": "https://example.com/slider1.jpg",
      "thumbnail": "https://example.com/slider1-thumb.jpg"
    },
    {
      "id": 2,
      "original": "https://example.com/slider2.jpg",
      "thumbnail": "https://example.com/slider2-thumb.jpg"
    }
  ],

  "settings": {
    "isHome": true,
    "layoutType": "standard",
    "productCard": "argon" // Determines the visual style of the product card
  }
}
```

## 3. Product Cards

Product cards display data fetched from the Products endpoint.

**Endpoint:** `GET /products`
**Query Parameters:**
- `page`: (number)
- `limit`: (number)
- `language`: (string)
- `type`: (string) slug of the type

**Data Structure (Product):**

```json
{
  "id": "1",
  "name": "Apples",
  "slug": "apples",
  "sku": "sku-1",
  "description": "Fresh apples",
  
  "price": 5.00,
  "sale_price": 4.50, // Optional
  "min_price": 4.50,
  "max_price": 5.00,
  
  "image": {
    "id": 1,
    "original": "https://example.com/product.jpg",
    "thumbnail": "https://example.com/product-thumb.jpg"
  },
  
  "product_type": "simple", // or "variable"
  "quantity": 100,
  "unit": "kg",
  
  "shop": {
    "id": "1",
    "name": "Grocery Store",
    "slug": "grocery-store"
  },

  "type": {
    "id": "1",
    "name": "Grocery",
    "slug": "grocery"
  }
}
```

## 4. Languages

Languages determine the localization of the content returned by the API.

**Configuration:**
The available languages are configured in the frontend application via Environment Variables:
- `NEXT_PUBLIC_AVAILABLE_LANGUAGES` (e.g., `en,ar,es`)
- `NEXT_PUBLIC_DEFAULT_LANGUAGE` (e.g., `en`)

**API Interaction:**
The UI automatically appends the `language` query parameter to API requests based on the user's current locale.

**Example Request:**
`GET /types?language=en`
`GET /products?language=ar`

**Expected API Behavior:**
The API should return translated `name`, `description`, `title`, and associated localized images (if applicable) matching the requested language code.
