After exploring the functionality of the AST80011 simulators, we sometimes are struck by inspiration - "I wish the simulator could so X"! This is a place to record those feature requests.  They may get picked up and worked on by a summer student or a future class member.

# Common Features

# The BP module
* A tool to transfer over configuration from a BSE json file to a SSE json file, facilitating a quick investigation of a given system in more detail.
* Add in an option for the kick velocity to be proportional to the mass lost during supernova such as proposed by Bray and Eldridge (2016) and others.
* Have the Kick velocity imposed during the second supernova included in the popgrd.out file
Could include an option for Monte Carlo (random) selection of initial parameters within defined ranges rather than just the log vs linear grid option.
* Ability to change the CE binding energy parameter to increase ability to explore mass loss effects on merger rates
* Additional information (a supplement/rewrite of the code description in Hurley et al. 2002) to ease understanding of how the code works.

# The GI module

# The SD module
* An automated check at job submission time that compares the integration timestep to the orbital period of the shortest planet and pops up a warning if numerical instabilities might be expected.