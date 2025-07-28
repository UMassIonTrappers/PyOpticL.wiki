Thank you for considering to contribute to PyOpticL!
The following guide will explain how contributions can be made.

## Register as a collaborator:

If you are using PyOpticL to design a research apparatus at another institution, please reach out to be registered as an official collaborator!

email: rniffenegger at umass dot edu

## Join the Discord! 

You can join with the link here: https://discord.gg/neykWFc5
Please tell us what you are working on and what you are trying to achieve with PyOpticL - you may find other researchers already working on a similar goal :) Please ensure you are using 2FA on Discord.

---

## Types of contributions

We anticipate two types of contributors:
1. Single Baseplate Developers
1. Full System Developers/ Optical Systems Engineers

# 1. Single Baseplate development

Researchers using PyOpticL as a tool to build specific baseplates that may be isolated from a larger system

PyOpticL is a helpful tool for developing space efficient and performant optical subsystems. We recognize that some labs will leverage PyOpticL to achieve a limited scope of goals (e.g. a single baseplate to lock the frequency of a laser; a single baseplate to shutter a laser with an AOM, etc…)
	
In these cases, we are happy to add baseplate designs to a folder within the GitHub repository for 'one-off' designs. In order to push such a baseplate design, please consider the following guidelines:
	
1. **Check for duplication:** Ensure your design is not already covered by an existing example
		
1. **Avoid custom parts:** Use standard, modular components. PyOpticL's mission is to provide highly modular layout tools and a reliance on highly custom parts and mounts goes directly against its main purpose!
		
1. **Submit changes via fork**: if you need to modify `optomech.py`, do so in a fork and submit a pull request once tested. 
( See Modifying `optomech.py` below)
		
1. **Maintain Modularity:** Every part should be a distinct element to ensure modularity and compatibility with other baseplate elements. Groups of elements automatically become a new baseplate!
		
1. Follow best practices:
	i. Align with the optical table grid (Imperial or Metric)
	ii. Include an optical 'passthrough' so that plates can be chained together
	iii. Provide sufficient degrees of freedom for each component requiring precise optical alignment (this generally means that 2 kinematic mirrors are required before every precision aligned optic). Micro-optical designs may be exempt from this requirement.
		
1. **Comment your code:** Describe your baseplates purpose and design logic.
		
1. Submit improvements: If your baseplate improves an existing design, please contact us so that we can review and update the example baseplates!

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
