Hur man gör en ny användare i linux teminalen.

1. Logga in som root användaren med komandot under.

$ ssh root@server_ip_address

2. Skapa ett nytt användarkonto.

$ adduser dittanvändarnamn

Efter det så kommer du behöva skapa och konfirmera ett lösenord för användaren. Terminalen kommer se ut så här när du är klar.

Adding user `dittanvändarnamn' ...
Adding new group `dittanvändarnamn' (1001) ...
Adding new user `dittanvändarnamn' (1001) with group `dittanvändarnamn' ...
Creating home directory `/home/dittanvändarnamn' ...
Copying files from `/etc/skel' ...
New password: 
Retype new password:
passwd: password updated successfully

Efter du har skapat ett lösenord så kommer kommandet skapa ett home directory för din användare. Efter det så kommer den att kopiera några konfigurationes filer in i ditt nya home directory. Där efter kommer den vilja att du ska skapa ny information till ditt nya home directory. Om du vill så kan du lämna dessa rutor blanka och bara trycka enter. De borde se ut något som texten under.

Changing the user information for dittanvändarnamn
Enter the new value, or press ENTER for the default
    Full Name []:
    Room Number []:
    Work Phone []:
    Home Phone []:
    Other []:
Is the information correct? [Y/n]

3. Nu måste du lägga till användaren i sudo gruppen. På Ubuntu så görs detta aoutomatiskt men det kan vara bra att kunna endå. För att lägga till en användare i sudo gruppen använd usermod kommandot: $ usermod -aG sudo dittanvändarnamn

Tästa där efter din sudo åtkommst genom att byda till din nygjorda användare med kommandot: $ su - dittanvändarnamn

Använd sedan whoami kommandot: $ sudo whoami

Om användaren nu har sudo åtkommst så ska utgången på whoami komandot vara root.





