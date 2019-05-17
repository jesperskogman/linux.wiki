Det är viktigt att hålla ditt system uppdaterat så att det funkar så bra som möjligt och för det så behöver du använda apt. 

apt fungerar på en databas med tillgängliga packages. Om databasen inte blir uppdaterad så vet inte ditt system om det finns nya packages tillgängliga. Det är på grund av den här anledningen som du borde uppdatera ditt repository i ditt linux system direkt efter du har instalerat det.

För att uppdatera package databasen så behöver du ha tillgång till sudo kommandot. Se till att du har det först. Efter det skriv komandot: sudo apt update

när du kör detta komando så kommer du se package informationen bli hämtad från olika servrar tills du får fram: X packages can be upgraded. Run 'apr list --upgradable' to see them

För att sen upgradera dina installerade packages skriv: sudo apt upgrade

Detta komandot kommer visa dig hur många och villka alla paketen är som kommer bli uppgraderade.

Det finns också ett annat komand som du kan använda för att komplett uppgradera dina packages. Det kommandot är: sudo apt full-upgrade

Detta komandot funkar lika dant som: sudo apt update. Den enda skillnaden är att om systemuppgraderingen behöver ta bort packages som redan är instalerade så kommer det att göra det till skillnad från: sudo apt upgrade som inte kommer att göra det

