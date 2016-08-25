dog (dog_id, cage number/name, breed, sex, age, size, time to live, shelter_id, s/n, hw, maternal status, fee)

cat (cat_id, cage number/name, breed, sex, age, time to live, shelter_id, s/n, hw, felv_fiv_status, maternal_status, claw_status, fee)

other_animal (other_id, cage number/name, species, sex, age, time to live, shelter_id, fee)

shelter (shelter_id, location_id, phone, email, website, hours_of_operation, kill_conditions)

location (location_id, address, city, state, country, zip)

person (person_id, location_id, phone, email, criteria_id)

adopter (adopter_id, person_id, criteria_id, vet/reference)

criteria (criteria_id, //add)

foster (foster_id, person_id, criteria_id, vet/reference)

rescue (rescue_id, name, location_id, phone, email, website, person_id, status)

transport (transport_id, name, range, phone, email, website, person_id, fees, animal type, requirements)

boarding (boarder_id, name, location_id, phone, email, website, person_id, fees, time_constraint, requirements, capacity)

vet (vet_id, name, location_id, phone, website, phone, hours, facility_info)
