# Action-Platformer: Projektkonzept & Game Design Document (GDD)

Ein 2D-Action-Jump-and-Run in Unity, das präzises Plattform-Movement mit taktischem Kampf und algorithmisch anspruchsvollen Gegner-Verhaltensmustern kombiniert.

---

## 1. Kernkonzept (Core Gameplay Loop)

Das Spiel kombiniert traditionelle Geschicklichkeitspassagen mit systemischem Kampf. Die Herausforderung besteht darin, die algorithmischen Verhaltensmuster der Gegner zu analysieren und mithilfe gesammelter Ausrüstung, Waffen und Mobilität effektiv zu kontern.

```
Erkunden & Ausweichen
         │
         ▼
Muster erkennen & analysieren (Gegner-KI)
         │
         ▼
Taktischer Kampf / Umgehen
         │
         ▼
Belohnung bergen (Waffen, Rüstung, Heilung)
         │
         ▼
Build & Fähigkeiten erweitern
```

---

## 2. Gegner-Archetypen & Verhaltens-Algorithmen

Gegner sind keine statischen Hindernisse, sondern stellen jeweils ein konkretes mathematisches oder logisches Problem dar.

| Gegnertyp | Algorithmus / Mechanik | Taktische Spieler-Herausforderung |
| :--- | :--- | :--- |
| **Decken-Spinne** | **Raycasting & Flächennormalen**<br>Patrouilliert an Decken/Wänden. Sendet kontinuierlich Raycasts nach unten. Befindet sich der Spieler vertikal darunter, löst sie einen schnellen Abseil-Angriff aus. | Bestraft unbedachtes Durchrennen; zwingt zum Blick nach oben und vorsichtigen Pacing. |
| **Einäugiges Monster (Beholder)** | **Predictive Aiming (Vorhaltepunkt)**<br>Berechnet anhand der aktuellen Spielergeschwindigkeit $\vec{v}$ und Projektilgeschwindigkeit $v_p$ den Kollisionspunkt in der Zukunft: $\vec{P}_{\text{ziel}} = \vec{P}_0 + \vec{v} \cdot t$. | Bestraft lineares Laufen; zwingt zu Richtungswechseln, Stopps und Sprüngen im Flug. |
| **Schwarm-Kreaturen (Fledermäuse)** | **Boids-Algorithmus (Flocking)**<br>Verhalten basiert auf 3 Grundregeln:<br>1. *Separation* (Kollisionsvermeidung)<br>2. *Alignment* (Richtungsabgleich)<br>3. *Cohesion* (Zusammenhalt)<br>+ Attraktor-Vektor in Richtung des Spielers. | Erzeugt organische, unberechenbare Gefahrenwolken; belohnt Area-of-Effect-Waffen. |
| **Schattenritter (Boden-Jäger)** | **State Machine & Edge-Detection**<br>Patrouilliert Plattformen via Kanten-Raycasts. Schaltet bei Sichtkontakt (*Line of Sight*) in den Jagdmodus und berechnet Sprungparabeln über Abgründe. | Übt horizontalen Druck aus und zwingt zu schnellen Entscheidungen auf engem Raum. |

---

## 3. Ausrüstungs- und Progressionssystem

Das Fortschrittssystem basiert auf modularen Items, die direkte Antworten auf die Bedrohungen im Level liefern.

### 3.1 Waffen
* **Nahkampfwaffen (Schwerter, Speere):**
  * Hoher Burst-Schaden.
  * Speere bieten vertikale Reichweite nach oben (Konter gegen Decken-Gegner).
* **Fernkampfwaffen (Bögen, Zauberstäbe):**
  * Ermöglichen sichere Distanz, erfordern jedoch Zielen oder Ressourcenmanagement (Mana/Munition).
* **Flächeneffekt-Waffen (Bomben, Schockwellen):**
  * Effektiv gegen Gegnergruppen und Boid-Schwärme.

### 3.2 Passive Ausrüstung & Rüstung
* **Mobilitäts-Relikte:** Doppelsprung, Dash oder Wandsprung zur Erweiterung des Bewegungsspielraums.
* **Taktische Relikte:** Magnetauren für Drops, Projektil-Schilde oder Dornenrüstungen bei Kontaktschaden.

### 3.3 Heilung & Ressourcen
* **Heiltränke / Essenzen:** Limitierte Vorräte, auffüllbar an Speicherpunkten oder als seltene Belohnungen besiegter Elite-Gegner.

---

## 4. Technische Architektur (Unity)

Um das Projekt modular und wartbar zu halten, werden folgende Design Patterns genutzt:

### 4.1 Interface-basiertes Schadenssystem
```csharp
public interface IDamageable
{
    void TakeDamage(int damageAmount, Vector2 knockbackDirection);
}
```
*Sowohl die Spielfigur als auch alle Gegner implementieren `IDamageable`, was Waffen und Schadensquellen vollständig entkoppelt.*

### 4.2 ScriptableObjects für Item- und Waffen-Daten
Waffen- und Itemwerte werden in wiederverwendbaren ScriptableObjects gespeichert:
* `WeaponData.cs` (`damage`, `attackRate`, `range`, `projectilePrefab`, `icon`)
* Neue Waffen können direkt im Editor ohne Codeänderungen erzeugt werden.

### 4.3 Finite State Machine (FSM) für Gegner
* **Basisklasse `EnemyController`:** Verwaltet Grundkomponenten (`Rigidbody2D`, `Animator`, `Health`).
* **Zustände (`IEnemyState`):** `Idle`, `Patrol`, `Chase`, `Attack`, `Hurt`, `Dead`.

---

## 5. Entwicklungs-Roadmap (Meilensteine)

- [ ] **Phase 1: Player Controller & Core Movement**
  - [ ] Rigidbody2D-Movement (Laufen, präziser Jump mit Coyote Time & Jump Buffering)
  - [ ] Grundlegende Animationen & Bodenprüfung (`Physics2D.OverlapCircle` / Raycasts)
- [ ] **Phase 2: Kampfgrundlagen & Damage System**
  - [ ] Implementierung von `IDamageable`
  - [ ] Nahkampfangriff mit Hitbox-Trigger
  - [ ] Lebensbalken & Treffer-Feedback (Knockback, Flash-Shader)
- [ ] **Phase 3: Erste Gegner-KI**
  - [ ] Prototyp Decken-Spinne (Abseil-Logik via Raycast)
  - [ ] Prototyp Einäugiges Monster (Predictive Aiming Schuss-System)
- [ ] **Phase 4: Items & ScriptableObject-Integration**
  - [ ] Waffenwechsel & Inventar-Prototyp
  - [ ] Truhen und Drops bei Gegner-Tod
- [ ] **Phase 5: Leveldesign & Polishing**
  - [ ] Tilemap-Setup mit Kollisions-Ebenen
  - [ ] Kameraführung mit Cinemachine
  - [ ] Soundeffekte und Partikel (VFX)