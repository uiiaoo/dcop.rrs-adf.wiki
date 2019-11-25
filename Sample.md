## Distributed Stochastic Algorithm (DSA)
In this section, we describe about implementing a task assignment module based on [DSA](https://www.aaai.org/Papers/Workshops/2002/WS-02-14/WS02-14-011.pdf) as a sample.
We referred to the DSA implementation of RMASBench.

### Message Implementation
The DSA module uses a message class to inform other agents which task its agent selected.

**Note**: `MessageAmbulanceTeam` can take the role, but we implement a new message only for providing a sample.

This new message is implemented by inheriting `StandardMessage`.
In its implementation, we make the message manage a task ID, in addition to the sender ID which is introduced by `StandardMessage`.

```java
package dcop.module.complex;

import adf.agent.communication.standard.bundle.StandardMessage;
import adf.agent.communication.standard.bundle.StandardMessagePriority;
import adf.component.communication.util.BitOutputStream;
import adf.component.communication.util.BitStreamReader;
import rescuecore2.worldmodel.EntityID;

public class DSAMessage extends StandardMessage
{
    // The task ID that the agent selected.
    private EntityID assignment;
    // The bit length of the assignment.
    private static final int SIZE_ASSIGNMENT = Integer.BYTES*8;

    // The constructor that creates a message (1).
    public DSAMessage(
        boolean isRadio, EntityID assignment)
    {
        this(isRadio, StandardMessagePriority.NORMAL, assignment);
    }

    // The constructor that creates a message (2).
    public DSAMessage(
        boolean isRadio, StandardMessagePriority priority,
        EntityID assignment)
    {
        super(isRadio, priority);
        this.assignment = assignment;
    }

    // The constructor that restores a message.
    public DSAMessage(
        boolean isRadio, int from, int ttl,
        BitStreamReader reader)
    {
        super(isRadio, from, ttl, reader);
        // An EntityID is stored and restored as an int value.
        this.assignment= new EntityID(reader.getBits(SIZE_ASSIGNMENT));
    }

    // The method that converts into a bit stream to send the message.
    @Override
    public BitOutputStream toBitOutputStream()
    {
        BitOutputStream ret = new BitOutputStream();
        ret.writeBits(this.assignment.getValue(), SIZE_ASSIGNMENT);
        return ret;
    }

    @Override
    public byte[] toByteArray()
    {
        return this.toBitOutputStream().toByteArray();
    }

    @Override
    public int getByteArraySize()
    {
        return this.toBitOutputStream().size();
    }

    // The method that converts into a string.
    @Override
    public String getCheckKey()
    {
        String ret = getClass().getName();
        ret += " --> ";
        ret += this.assignment;
        return ret;
    }

    // The method that gets the value of the managed parameter.
    public EntityID getAssignment()
    {
        return this.assignment;
    }
}
```

### Module Implementation
This new module is implemented by inheriting `AbstractDCOPHumanDetector`.
In its `improveAssignment()`, the following procedure is executed:

1. Send its own information, and the tasks' information that it perceived.
2. Receive all information from other agents and merge them into its world model.
3. Update its assignment 50 times based on DSA.

```java
package dcop.module.complex;

import rescuedcop.adf.module.AbstractDCOPHumanDetector;
import rescuedcop.adf.communication.CustomMessageBundle;
import adf.agent.info.*;
import adf.agent.module.ModuleManager;
import adf.agent.develop.DevelopData;
import adf.agent.communication.standard.bundle.MessageUtil;
import adf.agent.communication.standard.bundle.information.*;
import adf.component.communication.CommunicationMessage;
import rescuecore2.worldmodel.EntityID;
import rescuecore2.standard.entities.*;
import static rescuecore2.standard.entities.StandardEntityURN.*;
import rescuecore2.misc.Pair;
import java.util.*;
import static java.util.Comparator.*;

public class DSAHumanDetector extends AbstractDCOPHumanDetector
{
    // The count how many times improveAssignment was called.
    private int iterations = 0;

    private static final int TRAVEL_DISTANCE = 30000;
    private static final int MAX_PENALTY = 600;
    private static final double DSA_PROBABILITY = 0.6;

    private Map<EntityID, EntityID> assignments = new HashMap<>();
    private Set<EntityID> tasks = new HashSet<>();

    public DSAHumanDetector(
        AgentInfo ai, WorldInfo wi, ScenarioInfo si,
        ModuleManager mm, DevelopData dd)
    {
        super(ai, wi, si, mm, dd);
    }

    protected void registerCustomMessage(CustomMessageBundle bundle)
    {
        // This module registers the DSAMessage to use it on the communication.
        bundle.addClass(DSAMessage.class);
    }

    protected void initialize()
    {
        this.iterations = 0;
        this.assignments.clear();
        this.tasks.clear();
    }

    protected Pair<EntityID, Boolean> improveAssignment()
    {
        switch(this.iterations++)
        {
            // step 1
            case 0:
                this.buildEnvironment();
                this.shareEnvironmentWithNeighbors();
                break;
            // step 2
            case 1:
                this.renewEnvironment();
                // `break` is not necessary here
            // step 3
            default:
                this.executeDSA();
        }

        EntityID task = this.assignments.get(this.agentInfo.getID());
        return new Pair<>(task, this.iterations < 50);
    }

    private void buildEnvironment()
    {
        EntityID me = this.agentInfo.getID();
        this.assignments.put(me, null);

        Set<EntityID> changed =
            this.worldInfo.getChanged().getChangedEntities();
        for (EntityID id : changed)
        {
            StandardEntity entity = this.worldInfo.getEntity(id);
            if (entity.getStandardURN() != CIVILIAN) continue;
            Civilian civ = (Civilian)entity;

            // This module regards a civilian that has damage as a task.
            if (!civ.isDamageDefined() || civ.getDamage() <= 0) continue;
            this.tasks.add(id);
        }
    }

    private void shareEnvironmentWithNeighbors()
    {
        for (EntityID id : this.assignments.keySet())
        {
            AmbulanceTeam at = (AmbulanceTeam)this.worldInfo.getEntity(id);
            // An agent's information is shared by MessageAmbulanceTeam.
            this.send(new MessageAmbulanceTeam(false, at, 0, id));
        }

        for (EntityID id : this.tasks)
        {
            Civilian civ = (Civilian)this.worldInfo.getEntity(id);
            // A civilian's information is shared by MessageCivilian.
            this.send(new MessageCivilian(false, civ));
        }
    }

    private void renewEnvironment()
    {
        for (CommunicationMessage tmp : this.receive())
        {
            if (!MessageAmbulanceTeam.class.isInstance(tmp)) continue;
            MessageAmbulanceTeam message = (MessageAmbulanceTeam)tmp;

            EntityID neighbor = message.getAgentID();
            // A received message should be reflected into the world model.
            MessageUtil.reflectMessage(this.worldInfo, message);
            this.assignments.put(neighbor, null);
        }

        for (CommunicationMessage tmp : this.receive())
        {
            if (!MessageCivilian.class.isInstance(tmp)) continue;
            MessageCivilian message = (MessageCivilian)tmp;

            EntityID task = message.getAgentID();
            MessageUtil.reflectMessage(this.worldInfo, message);
            this.tasks.add(task);
        }

        this.tasks.add(null);
    }

    private void executeDSA()
    {
        EntityID me = this.agentInfo.getID();

        for (CommunicationMessage tmp : this.receive())
        {
            if (!DSAMessage.class.isInstance(tmp)) continue;
            DSAMessage message = (DSAMessage)tmp;

            EntityID neighbor = message.getSenderID();
            EntityID assignment = message.getAssignment();
            this.assignments.put(neighbor, assignment);
        }

        if (this.tasks.isEmpty()) return;
        EntityID bestTask =
            Collections.min(this.tasks, comparing(this::evaluate));

        EntityID lastTask = this.assignments.get(me);
        if (this.isEqual(bestTask, lastTask)) return;
        if (Math.random() >= DSA_PROBABILITY) return;

        this.assignments.put(me, bestTask);
        this.send(new DSAMessage(false, bestTask));
    }

    private double evaluate(EntityID assigned)
    {
        EntityID me = this.agentInfo.getID();
        double ret = 0.0;

        for (EntityID task : this.tasks)
        {
            int nAssigned =
                Collections.frequency(this.assignments.values(), task);
            if (task == null) continue;
            if (task.equals(this.assignments.get(me))) --nAssigned;
            if (task.equals(assigned)) ++nAssigned;

            ret += this.predictPenalty(task, nAssigned);
        }

        for (EntityID agent : this.assignments.keySet())
        {
            EntityID assignment =
                agent.equals(me) ? assigned : this.assignments.get(agent);
            ret += this.predictCost(agent, assignment);
        }

        return ret;
    }

    private double predictCost(EntityID agent, EntityID assignment)
    {
        if (assignment == null) return 0.0;
        final double d = this.worldInfo.getDistance(agent, assignment);
        return d / TRAVEL_DISTANCE;
    }

    private double predictPenalty(EntityID task, int nAssigned)
    {
        if (task == null) return 0.0;
        Civilian civ = (Civilian)this.worldInfo.getEntity(task);

        final double hp = (double)civ.getHP();
        final double damage = (double)civ.getDamage();
        final double buriedness =
            civ.isBuriednessDefined() ? (double)civ.getBuriedness() : 0.0;

        final double lifetime = hp/damage;
        final double nRequired = Math.ceil(buriedness/lifetime + 1.0);
        final double ratio = Math.min(nAssigned, nRequired) / nRequired;

        return MAX_PENALTY * (1.0-Math.pow(ratio, 2.0));
    }

    private static boolean isEqual(EntityID id1, EntityID id2)
    {
        return id1 == null ? id2 == null : id1.equals(id2);
    }
}
```