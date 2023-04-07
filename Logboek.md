# Sprint 9 
In deze sprint ben ik bezig met het ontwerpen en maken voor een opdrachtgever een interactieve toepassing die voor iedereen toegankelijk is.

## Week 1

### Maandag

Vandaag ben ik bezig geweest met het voorbereiden en inventariseren van de opdracht. Wat ik nog moet doen en wat ik daar voor nodig heb. Ik ben begonnen met het maken van een analyse van de leertaak. 

Hier heb ik geanalyseert over wat ik in de verschillende fases van de dev-lifecycle moet doen.


<img width="800" src="https://user-images.githubusercontent.com/64197688/227169877-57a378de-a0c3-4323-b0a8-83a9b02ef44e.jpg">

### Donderdag

Vandaag ben ik op de differentiatie bezig geweest met opzetten van een formulier op nieuwe spelers te kunnen posten naar https://api.ultitv.fdnd.nl/docs/players. Ik heb een form gebouwd in `newPlayer.ejs` om te kunnen testen met het posten van een nieuwe speler.

<img width="855" alt="Screenshot 2023-03-23 at 16 18 15" src="https://user-images.githubusercontent.com/64197688/227250057-e084a49a-898f-48ca-b66a-a529b91fe37f.png">

Deze form heb ik gemaakt aan de van de API van Joost en Justus. De vereiste structuur om hier data te kunnen posten is als volgt:


<img width="596" alt="Screenshot 2023-03-23 at 16 21 58" src="https://user-images.githubusercontent.com/64197688/227251142-8e5b3490-9412-464b-846c-c09e0feae86d.png">

Dit werkte alleen niet, na meerdere uren te besteden om dit proberen op te lossen. Heb ik Insomnia opgestart en een POST request gedaan. Hier kreeg ik een `"Internal Error 500"`, tot hier heb ik geprobeerd om oplossingen te zoeken. 

<img width="979" alt="Screenshot 2023-03-23 at 16 25 48" src="https://user-images.githubusercontent.com/64197688/227254577-c192f835-0233-44a3-9c17-d592d79e6f37.png">

<br>
Oplossing:  <br>
De uiteindelijke oplossing was het maken van een nieuw object en deze mee te geven met `req.body.answers` 

<img src="https://user-images.githubusercontent.com/64197688/230627263-59ca056e-c399-41cc-9a70-5077e84ed5c6.png" width="600">
