# Fix R36S clone (EmuELEC) – la console vede i giochi solo in una partizione da 5 MB e ignora quella grande

**Hardware:** clone R36S, scheda madre **GA36-MB v1.1**
**Firmware:** **EmuELEC** (single SD)
**PC usato per il fix:** Linux Mint, MicroSD da 128 GB collegata via lettore

---

## Prerequisito: parti dall'immagine originale del modello

Questa guida presuppone che la MicroSD sia stata **prima flashata con l'immagine originale
(recovery) di questo modello**. Quella è l'immagine che crea il layout di partizioni descritto
sotto (con la partizione ROMS da ~5 MB come `mmcblk0p1`), ed è il punto di partenza del fix.

- **Immagine originale (recovery) per R36 A33:**
  https://www.mediafire.com/file/6ynv87a26icrehx/r36-a33-recovery-img.zip/file

Passi:

1. Scarica ed estrai lo `.zip` (otterrai un file `.img`).
2. Scrivilo sulla MicroSD con **balenaEtcher** (consigliato, cross-platform) oppure con `dd`:
   ```bash
   # ATTENZIONE: controlla la lettera del device con lsblk, sbagliarla cancella il disco sbagliato!
   sudo dd if=r36-a33-recovery.img of=/dev/sdX bs=4M status=progress conv=fsync
   sync
   ```
3. (Opzionale, prima del fix) ingrandisci la partizione grande nello spazio libero della scheda
   e copiaci dentro le ROM, come avevi fatto tu.
4. A questo punto ti ritrovi nella situazione descritta sotto: la console vede solo i ~5 MB.
   Applica il fix.

---

## Il sintomo

La console si avvia, ma EmulationStation rileva i giochi **solo** se messi in una minuscola
partizione da ~5 MB (la prima della scheda). Se crei una partizione nuova e grande (es. 116 GB)
e ci copi le ROM, **la console la ignora completamente**.

## La causa (importante: vale per tutti questi cloni EmuELEC)

EmuELEC NON cerca la partizione delle ROM per **etichetta (label)** né per **UUID**.
Guardando lo script reale di mount dentro l'immagine di sistema
(`/usr/bin/mount_romfs.sh`, estratto dallo squashfs `SYSTEM`) si trova questa riga:

```bash
ROMS_PART_LABEL='mmcblk0p1'
LINE_EEROMS="$(blkid | grep "${ROMS_PART_LABEL}")"
```

Tradotto: EmuELEC monta come `/storage/roms` **la PRIMA partizione della SD**
(`mmcblk0p1`), col nome del device **scritto fisso nel codice**.

Per questo una partizione nuova creata "dopo" non viene mai vista: non è la partizione #1.

> Esiste anche un secondo meccanismo (per chiavette/HDD USB esterni): EmuELEC cerca
> `/var/media/*/roms/emuelecroms`, cioè una partizione con dentro una cartella `roms/`
> contenente un file vuoto chiamato `emuelecroms`. Ma è pensato per dischi esterni, non
> è garantito che monti una seconda partizione della stessa SD di boot.

## La soluzione che ho usato (la più pulita: ZERO copia di dati)

Non ho copiato 116 GB e non ho riformattato niente. Ho semplicemente **riscritto la "mappa"
(la tabella delle partizioni MBR)** in modo che la voce **#1** punti ai settori dove c'erano
già i giochi (la mia partizione grande), eliminando la voce della partizione vecchia.

Il trucco è non riscrivere TUTTA la tabella (su queste immagini fallisce, perché la partizione
di boot e le logiche stanno "dentro" il range della partizione estesa). Si modifica **solo la
singola voce** con `sfdisk -N`, che lascia intatto tutto il resto.

### Situazione di partenza (output `sudo sfdisk -d /dev/sdX`)

```
/dev/sdX1 : start=4956161,  size=11099,      type=b   <- ROMS da 5 MB (mmcblk0p1)
/dev/sdX2 : start=73728,    size=65536,      type=6, bootable
/dev/sdX3 : start=1,        size=4956160,    type=85  (partizione estesa)
/dev/sdX4 : start=4968448,  size=243302400,  type=b   <- la mia partizione grande (116 GB)
/dev/sdX5..8 : ... partizioni di sistema EmuELEC (dentro l'estesa)
```

Nota: la partizione grande (`sdX4`) iniziava **subito dopo** la piccola (`sdX1`), quindi
i settori erano contigui. Questo è ciò che rende il trucco possibile.

### Comandi (sostituisci `sdX` con la TUA scheda – controlla bene con `lsblk`!)

```bash
# 0) Identifica la scheda. NON sbagliare lettera o cancelli il disco sbagliato!
lsblk -f

# 1) BACKUP della tabella partizioni (per poter tornare indietro)
sudo sfdisk -d /dev/sdX > ~/backup_tabella_sd.txt
cat ~/backup_tabella_sd.txt   # annotati start/size della partizione GRANDE

# 2) Smonta tutte le partizioni della scheda
for p in 1 2 3 4 5 6 7 8; do sudo umount /dev/sdX$p 2>/dev/null; done

# 3) Elimina SOLO la voce della tua partizione grande dalla tabella
#    (cancella la riga in tabella, NON i dati: i byte restano sul disco)
sudo sfdisk --delete /dev/sdX 4

# 4) Ridefinisci la voce #1 perché punti ESATTAMENTE ai settori della partizione grande.
#    Usa gli stessi start= e size= che la grande aveva al passo 1!
#    (il "umount + comando insieme" evita che l'automount la rimonti a metà)
for p in 1 2 3 4 5 6 7 8; do sudo umount /dev/sdX$p 2>/dev/null; done
echo 'start=4968448, size=243302400, type=b' | sudo sfdisk --no-reread --force -N 1 /dev/sdX

# 5) Rileggi la tabella e verifica
sudo partprobe /dev/sdX
lsblk -f /dev/sdX
```

Suggerimento: prima di lanciare il passo 4 "per davvero", provalo a vuoto aggiungendo
`--no-act` (dry-run): non scrive nulla e ti mostra il risultato.

```bash
echo 'start=4968448, size=243302400, type=b' | sudo sfdisk --no-act -N 1 /dev/sdX
```

### Risultato

`mmcblk0p1` (la partizione #1) ora È la partizione da 116 GB con tutti i giochi già dentro.
Al riavvio EmuELEC la monta come `/storage/roms` e EmulationStation vede tutto.
Tempo: pochi secondi. Dati copiati: zero.

## Sulla console, dopo il fix

Inserisci la SD e avvia. Se ES mostra ancora la lista vecchia/vuota, vai su
**Game Settings -> Update Gamelists** (oppure riavvia una seconda volta) per rigenerare gli elenchi.

## Per tornare indietro (rollback)

```bash
for p in 1 2 3 4 5 6 7 8; do sudo umount /dev/sdX$p 2>/dev/null; done
sudo sfdisk /dev/sdX < ~/backup_tabella_sd.txt
```

## Avvertenze

- **Controlla TRE VOLTE la lettera del device** (`/dev/sdX`). Sbagliarla può distruggere
  un altro disco. Usa `lsblk -f` per essere sicuro.
- I valori `start=` e `size=` del comando sono i MIEI. Usa i TUOI (passo 1).
- **FAT32 ha il limite di 4 GB per singolo file.** Per GBA/SNES/Megadrive/PSX-compressi va
  benissimo. Se ti servono file più grossi (PSP, Dreamcast non compressi...), serve **exFAT**:
  in quel caso, oltre a formattare la partizione in exFAT, devi creare un file chiamato
  `ee_fstype` contenente la parola `exfat` sulla partizione di sistema `EMUELEC`, perché lo
  script di mount lo legge per decidere il filesystem.
- L'errore "partizioni che si sovrappongono" mostrato da `partprobe` su queste immagini è
  innocuo: è lo stesso overlap boot/estesa già presente nell'immagine originale di fabbrica.

---

*Fix documentato passo-passo. Se ti è stato utile, condividilo con chi ha lo stesso problema.*
