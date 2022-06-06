Taxa will be expanded a few levels as I decide how deep to go in with taxonomy.  The current plan I think is to limit identifications to family level.  (Kingdom > Phylum > Class > Family ) before diving into things like Genus/Species (where I'd need millions of rows) for simplicity in generating seeder data on the project.

![image](https://user-images.githubusercontent.com/8377372/172254230-00d1b4bb-f15d-4a16-8860-40cb3a049d9e.png)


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

Ref: "users"."id" < "observations"."id"

Ref: "users"."id" < "identifications"."user_id"

Ref: "observations"."id" < "identifications"."observation_id"

Ref: "taxa"."id" < "observations"."taxon_id"

Ref: "taxa"."id" < "identifications"."observation_id"
```