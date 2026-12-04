# Simon Kirrane — Content Director Portfolio

Live site: [https://portfolio.simonkirrane.com/](https://portfolio.simonkirrane.com/)

Selected content direction, digital publishing, B2B SaaS growth, and Generative Engine Optimization (GEO) case studies by **Simon Kirrane** ([simonkirrane.com](https://www.simonkirrane.com/)).

## Overview

This repository hosts the portfolio subdomain for Simon Kirrane, bridging senior editorial leadership and technical GEO/structured data governance ([signal.simonkirrane.com](https://signal.simonkirrane.com/)).

### Featured Case Studies
- **Kolekti & Mosaic (`#templates`):** Bottom-of-funnel Confluence templates and frameworks strategy scaling monthly organic traffic by 171% and monthly active users from 6,600 to 36,000.
- **Future plc — Advnture.com (`#advnture`):** Concept-to-market digital publishing launch in 6 weeks, scaling to 8.4 million quarterly visits.
- **Canon EMEA (`#canon`):** Global editorial workflows and evergreen creator profiles for the Canon EMEA Ambassador launch.
- **KOB Publishing — W42ST (`#w42st`):** Hyperlocal print and digital brand launch in New York.
- **AI & GEO Strategy (`#ai-work`):** Authoring the [Signal](https://signal.simonkirrane.com/) semantic GEO framework, *The Generative AI Playbook*, and Atlassian Rovo/Confluence macro extraction workflows.

## Entity & Schema Architecture

- **Page Type:** `CollectionPage` (`https://portfolio.simonkirrane.com/#collectionpage`) containing an `ItemList` of `CreativeWork` case studies.
- **Canonical Entity Anchor:** All case studies and page authorship resolve to `@id: "https://www.simonkirrane.com/#person"`, anchored on the primary `ProfilePage` at [https://www.simonkirrane.com/](https://www.simonkirrane.com/).
- **Static Fallback:** `index.html` includes a semantic `<noscript>` summary block so crawlers and non-JS parsers ingest the full case study text and citations cleanly.
