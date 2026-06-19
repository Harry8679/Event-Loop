Le modèle mental à savoir réciter
À chaque tour de boucle, Node vide les files dans cet ordre de priorité :

1- Pile d'appels — tout le code synchrone d'abord.
2- File process.nextTick — vidée entièrement, avant les Promises.
3- File des microtâches (Promise.then, queueMicrotask).
4- Phases des macrotâches — timers (setTimeout/setInterval), puis I/O, puis setImmediate (phase check).

La phrase qui fait mouche : « nextTick et les microtâches sont vidés entre chaque macrotâche, jamais l'inverse. »