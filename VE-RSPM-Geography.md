The below image shows an example for VE-RSPM geography from the Rogue Valley Metropolitan Planning Organization (RVMPO). Note that in this example, the Region is also the Marea. This is a common way to set up the model but not required. Both the Region geography (entire model area) and Marea are set as the RVMPO boundary. The Azones should be groupings of areas with similarities in land use development and transportation policy, such as municipalities or areas that are natural transportation and land use districts. The Bzones are Census Tract boundaries. 

[insert image of VE-RSPM geography]

Within VisionEval models, land area is charactered by development type. Development types are modeled Bzone level in VE-RSPM (versus the Azone level in VE-State). Land area and dwelling units are defined by development types. Development types determine the density important to many variables in the model including those that define how urban mixed-use areas perform. Thus, a critical determination is to distinguish between currently urbanized area and areas of potential urban growth. Development types include: 
* **Metropolitan** –The most urban areas of the region, typically defined as all urbanized land within the urban growth boundary (UGB) of the MPO’s primary city or contiguous cities. If large areas within the UGB are not urbanized, they should be classified as rural, to better reflect the actual density of the urbanized area.
* **Town** – Typically less dense but still urbanized areas that fall outside of the UGB of MPO’s primary city or contiguous cities (e.g., small towns within the MPO).
* **Rural** – All non-urbanized, less dense lands within the study area. This development type can include lands inside and outside the UGB (and outside the MPO boundary if the study area is larger than the MPO). Rural lands can be assumed to convert to the urbanized development types in future years, reflecting anticipated development densities.

Geography is important in VE-RSPM and treated differently than in traditional urban travel models. Importantly, different model inputs are developed at different geography levels. A list of VE-RSPM inputs by geography level can be downloaded from [GitHub here](https://github.com/VisionEval/VisionEval/wiki/VERSPM-Training/VE-RSPM_Inputs_by_Geo.pdf).  
Geography is also a significant factor in how the model calculates travel supply and demand:

* VE-RSPM predicts household travel based on the characteristics of the geographic area where a household resides including population density and housing type(s). 
* Inputs can vary by geographic area and therefore can be tailored to represent the differing characteristics of an urban pattern. For example, the proportion of mixed-use development is likely to be higher in districts near the city core than in those in the urban fringe. 
* By measuring land use details at the zonal level, VE-RSPM captures the relationship of each household to the land use characteristics in the whole neighborhood around it (i.e., local land use influences and informs household travel behavior). 
* By altering the mix of development types within a Bzone, the effects of different population and activity densities around the metropolitan area can be assessed in VE-RSPM. For example, modeling a scenario which allocates a larger proportion of households to lower density districts will produce higher VMT forecasts than modeling a scenario which allocates more households to higher density urban districts. 

## Example: Metro's Approach to VE-RSPM Geography
Portland Bureau of Transportation (PBOT) used a unique approach in developing a VE-RSPM model for the Oregon Metro Region so that the model aligned with PBOT’s Climate Smart work. 
### Mareas
Unlike the RVMPO model, which only had one Marea (equivalent to the Region), the PBOT model had multiple Mareas: Multonomah, Washington, Clackamas, and Clarck counties. 
### Azones
Azones for the PBOT model used the 20 districts used in Climate Smart, shown in Figure 4. The Central Business District (CBD) zone is highlighted because this zone was modified for the VE-RSPM model and expanded slightly to include neighboring areas with similar density, transportation, and parking charge characteristics.

Note that the Azones in the PBOT model do not align with the Census urbanized area boundaries, and it is not necessary that they do. Mareas and Azones can contain urbanized and non-urbanized areas. Including non-urbanized areas in Mareas and Azones makes it feasible to model future expansion of the urbanized area. 

[insert image of Metro Azones]
### Bzones
Bzones were defined as Census Tracts, with some exceptions near the CBD zone.
### Development Types
Determining development types in VE-RSPM is primarly deciding what land areas defined as Metropolitan and Town areas, the remaining land area is assumed to be Rural by the model.

PBOT used the Metro boundary and Census Urbanized Area boundary to define Metropolitan area. In general, users should include a community as Metropolitan area if it is likely to become part of the urban area or if it is functionally acting like it is part of the urban area with regards to transit service and road congestion. This is because the model applies different functions to the different development types (most notably VMT and other mode usage).

PBOT defined Town areas as municipalities that fell outside of these boundaries. There were two exceptions to this classification, Camas and Washougal. Although these two cities fell outside the MPO boundary, they are contiguous with the official urbanized area, use common (high frequency) transit systems, and share the same road congestion as the urbanized area, especially within the model’s future year of 2050. They were therefore classified as part of the Marea rather than as Towns in the model.

