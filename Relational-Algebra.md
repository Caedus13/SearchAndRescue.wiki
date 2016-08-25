Dogs table
∏pic, dog.name, breed, sex, age, size, time to live, shelter.name, address, city, state, country, zip(dog⨝shelter⨝location)

Cats table
∏pic, cat.name, breed, sex, age, time to live, shelter.name, address, city, state, country, zip(cat⨝shelter⨝location)

Other animals
∏pic, animal.name, series, sex, age, time to live, shelter.name, address, city, state, country, zip(other_animal⨝shelter⨝location)

Shelter
∏name, website, phone, hours, kill, address, city, state, country, zip(shelter⨝location)

Rescue
∏rescue.name, website, email, phone, preson.name, address, city, state, country, zip(rescue⨝person⨝location)

Transports
∏transport.name, website, email, phone, preson.name, animal_type, range(transport⨝person⨝location)

Adopters
∏name, email, phone, address, city, state, country, zip(boarder⨝person⨝location)

Fosters
∏name, email, phone, address, city, state, country, zip(foster⨝person⨝location)

Boarders
∏name, email, phone, address, city, state, country, zip(boarder⨝person⨝location)
