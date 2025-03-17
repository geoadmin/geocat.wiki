# 📍 When & Where
* 31.03.2025 and 01.04.2025
* Swisstopo (Wabern bei Bern). Room to be defined

# 📅 General objectives of the event
* Define a common architecture for federated search (multi-sources: [geo.admin.ch](https://map.geo.admin.ch/#/map?lang=en&center=2660000,1190000&z=1&topic=ech&layers=ch.swisstopo.zeitreihen@year=1864,f;ch.bfs.gebaeude_wohnungs_register,f;ch.bav.haltestellen-oev,f;ch.swisstopo.swisstlm3d-wanderwege,f;ch.vbs.schiessanzeigen,f;ch.astra.wanderland-sperrungen_umleitungen,f&bgLayer=ch.swisstopo.pixelkarte-farbe), [geocat.ch](https://www.geocat.ch/geonetwork/srv/eng/catalog.search#/home), [geodienste.ch](https://geodienste.ch/)).
* Prototype a unified search interface (UI/UX, results design).
* Test and validate an initial technical integration between the different platforms.
* Harmonise metadata (templates, priority fields for search).
* Decide on the backend technology and search engine ([ElasticSearch](https://www.elastic.co/docs) or other).

# 📍 Audience / Participants to be invited
* Back-end developers (API, search engines, ElasticSearch experts).
* Front-end developers (UI/UX, Angular, React, Vue, etc.).
* Geodata experts (knowledgeable in geodienste, geocat, geo.admin, and metadata standards).
* Business experts / end users (to define expectations in terms of research and results).
* DevOps / Integrators (CI/CD, API gateways, security, performance).
## 👉 Concrete list:
* Raphaëlle Arnaud (geocat.ch, Geodata + Business)
* Stefan Biegger (geo.admin.ch, DevOps + Front-end)
* Olivier Curdy (geocat.ch, Front-end + DevOps)
* Dominic Kottmann (geodienste.ch, Back-end + Front-end)
* Florent Gavin (geocat.ch, Back-end + Front-end)
* Pascal Barth (geo.admin.ch, Back-end + Front-end)
* Stefan Heinemann (geo.admin.ch)
* Rony Speck (geodienste.ch)
* Sarah Schöni (ebp.ch, Business expert / end users)
* Olivia Guyot (geocat.ch, Front-end) -> remote

# 🧭 3. Proposed format and schedule (over 2 days)
## 🗓️ Day 1 — Framing and brainstorming
### Morning:
* Presentation of search technology of the different apps(each in turn).
* User expectations: Use cases -> "Discovery of geo(meta)data and API documentation"[Discovery of geo(meta)data and API documentation](https://swissgeoplatform.atlassian.net/browse/GPS-32), ["Go4Sustainability"](https://swissgeoplatform.atlassian.net/browse/GPS-25), ["Finding place to live"](https://swissgeoplatform.atlassian.net/browse/GPS-24)...
* Limits of current searches on each platform.
### Afternoon:
* Workshops in sub-groups:
  * Harmonisation of data and metadata models.
  * Definition of research priorities (which fields are essential?).
  * Proposal of target architecture (API, engine, federation, interface).
* Pooling (sharing of results).
## 🗓️ Day 2 — Prototyping and technical development
### Morning:
* Formation of 2-3 teams according to the following areas:
  * ⚙️ Back-end (API federation / ElasticSearch interconnection / GeoNetwork).
  * 🎨 Front-end (search interface and results display).
  * 🧠 Common metadata model (mapping between systems).
### Afternoon:
* Rapid development sprint.
* Inter-team tests (e.g. the interface already uses the federated API).
* Quick demonstration of each prototype.
## 🗓️ Following days if necessary
* Finalisation of POCs.
* Quick documentation: what works, what remains to be done.
* Formal presentation to sponsors and decision-makers.
* Post-sprint action plan (roadmap, project team, next deliverables).
# 📊 5. Expected sprint results
Résultat | Description
-- | --
Search API prototype | An API that queries at least two platforms (e.g. geo.admin + geocat).
UI prototype | A functional search form with some visible results.
Metadata mapping document | Cross-tabulation of the main fields (from each platform to a common model).
Target technical architecture | Validated technical diagram with flows and interactions between systems.
Roadmap next steps | List of post-sprint projects (what remains to be done).

