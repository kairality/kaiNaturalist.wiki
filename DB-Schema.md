Taxa will be expanded a few levels as I decide how deep to go in with taxonomy.  The current plan I think is to limit identifications to family level.  (Kingdom > Phylum > Class > Family ) before diving into things like Genus/Species (where I'd need millions of rows) for simplicity in generating seeder data on the project.

All of the sub-tables below "taxa" are seeded and not part of CRUD, only used for metadata / tree traversal.

![Untitled (1)](https://user-images.githubusercontent.com/8377372/172713057-b99b0b10-8d1d-445d-aa80-a1b7ae52c562.png)





```
// Creating tables
Table users as U {
  id int [pk, increment] // auto-increment
  username varcharacter
  email varcharacter
  created_at datetime
  updated_at datetime
}

Table observations as O {
  id int [pk, increment]
  user_id int
  date date
  taxon_id int
  img_url varchar
  latitude float
  longtitude float
  description text
  created_at datetime
  updated_at datetime
  research_grade boolean
}

Table identifications as I {
  id int [pk, increment]
  user_id int
  observation_id int
  taxon_id int
  created_at datetime
  updated_at datetime
  comment varcharacter
}

Table taxa as T {
  id int [pk, increment]
  scientific_name varcharacter
  common_name varcharacter
  kingdom_id int
  phylum_id int
  class_id int
  order_id int
  family_id int
  external_url varcharacter
  external_rank int
}

Table kingdoms as K {
  id int [pk, increment]
  scientific_name varcharacter
  common_name varcharacter
  external_id int
  rank enum
  parent_rank enum
  parent_taxon_id int
}

Table phyla as P {
  id int [pk, increment]
  scientific_name varcharacter
  common_name varcharacter
  external_id int
  rank enum
  parent_rank enum
  parent_taxon_id int
}

Table classes as C {
  id int [pk, increment]
  scientific_name varcharacter
  common_name varcharacter
  external_id int
  rank enum
  parent_rank enum
  parent_taxon_id int
}

Table orders as Ord {
  id int [pk, increment]
  scientific_name varcharacter
  common_name varcharacter
  external_id int
  rank enum
  parent_rank enum
  parent_taxon_id int
}

Table families as F {
  id int [pk, increment]
  scientific_name varcharacter
  common_name varcharacter
  external_id int
  rank enum
  parent_rank enum
  parent_taxon_id int
}

Ref: "users"."id" < "observations"."user_id"

Ref: "users"."id" < "identifications"."user_id"

Ref: "observations"."id" < "identifications"."observation_id"

Ref: "taxa"."id" < "observations"."taxon_id"

Ref: "taxa"."id" < "identifications"."taxon_id"

Ref: "kingdoms"."id" < "phyla"."parent_taxon_id"


Ref: "phyla"."id" < "classes"."parent_taxon_id"

Ref: "classes"."id" < "orders"."parent_taxon_id"

Ref: "orders"."id" < "families"."parent_taxon_id"


Ref: "taxa"."kingdom_id" > "kingdoms"."id"

Ref: "taxa"."phylum_id" > "phyla"."id"

Ref: "taxa"."class_id" > "classes"."id"

Ref: "taxa"."order_id" > "orders"."id"

Ref: "taxa"."family_id" > "families"."id"
```