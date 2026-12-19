# kit25-git

## Ajalugu

```
* 71213b8 Lisa Dune ja Arrival
* ed124f8 Lisa Matrix
* a3e7a79 Lisa Inceptioni aasta
* 7d501c0 Lisa režissöör
*   80e699f Merge konflikt: lahenda konflikt
|\  
| * cd50770 Lisa Interstellari aasta
* | b3b1861 Märgi lemmikfilm
|/  
* 33c87c1 Lisa Inception
* 82953f3 Lisa filmide nimekiri
* 1400ff4 Esimene commit: README
```

**Merge vs rebase:** Kui lahendasin konflikti merge'iga, tekkis graafis hargnemine ja eraldi merge commit, millel on kaks vanemat. Rebase'i puhul tõsteti haru commit main'i otsa, nii et ajalugu jäi sirgeks jooneks ja main'i merge läks läbi fast-forwardina ilma merge commitita.

**git reflog** näitab kõiki kohti, kus HEAD on olnud (harude vahetused, commitid, rebase'id ja ka katkestatud rebase). Selle abil saab tagasi leida ka commitid, mis rebase'i või resetiga kadusid.
