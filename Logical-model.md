Conceptual model according to the php guide from a conceptual model to a database

person(pk_person, birth_date, birth_year, death_date death_year, gender, notes)

City(pk_city, region_according_to_actual_names, actual_country, notes)
¨
Relation_Person-City(fk_person, fk_city, pk_relation person-city, notes)

Book(pk_book, publicatio_begin_year, publication_end_year, notes)

Relation_book-person(fk_book, fk_person, pk_relation book-person, notes)

Topic(pk_topic, notes)

Relation_book-topic(fk_book, fk_topic, pk_relation_book-topic, notes)

Profession(pk_profession, notes)

Relation_person-profession(fk_person, fk_profession, pk_relation_person-profession)

Education_institution(pk_education_institution, institution_type)

Relation_person-education_institution(fk_person, fk_education_institution, pk_relation_person-
education_institution)

Relation_institution-city(fk_education_institution, fk_city, pk_relation_institution-city)
