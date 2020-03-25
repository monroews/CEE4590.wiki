# Background

* [Los Angeles Aqueduct: wikipedia](https://en.wikipedia.org/wiki/Los_Angeles_Aqueduct)
* [Los Angeles Department of Water and Power: LADWP](https://www.ladwp.com/ladwp/faces/ladwp/aboutus/a-water/a-w-factandfigures?_adf.ctrl-state=t9gnp6n4a_33&_afrLoop=709121042583253)
* [UV disinfection plant](http://www.iuva.org/resources/2018_IUVA_Americas_Conference/Technical-Proceedings/Municipal%20Water%20-%20Wastewater%202/Cotton-Christine.pdf)
* Why is [arsenic in this surface water](https://github.com/monroews/CEE4590/raw/master/LADWP/LA_Water_and_Arsenic.pdf)?
* [California Regulations Related to Drinking Water](https://github.com/monroews/CEE4590/raw/master/LADWP/dw_regulations_2019_04_16.pdf)

# Project Introduction
* [Project location](https://www.google.com/maps/place/Fairmont+Reservoir/@34.7153466,-118.435352,492m/data=!3m1!1e3!4m5!3m4!1s0x80c26e8699a09fbb:0x447a1a4b1c1dd4e4!8m2!3d34.7080299!4d-118.4323743)
* [Fairmont Sedimentation Plant Scope of Work](https://github.com/monroews/CEE4590/raw/master/LADWP/Fairmont%20Sedimentation%20Plant%20Scope%20of%20Work%20_FINAL%2006-01-17.pdf)
* [[Go-Bys]]


# Design decisions and constraints
* Will the plant be covered to protect from wind, dust, and sun? Wind will cause [seiche](https://en.wikipedia.org/wiki/Seiche) that will in turn cause excessive vertical velocities that propagate through the plate settlers. Sun will cause temperature gradients and density gradients in the sedimentation tanks that will generate plumes of warm water that rise quickly and carry flocs to the surface.
* The roof could be covered with solar panels to make this facility a net energy producer and to improve particle and arsenic removal efficiency.
* Coagulant nanoparticles that aren't removed by this facility will be carrying arsenic and those particles will be captured by the downstream filtration plant. Will disposal of the filtration plant waste be compromised if there is still significant incoming arsenic that is adsorbed to coagulant nanoparticles?
* What is the tradeoff between improved particle capture by the sedimentors and the amount of backwash water wasted at the filtration plant? Is the backwash water reclaimed?
* Which constraints determine the optimal particle removal efficiency of the floc/sed system?

## Flow distribution
The size of the facility will require multiple stages of splitting the flow to smaller and smaller scales until it finally flows through a single plate settler. 
* There are three flows that must be either split or combined (flocculated water, settled water, and sludge). Will those flow passages be in pipes or channels, stacked on top of each other, or crossing each other? Optimizing the design of these flows to make them as simple as possible will be very important.
* Could horizontal flow hydraulic flocculators be used as one of the flow passages to transport the water from a central dosing facility to sedimentors? 

## Flocculator
* Full comparison of mechanical vs hydraulic that includes an analysis of the uniformity of the velocity gradient. The higher efficiency of horizontal flow hydraulic flocculators would allow use of a smaller volume. 
* The huge range in flows must be accommodated!

## Sedimentor
* diurnal temperature variations will cause poor plate settler performance
* Maintenance and accessibility to flow passages and to the space beneath the plate settlers should be a high priority especially if a mechanical sludge removal system is installed. Access below the plate settlers should be a higher priority than the ability to walk on the plate settlers.

### Flow inlet and outlet
* The flow kinetic energy above and below the plate settlers must be low compared with the head loss through the plate settlers

### Floc Blanket
* Improves flow distribution into the plate settlers 
* Increases the size of the flocs entering the plate settlers
* Eliminates the mechanized sludge removal system
* Likely requires a larger sedimentor because of the optimal upflow velocity for floc blankets (close to 1 mm/s)

### Plate Settler
* The ability of plate settlers to capture flocs is apparently far from the theoretical value that would be estimated based on the capture velocity. We should see if we can find research to learn how far from theoretical the performance is.
* Is there any method to compare plate settler designs to see how close they are to theoretical performance? It should be possible to do this with a particle counter.
* Plate settler spacing could be optimized to reduce the overall size of the sedimentor


## CAD drawings (recommendation from a former student)
I would definitely recommend using Onshape. But expecting CAD designs from students who are initially unfamiliar with CAD in one semester is a tall order. If they have experience with Fusion, it is relatively seamless to switch over. They could look at any of the [online Onshape courses](https://learn.onshape.com/). 