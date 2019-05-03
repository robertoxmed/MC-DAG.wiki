# Mixed-Criticality system

Example of XML description for a Mixed-Criticality system with 3 criticality levels.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mcsystem>
	<!-- Number of cores in the architecture -->
	<cores number="2"/>

	<!-- Number of criticality levels -->
	<levels number="3"/>

        <!-- Schedulers to use for the systems -->
        <schedulers>
            <schedule>edf</schedule>
            <schedule>llf</schedule>
        <schedulers>

	<!-- Mixed-Criticality DAG(s) -->
	<mcdag name="D0" deadline="20">
               	<!-- Nodes in the DAG -->
		<actor name="D0A1">
			<wcet number="0">2</wcet>
			<wcet number="1">3</wcet>
			<wcet number="2">4</wcet>
		</actor>
                ...
		<ports>
			<port name="p_a0" srcActor="D0A1" dstActor="D0A2"/>
			<port name="p_a1" srcActor="D0A1" dstActor="D0A3"/>
                        ...
		</ports>
	</mcdag>
        ...
</mcsystem>
```

***

# Fault-tolerance mechanisms

Example of a Mixed-Criticality system with a (m-k) firm task.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mcsystem>
	<!-- Number of cores in the architecture -->
	<cores number="2"/>
	<!-- Mixed-Criticality DAG(s) -->
	<mcdag name="UAV" deadline="30">
               	<!-- Nodes in the DAG -->
		<actor name="Avoid0">
			<wcet number="0">3</wcet>
			<wcet number="1">3</wcet>
			<fprob>0.01</fprob>
                </actor>
                ...
	        <!-- Fault tolerant mechanisms -->
		<ftm name="Log0" type="mkfirm">
			<m>1</m>
			<k>5</k>
			<vtask>Log0</vtask>
		</ftm>
                ...
        	<!-- Communication ports/Edges -->
		<ports>
			<port name="p1" srcActor="Avoid0" dstActor="Nav0"/>
			<port name="p2" srcActor="Nav0" dstActor="Stab0"/>
                        ...
		</ports>
	</mcdag>

        <mcdag>
        ...
        </mcdag>
</mcsystem>
```



Example of XML description for a N-criticality system.

