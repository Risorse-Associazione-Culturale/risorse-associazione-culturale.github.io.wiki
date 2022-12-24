Tutti gli eventi sono salvati nella cartella [`_eventi`](https://github.com/Risorse-Associazione-Culturale/risorse-associazione-culturale.github.io/tree/main/_eventi).

## Creazione di un nuovo evento

Per creare un nuovo evento:

**1. Spostarsi sulla tab `<> Code` in alto a sinistra**

![image](https://user-images.githubusercontent.com/1325611/208992075-f58de524-37df-4762-b902-40bba19bdb07.png)

**2. Cliccare sulla cartella `_eventi`**

![image](https://user-images.githubusercontent.com/1325611/208992351-e2240a52-9308-41ef-ac23-3c01fa0442c6.png)

La schermata visualizza tutti gli eventi presenti:

![image](https://user-images.githubusercontent.com/1325611/208992568-03158aa1-8cc2-4ff6-a584-b02cd71c357c.png)

**3. Cliccare su `Add File` e successivamente `+ Create new file`**

![image](https://user-images.githubusercontent.com/1325611/208992978-ffeb9aa9-733c-4389-841b-9648ca8694bd.png)

**4. Assegnare un nome al nuovo file**

Il nuovo file vuoto viene creato e visualizzato. Assegnare un nome al file seguendo alcune regole di base:

- Il nome del file sia tutto minuscolo. Ad esempio, invece di `Reddito di Cittadinanza e Politiche del lavoro` è meglio usare `reddito di cittadinanza e politiche del lavoro`.
- Il nome del file non contenga spazi, possono essere rimpiazzati con `-`. Ed esempio, invece di `reddito di cittadinanza e politiche del lavoro` è meglio usare `reddito-di-cittadinanza-e-politiche-del-lavoro`.
- Il nome del file deve _sempre_ finire con `.md`. Ad esempio, `reddito-di-cittadinanza-e-politiche-del-lavoro.md`.
- Il nome del file sia preceduto dalla data dell'evento nel formato "anno-mese-giorno". Ad esempio, `2023-02-12-reddito-di-cittadinanza-e-politiche-del-lavoro.md` se l'evento è il 12 febbraio 2023.

![image](https://user-images.githubusercontent.com/1325611/208993507-10898115-9e1c-4179-91b1-7a8b6acfe2ce.png)

**5. Inserire l'intestazione di base**

È possibile copiare il contenuto dell'intestazione di base di seguito. Posizionando il mouse sul seguente box, nella parte in alto a destra del box viene visualizzato un pulsante per copiare. Il contenuto copiato può essere incollato nel file del nuovo evento.

```markdown
---
layout: event
stato: "futuro"
titolo: ""
luogo: ""
calendario: ""
---
```

Una volta incollato, o compilato manualmente, il nuovo file risulterà come di seguito:

![image](https://user-images.githubusercontent.com/1325611/208995914-e9077b93-802d-4c44-b3b1-490256be2c4c.png)

Completare il contenuto del file aggiungendo, tra le virgolette, il `titolo`, il `luogo`, e la data (`calendario`) dell'evento. I seguenti campi devono tutti essere compilati:

- `titolo`: Testo che rappresenta il titolo dell'evento
- `luogo`: Testo che rappresenta il luogo dell'evento
- `calendario`: La data dell'evento nel formato `ANNO-MESE-GIORNO` (`yyyy-MM-dd`). Se si desidera inserire l'ora di inizio è possibile aggiungerla come suffisso della data preceduta da una `T`. Ad esempio, `2022-12-21T20:30` rappresenta il "21 dicembre 2022 alle 20:30".

> Nota: Nessuno dei campi può contenere un "a capo", tutto il contenuto deve essere su una sola riga.

Il risultato sarà qualcosa di simile alla seguente immagine:

![image](https://user-images.githubusercontent.com/1325611/208997761-cf19f159-1ab7-48c8-a8e5-806e84ac4995.png)

**6. Aggiunta di testo libero per la pagina di dettaglio**

Le informazioni aggiunte fino ad ora servono per visualizzare gli eventi nelle varie liste presenti sul sito RISORSE. Lo spazio è limitato ed è importante essere succinti. È possible aggiungere ulteriori dettagli che compariranno nella pagina di dettaglio dell'evento. Come si vede dall'immagine qui sotto, tutto il testo che viene inserito dopo l'intestazione verrà visualizzato. È necessario che ci sia una riga vuota tra la fine dell'intestazione e il testo libero.

![image](https://user-images.githubusercontent.com/1325611/208997636-93e59e58-0b53-48c8-a6b2-09d1fc049f8d.png)

## Salvare un evento

Per salvare un nuovo evento o un evento appena modificato, scorrere verso il fondo della pagina e:

1. Selezionare "Create a new branch for this commit and start a pull request.", l'altra opzione dovrebbe essere disabilitata.
2. Lasciare il valore di default nel campo sottostante.
3. Premere "Propose new file":

![image](https://user-images.githubusercontent.com/1325611/209220428-52e361f2-0f7d-4b5a-aeaf-45f0ec1b482e.png)

4. Nella schermata successiva lasciare tutto invariato e premere "Create pull request":

![image](https://user-images.githubusercontent.com/1325611/209221037-98e6bdd6-93ca-47d1-b356-66c01eca133b.png)

In questa fase iniziale, solo l'utente `@mauroservienti` è autorizzato a pubblicare modifiche. La "Pull request" appena creata è una richiesta di apportare modifiche alla versione pubblicata del sito RISORSE.