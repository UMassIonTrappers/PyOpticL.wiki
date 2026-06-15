Thank you for considering to contribute to PyOpticL!
The following guide will explain how contributions can be made.

## Register as a collaborator:

If you are using PyOpticL to design a research apparatus at another institution, please reach out to be registered as an official collaborator!

email: rniffenegger at umass dot edu

## 💬 Join the Discord! 

You can join with the link here: https://discord.gg/neykWFc5
Please tell us what you are working on and what you are trying to achieve with PyOpticL - you may find other researchers already working on a similar goal :) Please ensure you are using 2FA on Discord 🔐.


---

## How to Clone Repo within FreeCAD Macro folder

1. Install FreeCAD, Python, Git, and an editor (e.g. Visual Studio Code)

2. [Install PyOpticL Addon via FreeCAD Add on Manager](https://github.com/UMassIonTrappers/PyOpticL#getting-setup)

3. Open a terminal and navigate to the FreeCAD Macros folder created by the installation (insert your USERNAME!)
```bash
cd C:\Users\USERNAME\AppData\Roaming\FreeCAD\v1-1\Mod
```

4. Set the directory as a safe directory (insert your USERNAME!)
```bash
git config --global --add safe.directory C:/Users/USERNAME/AppData/Roaming/FreeCAD
```

5. Rename the installed PyOpticL folder as a backup
```bash
ren "PyOpticL" "PyOpticL_backup"
```

6. Clone the repo:
```bash
git clone https://github.com/UMassIonTrappers/PyOpticL.git
```

7. Verify clone was successful:
```bash
cd PyOpticL
git status
```
 
You should see:

```bash
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

---


# Types of contributions

We anticipate two types of contributors:
1. Single Baseplate Developers
1. Full System Developers/ Optical Systems Engineers

# 1. Single Baseplate development

Researchers using PyOpticL as a tool to build specific baseplates that may be isolated from a larger system

PyOpticL is a helpful tool for developing space efficient and performant optical subsystems. We recognize that some labs will leverage PyOpticL to achieve a limited scope of goals (e.g. a single baseplate to lock the frequency of a laser; a single baseplate to shutter a laser with an AOM, etc…)
	
In these cases, we are happy to add baseplate designs to a folder within the GitHub repository for 'one-off' designs. In order to push such a baseplate design, please consider the following guidelines:
	
1. **✅ Check for duplication:** Ensure your design is not already covered by an existing example
		
1. **🚫 Avoid custom parts:** Use standard, modular components. PyOpticL's mission is to provide highly modular layout tools and a reliance on highly custom parts and mounts goes directly against its main purpose!
		
1. **🍴 Submit changes via fork**: if you need to modify the PyOpticL library itself (not just create a new design), do so in a fork and submit a pull request once tested. 
		
1. **Maintain Modularity:** Every part should be a distinct element to ensure modularity and compatibility with other baseplate elements. Groups of elements automatically become a new baseplate!
		
1. **📐 Follow best practices:**
   * Align with the optical table grid (Imperial or Metric)
   * Include an optical 'passthrough' so that plates can be chained together
   * Provide sufficient degrees of freedom for each component requiring precise optical alignment (this generally means that 2 kinematic mirrors are required before every precision aligned optic). Micro-optical designs may be exempt from this requirement.
		
1. **💬 Comment your code:** Describe your baseplates purpose and design logic.
		
1. **🛠️ Submit improvements:** If your baseplate improves an existing design, please contact us so that we can review and update the example baseplates!

# 2. Optical Systems Engineers

Researchers expanding PyOpticL to support larger-scale system designs or broader research goals.
	
## **🔭 Stay within scope** 
PyOpticL is not a physics engine or a full optical simulation. Extensions for interoperability (e.g., with other simulation engines) should be developed in forks.
	
## Large System Development 

Larger systems should be structured as nested, modular subsystems composed of baseplates.

### Best Practices:
		
1. **🔺 Hierarchy:** Systems are composed of subsystems and subsystems are composed of baseplates etc. 
1. **♻️ Modularity:** Subsystems should be composed out of existing baseplates wherever possible to avoid duplicate plates and keep systems modular	
1. **🔌 Interchangeability:** Subsystems should have plates which "tap" power from a main "bus" line
1. **🎯 Grid Alignment:**
   1. Align beam handoff between plates to the table grid.
   1. Even fiber couplers should respect the grid for modularity


## 3. Adding new CAD models to the PyOpticL Library (Editing thorlabs.py etc.)

Files like thorlabs.py are central to PyOpticL. They defines parts that are widely available or easy to 3D print. To keep collaboration and iteration simple:
		
*  **🧩 Use general, standard components:** Name parts using manufacturer terminology
			
*  **📏 Ensure Accuracy:** Optical centers and angles must be carefully measured _in_ CAD

*  **🧱 Ensure Modularity:** New components should be self-contained and must not break or modify existing functionality

	
1. JOIN THE DISCORD and let us know what you are working on!
	
1. 🍴 Fork the PyopticL repository
	
1. Make local changes to the `thorlabs.py` file following the [Model Import Guide](https://github.com/UMassIonTrappers/PyOpticL/wiki#model-import-guide)
	
	a. Keep your changes contained to modular blocks of code that can be efficiently reviewed and merged
		
	b. Comment your code when appropriate and avoid overly verbose or LLM-generated code blocks
		
1. When you have a working baseplate, request to merge your changes into PyOpticL
	
1. If you wish to push a new baseplate, place it in the baseplate folder as part of the merge request


	
