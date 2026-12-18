# Your first simulation

[Downloads](../README.md) · [Français](guide-fr.md)

1. On the home screen, open **Démarrage étoile-triangle**. This example starts a motor in star, then switches to delta.
2. Click **Simuler**, then **S1 · Marche**. Watch the status change from **Étoile** to **Triangle** after three seconds.
3. Click **S0 · Arrêt**. Start again and click **F1 · Déclencher** to simulate an overload trip. **F1 · Réarmer** clears the trip. Press **S1** again to restart.
4. Choose **Fin de simulation** to edit. Double-click a timed contact to change its delay. Save a copy with **Ctrl+Shift+S** or **Cmd+Shift+S**.

## Draw and troubleshoot

- Select **Triphasé** and click the canvas to place L1, L2 and L3.
- Press **W** and click two terminals to connect them. Click between terminals to add bends. Click a wire to create a junction. A crossing alone leaves the wires independent.
- Press **Esc** to finish and **V** to select. A red ring indicates an unconnected terminal. Choose **Analyser** and click a finding to locate the terminal.
- Give a coil and its associated contacts the same reference on the same sheet. Press **0** to fit the drawing.
- Save with **Ctrl+S** or **Cmd+S** before closing. Use **Exporter en PDF** for an A4 copy of the active sheet.

## Motor catalogs

The catalog starts empty. Open **Catalogue moteurs** → **Importer un catalogue**, select a compatible Grupedia motor JSON file and choose **Installer**. Try the fictional record in `examples/demo.json` included in the download. Installed catalogs stay on your device. A reference attached to a motor travels with the project.

## Upgrade to Pro

1. Save your projects. If you have Community 0.3.9, install Community 0.3.11 to see **Passer à Pro**. Choose **Voir les offres** to compare plans. Online checkout is not available yet.
2. Extract your private delivery ZIP. Open **Passer à Pro → J’ai déjà une clé** and paste the complete key from **License.txt**. Activation requires internet. Reconnect every 30 days.
3. On Apple Silicon, open the included DMG and drag Pro to Applications. On Windows x64, extract the inner ZIP fully, then launch the EXE. Run Setup.exe.
4. Open Pro under the same system account. If the system credential is unavailable, use **Gérer la licence** in Pro and enter the same key. You can also activate directly in Pro without installing Community.
5. Open your saved projects. When you first open the motor catalog, Pro copies the Community library if no Pro library exists. Later changes stay separate.

Keep the ZIP and key private. If either is missing, contact the person who supplied your license.

## Two-position selector

Under **Commande**, place a **Sélecteur NO** and **Sélecteur NF**. Give both contacts the same tag, such as **SA1**, to operate them together. In simulation click either selector or **SA1 · Position 0**. Position 1 closes the normally open contact and opens the normally closed one. It stays selected until clicked again. Each simulation starts in position 0.

Open `examples/Selecteur.schema` from the download to try the two-lamp example. Drawings with selectors require version 0.3.13 or later.

## Simulate a 24 V control circuit

Open `examples/Transformateur.schema`, click **Simuler**, then toggle **SA1**. T1 supplies 24 V to the KM1 coil. The matching KM1 contactor closes the three-phase motor circuit.

Choose **Commande → Transformateur** and double-click T1 to set both voltages. The simulated supply provides 400 V between phases or 230 V between phase and neutral at P1 and P2. Use S1 and S2 as the two ends of the isolated control loop. Double-click a coil or lamp to set its rated voltage. A blank rating accepts any voltage.

The simulation flags voltage mismatches and secondary shorts. It does not model currents or losses or validate real installations.
