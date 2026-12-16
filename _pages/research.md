---
permalink: /research/
title: "Ricerca"
author_profile: false
---

Il gruppo si occupa di neuroscienze computazionali, sviluppando modelli matematici e simulazioni di reti neurali, sia spiking che basate sul firing rate, e integrando questi approcci con l'analisi di dati sperimentali. L'obiettivo è studiare i meccanismi alla base del funzionamento del sistema nervoso, dall'attività delle singole componenti neuronali alle dinamiche di rete, con particolare attenzione ai processi cognitivi e ai meccanismi coinvolti nelle patologie neurologiche.

Le nostre attività di ricerca si articolano principalmente nelle seguenti linee.

## Simulazione e analisi di reti neuronali su larga scala

In questo filone di ricerca ci occupiamo della simulazione di reti neuronali spiking su larga scala, sviluppando modelli basati su dati anatomici e fisiologici. L'obiettivo è studiare le dinamiche emergenti dall'attività collettiva dei neuroni, analizzando come queste varino al modificarsi dei parametri neuronali e sinaptici.

Un ulteriore aspetto riguarda la possibilità di ricavare, a partire dall'attività dei singoli neuroni, segnali macroscopici confrontabili con osservazioni sperimentali e cliniche. Ad esempio, è possibile ottenere una stima del segnale BOLD della risonanza magnetica funzionale (fMRI) a partire dall'attività di popolazioni neuronali che rappresentano specifiche aree della corteccia cerebrale. Studiamo inoltre l'impatto dell'eterogeneità dei parametri neuronali e sinaptici sulle dinamiche delle reti.

![Schema di una rete della corteccia del macaco.]({{ site.baseurl }}/images/schema_mam.png)

*Schema di una rete che abbiamo simulato, che rappresenta 32 aree della corteccia cerebrale del macaco (adattato da [Tiddia et al., 2022](https://doi.org/10.3389/fninf.2022.883333)).*

## Modellizzazione multiscala di meccanismi neurali e sinaptici

Nella maggior parte delle linee di ricerca trattate, i modelli di neurone sono basati su equazioni differenziali che hanno come variabile di stato il potenziale elettrico della membrana del neurone, o anche il rateo di emissione degli spikes (i.e., il firing rate). Si tratta di modelli con alto livello di astrazione, che catturano solo gli aspetti generali della dinamica del neurone. È però noto che molti aspetti della dinamica ed eventuali anomalie sono collegate a meccanismi di natura molecolare. Questo filone di ricerca si propone quindi di unire le competenze della biofisica computazionale con quella delle neuroscienze computazionali per realizzare modelli neurali e sinaptici in grado di implementare meccanismi di natura molecolare in modo che influenzino la dinamica in modo simile a quanto accade nelle controparti biologiche. 

Un particolare interesse è rivolto ai meccanismi di plasticità sinaptica, studiati a diversi livelli di descrizione: dalle modificazioni dell'efficacia delle connessioni, sia a breve che a lungo termine, ai processi biochimici intracellulari che le regolano, come la segnalazione mediata dal calcio e dalla chinasi CaMKII. Questi approcci permettono di indagare il contributo dei diversi meccanismi ai processi di apprendimento e memoria, mettendo in relazione le dinamiche molecolari e sinaptiche con l'attività collettiva delle reti neuronali.

![Dinamica CaMKII.]({{ site.baseurl }}/images/schema_rete_feedforward.png)

*Schema della crescita delle spine dendritiche mediato dalla proteina CaMKII, che viene attivata dall'ingresso dello ione calcio all'interno del neurone per l'azione dei recettori NMDA. (Itzy, CC BY-SA 3.0, via Wikimedia Commons).*

## Plasticità sinaptica e strutturale nell'apprendimento e nella memoria

L'apprendimento e la formazione di memorie a lungo termine si basano sulla capacità delle reti neuronali di modificare nel tempo la propria organizzazione e l'efficacia delle connessioni tra neuroni. Questi fenomeni coinvolgono diversi meccanismi di plasticità sinaptica, attraverso cui le connessioni possono rafforzarsi o indebolirsi, e di plasticità strutturale, che permette la formazione, l'eliminazione e la riorganizzazione delle sinapsi.

Una parte delle nostre attività di ricerca è dedicata allo sviluppo e allo studio di modelli computazionali che implementano questi meccanismi, sia in reti spiking che basate sul *firing rate*. Attraverso simulazioni numeriche e approcci teorici, indaghiamo come le modificazioni delle connessioni influenzino la capacità delle reti di apprendere, consolidare e recuperare informazioni, con particolare attenzione all'organizzazione delle popolazioni neuronali e alla formazione di rappresentazioni di memoria. Il comportamento delle reti plastiche non può essere ricondotto a quello di singoli neuroni isolati: l'attività dei neuroni modella la connettività e la connettività, a sua volta, modella l'attività. Con approcci di campo medio, raggruppiamo neuroni e connessioni in classi, in base al ruolo avuto durante l'apprendimento, e descriviamo come l'attività media di ciascuna popolazione dipenda da quella di tutte le altre, proprio attraverso i legami che la plasticità ha creato, rafforzato o eliminato.

![Schema di un modello di rete feedforward firing-rate.]({{ site.baseurl }}/images/schema_rete_feedforward.png)

*Schema di un modello di rete firing-rate per lo studio dell'apprendimento, sviluppato dal nostro gruppo (adattato da [Tiddia et al., 2024](https://doi.org/10.1103/PhysRevE.110.044311)).*

## Memoria di lavoro e plasticità sinaptica a breve termine

La memoria di lavoro è il processo cognitivo che permette di mantenere e manipolare temporaneamente le informazioni necessarie allo svolgimento di attività complesse, come il ragionamento, la risoluzione di problemi e la comunicazione verbale. Dal punto di vista neurobiologico, uno degli aspetti ancora oggetto di studio riguarda i meccanismi attraverso cui queste informazioni vengono mantenute all'interno delle reti neuronali.

Due principali ipotesi attribuiscono questo ruolo, rispettivamente, all'attività persistente di specifiche popolazioni neuronali e a modificazioni transitorie dell'efficacia sinaptica (*short-term plasticity*), che permetterebbero di mantenere informazioni anche in presenza di un'attività neuronale intermittente. Le nostre attività di ricerca si concentrano sullo sviluppo di modelli computazionali per studiare questi meccanismi e comprenderne il contributo al mantenimento e alla manipolazione delle informazioni.

![Rete modello WM.]({{ site.baseurl }}/images/wm_model.png)

*Dinamica della rete spiking in cui è stato indotto un comportamento compatibile con la memoria di lavoro utilizzando la plasticità sinaptica a breve termine (adattato da [Tiddia et al., 2026](https://doi.org/10.1103/zcmm-3cgh)).*


## Tecnologie per la simulazione
Una componente importante delle nostre attività riguarda lo sviluppo e l'ottimizzazione di strumenti software per la simulazione di reti neuronali spiking su larga scala. In particolare, ci occupiamo dello sviluppo di modelli neuronali e sinaptici e della loro implementazione su architetture GPU, con particolare riferimento alla libreria [NEST GPU](/neuroscienze_computazionali_unica/software/#nest-gpu).

Le attività comprendono anche il benchmarking del simulatore, sia in termini di prestazioni computazionali che di consumo energetico, e la validazione dei risultati rispetto al simulatore NEST, uno degli strumenti di riferimento per la simulazione di reti neuronali spiking.

![Scaling per costruzione della rete.]({{ site.baseurl }}/images/scalingngpu.png)

*Esempio di strong scaling, in cui abbiamo misurato il tempo di simulazione del modello della corteccia del macaco su NEST GPU, simulato per 10 secondi di attività neurale su LEONARDO Booster (adattato da [Golosio et al., 2026](https://doi.org/10.1088/2634-4386/ae65d2)).*

