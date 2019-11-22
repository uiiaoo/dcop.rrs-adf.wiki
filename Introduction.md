Welcome to the RRS-ADF-DCOP wiki!

RRS-ADF-DCOP is an extension of RoboCupRescue Simulation(RRS) and RRS-ADF, that provides an environment to utilize any DCOP algorithm on RRS.
If you need more details except for how to use, refer to [our TDP on RoboCup 2019](https://sourceforge.net/projects/roborescue/files/competitions/2019-RSL/infra/).

## Installation
1. Install the [SERVER](https://github.com/roborescue/rcrs-server) and [RRS-ADF-SAMPLE](https://github.com/roborescue/rcrs-adf-sample) like the following file tree:
```
- WORKING_DIR (e.g. $HOME/Desktop/)
    +- SERVER
    +- RRS-ADF-SAMPLE
```

2. Download this extension from GitHub.
```sh
$ cd WORKING_DIR
$ git clone https://github.com/uiiaoo/rrs-adf-dcop.git
```

3. Build it.
```sh
$ cd rrs-adf-dcop
$ gradle build
```

4. Put the extension in the SERVER and RRS-ADF-SAMPLE.
```sh
$ cd build/libs
$ cp rrs-adf-dcop.jar WORKING_DIR/SERVER/jars
$ cp rrs-adf-dcop.jar WORKING_DIR/RRS-ADF-SAMPLE/library
```

## Configuration
**Note**: You have to configure on each config directory (that is paired with a scenario).
All standard config directories are located at `SERVER/maps/gml/SCENARIO_NAME/config/`.

1. Edit `kernel.cfg` in the directory like the following:
```yaml
# kernel.communication.auto: rescuecore2.standard.kernel.comms.ChannelCommunicationModel
kernel.communication.auto: rescuedcop.rescuecore2.communication.DCOPChannelCommunicationModel  
comms.channels.dcop.range: 100000 # communication range
comms.channels.dcop.bandwidth: -1 # bandwidth, -1 = unlimited
```

## Development
1. Create a file for a task assignment module using any DCOP algorithm.
```sh
$ cd WORKING_DIR/RRS-ADF-SAMPLE
$ mkdir -p src/dcop/module/complex
$ touch src/dcop/module/complex/DCOPHumanDetector.java
```

2. Write the following template codes to the file:
```java
package dcop.module.complex;

import rescuedcop.adf.module.AbstractDCOPHumanDetector;
import rescuedcop.adf.communication.CustomMessageBundle;
import adf.agent.info.*;
import adf.agent.module.ModuleManager;
import adf.agent.develop.DevelopData;
import rescuecore2.worldmodel.EntityID;
import rescuecore2.misc.Pair;

public class DCOPHumanDetector extends AbstractDCOPHumanDetector
{
    public DCOPHumanDetector(
        AgentInfo ai, WorldInfo wi, ScenarioInfo si,
        ModuleManager mm, DevelopData dd)
    {
        super(ai, wi, si, mm, dd);
    }

    @Override
    protected void registerCustomMessage(CustomMessageBundle bundle)
    {
    }

    @Override
    protected void initialize()
    {
    }

    @Override
    protected Pair<EntityID, Boolean> improveAssignment()
    {
        return new Pair<>(null, false);
    }
}
```

3. Write your codes on the following methods with some additional methods:
    * **`Pair<EntityID, Boolean> improveAssignment()`**  
    This method executes a task assignment on behalf of the `calc()` method.
    It is called repeatedly in each step until the second return-value is `false`, so the first return-value is handled as the assigned task when the first return-value is `true`.
    In the method, each agent can communicate with other agents on each call with the following two methods:
        * **`List<CommunicationMessage> receive()`**  
        This method gets any messages that are received from other agents.
        * **`void send(CommunicationMessage)`**  
        This method queues a message to the send-queue.

    * **`void initialize()`**  
    This method initializes any states related to `improveAssignment()`.
    It is called at the beginning of each step.

    * **`void registerCustomMessage(CustomMessageBundle bundle)`**  
    This method registers any new message classes inheriting `CommunicationMessage`.
    You can use any new messages on the communication, if you implements their classes and write `bundle.addClass(NEW_MESSAGE_CLASS.class)` in this method.

4. Edit `config/module.cfg` like the following:
```yaml
TacticsAmbulanceTeam.HumanDetector : dcop.module.complex.DCOPHumanDetector
```

## Boot
**Note**: It is the same as the standard.