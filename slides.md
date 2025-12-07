---
marp: true
title: Product Documentation Overview
author: Shubhangi Sharma
theme: default
paginate: true
---

<style>
/* Custom theme styling */
section {
  font-family: "Segoe UI", system-ui, sans-serif;
  background: #0b1020;
  color: #f5f5f5;
}
h1, h2, h3 {
  color: #ffc857;
}
code {
  background: rgba(255, 255, 255, 0.06);
  padding: 0.1em 0.3em;
  border-radius: 4px;
}
footer {
  font-size: 0.6em;
}
</style>

<!-- _class: lead -->
<!-- _footer: "Product Docs • Page $page / $total" -->

# Product X Documentation

**Technical writer:** Shubhangi Sharma  
**Email:** **22f2000167@ds.study.iitm.ac.in**

Modern, version-controlled documentation for a software product, authored entirely in Markdown and rendered with **Marp**.

---

<!-- _backgroundColor: #111827 -->
<!-- _color: #e5e7eb -->
<!-- _footer: "Architecture • Page $page / $total" -->

## Why Marp for Product Documentation?

- Version-controlled in Git
- Same Markdown used for:
  - 📘 Developer docs
  - 📊 Product training
  - 🎤 Release presentations
- Export to **HTML, PDF, PPTX, and images**
- Ideal for remote & asynchronous teams

> Single source of truth for documentation and slides.

---

<!-- _class: lead -->
<!-- _footer: "Contact • Page $page / $total" -->

## Author & Contact

- **Role:** Technical Writer – Product X
- **Owner of this deck:** Shubhangi Sharma
- **Primary contact for updates:**  
  📧 **22f2000167@ds.study.iitm.ac.in**

This address should be used for documentation reviews, change requests, and release notes coordination.

---

<!-- Background image slide -->
<!-- _footer: "System Overview • Page $page / $total" -->

![bg cover](https://images.pexels.com/photos/1181671/pexels-photo-1181671.jpeg)

# System Overview

Product X is a cloud-native microservices platform for data-intensive applications.

- Kubernetes-based deployment
- REST + gRPC APIs
- Observability via centralized logging and metrics

---

<!-- _backgroundColor: #020617 -->
<!-- _footer: "Complexity • Page $page / $total" -->

## Algorithmic Complexity (Search Module)

The core search pipeline has:

- Index build step: complexity  
  $$
  T_{\text{build}}(n) = O(n \log n)
  $$
- Query evaluation: average complexity  
  $$
  T_{\text{query}}(k) = O(k \log n)
  $$
  where:
  - $n$ = number of indexed documents  
  - $k$ = number of matching candidates

Overall throughput scales as:

$$
\text{Throughput} \approx \frac{1}{T_{\text{query}}(k)}
$$

---

<!-- _footer: "Configuration • Page $page / $total" -->

## Configuration Example (Code with Highlighting)

```yaml
# config/app.yaml
service:
  name: product-x-api
  replicas: 3
  logLevel: info

database:
  host: db.internal
  port: 5432
  poolSize: 20
```


```bash
# Start service in production mode
PRODUCT_ENV=prod ./bin/product-x-api
```
