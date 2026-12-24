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

## Docker

```
Docker version 29.1.3, build f52814d
```

```
Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

```
