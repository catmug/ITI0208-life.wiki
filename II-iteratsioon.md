JPA (+ et me ei peaks kasutama skripte baasi loomiseks) + PaginationRepo FE Tabel 
1. Kasutajana soovin vaadata oma kulutusi, mis on lisatud etteantud perioodil
2. Kasutajana soovin vaadata oma kulutusi kuu vaates
3. Kasutajana soovin vaadata oma kulutusi nädala vaates

Spring security, Login page (oAuth) krista
4. Sisselogimine

Issues brainstrorm
Technical debt:
* Rename class fields, table columns, frontend variables (classfields ja front jah, aga andmebaasi ei ole tarvis muuta)
* Add DTO's to simplyfy api
* Add JPA
* Should we validate?? see vee validate js (kui ei ole piisavalt tööd)

Bug:
* When editing expense in modal category is not selected
* When you start adding an expense there should be an initial selection 

Rewrite:
* Category Dropdown should have possibility to add initial selected value from another component
* See if modal can be made into a component

Enhancement:
* User gets feedback when adds/deletes/updates + empty field (krista)
* Add login
* add month view/ add week view / add period view (this is the same component)