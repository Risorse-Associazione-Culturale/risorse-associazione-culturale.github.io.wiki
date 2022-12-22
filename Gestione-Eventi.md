Ogni evento è rappresentato da un file markdown. Un file markdown è un file di solo testo con estensione `.md`, non richiede nessun editor (come Word or altri) per essere manipolato, ma il Blocco Note di Windows, TextEdit su macOS, or l'interfaccia web di GitHub sono sufficienti per creare o modificare un file markdown.

## Dove sono salvati gli eventi

Tutti gli eventi sono definiti nella cartella [`_eventi`](https://github.com/Risorse-Associazione-Culturale/risorse-associazione-culturale.github.io/tree/main/_eventi).

Il nome del file dell'evento determina anche il suo indirizzo sul sito RISORSE.

> Ad esempio, un evento il cui file si chiama `un-evento.md` sarà visualizzabile all'indirizzo `/eventi/un-evento`. Il nome del file senza l'estensione `.md`.

Per questo motivo è importante che i nomi di file non contengano spazi (possono essere rimpiazzati con `-`) e non contengano caratteri speciali, o simboli come @, #, %, o altri, o caratteri accentati.

Nella cartella `_eventi` i file sono ordinati alfabeticamente. Un modo semplice per tenerli ordinati è usare come prefisso del nome del file la data dell'evento in un formato ordinabile. Ad esempio:

- `2021-10-05-un-evento.md`
- `2021-11-23-un-altro-evento.md`

La data è nel formato `ANNO-MESE-GIORNO`. I due file rappresentano due eventi diversi, saranno ordinati alfabeticamente dal più vecchio al più recente, e i loro indirizzi sul sito RISORSE saranno, rispettivamente:

- `/eventi/2021-10-05-un-evento`
- `/eventi/2021-11-23-un-altro-evento`

## Formato di un evento

Ogni evento ha lo stesso formato. I file iniziano sempre con un'intestazione. L'intestazione inizia con tre trattini `---` e si conclude con tre trattini `---`. Ad esempio, la seguente struttura rappresenta un evento:

```markdown
---
layout: event
stato: "futuro"
titolo: "Evento di esempio"
luogo: "l'indirizzo del luogo dell'evento"
calendario: "2019-03-14"
---
```

L'intestazione di esempio sopra riportata contiene tutti gli elementi obbligatori per definire un evento:

- `layout`:
  - valore obbligatorio
  - Il valore è sempre "event" e definisce che il file in questione rappresenta un evento
- `stato`
  - valore obbligatorio
  - Può assumere il valore di `futuro` o `completato `, definisce se un evento compare tra quelli futuri o tra quelli passati.
- `titolo`
  - valore obbligatorio
  - Testo che rappresenta il titolo dell'evento
- `luogo`
  - valore obbligatorio
  - Testo che rappresenta il luogo dell'evento
- `calendario`
  - valore obbligatorio
  - La data, e opzionalmente l'ora, dell'evento nel formato `ANNO-MESE-GIORNO` (`yyyy-MM-dd`). Se si desidera inserire l'ora di inizio è possibile aggiungerla come suffisso della data preceduta da una `T`. Ad esempio, `2022-12-21T20:30` rappresenta il "21 dicembre 2022 alle 20:30".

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

Il nuovo file vuoto viene creato e visualizzato. Assegnare un nome, seguendo il formato [descritto in precedenza](#dove-sono-salvati-gli-eventi), ad esempio: `2023-02-12-reddito-di-cittadinanza-e-politiche-del-lavoro.md`:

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

Completare il contenuto del file aggiungendo, tra le virgolette, il `titolo`, il `luogo`, e la data (`calendario`) dell'evento. nessuno dei campi può contenere un "a capo", tutto il contenuto deve essere su una sola riga. Il risultato sarà qualcosa di simile alla seguente immagine:

![image](https://user-images.githubusercontent.com/1325611/208997761-cf19f159-1ab7-48c8-a8e5-806e84ac4995.png)

**6. Aggiunta di testo libero per la pagina di dettaglio**

Le informazioni aggiunte fino ad ora servono per visualizzare gli eventi nelle varie liste presenti sul sito RISORSE. Lo spazio è limitato ed è importante essere succinti. È possible aggiungere ulteriori dettagli che compariranno nella pagina di dettaglio dell'evento. Come si vede dall'immagine qui sotto, tutto il testo che viene inserito dopo l'intestazione verrà visualizzato. È necessario che ci sia una riga vuota tra la fine dell'intestazione e il testo libero.

![image](https://user-images.githubusercontent.com/1325611/208997636-93e59e58-0b53-48c8-a6b2-09d1fc049f8d.png)

**7. Salvare il nuovo evento**

Scorrere verso il fondo della pagina:

1. Selezionare "Create a new branch for this commit and start a pull request.", l'altra opzione dovrebbe essere disabilitata.
2. Lasciare il valore di default nel campo sottostante.
3. Premere "Propose new file".

![image](https://user-images.githubusercontent.com/1325611/209220428-52e361f2-0f7d-4b5a-aeaf-45f0ec1b482e.png)

4. Nella schermata successiva lasciare tutto invariato e premere "Create pull request"

![image](https://user-images.githubusercontent.com/1325611/209221037-98e6bdd6-93ca-47d1-b356-66c01eca133b.png)

In questa fase iniziale, solo l'utente `@mauroservienti` è autorizzato a pubblicare modifiche. La "Pull request" appena creata è una richiesta di apportare modifiche alla versione pubblicata del sito RISORSE.