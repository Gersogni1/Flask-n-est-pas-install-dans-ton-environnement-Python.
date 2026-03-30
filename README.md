###  ❌ ModuleNotFoundError: No module named 'flask'

## 👉 Ça veut dire que Flask n’est pas installé dans ton environnement Python.

✅ Solution rapide

1. Installer Flask

Dans ton terminal :


``` bash
pip3 install flask
```

2. Vérifier l’installation

``` bash
python3 -m flask --version
```

👉 Si ça affiche une version → c’est bon ✅

###  🔥 Utiliser un environnement virtuel (RECOMMANDÉ)

1. Créer un venv

``` bash
python3 -m venv venv
```
2. Activer

``` bash
source venv/bin/activate
```
3. Installer Flask dedans

``` bash
pip install flask
```

4. Lancer ton projet

``` bash
python3 app.py
```






