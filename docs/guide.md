# Your first simulation

[Downloads](../README.md#download-community) · [Français](guide-fr.md)

The app starts in French. Click **FR** in the top bar to switch to English. Click **EN** to switch back. The moon and sun buttons change the theme. Both preferences stay on this device. Switching preserves unsaved work. This guide uses the French labels shown by default.

In version 0.3.28, click **Accueil** to return home and **Reprendre** to continue editing. Save your work before closing the app. Filter the component library with **Toutes les catégories**. Select a component or wire to see its controls on the right, or in a floating toolbar on smaller screens. Undo and redo are above the drawing.

The gear opens **Paramètres** for language, theme, licensing, help and updates. The **PRO** badge beside the app name indicates an active license.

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

## Motor rotation

During simulation, a green clockwise arrow ↻ shows forward rotation and a blue counterclockwise arrow ↺ shows reverse rotation. The simulator uses the phase sequence at U1, V1 and W1. Try **Démarrage à deux sens** with S1, then S0, then S2. The arrow disappears when the motor stops. No arrow appears if direction is unknown, including for single-phase motors.

## Upgrade to Pro

Trials last the specified number of days. Other licenses can cover a number of months or years, or last a lifetime. Each new term starts at the first successful online activation of that key, including trials and individual keys in a batch. All devices using that key share one expiry. Changing devices does not reset the start date. Previously issued keys keep their original terms. Calendar terms use UTC and end on the last day of a shorter month if needed. Activate only your individual key from a company or university batch. Existing licenses remain valid.

1. Save your work and update Community to 0.3.26 or later. Close any running Pro instance.
2. Choose **Upgrade to Pro → I already have a key**, paste the key from your Gumroad receipt or your Schema key and activate online. If the order is pending, wait a minute and retry with the same key. If already activated, choose **Manage license → Install and open Pro**.
3. Community downloads the private package, verifies its signature and starts installation. On Apple Silicon, Pro installs in your personal Applications folder (`~/Applications`). On Windows x64, the installer runs for your user account. Follow any system prompts.
4. Pro opens and Community closes. Both apps remain installed. Launch **Grupedia Schema Pro** for future work. Use the same system account and allow keychain access if prompted. If necessary, enter the same key in Pro. Reconnect at least every 30 days.
5. Reopen your saved projects. The first time you open the catalog, Pro copies your Community library if no Pro library exists. Later changes stay separate.

If installation fails, retry in **Manage license**. Your activation stays on the device. A copied installer alone cannot activate another computer. Keep your key and any earlier delivery ZIP private.

## Two-position selector

Under **Commande**, place a **Sélecteur NO** and **Sélecteur NF**. Give both contacts the same tag, such as **SA1**, to operate them together. In simulation click either selector or **SA1 · Position 0**. Position 1 closes the normally open contact and opens the normally closed one. It stays selected until clicked again. Each simulation starts in position 0.

Open `examples/Selecteur.schema` from the download to try the two-lamp example. Drawings with selectors require version 0.3.13 or later.

## Simulate a 24 V control circuit

Open `examples/Transformateur.schema`, click **Simuler**, then toggle **SA1**. T1 supplies 24 V to the KM1 coil. The matching KM1 contactor closes the three-phase motor circuit.

Choose **Commande → Transformateur** and double-click T1 to set both voltages. The simulated supply provides 400 V between phases or 230 V between phase and neutral at P1 and P2. Use S1 and S2 as the two ends of the isolated control loop. Double-click a coil or lamp to set its rated voltage. A blank rating accepts any voltage.

The simulation flags voltage mismatches and secondary shorts. It does not model currents or losses or validate real installations.

## Simple and advanced modes

Stop the simulation and select **Simple** or **Avancé** in the **Inspecteur** panel on the right, or above the component library in a narrow window. The file saves this choice for each sheet. Simple retains the existing transformer checks and optional voltage ratings for coils and lamps.

In advanced mode, double-click a device to edit its ratings. On timed contacts, select **Caractéristiques électriques** in the inspector or the floating selection toolbar to edit limits separately from timing.

- Three-phase sources use line-to-line voltage (400 V by default). Single phases use line-to-neutral voltage (230 V by default). Set a current limit per phase. Connected loads determine the actual demand.
- Powered motors, coils and lamps require a voltage rating. Default powers are 750 W, 10 W and 5 W respectively. Use the line voltage for the simulated motor connection. Catalog motors use nameplate data. Changing power or voltage recalculates current using available efficiency and power factor, each defaulting to 1.
- Empty limits are disabled. Transformer capacity is in VA. Source and contact limits use W. Open **Mesures estimées** for readings. Multi-pole devices show the highest pole current.
- Missing ratings and undervoltage block operation. Overvoltage simulates immediate damage. Overload trips supplies and protective devices or simulates equipment failure. Click an alert to locate the device. Reset or stop the simulation to clear faults.

**Try it** — Open `examples/Avance.schema` from the installer package, start simulation and toggle SA1. Check the readings. Stop, set M1 to 230 V and repeat. M1 now shows an overvoltage alert on the 400 V supply.

This teaching model applies exact voltage checks, sums current magnitudes and assigns loads to the shortest conducting path in parallel circuits. It omits startup transients, winding voltage changes during reconnection, trip curves and heating. It cannot size or validate a real installation.

## Test circuit breakers and control isolation

1. Open `examples/Protection.schema` in version 0.3.27 or later. Start the simulation and switch SA1 to position 1. Q1 protects the motor circuit and its auxiliary contact shares its tag. Q2 independently controls the 24 V circuit. Open Q2 to see KM1 drop out. Return SA1 to 0 before closing Q2.
2. In **Control**, the 1P disconnector opens one conductor and the 2P version opens both conductors together. Give independent devices distinct tags. A Q auxiliary contact follows the switch or breaker with the same tag.
3. In **Protection**, choose a simple or thermal-magnetic breaker with one or three poles. Both types operate manually in simple mode. In advanced mode the simple version trips immediately when its configured limit is exceeded.
4. To simulate overload in this example, stop the simulation, double-click Q1 and set Ir to 2 A. Start again and switch SA1 on. After two seconds of sustained overload Q1 trips. The magnetic threshold Im equals Ir times the selected multiplier. Current at or above Im or a direct short through the device trips it immediately. **Reset** leaves the breaker open. **Close** reconnects it.

This teaching model uses a fixed delay and ideal conductors. It does not calculate manufacturer trip curves, actual short-circuit currents or protection selectivity. The settings are for this exercise only.

## Find and configure devices

In either mode, open **Appareils** with **Ctrl+F** or **⌘F** on Mac. Search the current sheet by tag, device type or motor reference. Click a row to locate a device or press Enter to locate the first result.

In advanced mode, stop the simulation and select **Tension manquante**. Filter by type or tag, check the list and enter a shared voltage. Only visible loads without ratings change. **Ctrl+Z** or **⌘Z** undoes the entire change.

- **Motors** — Double-click a motor to set efficiency as a percentage and power factor from 0.001 to 1. Enter shaft output power to preview input power and current. **Rétablir la fiche moteur** restores the linked catalog values.
- **Readings** — The three-phase card shows each line current. Bars scale to the configured current limit or the highest current when unlimited. Transformer readings separate active power (W) from apparent power (VA). The transformer limit applies to VA. Click a reading to locate its device.
- **Faults** — Click an alert to locate the device. **Arrêter et régler** ends simulation and opens the device settings. Start another run to test your changes.

## Using the multimeter

The check mark under **Mode de simulation** shows the active mode for this sheet. **Simple** uses a 400/230 V supply and the specified or default load powers. **Avancé** includes customized supplies and simulated failures. End the simulation before switching modes.

1. Open `examples/Avance.schema`, click **Simuler**, then **Multimètre** at the lower left of the drawing.
2. In **V~ Tension**, click T1 terminals S1 and S2. Probes A and B mark the two points. The display reads 24 V. You can also click wires. A third click starts a new pair.
3. In **A~ Courant**, click the wire between SA1 and coil KM1. The selected wire turns orange. Toggle SA1 to see the current change from 0 to 0.5 A. The meter follows changes while you operate the controls.
4. Use the double arrow to move the meter, the eraser to clear it or the cross to close it. Probing leaves the wiring unchanged.

A dash indicates an unavailable measurement, for example across isolated circuits or on a parallel path with an unknown current split. Zero is displayed explicitly. Current is a steady-state estimate. The model assumes balanced windings for star and delta readings.

## Try the electro-pneumatic cycle

1. On the home screen, open **Cycle de deux vérins**. Click **Simuler**, then **S1 · Marche**. A extends, B extends, B retracts, then A retracts. End sensors advance the sequence. Press S1 again once both cylinders are home to repeat the cycle.
2. Watch the blue pressurized hoses and each rod’s travel percentage. **P1** cuts the air and pauses motion. The control circuit stays live, so motion can resume when you restore air.
3. Press **S0** during the cycle. The solenoids drop out, the valves spring back and the cylinders retract if air is available.

To draw your own circuit, open **Électropneumatique**. The wiring tool recognizes air hoses. In the example, port 1 of each 5/2 valve receives air, 4 connects to the cap end and 2 to the rod end. Exhausts 3 and 5 are built in. Give the valve and its solenoid the same tag, such as **Y1**. For cylinder **A**, use **A-** for the retracted position and **A+** for the extended position on NO or NC sensors.

### Pressure and speed

Open **Simulation → Cycle de deux vérins**, start the simulation and scroll to **Pression et débit**. P1 sets the supply from 0 to 12 bar. R1 sets extension and R2 sets retraction for A. R3 and R4 do the same for B. The settings stay in the project. Outside simulation, double-click a symbol to enter an exact value.

At 6 bar, set R1 to 50% and R2 to 100%. Press S1. A extends in 2.4 s and retracts in 1.2 s. At 0%, the metered path closes while reverse flow stays free. For exhaust control, connect V to the cylinder and D to the valve. The rod end controls extension and the cap end controls retraction.

The example uses 24 V DC. Relative speed equals the opening fraction times the square root of the pressure divided by 6 bar. This educational approximation omits actual flow, force and load.

### Try the valves

Open **Distributeurs.schema** from the examples. Five sheets demonstrate a bistable 5/2, a 5/3, a 4/2 and NC and NO 3/2 valves with spring-return cylinders. On the first two sheets, S1 and S2 pulse Y1 and Y2. The bistable valve retains its position. The 5/3 returns to center. Double-click it outside simulation to choose closed, exhausted or pressurized center. This unloaded model does not simulate drift at center.

### Desktop menus

**File** creates, opens and saves projects and exports sheets as PDF. **Edit** modifies, duplicates or removes selections and supports undo and redo. **View** controls zoom, fit, grid and sidebar. **Simulation** runs, stops or analyzes a diagram. Unavailable actions are disabled.
