# Assets
These encompass conventional units from all four functional components of the U.S. military. Each functional component is controlled by its respective commander(see commander roles for more details) and together they are under the command of the COCOM who is responsible for executing the joint fight.
Assets include : [Air Assets](https://github.com/island-rush/K3/wiki/Units#Air-Assets), [Land Assets](https://github.com/island-rush/K3/wiki/Units#Land-Assets), [Maritime Assets](https://github.com/island-rush/K3/wiki/Units#Maritime-Assets), [SOF Assets](https://github.com/island-rush/K3/wiki/Units#SOF-Assets), [Speciality Groups](https://github.com/island-rush/K3/wiki/Units#Specialty-Groups).

## Air Assets
These consist of air to air, air to ground, and air ISR capable units controlled by the JFACC. These units can go over land and water and are limited by both range and fuel consumption which can be augmented by in air refueling and friendly air bases. Air assets CANNOT capture land by itself.

<table id="airAssetsTable">
  <col width="100">
  <tr>
    <th>Icon/Symbol</th>
    <th>Statistics</th>
    <th>Description</th>
    <th>Capabilities</th>
  </tr>
  <tr>
    <td align="center">
     <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/bomber.png" alt="TransportPiece" width="100">
     <p>Bomber Squadron</p>
    <td>
     <table>
      <tr><th>Cost</th><th>15</th></tr>
      <tr><th>Fuel</th><th>15</th></tr>
      <tr><th>Movement</th><th>6</th></tr>
     </table>
    </td>
    <td>Long range attack unit, minimal defensive capabilities</td>
    <td>
     Air refuelable from Tankers or Air Fields
    </td>
  </tr>
  <tr>
    <td align="center">
     <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/stealthBomber.png" alt="TransportPiece" width="100">
     <p>Stealth Bomber Squadron</p>
    </td>
    <td>
     <table>
      <tr><th>Cost</th><th>21</th></tr>
      <tr><th>Fuel</th><th>12</th></tr>
      <tr><th>Movement</th><th>8</th></tr>
     </table>
    </td>
    <td>Low radar cross section, ranged attack unit, minimal defensive capabilities</td>
    <td>
     Air refuelable from Tankers or Air Fields
    </td>
  </tr>
  <tr>
    <td align="center">
     <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/fighter.png" alt="TransportPiece" width="100">
     <p>Stealth Fighter Squadron</p>
    </td>
    <td>
     <table>
      <tr><th>Cost</th><th>18</th></tr>
      <tr><th>Fuel</th><th>8</th></tr>
      <tr><th>Movement</th><th>12</th></tr>
     </table>
    </td>
    <td>Low radar cross section, air dominance fighter</td>
    <td>
     Air refuelable from Tankers or Air Fields
    </td>
  </tr>
  <tr>
    <td align="center">
     <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/tanker.png" alt="TransportPiece" width="100">
     <p>Air Refueling Squadron</p>
    </td>
    <td>
     <table>
      <tr><th>Cost</th><th>11</th></tr>
      <tr><th>Fuel</th><th>22</th></tr>
      <tr><th>Movement</th><th>6</th></tr>
     </table>
    </td>
    <td>Air refueler, no defensive capabilities</td>
    <td>
     <li>Refuels all air assets (excluding helicopters)</li>
     <li>Performed by using the refuel menu</li>
    </td>
  </tr>
  <tr>
    <td align="center">
     <img src="" alt="No Image" width="100">
     <p>Tactical Airlift Squadron</p>
    </td>
    <td>
     <table>
      <tr><th>Cost</th><th>12</th></tr>
      <tr><th>Fuel</th><th>17</th></tr>
      <tr><th>Movement</th><th>7</th></tr>
     </table>
    </td>
    <td>Troop transport, long range, no defensive capabilities</td>
    <td>
     <li>Air refuelable from Tankers or Air Fields</li>
     <li>Transports one Marine Infantry Platoon OR one Army Infantry Platoon</li>
     <li>Only able to open cargo bay on Air Fields to allow troops to enter/exit</li>
    </td>
  </tr>
  <tr>
    <td align="center">
     <img src="" alt="No Image" width="100">
     <p>ISR</p>
    </td>
    <td>
     <table>
      <tr><th>Cost</th><th>8</th></tr>
      <tr><th>Fuel</th><th>13</th></tr>
      <tr><th>Movement</th><th>7</th></tr>
     </table>
    </td>
    <td>Aircraft reconnaissance platform, no attack or defense values</td>
    <td>
     Air refuelable from Tankers or Air Fields
    </td>
  </tr>
  <tr>
    <td align="center">
     <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/radar.png" alt="TransportPiece" width="100">
     <p>Radar Station*</p>
    </td>
    <td>
     <table>
      <tr><th>Cost</th><th>20</th></tr>
      <tr><th>Fuel</th><th>N/A</th></tr>
      <tr><th>Movement</th><th>N/A</th></tr>
     </table>
    </td>
    <td>Fixed ground station capable of detecting land and air units.</td>
    <td>
     <li>Must be placed on area where command post is controlled</li>
     <li>Player must own the hex it is to be placed on</li>
     <li>Cannot be placed on any hex containing enemy units</li>
     <li>Once placed, cannot be relocated or captured</li>
     <li>Has no combat capability but can be destroyed by enemy units</li>
    </td>
  </tr>
</table>

## Land Assets
These consist of all units that walk, roll, or roter across the land. These units are responsible for capturing and holding all territories as well as defending local infrastructures such as air bases, missile sites, and radar stations.

<table id="landAssetsTable">
  <col width="100">
  <tr>
    <th>Icon/Symbol</th>
    <th>Statistics</th>
    <th>Description</th>
    <th>Capabilities</th>
  </tr>
  <tr>
   <td align="center">
    <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/infantry.png" alt="TransportPiece" width="100">
    <p>Army Infantry Company</p>
   </td>
   <td>
    <table>
     <tr><th>Cost</th><th>3</th></tr>
     <tr><th>Fuel</th><th>N/A</th></tr>
     <tr><th>Movement</th><th>1</th></tr>
    </table>
   </td>
   <td>Basic ground unit</td>
   <td>
    <li>Attacking with Artillery adds +1 to attacks against land assets</li>
    <li>Max attack value of 12</li>
   </td>
  </tr>
  <tr>
   <td align="center">
    <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/marine.png" alt="TransportPiece" width="100">
    <p>Marine Infantry Company</p>
   </td>
   <td>
    <table>
     <tr><th>Cost</th><th>4</th></tr>
     <tr><th>Fuel</th><th>N/A</th></tr>
     <tr><th>Movement</th><th>1</th></tr>
    </table>
   </td>
   <td>Less basic ground unit</td>
   <td>
    <li>Attacking with Attack Helicopter adds +1 to attacks against land assets</li>
    <li>Max attack value of 12</li>
   </td>
  </tr>
  <tr>
   <td align="center">
    <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/convoy.png" alt="TransportPiece" width="100">
    <p>Light Infantry Vehicle Convoy</p>
   </td>
   <td>
    <table>
     <tr><th>Cost</th><th>7</th></tr>
     <tr><th>Fuel</th><th>N/A</th></tr>
     <tr><th>Movement</th><th>2</th></tr>
    </table>
   </td>
   <td>Light armor attack vehicles</td>
   <td>
    None
   </td>
  </tr>
  <tr>
   <td align="center">
    <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/tank.png" alt="TransportPiece" width="100">
    <p>Tank Company</p>
   </td>
   <td>
    <table>
     <tr><th>Cost</th><th>8</th></tr>
     <tr><th>Fuel</th><th>N/A</th></tr>
     <tr><th>Movement</th><th>1</th></tr>
    </table>
   </td>
   <td>Armored attack vehicles</td>
   <td>
    None
   </td>
  </tr>
  <tr>
   <td align="center">
    <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/artillery.png" alt="TransportPiece" width="100">
    <p>Artillery Battery</p>
   </td>
   <td>
    <table>
     <tr><th>Cost</th><th>8</th></tr>
     <tr><th>Fuel</th><th>N/A</th></tr>
     <tr><th>Movement</th><th>1</th></tr>
    </table>
   </td>
   <td>Mobile indirect fire support vehicles</td>
   <td>
    Supports Army Infantry units (see Army Infantry unit)
   </td>
  </tr>
  <tr>
   <td align="center">
    <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/sam.png" alt="TransportPiece" width="100">
    <p>SAM Site</p>
   </td>
   <td>
    <table>
     <tr><th>Cost</th><th>9</th></tr>
     <tr><th>Fuel</th><th>N/A</th></tr>
     <tr><th>Movement</th><th>1</th></tr>
    </table>
   </td>
   <td>Anti access area denial for airborne units</td>
   <td>
    <li>SAM Range based on the visibility matrix</li>
    <li>A/C are attacked automatically if in range</li>
    <li>Attacks until A/C destroyed or out of range</li>
   </td>
  </tr>
  <tr>
   <td align="center">
    <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/attackHeli.png" alt="TransportPiece" width="100">
    <p>Attack Helicopter</p>
   </td>
   <td>
    <table>
     <tr><th>Cost</th><th>11</th></tr>
     <tr><th>Fuel</th><th>3</th></tr>
     <tr><th>Movement</th><th>2</th></tr>
    </table>
   </td>
   <td>Heavily armored close air support</td>
   <td>
    <li>Supports Marine Infantry units (see Marine Infantry units)</li>
    <li>Capable of flying over land or sea</li>
    <li>Auto refuels when over land or on Carrier/Transport</li>
    <li>Not refuelable by the Tanker</li>
    <li>Not able to capture land</li>
    <li>Able to take off from an A/C Carrier</li>
    <li>Cannot take off from a Transport</li>
    <li>Enter/exit Transports from land only</li>
   </td>
  </tr>
</table>

## Maritime Assets
These consist of all units that float on water or submerge under it. These units are responsible for transporting land units, supporting land or air units, or facilitating floating landing strips for aircraft.

<table id="maritimeAssetsTable">
  <col width="100">
  <tr>
    <th>Icon/Symbol</th>
    <th>Statistics</th>
    <th>Description</th>
    <th>Capabilities</th>
  </tr>
  <tr>
   <td align="center">
    <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/destroyer.png" alt="TransportPiece" width="100">
    <p>Destroyer</p>
   </td>
   <td>
    <table>
     <tr><th>Cost</th><th>18</th></tr>
     <tr><th>Fuel</th><th>N/A</th></tr>
     <tr><th>Movement</th><th>2</th></tr>
    </table>
   </td>
   <td>Fast Maneuverable Long endurance warship intended to escort larger vessels in a fleet</td>
   <td>
    <li>Only vessel able to detect Subs</li>
    <li>Only unit capable of bombarding land hexes touching sea hexes</li>
    <li>Cannot move after bombardment</li>
    <li>Bombardment attacks friendly & enemy units</li>
   </td>
  </tr>
  <tr>
   <td align="center">
    <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/aircraftCarrier.png" alt="TransportPiece" width="100">
    <p>Aircraft Carrier</p>
   </td>
   <td>
    <table>
     <tr><th>Cost</th><th>24</th></tr>
     <tr><th>Fuel</th><th>N/A</th></tr>
     <tr><th>Movement</th><th>2</th></tr>
    </table>
   </td>
   <td>A warship that serves as a seagoing airbase, equipped with a full-length flight deck</td>
   <td>
    <li>Can only harbor C130s and Stealth Fighters</li>
    <li>No more than 3 C130s or Stealth Fighters together</li>
    <li>Can never hold 3 C130s alone</li>
    <li>Can hold 2 Helicopters at any time</li>
    <li>Every landed asset is automatically refueled</li>
   </td>
  </tr>
  <tr>
   <td align="center">
    <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/submarine.png" alt="TransportPiece" width="100">
    <p>Sub</p>
   </td>
   <td>
    <table>
     <tr><th>Cost</th><th>16</th></tr>
     <tr><th>Fuel</th><th>N/A</th></tr>
     <tr><th>Movement</th><th>2</th></tr>
    </table>
   </td>
   <td>A submarine specifically designed for the purpose of attacking and sinking other submarine or surface combatants</td>
   <td>
    <li>Only visible via destroyers and other submarines</li>
    <li>Undetectable by other units</li>
    <li>Combat optional if not detected</li>
   </td>
  </tr>
  <tr>
   <td align="center">
    <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/transport.png" alt="TransportPiece" width="100">
    <p>Transport (Sea)</p>
   </td>
   <td>
    <table>
     <tr><th>Cost</th><th>10</th></tr>
     <tr><th>Fuel</th><th>N/A</th></tr>
     <tr><th>Movement</th><th>2</th></tr>
    </table>
   </td>
   <td>A large, medium-speed roll-on/roll-off (LSMR) cargo ship specifically built to move military cargo</td>
   <td>
    <li>Has no combat capabilities</li>
    <li>Carries a max of 3 Infantry or 2 Infantry & 1 Vehicle units</li>
    <li>Vehicle units may be Tanks, Convoys, Artilleries, SAMs, or Helicopters</li>
   </td>
  </tr>
</table>

## SOF Assets
These units are composed of 12 man teams composed of highly trained operators as well as their supporting aircraft. These units can be air-dropped over land via the C-130 and are used for sabotage, airfield seizure, and are much harder to detect than typical infantry units.

<table id="sofAssetsTable">
  <col width="100">
  <tr>
    <th>Icon/Symbol</th>
    <th>Statistics</th>
    <th>Description</th>
    <th>Capabilities</th>
  </tr>
  <tr>
   <td align="center">
    <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/mc12.png" alt="TransportPiece" width="100">
    <p>MC-12</p>
   </td>
   <td>
    <table>
     <tr><th>Cost</th><th>11</th></tr>
     <tr><th>Fuel</th><th>12</th></tr>
     <tr><th>Movement</th><th>4</th></tr>
    </table>
   </td>
   <td>Twin engine ISR platform capable of detecting the majority of ground units</td>
   <td>
    <li>Air refuelable from Tankers or Air Fields</li>
    <li>Non-combat unit</li>
   </td>
  </tr>
  <tr>
   <td align="center">
    <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/c130.png" alt="TransportPiece" width="100">
    <p>C-130</p>
   </td>
   <td>
    <table>
     <tr><th>Cost</th><th>12</th></tr>
     <tr><th>Fuel</th><th>14</th></tr>
     <tr><th>Movement</th><th>7</th></tr>
    </table>
   </td>
   <td>Tactical airlift unit</td>
   <td>
    <li>Air refuelable from Tankers or Air Fields</li>
    <li>Cargo can only be 1 SOF team only</li>
    <li>Only A/C able to perform airdrop (drop units outside of Air Field)/li>
    <li>Non-combat cargo unit</li>
   </td>
  </tr>
  <tr>
   <td align="center">
    <img src="https://github.com/island-rush/Images/blob/master/K3/unitImages/sofTeam.png" alt="TransportPiece" width="100">
    <p>SOF Team</p>
   </td>
   <td>
    <table>
     <tr><th>Cost</th><th>7</th></tr>
     <tr><th>Fuel</th><th>N/A</th></tr>
     <tr><th>Movement</th><th>1</th></tr>
    </table>
   </td>
   <td>Military units trained to conduct special operations (12 man team)</td>
   <td>
    <li>Difficult to detect unit because of size</li>
    <li>Specializes in SAM site destruction</li>
    <li>Not intended for direct action</li>
    <li>Can seize enemy Air Fields and destroy A/C housed there</li>
    <li>If no A/C occupy the Air Field: captured immediately</li>
    <li>If A/C occupy Air Field: A/C destroyed by SOF team and Air Field captured</li>
    <li>If land units occupy Air Field: SOF team must engage land then air units to capture</li>
   </td>
  </tr>
</table>

## Specialty Groups

Functional military units are regularly grouped into specialized units based on their mission.  In reality, the combined capability of these units is greater than the sum of its parts.  The following units will receive an additional +1 to their combat value if they participate in combat together:

Group Name|Acronym|Units
----------|-------|-----
Armored Brigade Combat Team|Armored BCT|2x Infantry Units, 1x Tank Battalion, 1x Convoy, 1x Artillery Battery
Marine Expeditionary Unit|MEU|3x Marine Infantry Units, 1x Helicopter Squadron, 1x Artillery Battery
Carrier Strike Group|CSG)|1x Aircraft Carrier, 1x Fighter Squadron, 2x Destroyers, 1x Submarine

Note: Additional units in the same zone that are not included in the grouping do not receive the combat bonus.  Example: If there is the units that make up a CSG in a hex and an additional submarine is also located in the hex, the additional submarine will not receive the increase in combat value. 