# 1. Introduction

This manual consists of forms explanations of the "Alexandria" application. Through this document, we will try to explain the functionality of the elements of each form and thus further facilitate the already quite intuitive use of the application interface.

# 2. Login

When starting the application, a form opens where we can enter our username and password, and then by pressing the "Log in" button, the application goes through input authentication and authorization. If the data is invalid, the "Login failed" pop-up window pops up.

![Login Form](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormLogin.png)

# 3. Homepage

Application homepage. By pressing the "Log out" button, the user returns to the login form. Pressing the remaining buttons opens the forms that are explained in the text below. <br>

![Homepage Form](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormMain.png)

# 4. Literatures <br>

On this page of the application, we have records of all literature, options for adding new ones, withdrawing existing literature, records of all pickings, as well as the possibility of adding authors and categories (if we need them when adding new literature).

![Literatures Form](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormLiteratures.png)

# 5. Dodaj knjižnu građu <br>

Forma za dodavanje nove knjižne građe gdje dodajemo njen naziv, autora i kategoriju i kada je dodamo ona se nalazi u listi primki unutar koje možemo dodati više knjižnih građi unutar jedne primke.

![Forma Primka](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormPickingIn.png)

# 6. Dodaj autora <br>

Na ovoj formi dodajemo ime i prezime autora.

![Forma Dodaj autora](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormAddAuthor.png)

# 7. Dodaj kategoriju <br>

Ovdje unosimo naziv kategorije i kratki opis iste.

![Forma Dodaj kategoriju](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormAddCategory.png)

# 8. Primke i otpremnice <br>

Forma na kojoj možemo vidjeti sve primke i njihove stavke, kao i sve otpremnice.

![Forma Primke i otpremnice](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormPickings.png)

# 9. Korisnici <br>

Forma za uređivanje korisnika i članarina, na kojoj vidimo i njihove elemente u obliku popisa. Pritiskom na tipke _Aktiviraj/Deaktiviraj_ i _Obriši korisnika_ odmah vidimo promjene, dok _Kreiraj članarinu_ i _Kreiraj korisnika_ otvara za to predviđene forme.

![Forma Korisnici](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormUsers.png)

# 10. Kreiraj korisnika <br>

Ovdje unosimo informacije o novom korisniku i dodjeljujemo mu ulogu.

![Forma Novi korisnik](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormCreateUser.png)

# 11. Kreiraj članarinu <br>

U padajućem izborniku biramo željenog korisnika i pritiskom na _Kreiraj_ u bazu se dodaje članarina za tog korisnika u trajanju od jedne godine.
 
![Forma Kreiraj članarinu](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormCreateMembership.png)

# 12. Loans<br>

This form enables us to se a list of all loans and can create a new one, return an active one, display all late loans and see issued receipts.

![Loans Form](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormLoans.png)

# 13. New loan <br>

Here we can loan literature to the member by selecting the literature and user from the list. Instead of selecting the member from the list, we can scan the QR code from his membership card.

![New Loan Fomr](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormNewLoan.png)

# 14. Late loans<br>

Form which shows information about late loans and on which, by pressing the button _Notify user_, email is send to the selected user that he has unpaid late loan. Before being able to send an email, you need to provide your SMTP server and email credentials in the app config file.

![Late Loans Form](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormLateLoansList.png)

# 15. Receipts<br>

On this form, we can see all issued receipts, including the employee who issued the receipt, the user for whom the receipt is issued and the cost of his late literature return.

![Receipts Form](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormReceipts.png)

# 16. Statistics <br>

Graphic display of the number of loans per member, the number of loans per literature and the number of loans per author.

![Statistics Form](https://github.com/tskobic/Alexandria/blob/master/Documentation/FormStatistics.png)