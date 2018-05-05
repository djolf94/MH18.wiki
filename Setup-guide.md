💻 UPUTSTVO ZA SETUP 


1. npm install u oba direktorijuma

2. instalirati mongodb i nodemon

3. pokrenuti mongodb i napraviti bazu bookstore sa 
    use bookstore 

4. napraviti usera  
    db.createUser({ user:"IME", pwd: "1234", roles: ["readWrite", "dbAdmin"] });

5. napraviti kolekciju users
    db.createCollection('users');

6. pokrenuti mongodb ako nije pokrenut

7. pokrenuti server sa nodemon app.js

8. pokrenuti klijenta sa npm run dev 

😄 