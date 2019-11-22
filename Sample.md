## Distributed Stochastic Algorithm (DSA)
In this section, we describe about implementing a [DSA](https://www.aaai.org/Papers/Workshops/2002/WS-02-14/WS02-14-011.pdf) task assignment module as a sample.
We refered to the DSA implementation of RMASBench.

### Message Implementation
The DSA module uses a message to inform other agents which task its agent selected.

**Note**: `MessageAmbulanceTeam` can take the role, but we implement this message only for providing a sample.

The new message is implemented by inheriting `StandardMessage`.
In this implementation, we make the message manage a task ID, in addition to the sender ID which is introduced by `StandardMessage`.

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

    // The constructor to create a message (1).
    public DSAMessage(
        boolean isRadio, EntityID assignment)
    {
        this(isRadio, StandardMessagePriority.NORMAL, assignment);
    }

    // The constructor to create a message (2).
    public DSAMessage(
        boolean isRadio, StandardMessagePriority priority,
        EntityID assignment)
    {
        super(isRadio, priority);
        this.assignment = assignment;
    }

    // The constructor to restore a message.
    public DSAMessage(
        boolean isRadio, int from, int ttl,
        BitStreamReader reader)
    {
        super(isRadio, from, ttl, reader);
        // An EntityID is stored and restored as an int value.
        this.assignment= new EntityID(reader.getBits(SIZE_ASSIGNMENT));
    }

    // The method to convert into a bit stream to send the message.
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

    // The method to convert into a string.
    @Override
    public String getCheckKey()
    {
        String ret = getClass().getName();
        ret += " --> ";
        ret += this.assignment;
        return ret;
    }

    // The method to get the value of the managed parameter.
    public EntityID getAssignment()
    {
        return this.assignment;
    }
}
```

### Module Implementation
The module is implemented by inheriting `AbstractDCOPHumanDetector`.
In its `improveAssignment()`, the following procedure is executed:

1. Send its own information, and the tasks' information that it percepted.
2. Receive all information from other agents and merge them into its world model.
3. Update its assignment 50 times based on DSA.