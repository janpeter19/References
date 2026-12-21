# Notes history


**Note 2026-12-10** Now major update **FMU_explore v1.3.0** is released. The applications will be updated in the coming days.

**Note 2026-12-04** Now <code>simu('cont')</code> works for all applications with latest update **OMSimulator 3.0.0.post241** and latest pre-release **FMU_explore v1.2.10**.
 
**Note 2026-11-25**
All applications now run with the latest **OMSimulator 3.0.0.post218** and the latest pre-release **FMU_explore v1.2.9**. Now remains to implement <code>simu('cont')</code> that is the next step.

**Note 2026-11-20** 
All applications now run with the latest **OMSimulator 3.0.0.post214**. Exception for application BPL_YEAST_COB_Batch that is dependent on simu('cont') not yet implemented in the module fmu\_expore\_oms for OMSimulator. Further the module **FMU\_explore v1.2.8** pre-release is out with update for OMSimulator.

**Note 2026-11-06**
The module fmu\_explore\_oms is further developed and now pre-release **v1.2.7** is out. The function <code>disp()</code>  can now be used.

**Note 2026-10-28**
The following maintenance work has been done. The setup of fmpy notebooks are now done more consistently with "uv pip" and improves the setup speed. Further all setup-files have at the end a clean-up section to delete not necessary variables in the workspace after the fmu_explore class module has been populated with this context information about the application. And that item is now called Application (previously called Adapted). Finally here is progress with using the rudimentary module for OMSimulator and a handful of applications can be run. Good to see that **OMSimulator** handle well also the applications that fmpy has documented problems with!

**Note 2026-10-05**
I have developed a first prototype fmu_explore_oms that provide the inteface also to **OMSimulator**.
It is not complete and you only have the functions: par(), init(), newplot(), and simu() at the moment.
Further, the simu() function does not include 'cont'. You can find test notebooks for just a few applications so far BPL_TEST2_Batch, BPL_TEST2_Fedbatch. For the near future the aim is mianly to get this module comparable with the other two. In the longer perspective it would be interesting to expand the usage of FMU_explore to applications with two or more FMUs in combination and here OMSimulator has advantages compared to the other two simulator-enginges.

**Note 2026-09-28**
Now all applications have been run using **FMU\_explore version 1.2.4** and with the new **default VM Ubuntu 24.04.5 LTS**.
The setup-files for each application are also polished to the Python standard. The latest versions of PyFMI and FMPy have generally been used. However, for FMPy the older version 0.3.29 was needed for two applications as before. I will try to get the developers attention and I hope they think it might be important more generally.

**Note 2026-09-23** I just became aware of that Colab VM now runs by **default Ubuntu 24.04.5 LTS**. The upgrade have likely been made in the first half of September. So far, I have not seen any problems due to this upgrade. The FMUs are made in an Ubuntu 22.04.5 LTS environment but re-compilation seems not needed.

**Note 2026-09-21** Now FMU\_explore **version 1.2.4** is released. It is a maintenance release with focus on code improvements. The applications will be updated with this version of the package as default during the days to come.

**Note 2026-09-14** Today FMU\_explore **version 1.2.0** is released! This means that the version is addressed slightly differently from before, see the notebooks. The application BPL\_TEST2\_Batch can be run with both pyfmi and fmpy using this released version. The other applications will gradually in the coming days be updated in a similar way.  

**Note 2026-09-07** Now FMU_explore 1.1.5 is here and can be used for both PyFMI and FMPy. The notebook for FMPy is adjusted for the application BPL_TEST2_Batch and gradually the notebooks will be updated for the other applications as well. The adjustments for all notebooks with PyFMI are already in place.

**Note 2026-09-01** Now all applications can run with PyFMI 2.22.0 and FMU_explore 1.1.4 in the Python 3.13 environment. 

**Note 2026-08-28** Now most applications can also run with PyFMI under the new default Python 3.13. These applications are also updated with FMU_explore ver 1.1.1. All applications can also run with FMPy with Python 3.13 with the older version of FMU_explore without problems. Development of the package FMU\_explore continues!

**Note 2026-08-24** Here seems to be a general problem with installing PyFMI that has nothing to do with my work to use the new package FMU_explore. The main reason seems to be that from today default Python shifted from 3.12 to 3.13. I recommend you to use the notebook using fmpy instead for the time being and here no problem with the new default Python.

**Note 2026-08-21** The setup-scripts for each application have for a long time had a structure of a specific application part and a general part that I call **FMU\_explore**. Now this general part is imported as a separate module file and placed at a central place. This organisation facilitates future maintenance and further development. The setup files are now two smaller files and the setup takes up a few lines in the notebook for clarity. Now for test just for the application BPL\_TEST2\_Batch. The module is done for PyFMI and will later be done also for FMPy. The **version is 1.1.0** and have otherwise the same functionality as before. The ideas behind FMU\_explore you find [here](https://www.openmodelica.org/images/M_images/OpenModelicaWorkshop_2022/1505_Axelsson%202022,%20Design%20aspects%20of%20FMU-explore%20a%20Python%20module%20to%20complement%20PyFMI.pdf).

**Note 2026-07-06** Now applications run with the ltest **FMPy 0.3.30** in Google Colab with Linux. I am happy to see that now also the application BPL\_IEC\_operation also works with this new update of FMPy. However, two new problems arise with applications BPL\_TEST2\_design\_space and BPL\_YEAST\_AIR\_Fedbatch, and these applicatíons worked fine with the previous version of FMPy. The sporadic dialogue with the vendor continues, see [#742](https://github.com/CATIA-Systems/FMPy/issues/742).

**Note 2026-04-14** Now all Linux FMUs are recompiled with **OpenModelica latest stable version 1.26.3** and using BPL 2.3.2.

**Note 2026-04-09** Now **BPL 2.3.2** is released and so far only used in application BPL\_YEAST\_AIR\_Fedbatch. Gradually FMUs will be re-compiled. The updated library brings process descriptions and annotation for default values of simulation. This works well in OpenModelica, while for depracated JModelica it does not, and here only used locally for Windows.

**Note 2026-03-31**
Now applications run with **latest PyFMI 2.21.0 and FMPy 0.3.29** in Google Colab with Linux. The application BPL\_IEC\_operation still has problems using FMPy and works only up to version 0.3.21. The dialogue with the vendor continues. The FMUs are re-compiled now including a description accesible with command describe('process') using the updated FMU-explore 1.0.3. 

**Note 2026-03-16**
Now applications run with **latest PyFMI 2.20.1 and FMPy 0.3.28** in Google Colab with Linux. The application BPL\_IEC\_operation still has problems using FMPy and works only up to version 0.3.21. The dialogue with the vendor continues. Now all applications directly start in Google Colab and simplify the interaction.

**Note 2026-01-20**
Now applications run with **latest PyFMI 2.20.0** both in Linux and in Windows. Note that PyFMI has no problems with the applications BPL\_IEC\_operation and BPL\_TEST2\_Perfusion while FMPy 0.3.27 has.

**Note 2026-01-15**
Now applications run with **latest FMPy 0.3.27.** This update fixed a defect in FMPy for Linux and now works also for the application BPL\_TEST2\_Batch\_design\_space. The application BPL\_IEC\_operation still has problems using FMPy in Colab using Linux and the dialog with the vendor continuous.

**Note 2025-11-19**
The Python code for notebook interaction **FMU-explore is updated to 1.0.2** and all runs in Python 3.12. 

  * The function<code>par()</code>can now also have dictionaries (of parameters) as arguments, for improved convenience. See an example in BPL\_TEST2\_Fedbatch.

  * The new functions<code>readParValue()</code> and <code>readParLocation()</code> reads parameters from an excel-sheet. This provide better overview than a script and useful for largers models. See an example in BPL\_CHO\_Fedbatch.

  * The FMU-explore code is also simplified under the hood and now global variables are only used around plotting diagrams. This facilitates further development. 

  * The two underlying dictionaries <code>parDict</code> and <code>stateDict</code> have changed name to <code>parValue</code> and <code>stateValue</code>, but best is to interact with them through <code>par(), init(),</code> <code> disp() and describe()</code> as before. 

  All examples run well in newly released PyFMI 2.19.0. You can also use FMPy as before.

**Note 2025-08-20** All applications run in updated Colab with Python 3.12. In the near future Colab is expected to upgrade default Ubuntu to 24.04 and may call for recompilations of the FMUs from my side. 

**Note 2025-08-04** All applications run in Colab with Python 3.11 with BPL 2.3.1 with MSL 4.1.0, using PyFMI 2.18.0 or FMPy 0.3.25. However, here are three applications that needs the older FMPy 0.3.21 and I will take a dialogue with the vendor, see [#742](https://github.com/CATIA-Systems/FMPy/issues/742) 

**Note 2025-06-28** Now also the application with PID-control is updated and use BPL 2.3.1. with MSL 4.1.0.

**Note 2025-06-12** Here are some changes in the Colab environment that makes it difficult to run the demo examples.

* PyFMI: The script setting up the environment is occasionally very slow. Loading Miniconda used to take 1-2 minuntes but now takes much longer time, but works. Not clear why it is slow.

* FMPy: The script setting up the environment comes to a halt. Follow the instruction and restart the session.  The the script comes to a new halt. Then just choose the next cell cd BPL_ (and the address depends on the application chosen). Then choose Runtime/Run cell and below.

Further, I also gradually update the FMUs with MSL 4.1.0. For applications using PID-control that needs an update of BPL and will be done later. This updates should not affect the demo examples here. 


**Note 2025-03-27** Recently i have made some new bioprocess examples and updated some old, within the current notebooks.

* BPL\_YEAST\_AIR\_Fedbatch - Here is now a section illustrating the impact of low dissolved oxygen levels in a homogenous bioreactor. 
 This subject is important for understanding scale-up but clear-cut simple dynamic experiments in the lab scale are difficult to find. 
 Instead people in the 80s and 90s focused on the more complicated two-reactor setups. These experiments are the focus of a notebook to 
 be made, before long.

* BPL\_CHO\_Fedbatch - The model is updated and includes a state for lysed cell mass and the toxic impact that material may have on 
 specific growth rate. Now the simulations can capture the decline of viable cell mass during later part of cultivation often found.

* BPL\_CHO\_Perfusion\_cspr - This model is also updated and includes a state for lysed cell mass and toxic impact that the material may 
 have. The phenomena is however not yet illustrated in this notebook, but the model is there. Try yourself!

Further, the PDF-version of notebooks have been updated and corrected and now truncation has been eliminated. Each notebook has been 
locally printed to a PDF using the package `nbconvert` together with `MikTex` in a Windows environment.


**Note 2025-02-17**
Now all Colab scripts are adjusted for Python 3.11 and running either PyFMI 2.16.3 or FMPy 0.3.22. 
For FMPy scripts the conda environment is dropped and installation done with pip. This results in much faster setup than before.
The two application BPL\_IEC\_operation and BPL\_CHO\_Perfusion\_cspr runs with FMPy 0.3.21 and investigated
[here](https://github.com/CATIA-Systems/FMPy/issues/742).
Further update to Python 3.12 is expected in April according to Google Colab announcement.
The off-line Windows scripts are already running with that version.

**Note 2025-02-10**
Now all scripts are adjusted for Python 3.11 and running either PyFMI 2.16.3 or FMPy 0.3.19. 
Further update to Python 3.12 is expected in April according to Google Colab announcement.

**Note 2025-02-07**
Now the issue with running notebooks with PyFMI is resolved and running latest version 2.16.3. 

**Note 2025-01-25**
Please use notebooks using FMPy instead of PyFMI. 
There is an installation problem with the notebooks using PyFMI and reported and got issue number
[#287.](https://github.com/modelon-community/PyFMI/issues/287) 
      
**Note 2024-11-11** 
The BPL is updated to ver 2.3.0 and now used in all examples. The GUI part has been developed in parallell with the main development of the library for more than a year. Now it is fully integrated and this update is an important consolidating step. Focus has been to use standard Modelica GUI facilities and to simplify the code. The main structure of the code still follows well the outline in section 6 in the paper referred above. The library has been tested mainly with the GUI of OpenModelica and Modelon Impact.

**Note 2024-10-04**
The GUI for BPL ver 2.2.1 is an update with minor adjustments after now longer of time usage.

Further, the possibility to simulate, change a parameter, and then continue simulation using the command simu('cont'), now finally works also for OpenModelica Linux FMUs, see their Github-list of issues 
[#12561](https://github.com/OpenModelica/OpenModelica/issues/12561). 
The command is part of the simplified interface FMU-explore for the packages PyFMI and FMPy. 

OpenModelica nightly build 1.25.0-dev after 2024-10-02 is now used throughout for running notebooks in Google Colab.

**Note 2024-07-20**
The GUI for BPL has now reached an important milestone and all applications can be GUI-configured and the notebooks include corresponding process diagram. The models and results are the same, of course. Recent GUI work:

* An example of fedbatch cultivation of yeast with control of dissolved oxygen (now also including icons for the gasphase) - see repository BPL\_YEAST\_AIR\_Fedbatch

* An example of ion exchange chromotagraphy - see repositories BPL\_IEC\_validation (but BPL\_IEC\_operation needs a fix around scale_volume, i.e. scaling of the time axis).

OpenModelica 1.23.1 was used. In the fall a subset of GUI for the liquid phase only was validated with Impact 2.1 

The issue #12561 with the OpenModelica FMUs still remains / fixed nighly build 1.25.0-dev 2024-10-02.

**Note 2024-07-04**
The BPL is updated to 2.2.1 and the GUI for gasphase is included, see the process diagram for BPL\_YEAST\_AIR Fedbatch DO-control. In general, the gasphase is coloured in grey, while liquid media is as before for nutriens yellow, for cells orange, and for recombinant product violet. The simulation results are identical and the underlying model code only differs in a few variable names. Text material like UsersGuide with References in MSL-style are now also included. Here is an old subtle problem with the FMUs that occurs when simulations are re-started at some point. It has nothing to do with update of BPL. The OpenModelica community works on it, see issue #12561 on their GitHub-site. 

Note that Google Colab automatically introduce a code line at the end "Start coding or generate with AI" as some kind of advertisment. It is difficult to take away.

**Note 2024-05-24**
Now PyFMI 2.13.0 is available again, as well as FMPy 0.3.20, for running the simulations in the notebooks.
Now Linux FMUs are updated to OpenModelica ver 1.23.0-dev. The FMUs are compiled with recently updated Bioprocess Library 2.2.0. The common command-line interactions for both PyFMI and FMPy is done with FMU-explore updated to 1.0.0. 

**Note 2024-05-22**
Here is a problem with PyFMI 2.13-0 installation using conda-forge and seems not possible to go back to the earlier version either. The problem is reported to the people in charge. In the mean time, use FMPy that works fine. Now Linux FMUs are updated to OpenModelica ver 1.23.0-dev. The FMUs are compiled with recently updated Bioprocess Library 2.2.0.

**Note 2024-05-06**
Now the simulations are run with latest Python package PyFMI 2.12-0, or alternatively FMPy 0.3.20.
It seems to work well but let me know if you encounter any problems.

**Note 2024-01-18**
The conference paper "Design ideas behind Bioprocess Library for Modelica" by myself, and presented at the 15th International Modelica Conference in the fall, you can now find in the proceeding [here](https://ecp.ep.liu.se/index.php/modelica/issue/view/83) on page 453-462.

  **CONF\_2023\_10\_MODELICA15**  - The repository contains  a few basic examples used for illustrations in the paper.
  
**Note 2023-10-04**
The BPL ver 2.1.1 with GUI-configured applications with only liquidphase passed validation successfully with Modelon Impact Cloud ver 2.9.25 for Windows. 

**Note 2023-09-26**
I would like to draw your attention to two conference contributions recently and examples represented in the repositories. Here will be some further updates in the coming days.

  **CONF\_2023\_08\_NPCW24** - The example on ion chromatography was presented that we have worked on for some time.

  **CONF\_2023\_10\_MODELICA15**  - The design ideas behind BPL is presented with focus on the library structure. A few basic examples are used for illustration and found here.

  Now PyFMI works as usual again after adjustments in the package environment. And you also alternatively can use FMPy as before.

**Note 2023-09-13**
Now several notebooks also include a process diagram. They are generated from GUI configuration using OpenModelica and BPL equipped with icons. This new version of BPL with GUI is under further development. I am also aware of that notebooks with PyFMI do halt for some errors in the package environment. In the meantime, use notebooks with FMPy instead and available in most repositories. 

**Note 2023-08-15** The Google Colab VM has recently been updated to Ubuntu 22.04 and runs Python 3.10 and enables us to use the latest version of the key package PyFMI. Most FMUs are still made for Ubuntu 20.04 but still works what I can see after testing a few notebooks.

**Note 2023-03-30** Now the setup scripts including FMU-explore ver 0.9.7 has after a longer trial period matured and provide interface for both the packages PyFMI and FMPy and almost identical notebooks can be used. The  different setup scripts for both packages  have very similar structure.  The difficulties to load PyFMI is now eliminated and was due to mismatch between Colab and Miniconda.   Colab now use Python 3.9 as default. Here are several new repositories in the pipe-line. Stay tuned!

**2023-03-22** There is still a problem with Google Colab VM and PyFMI.  However,  now I have added a link to almost all notebooks for using FMPy instead to run the FMUs. This is still experimental and further improvements will be done in the setup-scripts. 

**2023-03-16** The Google Colab VM has for a week problem with the package PyFMI. You can look at the PDF of the notebooks though. For the repository BPL_TEST2_Batch_calibration the notebook can be run with the alternative package that is for evaluation.

**2023-02-20** 
The Google Colab VM has in mid January been updated to Ubuntu 20.04 and runs now Python 3.8 and enables us to use the latest version of the key package PyFMI.  This is all good news! The software has been updated accordingly.

**2023-01-16**
The Google Colab VM updated from Ubuntu 18.04 LTS (Python 3.7 default) to Ubuntu 20.04 LTS (Python 3.8 default). 
This means updates are needed in the different repositories concerning scripts and re-compilation of FMUs to function.
