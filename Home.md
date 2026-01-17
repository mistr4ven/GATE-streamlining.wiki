# Summary
This project presents a modular, scalable and efficient workflow to streamline the parallelization of **GATE** Monte-Carlo simulations as well as their postprocessing without sacrificing flexibility or introducing large amounts of overhead.  


The [[Preprocessing]] step revolves around merging individual simulations, implementing a divide-and-conquer approach by running multiple smaller simulations instead of one large one.  
Key steps include creating the macro files for each division split, executing the individual simulations, and merging the results. Simulation macros are created based on a user-provided macro using a placeholder syntax. The simulations are consequently run simultaneously after monitoring resource usage.  

The [[Postprocessing]] step aims to apply user-specified operations on simulation results efficiently without restricting options available. This is implemented using a plug and play approach.  
During postprocessing, two main steps are performed sequentially: transformations, which modify data but retain the original file format, and math operations that convert data to a compact format.   

As a third step, [[Visualization]] is supported by providing Jupyter notebook templates including examples.  

> Please note the [[Requirements]]
