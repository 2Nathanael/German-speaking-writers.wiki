
SELECT "relation_person-education_institution_name", person_name, institution_name
from "Relation_person-education_institution" rpei 
join Person p on pk_person =fk_person 
JOIN Education_institution ei on fk_education_institution =ei.pk_institution ;

Studied at	Judith Kerr	Central School for Art and Craft
Studied at	Irmgard Keun	Mädchenlyzeum Techner
Studied at	Irmgard Keun	Business School
Studied at	Irmgard Keun	Berlitz School
Studied at	Eduard von Keyserling	University of Tartu
Studied at	Johan Gottfried Kinkel	University of Bonn
Studied at	Bodo Kirchhoff	Schloss Gaienhofen - Evangelische Schule am Bodensee
Studied at	Bodo Kirchhoff	University of Frankfurt

select "relation_city-person_name" , person_name, city_name
from "relation_city-person" rcp 
join Person p on pk_person =fk_person 
join City c on pk_city =fk_city ; 

Birth place	Judith Kerr	Berlin
Exil place	Judith Kerr	Prague
Exil place	Judith Kerr	Paris
Exil place	Judith Kerr	London
Birth place	Irmgard Keun	Berlin
Childhood place	Irmgard Keun	Cologne
Work place	Irmgard Keun	Bonn
Exil place	Irmgard Keun	Amsterdam
Exil place	Irmgard Keun	Ostende
Birth place	Eduard von Keyserling	Tels-Paddern
Study place	Eduard von Keyserling	Tartu
Work place	Eduard von Keyserling	Vienna
Exil place	Eduard von Keyserling	Münich
Study place	Johan Gottfried Kinkel	Bonn
Prison place	Johan Gottfried Kinkel	Berlin
Exil place	Johan Gottfried Kinkel	London
Work place	Johan Gottfried Kinkel	Zürich
Study place	Bodo Kirchhoff	Gaienhofen
Childhood place	Bodo Kirchhoff	Hamburg
Study place	Bodo Kirchhoff	Kirchzarten
Work place	Bodo Kirchhoff	Frankfurt
Study place	Irmgard Keun	Hartz