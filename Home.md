# Modellazione di una schiumarola
## Modellazione del manico
### Ho iniziato con l'inserire le immagini delle tre viste ortogonali dell'oggetto.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/1.PNG)
### Per la realizzazione del manico sono partita da un cilindro. Ho inserito una serie di loop di cui poi ho modificato ampiezza e posizione tramite il comando sposta e scala, facendo in modo che il cilindro seguisse la forma dell'oggetto.![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/3.PNG) 
### Su un estremo del manico ho inserito un ulteriore loop (comando swift loop) in modo da avere uno spigolo più netto. Usando il comando Inset ho creato un poligono più piccolo sulla faccia. Ho poi estruso tale poligono con Bevel per ottenere la sporgenza caratteristica dell'oggetto. Ho inserito spigoli di supporto con swift loop. Ho infine ripetuto l'operazione anche sull'estremo opposto.![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/4.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/7.PNG)
### Per la realizzazione dell'anello all'estremità del manico ho disegnato una linea (Create->shape->line) che ne riprendesse l'andamento basandomi sulla vista dell'oggetto dall'alto, fermandomi tuttavia a metà dell'anello. Con il comando Cut ho unito i vertici dell'ottagono e con il comando Chamfer ho creato dei quadrati sulla faccia. Ne ho poi selezionato uno dei due e ho usato il comando extrude along spline. Infine ho usato il tasto simmetria per completare l'elemento.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/11PNG.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/12.PNGhttps://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/12.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/13.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/14PNG.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/15.PNG)
## Modellazine della spatola
### Per la realizzazione della spatola sono partita da un esagono che rappresenta il buco centrale, l'ho poi copiato più volte mantenendo la stessa distanza (shift+ sposta/ruota inserendo il numero di copie necessarie) in modo da ottenere la stessa trama di buchi della spatola, il tutto limitandomi ad un sesto di cerchio. Tramite il comando Bridge ho collegato i lati degli esagoni creando una maglia regolare. Una volta creata la maglia ho cancellato gli esagoni creando così i buchi della schiumarola. Infine ho ruotato e copiato lo spicchio in modo da completare il cerchio e ho unito i vari elementi con il comando Attach.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/17.PNG)
### Per dare la curvatura alla spatola ho usato una soft selection.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/18.PNG)
### Ho poi ruotato la spatola basandomi sulla foto frontale dell'oggetto.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/19.PNG)
### Con lo strumento sposta ho allungato i bordi di una parte del cerchio per creare la parte allungata della spatola.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/20.PNG)
### Ho allineato i vertici e creato dei loop in prossimità del cerchio. Ho modificato i vari loop con lo stumento Scale rendendo la struttura simile a quella dell'oggetto.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/21.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/22.PNG)
### Da una vista frontale ho spostato poi i vertici dell'estremità dell'elemento portandoli alla giusta altezza.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/23.PNG)
### Ho dato poi la tridimensionalità all'intera struttura tramite il comando Shell.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex1/master/img/tutorial/24.PNG)
### Infine ho unito spatola e manico con il comando Attach.

