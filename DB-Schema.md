Taxa will be expanded a few levels as I decide how deep to go in with taxonomy.  The current plan I think is to limit identifications to family level.  (Kingdom > Phylum > Class > Family ) before diving into things like Genus/Species (where I'd need millions of rows) for simplicity in generating seeder data on the project.

I added the Kingdom > Phylum Class > Family side schema as an  example of the type of taxa I would allow, but this will be seeded via API (I will use the iNaturalist API to generate taxonomy objects (https://api.inaturalist.org/v1/docs/)

![image](https://user-images.githubusercontent.com/8377372/172254230-00d1b4bb-f15d-4a16-8860-40cb3a049d9e.png)

```

// Creating tables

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
  taxon_id int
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
}

Table kingdom as K {
  id int [pk, increment]
  scientific_name varcharacter
  common_name varcharacter
}

Table phylum as P {
  id int [pk, increment]
  kingdom_id kingdom_id
  scientific_name varcharacter
  common_name varcharacter
}

Table class as C {
  id int [pk, increment]
  phylum_id int
  scientific_name varcharacter
  common_name varcharacter
}

Table family as F {
  id int [pk, increment]
  class_id int
  scientific_name varcharacter
  common_name varcharacter
}

Ref: "users"."id" < "observations"."id"

Ref: "users"."id" < "identifications"."user_id"

Ref: "observations"."id" < "identifications"."observation_id"

Ref: "taxa"."id" < "observations"."taxon_id"

Ref: "taxa"."id" < "identifications"."observation_id"


Ref: "kingdom"."id" < "phylum"."kingdom_id"

Ref: "phylum"."id" < "class"."phylum_id"

Ref: "class"."id" < "family"."class_id"
```