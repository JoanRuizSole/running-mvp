# 🏃‍♂️ Running MVP — Control de quilometratge de sabatilles (Garmin + Flask)

Aplicació desenvolupada per portar un registre real i automàtic dels quilòmetres acumulats amb cada parell de sabatilles d'entrenament, connectant una interfície per a rellotge Garmin amb un servidor web i base de dades pròpia.

## ⚙️ Com funciona
1. **Selecció de calçat al rellotge:** L'usuari tria el model de sabatilla (ex. *Hoka Clifton* o *Hoka Mafate*).
2. **Registre de distància:** S'introdueixen els quilòmetres de la sessió i s'envien al servidor.
3. **Garatge Web:** Una pàgina web connectada a MongoDB mostra el quilometratge acumulat de cada parell en temps real.

## 🛠️ Tecnologies utilitzades
* **Backend:** Python, Flask
* **Base de dades:** MongoDB Atlas (`pymongo`)
* **Dispositiu:** Simulació / integració amb rellotge Garmin

## 📸 Captures del projecte

### Flux al rellotge Garmin
<p align="center">
  <img src="images/clifton.jfif" width="180" />
  <img src="images/distance.jfif" width="180" />
  <img src="images/registered.jfif" width="180" />
</p>

### Panell Web ("El meu Garatge")
<p align="center">
  <img src="images/web.jfif" width="500" />
</p>
