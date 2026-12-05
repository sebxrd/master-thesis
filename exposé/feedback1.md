# "Related Work"

Please also consider relevant work beyond embedded firmware, particularly analyses of data flow through queues, channels, or other communication mechanisms between threads or processes.
This should include source-based approaches where the underlying techniques may be transferable.
Explain what these methods already solve and which assumptions or missing information prevent their application to RTOS binaries.
An evaluation restricted to Linux firmware does not, by itself, establish a limitation of the underlying method.
For the application to Monolithic firmware you have to identify the shortcomings and differences between both types of firmware.
The comparison should clarify what your work needs to add beyond adapting existing techniques.


# "address inter-task communication in RTOS firmware."

This needs to be more convincingly tied to the taint analysis problem itself.

While the paragraph describes the intended output of the thesis, the research contribution remains largely unclear.

Please explain which established analysis techniques you build on, what prevents them from capturing communication through RTOS queues, and what your method adds to address that limitation. In particular, "Identifying handles and associating calls" needs to expose the actual analysis problem and how you address / solve it.

Also clarify what the graph represents, is it task-queue relationships, matching send and receive operations, or dependencies between their buffers.

The proposed solution is introduced before the underlying research problem has been sufficiently established. Please use the existing literature to explain which analysis methods struggle with cross-task communication in RTOS firmware, what specifically prevents them from capturing these dependencies, and under which assumptions this limitation arises. This should establish a concrete research gap and motivate what your method needs to contribute. Currently, the problem and the need for the proposed solution are not sufficiently supported by the discussion of existing work.

# "FreeRTOS [7]"

Please also justify the restriction to FreeRTOS. Given the broader framing around RTOS firmware, I would expect evaluation across several systems, such as FreeRTOS, Zephyr, ChibiOS, and RIOT, to demonstrate which parts of the method transfer and which require adaptation. A FreeRTOS-only scope needs a clear justification in terms of technical depth.


# "RQ1"

The RQs need a stronger and clearer connection between the research gap, the method, and the evaluation.

RQ1 currently mixes foundational understanding of FreeRTOS with a possible empirical study. You have to clarify what new findings it will produce.

RQ2 should explain the actual challenges in recovering queue identities and task associations, define precisely what the graph represents, and distinguish your contribution from the functionality provided by already existing tools or papers.

RQ3 must define correctness against that graph specification and explain what the proposed dataset can demonstrate. More precisely, you have to distinguish shared-queue relationships from feasible runtime data flow and account for unresolved cases and errors inhertied from HESTIA. If taint analysis and support for other RTOSes remain optional, the main contribution and evaluation claims should reflect that scope.

I strongly favor going abstract from FreeRTOS and handle other RTOSes as well tho.