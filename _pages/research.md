---
permalink: /research/
title: "Ricerca"
author_profile: false
---

Il gruppo si occupa di neuroscienze computazionali, sviluppando modelli matematici e simulazioni di reti neurali, sia spiking che basate sul firing rate, e integrando questi approcci con l'analisi di dati sperimentali. L'obiettivo è studiare i meccanismi alla base del funzionamento del sistema nervoso, dall'attività delle singole componenti neuronali alle dinamiche di rete, con particolare attenzione ai processi cognitivi e ai meccanismi coinvolti nelle patologie neurologiche.

Le nostre attività di ricerca si articolano principalmente nelle seguenti linee.

## Simulazioni di reti neuronali su larga scala

In questo filone di ricerca ci occupiamo della simulazione di modelli di reti neurali spiking su larga scala con un architettura basata su dati anatomici e fisiologici. Si vuole poi analizzare l'attività neurale di queste reti al variare dei parametri sinaptici e neuronali, o ancora analizzare i risultati del modello per ricavare, a partire dall'attività dei singoli neuroni, dei segnali di vasta scala che possano poi essere comparati con risultati clinici. Un esempio potrebbe essere l'estrazione del segnale BOLD della risonanza magnetica funzionale a partire dagli spike dei neuroni appartenenti a popolazioni di neuroni di modelli che rappresentano aree della corteccia cerebrale. Abbiamo anche lavorato a degli studi per studiare l'impatto dell'eterogeneità dei parametri della rete sulla dinamica dei modelli.


## Approcci multiscala di meccanismi neurali e sinaptici

Nella maggior parte delle linee di ricerca trattate, i modelli di neurone sono basati su equazioni differenziali che hanno come variabile di stato il potenziale elettrico della membrana del neurone, o anche il rateo di emissione degli spikes (i.e., il firing rate). Si tratta di modelli con alto livello di astrazione, che catturano solo gli aspetti generali della dinamica del neurone. È però noto che molti aspetti della dinamica ed eventuali anomalie sono collegate a meccanismi di natura molecolare. Questo filone di ricerca si propone quindi di unire le competenze della biofisica computazionale con quella delle neuroscienze computazionali per realizzare modelli neurali e sinaptici in grado di implementare meccanismi di natura molecolare in modo che influenzino la dinamica in modo simile a quanto accade nelle controparti biologiche. Un particolare interesse è rivolto ai meccanismi di plasticità sinaptica, studiati a diversi livelli di descrizione: dalle modificazioni dell'efficacia delle connessioni, sia a breve che a lungo termine, ai processi biochimici intracellulari che le regolano, come la segnalazione mediata dal calcio e dalla chinasi CaMKII. Questi approcci permettono di indagare il contributo dei diversi meccanismi ai processi di apprendimento e memoria, mettendo in relazione le dinamiche molecolari e sinaptiche con l'attività collettiva delle reti neuronali.


## Plasticità sinaptica a lungo termine e plasticità strutturale

Il nostro cervello è plastico: continuamente nuove connessioni vengono create, alcune vengono distrutte e molte altre ancora evolvono, diventando più o meno efficaci nella trasmissione degli inpulsi che permettono ai neuroni di comunicare. Questi fenomeni avvengono su tempi scala delle ore, o dei giorni, e permettono il mantenimento delle informazioni nel nostro cervello per tempi lunghi, anche per tutta la vita. Esistono diversi modelli che implementano meccanismi di *plasticità sinaptica*, che modellano quindi con delle equazioni differenziali la dinamica delle sincole sinapsi. Parte delle attività del nostro gruppo consiste nell'utilizzare questi modelli nella realizzazione di protocolli di apprendimento biologicamente realistici, e per valutare l'impatto dei singoli meccanismi sul processo di apprendimento. Il cambiamento di topologia della rete (i.e., la creazione o distruzione di connessioni) prende il nome di *plasticità strutturale* e anche questo è un fenomeno di grande interesse legato all'apprendimento. Come per la plasticità sinaptica in generale, anche per la plasticità strutturale abbiamo lavorato a diversi modelli, sia spiking che basati sul firing rate e supportati da un framework teorico, che permettono di valutare l'importanza di questi meccanismi sull'apprendimento.


## Memoria di lavoro e plasticità sinaptica a breve termine

La memoria di lavoro è un meccanismo che permette di mantenere in mente e manipolare le informazioni per un breve periodo di tempo. È una capacità che si usa nella vita quotidiana, per esempio per trattenere le indicazioni stradali, i dati di un problema che si vuole risolvere ed è anche fondamentale per la comunicazione verbale. Da un punto di vista di dinamica neuronale che sottende questo processo cognitivo, sono state fatte due ipotesi. La prima è che la memoria di lavoro si manifesti con un'attivazione persistente dei neuroni durante tutta la delay-response task, con neuroni che emettono segnali ad alta frequenza. La seconda suggerisce un meccanismo in cui la memoria durante il delay sia mantenuta principalmente dal lato sinaptico, con un'attività dei neuroni intermittente e a bassa frequenza. Si tratta di teorie attualmente in studio, con diversi modelli computazionali sviluppati per testarne l'efficacia. Risultati sperimentali non forniscono un quadro univoco, suggerendo che in qualche modo questi meccanismi possano entrambi essere presenti, modulati da ulteriori meccanismi sinaptici o neuronali. Lo scopo di questo filone di ricerca e cercare di realizzare dei modelli in grado di migliorare la comprensione della memoria di lavoro da un punto di vista della dinamica delle singole componenti delle reti neuronali.


## Tecnologie per la simulazione

Una parte importante delle simulazioni è, ovviamente, il software che si utilizza: non solo in relazione all'efficienza, ma anche per la flessibilità e la possibilità di integrare con facilità modelli e feature. Da questo punto di vista siamo attivi nello sviluppo e nell'ottimizzazione di strumenti di simulazione per le reti neurali spiking su GPU, con particolare riferimento alla libreria [NEST GPU](https://nest-gpu.readthedocs.io/en/latest/). Ci occupiamo non solo dell'implementazione di modelli di neuroni, sinapsi o di reti di neuroni, ma anche del benchmarking del simulatore (sia in termini di performance che di consumo energetico) e della validazione rispetto al più diffuso simulatore spiking NEST, di cui NEST GPU è l'implementazione per GPU Nvidia.
