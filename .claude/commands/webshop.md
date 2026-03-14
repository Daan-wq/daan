---
auto_execution_mode: 0
description: Webshop workflow — alles van /website PLUS Shopify API integratie, shop UI componenten, cart en checkout. Product management gebeurt in Shopify Dashboard.
---

# /webshop — Shopify Webshop Workflow

Complete webshop workflow die ALLES van `/website` bevat, plus Shopify-specifieke functionaliteit.
Product management, order management en inventory beheer gebeuren in het Shopify Dashboard — niet hier.

**Basis:** `/website` workflow (alle 7 fases) + Shopify-specifieke fases 7-10.

---

## Fases 0-6: Volledige /website Workflow

> **Voer ALLE fases van `/website` uit.** Inclusief:
> - Phase 0: Context Intake
> - Phase 1: Research
> - Phase 2: Direction & Commitment
> - Phase 2.5: Nano Banana Design Preview (inclusief shop pagina's!)
> - Phase 3: Narrative & Architecture
> - Phase 4: Production Build
> - Phase 4.5: Post-Build Screenshot Verificatie
> - Phase 5: Verification
> - Phase 6: Closure

**Aanvullingen op /website fases voor webshop:**

### Phase 0 — Extra voor webshop

Bij Step 0.1 (Context Intake), controleer ook:
- Shopify store URL en credentials
- Product categorieën en collecties
- Gewenste checkout flow (redirect naar Shopify of embedded)
- Betaalmethoden (iDEAL, creditcard, etc.)
- Verzendopties en -tarieven

### Phase 2.5 — Extra design previews

Genereer ook Nano Banana previews voor:
- Product listing pagina (grid met filters)
- Product detail pagina (gallery, varianten, add-to-cart)
- Winkelwagen (cart drawer of cart page)
- Checkout flow preview

### Phase 3 — Extra architectuur

Bij Step 3.2 (Technical Architecture), voeg toe:
- Shopify Storefront API schema
- Cart state management strategie
- Checkout redirect flow
- Product data fetching strategie (SSR vs CSR)

---

## Phase 7 – Shopify Setup

### Step 7.1 — Credentials Check

- **Action:** Controleer of alle Shopify credentials aanwezig zijn
- **Vereist in `.env.local`:**
  ```
  SHOPIFY_STOREFRONT_ACCESS_TOKEN=...
  SHOPIFY_STORE_DOMAIN=your-store.myshopify.com
  NEXT_PUBLIC_SHOPIFY_STORE_DOMAIN=your-store.myshopify.com
  ```
- **Decision:** Als credentials ontbreken → **STOP**, vraag aan gebruiker
- **Instructies voor gebruiker:**
  1. Ga naar Shopify Admin → Settings → Apps and sales channels → Develop apps
  2. Maak een Custom app aan
  3. Configureer Storefront API scopes: `unauthenticated_read_products`, `unauthenticated_read_product_listings`, `unauthenticated_write_checkouts`, `unauthenticated_read_checkouts`
  4. Kopieer de Storefront access token

### Step 7.2 — Dependencies Installatie

- **Command:**
  ```bash
  npm install @shopify/hydrogen-react graphql graphql-request
  ```

### Step 7.3 — Shopify Client Configuratie

- **Bestanden:**
  - `lib/shopify/client.ts` — GraphQL client configuratie
  - `lib/shopify/queries.ts` — Product, collection, cart queries
  - `lib/shopify/mutations.ts` — Cart create, update, checkout mutations
  - `lib/shopify/types.ts` — TypeScript types voor Shopify data

---

## Phase 8 – Shop UI Componenten

### Step 8.1 — Product Listing Pagina

- **Route:** `/products` of `/shop`
- **Componenten:** Product grid (responsive), filter sidebar, product cards, pagination
- **Data:** Shopify Storefront API → `products` query

### Step 8.2 — Product Detail Pagina

- **Route:** `/products/[handle]`
- **Componenten:** Image gallery (zoom), product info, variant selector, quantity selector, add-to-cart button, related products
- **Belangrijk:** Variant selectie moet prijs en beschikbaarheid live updaten

### Step 8.3 — Winkelwagen (Cart)

- **Implementatie:** Cart drawer (slide-in) OF dedicated cart page
- **Componenten:** Cart items, quantity controls, remove button, subtotaal, checkout button, lege cart state
- **State:** Cart ID in `localStorage`, React Context of Zustand
- **API:** `cartCreate`, `cartLinesAdd`, `cartLinesUpdate`, `cartLinesRemove` mutations

### Step 8.4 — Checkout Flow

- **Methode:** Redirect naar Shopify Hosted Checkout
- **Flow:** Cart → `checkoutUrl` → Shopify Checkout → Order confirmation page
- **Bevestigingspagina:** `/order-confirmation` met bedankbericht

### Step 8.5 — Zoekfunctie

- **Route:** `/search?q=...`
- **Componenten:** Search input (navbar, debounce), results grid, "geen resultaten" state

---

## Phase 9 – Shopify Integratie

### Step 9.1 — Data Fetching Strategie

| Data | Methode | Cache |
|---|---|---|
| Product listings | SSR (Server Components) | ISR 60s |
| Product detail | SSR + on-demand revalidation | ISR 60s |
| Cart data | Client-side | Geen cache |
| Search results | Client-side | Geen cache |

### Step 9.2 — Cart Context Provider

- **Bestand:** `context/CartContext.tsx`
- **Features:** `addToCart()`, `updateQuantity()`, `removeFromCart()`, `cartCount`, `cartTotal`, `checkoutUrl`, `isCartOpen`

### Step 9.3 — Inventory Status

- Toon: "Op voorraad", "Bijna uitverkocht", "Uitverkocht"
- Bij uitverkocht: disable add-to-cart, toon melding

---

## Phase 10 – Shop Verificatie

### Step 10.1 — Functional Testing

Activeer `verifier` agent (`.claude/agents/verifier.md`):

| Test | Verwacht |
|---|---|
| Product listing laadt | Grid met producten zichtbaar |
| Product detail laadt | Info, images, varianten zichtbaar |
| Add to cart | Item in cart, count update |
| Quantity wijzigen | Prijs/totaal update correct |
| Remove from cart | Item verdwijnt, totaal update |
| Lege cart | "Winkelwagen is leeg" message |
| Checkout redirect | Redirect naar Shopify Checkout |
| Search | Relevante resultaten |
| Uitverkocht product | Add-to-cart disabled |

### Step 10.2 — Edge Cases

| Test | Verwacht |
|---|---|
| Cart met 0 quantity | Minimum = 1 |
| Boven max voorraad | Foutmelding |
| Network error | Graceful handling, retry |
| Expired cart ID | Nieuwe cart aanmaken |

### Step 10.3 — Screenshot Verificatie

- Screenshots van ALLE shop pagina's (desktop + mobile)
- Stuur naar gebruiker → **WACHT** op feedback

---

## Niet in scope (Shopify Dashboard)

- Product aanmaken/bewerken
- Order management en fulfillment
- Inventory beheer
- Kortingscodes en promoties
- Verzendtarieven configuratie
- Betaalprovider setup

---

## Referenties

| Bestand | Rol |
|---|---|
| `/website` workflow | Basis (fases 0-6) |
| `.claude/commands/creative-prod.md` | Originele webdesign workflow |
| `.claude/agents/verifier.md` | Quality gate (Phase 10) |
| `.claude/skills/api-patterns/` | API integratie patterns |
