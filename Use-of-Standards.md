# Use of Standards

This page documents the web and data standards selected for integration into the
Cross-Generational Recipe & Food Heritage Platform.

---

## 1. Schema.org – Recipe Vocabulary

**Standard:** [Schema.org/Recipe](https://schema.org/Recipe)  
**Type:** Semantic Web Vocabulary (maintained by Google, Microsoft, Yahoo, Yandex)

### Why we chose it
Our platform revolves around structured recipe data with rich cultural metadata
(origin, heritage tags, regional variety). Schema.org's `Recipe` type provides a
widely adopted, machine-readable vocabulary that covers exactly the fields we store:
ingredients, cooking times, cuisine type, nutrition, and authorship. It also enables
SEO-friendly rich results on search engines with no additional effort.

### How we plan to integrate it
- Each recipe endpoint (`GET /recipes/:id`) will include a `jsonld` field in its
  response containing a `@type: "Recipe"` JSON-LD block.
- The `jsonld` field is generated server-side in the Node.js/TypeScript backend by
  mapping our Supabase `recipes` table columns to Schema.org property names.
- Extended fields such as `culturalOrigin` and `heritageTag` will be expressed using
  `additionalProperty` entries within the Schema.org object.

---

## 2. JSON-LD – Linked Data Format

**Standard:** [JSON-LD 1.1](https://www.w3.org/TR/json-ld11/) (W3C Recommendation)  
**Type:** W3C Data Format Standard

### Why we chose it
JSON-LD is the recommended serialization format for Schema.org vocabularies and is
natively compatible with our existing JSON-based REST API. It allows us to embed
structured, linked data directly into API responses without breaking existing clients,
since the `@context` and `@type` fields are simply additional JSON keys. This is
especially meaningful for a food heritage platform where recipes carry cultural
provenance that benefits from semantic interlinking.

### How we plan to integrate it
- API responses will embed JSON-LD blocks under a dedicated `jsonld` key, served
  alongside the regular recipe data fields.
- Content-Type header `application/ld+json` will be supported as an `Accept` header
  option for clients that request pure Linked Data responses.
- A utility function `toJsonLd(recipe: Recipe): object` will be added to the backend
  shared utilities to keep the mapping DRY and testable.

---

## 3. OpenAPI 3.1 – REST API Specification

**Standard:** [OpenAPI Specification 3.1](https://spec.openapis.org/oas/v3.1.0)  
**Type:** Linux Foundation / OpenAPI Initiative Industry Standard

### Why we chose it
Our backend exposes a REST API consumed by the frontend and tested via Postman.
Documenting it with OpenAPI 3.1 creates a single source of truth for all endpoints,
their request/response schemas, authentication requirements, and error codes. This
reduces integration friction between subteams and provides auto-generated, interactive
documentation via tools like Swagger UI.

### How we plan to integrate it
- An `openapi.yaml` specification file will be maintained in the repository root
  under `/docs/openapi.yaml`.
- All implemented endpoints (discovery, recipe listing, star ratings, translation
  trigger) will be documented with full request/response schemas using Zod-to-OpenAPI
  mapping where applicable.
- The spec will be validated in CI using the `openapi-schema-validator` npm package
  to prevent documentation drift.
