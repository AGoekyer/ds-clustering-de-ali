[![Shipping files](https://github.com/neuefische/ds-clustering/actions/workflows/workflow-07.yml/badge.svg?branch=main&event=workflow_dispatch)](https://github.com/neuefische/ds-clustering/actions/workflows/workflow-07.yml)

# Clustering

In diesem Repo schauen wir uns das Thema Clustering an.

## Aufgabe

Bitte arbeitet zu zweit alle Notebooks in der folgenden Reihenfolge durch:

1. [Comparing Clustering Algorithms](1_Comparing_Clustering_Algorithms.ipynb)
2. [Clustering for Customer Segmentation](2_Clustering_for_Customer_Segmentation.ipynb)
3. [Image Clustering](3_Clustering_Images.ipynb)
4. [BONUS: Text Clustering](4_Bonus_Clustering_Texts.ipynb)

## Umgebung einrichten

Stelle bitte sicher, dass du das Repository geforkt und eine neue virtuelle Umgebung eingerichtet hast. 

Die beigefügte [requirements file](requirements.txt) enthält alle Bibliotheken und Abhängigkeiten, die wir zur Ausführung der Clustering-Notebooks benötigen.

*Hinweis: Falls bei der Einrichtung der Umgebung Fehler auftreten, versuche die Versionsnummern der fehlerhaften Pakete in der requirements-Datei zu entfernen. M1-Probleme ("shizzle").*

### **`macOS`** – gib die folgenden Befehle ein: 

Stelle sicher, dass du **GDAL** installiert hast, falls du das noch nicht getan hast.

Falls du es noch nicht installiert hast, beginne bei `Schritt 1`. Andernfalls fahre mit `Schritt 2` fort.

- Wir haben auch ein [Makefile](Makefile) hinzugefügt, das das Rezept „setup“ enthält. Dieses führt alle Befehle zur Einrichtung der Umgebung automatisch aus. Nutze es gerne, wenn du keine Lust auf Copy-Paste der vielen Befehle hast.

    ```BASH
    make setup
    ```
    Aktiviere danach deine Umgebung mit folgendem Befehl:
    ```BASH
    source .venv/bin/activate
    ```
Oder ....

- `Schritt 1:` Aktualisiere Homebrew und installiere GDAL mit folgenden Befehlen:
    ```sh
    brew update
    brew install GDAL
    ```
  
- `Schritt 2:` Installiere die virtuelle Umgebung und die benötigten Pakete mit folgenden Befehlen:

    ```BASH
    pyenv local 3.11.3
    python3 -m venv .venv
    source .venv/bin/activate
    pip install --upgrade pip
    pip install -r requirements.txt
    ```
    
### **`WindowsOS`** – gib die folgenden Befehle ein:

- Installiere die virtuelle Umgebung und die benötigten Pakete mit den folgenden Befehlen.

   Für die `PowerShell` CLI:

    ```PowerShell
    pyenv local 3.11.3
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    python -m pip install --upgrade pip
    pip install -r requirements.txt
    ```

   Für die `Git-bash` CLI:
  
    ```BASH
    pyenv local 3.11.3
    python -m venv .venv
    source .venv/Scripts/activate
    python -m pip install --upgrade pip
    pip install -r requirements.txt
    ```

    **`Hinweis:`**
    Falls du eine Fehlermeldung beim Ausführen von `pip install --upgrade pip` erhältst, versuche es mit folgendem Befehl:
    ```Bash
    python.exe -m pip install --upgrade pip
    ```