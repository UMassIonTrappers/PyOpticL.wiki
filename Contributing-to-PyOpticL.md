Thank you for considering to contribute to PyOpticL!
The following guide will explain how contributions can be made.

## Register as a collaborator:

If you are using PyOpticL to design a research apparatus at another institution, please reach out to be registered as an official collaborator!

email: rniffenegger at umass dot edu

## Join the Discord! 

You can join with the link here: https://discord.gg/neykWFc5
Please tell us what you are working on and what you are trying to achieve with PyOpticL - you may find other researchers already working on a similar goal :) Please ensure you are using 2FA on Discord.


For PyOpticL development, we anticipate that most contributors will fall into one of two main categories.

1. Single baseplate development
1. Full System Development

# Single Baseplate development

Researchers using PyOpticL as a tool to build specific baseplates that may be isolated from a larger system

PyOpticL is a helpful tool for developing space efficient and performant optical subsystems. We recognize that some labs will leverage PyOpticL to achieve a limited scope of goals (e.g. a single baseplate to lock the frequency of a laser; a single baseplate to shutter a laser with an AOM, etc…)
	
In these cases, we are happy to add baseplate designs to a folder within the GitHub repository for 'one-off' designs. In order to push such a baseplate design, please consider the following guidelines
	
1. Ensure that your baseplate has not been created already, and that its purpose cannot be achieved solely with existing example plates
		
1. Avoid the use of custom adapters and mounts wherever possible! PyOpticL's mission is to provide highly modular layout tools and a reliance on highly custom parts and mounts goes directly against its main purpose!
		
1. Necessary changes to optomech.py should be written in a separate fork and submitted for merging once they are working. Please read below for our guidelines of Modification of optomech.py
		
1. Likewise, ensure that each part used in the design is placed as a separate element to ensure modularity and compatibility with other baseplate elements. (Remember that if you wish to couple parts in many places, you can define a Python function to place a group of elements together)
		
1. Ensure that your baseplate still conforms to PyOpticL best practices for:
	i. Optical table grid alignment including bolt tholes for mounting (either Imperial or Metric)
	ii. An optical 'passthrough' so that plates can be chained together
	iii. Sufficient degrees of freedom for each component requiring precise optical alignment (this generally means that 2 kinematic mirrors are required before every precision aligned optic). Micro-optical designs may be exempt from this requirement.
		
1. Comment your code with explanations of the baseplates purpose and how its purpose is achieved!
		
1. If a baseplate developer believes they have made improvements to the reference designs within PyOpticL which enhances the performance of an existing baseplate design, they should reach out to get in touch with us so that we can review and update the example baseplates!

# Optical Systems Engineers

Researchers who intend on expanding PyOpticL as a tool (within the scope of its mission) to better address their research needs.

This group of contributors may be nuanced and guidelines for contributions may need to be reviewed on a case-by-case basis. However, some generally themes will be:
	
1. Changes to PyOpticL as a tool should generally not change the scope of its mission. PyOpticL does not attempt to act as a physics engine, nor a fully-featured optical simulation suite. Some developers have considered exploring the interoperability of PyOpticL with other simulation engines in Python. For such work, consider forking PyOpticL and developing a special purpose built tool with a separate mission
		
1. The optomech.py file lies at the heart of PyOpticL's mission. Optomech acts as a database that anyone can benefit from using, since all of its parts are either immediately available off the shelf, or very easily 3D printed by our users. Our goal is to achieve exceptional ease of collaboration and iteration by keeping optomech.py general. Modifications to optomech.py should be:
		
	i. Constrained to generally available/widely used optical components. Components should be given general names in optomech.py which follow their product names from the manufacturer
			
	ii. Of high precision (optical centers and relevant angles should be very carefully and robustly measured IN CAD SOFTWARE)
			
	iii. Self-contained and highly modular so that new components cannot affect existing components
		
1. Large system development should conform to best practices for PyOpticL systems.
		
	i. Systems should be laid out with subsystems, and subsystems should be laid out as a collections of baseplates
			
	ii. Subsytems should be composed out of pre-designed baseplates wherever possible to mitigate the development of duplicate plates and keep systems highly modular
			
	iii. Subsystems should generally have a series of plates which "tap" power from a main "bus" line designed into the input of each plate
			
	iv. Systems and subsystems should still respect the table grid. Beam handoff between plates should still align with the table grid (even when a fiber is being used, for the sake of modularity)
		
		
## How to Contribute to optimech.py
	
1. JOIN THE DISCORD and let us know what you are working on!
	
1. Fork the PyopticL repository
	
1. Make local changes to the optomech file following the Model Import Guide [https://github.com/UMassIonTrappers/PyOpticL/wiki#model-import-guide]
	
	a. Keep your changes contained to modular blocks of code that can be efficiently reviewed and merged
		
	b. Comment your code when appropriate and avoid overly verbose or LLM-generated code blocks
		
1. When you have a working baseplate, request to merge your changes into PyOpticL
	
1. If you wish to push a new baseplate, place it in the baseplate folder as part of the merge request
