---
type: system
icon: "🏷️"
registry:
  - id: story
    tr: "Hikaye"
    en: "Story"
    icon: "📖"
    folder: "02 — Stories"
    template: "Story"
    timeline: true
    fields: []
  - id: character
    tr: "Karakter"
    en: "Character"
    icon: "👤"
    folder: "03 — Characters"
    template: "Character"
    timeline: true
    fields:
      - { name: species, tr: "Tür", en: "Species", kind: link }
      - { name: faction, tr: "Fraksiyon", en: "Faction", kind: link }
      - { name: titles, tr: "Unvanlar", en: "Titles", kind: list }
      - { name: birth, tr: "Doğum", en: "Birth", kind: time }
      - { name: death, tr: "Ölüm", en: "Death", kind: time }
      - { name: alias-history, tr: "Ad geçmişi", en: "Alias history", kind: aliases }
  - id: species
    tr: "Tür / Yaşam Formu"
    en: "Species"
    icon: "🧬"
    folder: "04 — Species"
    template: "Species"
    timeline: false
    fields:
      - { name: homeworld, tr: "Anayurt", en: "Homeworld", kind: link }
      - { name: lifespan, tr: "Ömür", en: "Lifespan", kind: text }
      - { name: intelligence, tr: "Zekâ", en: "Intelligence", kind: text }
      - { name: traits, tr: "Özellikler", en: "Traits", kind: list }
  - id: place
    tr: "Mekân / Gezegen"
    en: "Place"
    icon: "🪐"
    folder: "05 — Places"
    template: "Place"
    timeline: false
    fields:
      - { name: place-kind, tr: "Mekân tipi", en: "Place kind", kind: select, options: ["planet", "star system", "city", "station", "region", "dimension"] }
      - { name: parent-place, tr: "Üst mekân", en: "Parent place", kind: link }
      - { name: inhabitants, tr: "Sakinleri", en: "Inhabitants", kind: links }
      - { name: conditions, tr: "Koşullar", en: "Conditions", kind: text }
  - id: faction
    tr: "Fraksiyon"
    en: "Faction"
    icon: "⚔️"
    folder: "06 — Factions"
    template: "Faction"
    timeline: false
    fields:
      - { name: founded, tr: "Kuruluş", en: "Founded", kind: time }
      - { name: dissolved, tr: "Dağılış", en: "Dissolved", kind: time }
      - { name: base, tr: "Merkez", en: "Base", kind: link }
      - { name: leaders, tr: "Liderler", en: "Leaders", kind: links }
      - { name: members, tr: "Üyeler", en: "Members", kind: links }
      - { name: allies, tr: "Müttefikler", en: "Allies", kind: links }
      - { name: enemies, tr: "Düşmanlar", en: "Enemies", kind: links }
  - id: object
    tr: "Nesne / Silah"
    en: "Object"
    icon: "🗡️"
    folder: "07 — Objects"
    template: "Object"
    timeline: false
    fields:
      - { name: object-kind, tr: "Nesne tipi", en: "Object kind", kind: select, options: ["weapon", "artefact", "vehicle", "technology", "relic"] }
      - { name: owner, tr: "Sahibi", en: "Owner", kind: link }
      - { name: origin, tr: "Kökeni", en: "Origin", kind: text }
      - { name: abilities, tr: "Yetenekler", en: "Abilities", kind: list }
  - id: event
    tr: "Olay"
    en: "Event"
    icon: "⚡"
    folder: "08 — Events"
    template: "Event"
    timeline: true
    fields:
      - { name: participants, tr: "Katılanlar", en: "Participants", kind: links }
      - { name: location, tr: "Yer", en: "Location", kind: link }
      - { name: outcome, tr: "Sonuç", en: "Outcome", kind: text }
  - id: law
    tr: "Yasa / Kural"
    en: "Law"
    icon: "📜"
    folder: "00 — Laws"
    template: "Law"
    timeline: false
    fields:
      - { name: scope, tr: "Kapsam", en: "Scope", kind: select, options: ["universe", "local"] }
      - { name: applies-to, tr: "Geçerli olduğu", en: "Applies to", kind: links }
      - { name: timeline-scope, tr: "Geçerli çizgiler", en: "Timeline scope", kind: list }
      - { name: exceptions, tr: "İstisnalar", en: "Exceptions", kind: links }
  - id: draft
    tr: "Taslak / Konsept"
    en: "Draft"
    icon: "💭"
    folder: "09 — Drafts"
    template: "Draft"
    timeline: false
    fields:
      - { name: idea-for, tr: "Şunun için fikir", en: "Idea for", kind: text }
      - { name: promoted-to, tr: "Terfi edildi", en: "Promoted to", kind: link }
  - id: timeline
    tr: "Zaman Çizgisi"
    en: "Timeline"
    icon: "🕰️"
    folder: "01 — Timelines"
    template: "Timeline"
    timeline: false
    fields:
      - { name: timeline-kind, tr: "Çizgi tipi", en: "Timeline kind", kind: select, options: ["primary", "parallel"] }
      - { name: timeline-id, tr: "Çizgi kimliği", en: "Timeline id", kind: text }
      - { name: diverges-from, tr: "Ayrıldığı çizgi", en: "Diverges from", kind: link }
      - { name: divergence-point, tr: "Ayrılma noktası", en: "Divergence point", kind: link }
      - { name: flows, tr: "Akışlar", en: "Flows", kind: list }
---

# Types

This note's frontmatter is read by the plugin. Add an entry to define a new type; the body is yours to document them in.
