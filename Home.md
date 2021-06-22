## Initialisation de la blockchain

1. Cloner le dossier Ethereum dans votre librairie pour cela taper la commande :
```
brew tap ethereum/ethereum
```
2. Installer Ethereum :

```
brew install ethereum
```

3. Créer un dossier et se placer dedans :

```
mkdir -p ethereum-tutorial && cd ethereum-tutorial
```

4. Créer un fichier privé dans le dossier précédent :

```
mkdir -p private && cd private
```

5. Génerer le block générique :
* taper la commande et insérer votre nom de blockchain à l'intérieur :

```
puppeth
```

+ Là, vous allez répondre à une série de question pour générer le block générique et ensuite l'exporter. Les réponses dans l'ordre sont :
```
		1. 2
		2. 1
		3. 1
		4. 0x
		5. 
		6.4224
		7.2
		8.2
```
	Notre block générique est crée et exporté. Maintenant vous pouvez quitter puppeth avec `^C`

6. Maintenant nous allons initialiser la blockchain avec la commande suivante (où vous remplacer blockchain.json par le nom_de_votre_blockchain.json) :

```
geth —datadir ~/ethereum-tutorial/private init blockchain.json
```

7. Nous allons créer les différent comptes qui vont nous servir dans le blockchain. Ici, en créer 3 avec la commande suivante et tapez le mot de passe de ce compte après : 

```
geth —datadir . account new
```

Pour voir les différents comptes que vous avez :

```
geth —datadir . account list
```

8. Nous allons écrire le script qui permet de démarrer la blockchain. Pour cela, il faut créer un fichier `startnode.sh` dans le dossier privé puis éditez-le avec le code suivant (pour l'éditer, utilisez un éditeur comme vi, nano) :

```
geth --allow-insecure-unlock --networkid 4224 --mine --miner.threads 1 --datadir "~/ethereum-tutorial/private" --nodiscover --rpc --rpcport "8545" --port "30303" --rpccorsdomain "*" --nat "any" --rpcapi eth,web3,personal,net --unlock 0 --password ~/ethereum-tutorial/private/password.sec --ipcpath « ~/Library/Ethereum/geth.ipc »
```

Maintenant, vous devez rendre exécutable ce fichier, pour cela utilisez cette commande :

```
chmod +x startnode.sh
```

9. Créez le fichier password.sec où vous aller écrire le mot de passe de votre premier compte crée

10. Maintenant exécutez le script avec la commande suivant :

```
 ./startnode.sh
```

Après avoir lancer cette commande, votre chaine va créer les différent DAG (une structure mathématiques). Après avoir crée tous les DAGs, il va commencer à miner et vous verrez apparaitre ceci :

```console
INFO [06-22|11:16:21.130] Commit new mining work                   number=890 sealhash=a652ca..d6a194 uncles=0 txs=0 gas=0 fees=0 elapsed="306.445µs"
INFO [06-22|11:16:30.064] Successfully sealed new block            number=890 sealhash=a652ca..d6a194 hash=0fdc00..dfd79b elapsed=8.933s
INFO [06-22|11:16:30.064] 🔗 block reached canonical chain          number=883 hash=a769b4..3878c9
INFO [06-22|11:16:30.064] 🔨 mined potential block                  number=890 hash=0fdc00..dfd79b
```


11. Ouvrez un nouveau terminal et tapez la commande suivante pour effectuer la connexion entre la console Javascript et la blockchain :

```console
geth attach
```

12.Annexe de commande pour la blockchain : 
```js
	// voir tout les accounts dans la blockchain :
	eth.accounts

	// Pour voir ce que chaque compte possède :
	eth.getBalance(eth.accounts[0])

	// Pour convertir en ether :
	web3.fromWei(eth.getBalance(eth.accounts[0]), "ether")

	// stoper de miner :
	miner.stop()

	// redémarrer le minage :
	miner.start()

	// faire des transaction au compte 1 :
	eth.sendTransaction({from: eth.coinbase, to: eth.accounts[1], value: web3.toWei(10, "ether")})
```
