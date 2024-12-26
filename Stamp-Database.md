The database is backended with Redis. 

Each stamp record consists of: 

1. Stamp ID. This is automatic by Redis and won't be displayed on the site

2. Stamp Image. 

3. Year of the stamp. This field may be empty

4. Country/region of the stamp. This field may be empty

5. Theme of the stamp. This field can be of multiple values

6. Condition of the stamp. This is selective from: intact, filthy, broken

6. Name of the stamp. This is automatic and in the form of: [first theme elmenet], [condition], [country/region], [year]

7. A short description of the stamp. 