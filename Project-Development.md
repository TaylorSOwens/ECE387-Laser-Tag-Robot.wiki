# Hardware Design
Within this project, I designed three individual components:
* Remote Controlled Robot
* Remote Controller
* Target to Simulate Another Robot

Each component utilized specific parts to accomplish an individual task. Below is a breakdown of the physical makeup of each component.

## Remote Controlled Robot
### Components
* Arduino Uno
* IR Transmitter
* nRF24l01 Transceiver
* H-Bridge Motor Controller
* DC Motors

### Wiring Diagram
![robot_bb](https://user-images.githubusercontent.com/25820879/168178292-f5f62b1a-d182-41b7-b325-00fef929e842.png)

## Remote Controller
### Components
* Arduino Uno
* HiLetgo Arduino Joystick Shield
* nRF24l01 Transceiver

<module fritzingVersion="0.9.9b.2021-09-22.CD-348-0-f0af53a9">
 <boundingRects>
  <boundingRect name="Breadboard View" rect="855.953 -348.132 116.518 354.221"/>
  <boundingRect name="Schematic View" rect="0 0 0 0"/>
  <boundingRect name="PCB View" rect="0 0 0 0"/>
 </boundingRects>
 <instances>
  <instance path="C:/Program Files/Fritzing/fritzing-parts/core/gear-motor_2.fzp" moduleIdRef="gear-motor_2" modelIndex="7074">
   <title>M1</title>
   <views>
    <breadboardView layer="breadboard">
     <geometry y="-285.475" x="793.296" z="2.50002">
      <transform m11="0" m32="179.175" m31="62.6564" m12="-1" m21="1" m33="1" m13="0" m23="0" m22="0"/>
     </geometry>
     <connectors>
      <connector layer="breadboard" connectorId="connector0">
       <geometry y="0" x="0"/>
       <connects>
        <connect layer="breadboardWire" connectorId="connector0" modelIndex="7083"/>
       </connects>
      </connector>
      <connector layer="breadboard" connectorId="connector1">
       <geometry y="0" x="0"/>
       <connects>
        <connect layer="breadboardWire" connectorId="connector0" modelIndex="7090"/>
       </connects>
      </connector>
     </connectors>
    </breadboardView>
    <schematicView layer="schematic">
     <geometry y="-499.928" x="-1342.33" z="2.50001">
      <transform m11="0" m32="8.12189" m31="19.8295" m12="1" m21="-1" m33="1" m13="0" m23="0" m22="0"/>
     </geometry>
     <titleGeometry yOffset="-7" y="-506.928" fontSize="5" visible="true" x="-1330.62" z="6.50002" textColor="#000000" xOffset="11.7076">
      <displayKey key=""/>
      <displayKey key="part number"/>
     </titleGeometry>
     <connectors>
      <connector layer="schematic" connectorId="connector0">
       <geometry y="0" x="0"/>
       <connects>
        <connect layer="schematicTrace" connectorId="connector0" modelIndex="7083"/>
       </connects>
      </connector>
      <connector layer="schematic" connectorId="connector1">
       <geometry y="0" x="0"/>
       <connects>
        <connect layer="schematicTrace" connectorId="connector0" modelIndex="7090"/>
       </connects>
      </connector>
     </connectors>
    </schematicView>
    <pcbView layer="copper0">
     <geometry y="11.7" x="308.7" z="5.50002"/>
     <titleGeometry yOffset="-7" y="4.7" fontSize="5" visible="true" x="321.3" z="12.5" textColor="#000000" xOffset="12.6">
      <displayKey key=""/>
     </titleGeometry>
     <connectors>
      <connector layer="copper0" connectorId="connector0">
       <geometry y="0" x="0"/>
       <connects>
        <connect layer="copper1trace" connectorId="connector0" modelIndex="7083"/>
       </connects>
      </connector>
      <connector layer="copper0" connectorId="connector1">
       <geometry y="0" x="0"/>
       <connects>
        <connect layer="copper1trace" connectorId="connector0" modelIndex="7090"/>
       </connects>
      </connector>
     </connectors>
    </pcbView>
   </views>
  </instance>
  <instance path=":/resources/parts/core/wire.fzp" moduleIdRef="WireModuleID" modelIndex="7083">
   <title>Wire24</title>
   <views>
    <breadboardView layer="breadboardWire">
     <geometry wireFlags="64" y="-117" y1="0" x2="15.9339" x="882" z="3.50008" x1="0" y2="118.668"/>
     <wireExtras color="#cc1414" mils="22.2222" opacity="1" banded="0"/>
     <connectors>
      <connector layer="breadboardWire" connectorId="connector0">
       <geometry y="0" x="0"/>
       <connects>
        <connect layer="breadboard" connectorId="connector0" modelIndex="7074"/>
       </connects>
      </connector>
      <connector layer="breadboardWire" connectorId="connector1">
       <geometry y="0" x="0"/>
       <connects/>
      </connector>
     </connectors>
    </breadboardView>
    <schematicView layer="schematicTrace">
     <geometry wireFlags="64" y="-117.012" y1="0" x2="13.4153" x="884.668" z="5.5001" x1="0" y2="117.012"/>
     <wireExtras color="#404040" mils="9.7222" opacity="1" banded="0"/>
     <connectors>
      <connector layer="schematicTrace" connectorId="connector0">
       <geometry y="0" x="0"/>
       <connects>
        <connect layer="schematic" connectorId="connector0" modelIndex="7074"/>
       </connects>
      </connector>
      <connector layer="schematicTrace" connectorId="connector1">
       <geometry y="0" x="0"/>
       <connects/>
      </connector>
     </connectors>
    </schematicView>
    <pcbView layer="copper1trace">
     <geometry wireFlags="64" y="-117.012" y1="0" x2="13.4153" x="884.668" z="9.5001" x1="0" y2="117.012"/>
     <wireExtras color="#f2c600" mils="11.1111" opacity="1" banded="0"/>
     <connectors>
      <connector layer="copper1trace" connectorId="connector0">
       <geometry y="0" x="0"/>
       <connects>
        <connect layer="copper0" connectorId="connector0" modelIndex="7074"/>
       </connects>
      </connector>
      <connector layer="copper1trace" connectorId="connector1">
       <geometry y="0" x="0"/>
       <connects/>
      </connector>
     </connectors>
    </pcbView>
   </views>
  </instance>
  <instance path=":/resources/parts/core/wire.fzp" moduleIdRef="WireModuleID" modelIndex="7090">
   <title>Wire27</title>
   <views>
    <breadboardView layer="breadboardWire">
     <geometry wireFlags="64" y="-117" y1="0" x2="-30.244" x="944.999" z="3.50009" x1="0" y2="118.668"/>
     <wireExtras color="#404040" mils="22.2222" opacity="1" banded="0"/>
     <connectors>
      <connector layer="breadboardWire" connectorId="connector0">
       <geometry y="0" x="0"/>
       <connects>
        <connect layer="breadboard" connectorId="connector1" modelIndex="7074"/>
       </connects>
      </connector>
      <connector layer="breadboardWire" connectorId="connector1">
       <geometry y="0" x="0"/>
       <connects/>
      </connector>
     </connectors>
    </breadboardView>
    <schematicView layer="schematicTrace">
     <geometry wireFlags="64" y="-117.012" y1="0" x2="-26.0854" x="942.801" z="5.50011" x1="0" y2="117.757"/>
     <wireExtras color="#404040" mils="9.7222" opacity="1" banded="0"/>
     <connectors>
      <connector layer="schematicTrace" connectorId="connector0">
       <geometry y="0" x="0"/>
       <connects>
        <connect layer="schematic" connectorId="connector1" modelIndex="7074"/>
       </connects>
      </connector>
      <connector layer="schematicTrace" connectorId="connector1">
       <geometry y="0" x="0"/>
       <connects/>
      </connector>
     </connectors>
    </schematicView>
    <pcbView layer="copper1trace">
     <geometry wireFlags="64" y="-117.012" y1="0" x2="-26.0854" x="942.801" z="9.50011" x1="0" y2="117.757"/>
     <wireExtras color="#f2c600" mils="11.1111" opacity="1" banded="0"/>
     <connectors>
      <connector layer="copper1trace" connectorId="connector0">
       <geometry y="0" x="0"/>
       <connects>
        <connect layer="copper0" connectorId="connector1" modelIndex="7074"/>
       </connects>
      </connector>
      <connector layer="copper1trace" connectorId="connector1">
       <geometry y="0" x="0"/>
       <connects/>
      </connector>
     </connectors>
    </pcbView>
   </views>
  </instance>
 </instances>
</module>

