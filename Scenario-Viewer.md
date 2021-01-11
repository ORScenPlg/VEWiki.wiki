Both RSPM and VE-RPAT have the built-in scenario viewers, which allows for assessing a large numbers of future scenarios, each with a different combination of prioritizations, policy decisions, and constraints. The VEScenarios module provides the capability to quickly set up, run, and visualize large numbers of VE-RPAT and RSPM scenarios using a baseline scenario combined with multiple changes to model inputs. VE-State does not yet compatible with the VEScenarios module but it is a goal of future work on VisionEval project. 

The scenario viewer will open automatically after a multi-scenario run of RSPM or VE-RPAT is complete. The scenario viewer can also be opened manually once the scenarios have been run, by opening the VE-RPAT.html file in a web browser.

Each directory is essentially a copy of RSPM or VE-RPAT base model, with inputs modified as specified in the scenario_inputs directory. Each scenario directory contains the results of a model run with its own inputs, datastore, and log file.


## Example - VERPAT Scenario Viewer
![VERPAT Scenario Viewer](https://github.com/ORScenPlg/VETechWiki/blob/main/media/VERPAT_ScenarioViewer.jpg)


The top of the scenario viewer shows scenario input levels by categories. Categories combine changes to multiple input files to help simplify a large number of scenarios. Categories can be defined by the user in the “category_config.json” file. [ screen shot of the folder structure] The default categories are the following:

**Policy Factors:** These categories represent factors within local and state control.
* Community Design Policies that seek to enable shorter trips and alternate modes such as promotion of mixed use land use, transit service, bicycling, and parking management.
* Marketing & Incentives Policies that improve driving efficiency such as ecodriving,and Intelligent Transportation System efforts, as well as programs that reduce auto demand such as carsharing, and home or work-based transportation demand management.
* Pricing Policies that move towards true cost pricing such as road user fees to pay for the cost of operating, maintaining and improving roads, pay-as-you-drive (PAYD) insurance, and environmental impact fees such as a carbon tax.
* Vehicles & Fuels Factors representing the anticipated changes to future vehicles and fuels, in addition to those resulting from existing federal and state laws, including market changes such as the shift to electric vehicles or more fuel efficient vehicles, reduced carbon intensity of fuels, pace of vehicle turnover, and the light truck share of vehicles. Since these shifts would primarily result from additional federal and state policies promoting market changes, these scenarios assume supportive local actions that advocate for more ambitious policies along with local efforts, such as installing charging stations and using landfill captured gases (renewable natural gas) to fuel buses.

**Context Factors:** These categories represent factors outside our control, but help evaluate the robustness of policies in the face of uncertain future conditions.

* Fuel Price The assumed market price of gasoline and other fuels (exclusive of fuel taxes).
* Income Growth The assumed growth of average per capita income, representing the health of the economy.

The default settings for the scenario viewer define several levels for each of the categories. These levels are numbered to indicate the amount of change from a reference case which represents the continuation of adopted local plans, policies and trends.
* Level 1: Corresponds to the reference case.
* Level 0: Is often used to represents a retreat from current plans (such as lower parking fees or less bicycling than anticipated), or lower context forecasts (i.e., lower fuel price or lower income).
* Levels 2-3: Representing more ambitious policies or higher context forecasts (i.e., higher fuel price or higher income).

The levels are displayed in category bar charts, one for each Category. Note that the scenario viewer is also interactive. The user can select on or multiple of the scenario input levels to filter out their corresponding scenarios and data. 
