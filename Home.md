# Bienvenu sur le wiki des PO2023!

> [!NOTE]  
> Pour run le projet vous avez besoin de python.

Il faut bien entendu mettre le token d'API dans un fichier `.env` au même endroit que le fichier `index.py`. Example:

```env
OPENAI_API_KEY=sk-YsDl...ez44
```

###  Utilisation Linux

Premièrement il faut ajouter les droits d'exécution sur le fichier `install.sh` et installer les dépendances:

```sh
sudo chmod +x ./install.sh
sudo ./install.sh
``` 

Une fois les dépendances installé nous pouvons exécuter le `run.sh`:

```sh
sudo ./run.sh
```

### Windows

Premièrement il faut mettre à jour `pip` avec la commande suivante:

```bat
python -m pip install --upgrade pip
```

Une fois pip à jour il faut installer les paquets:

```batch
python -m pip install openai python-dotenv fastapi "uvicorn[standard]"
```

Finalement nous pouvons démarrer le serveur:

```batch
python -m uvicorn index:app --host 0.0.0.0 --port 3000
```

