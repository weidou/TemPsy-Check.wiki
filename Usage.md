Please follow the steps below to set up the environment for the trace checker.

1. Create a new Java Project named "lu.svv.offline" and click __Finish__ (Please use this name, otherwise, you have to modify the code).

  [[screenshots/1.png]]
2. Copy the folder "/check/models/" (in this repository) to the Java project.

  [[screenshots/2.png]]
3. Choose the file "check.ecore" in Eclipse and then create an __EMF Generator Model__ named "check.genmodel" by following the steps below.

  [[screenshots/3.png]]

  [[screenshots/4.png]]

  Choose __Ecore model__ and click __Next__.

  [[screenshots/5.png]]

  Load the model "check.ecore" and click __Next__.

  [[screenshots/6.png]]

  Click __Select All__ at the upper right and click __Finish__.

  [[screenshots/7.png]]

4. Open "check.genmodel" with the __EMF Generator__, choose the second, nested occurrence of "Check"

  [[screenshots/8.png]]
  
  and make the following changes.
  Open the __Properties__ view from the Menu (__Window > Show View > Properties__) and fill the __Base Package__ with "lu.svv.offline".

  [[screenshots/9.png]]

  Choose "Trace" in "check.genmodel" and fill the __Base Package__ with "lu.svv.offline".

  [[screenshots/10.png]]

  Choose "Oclr" in "check.genmodel" and fill the __Base Package__ with "lu.svv.offline".

  [[screenshots/11.png]]

5. Choose the first (outer) "Check" instance and right-click on it. Choose __Generate Model Code__ from the pop-up menu.

  [[screenshots/12.png]]

6. Once generating the model code, copy the two files under "/checker/main/" (in this repository) to the Eclipse package "/src/lu.svv.offline.check/".

  [[screenshots/13.png]]

  If you find errors about missing packages in the Java files, open the files, click on the errors and choose the last option __Fix project setup...__. The missing packages will be added into the __Plug-in Dependencies__.

  [[screenshots/14.png]]

7. Create a new folder named "lib" in the project and copy the file "/checker/oclr2ocl/oclr.ocl" (in this repository) to the new folder "lib".

  [[screenshots/15.png]]

  You may get errors if you open "oclr.ocl" with the __CompletOCL Editor__. The OCL code is correct; however, the editor cannot identify the models elements in the code. (If you uncomment the three lines at the top of the file, errors will disappear. However, keep these three lines commented, otherwise the checker programs will not work).

  [[screenshots/16.png]]

8. Create a new folder named "instances" in the project and copy the properties you'd like to test under the folder "/evaluation/properties/OCLR-XMI-instances"  and the corresponding traces under the folder "/evaluation/traces/XMI/" (You need to unzip the files to get traces).

  [[screenshots/17.png]]

9. The project will look like this (The error of the project is from the OCL file. Please ignore it):

  [[screenshots/18.png]]

10. Invoke the test methods in the *main* method of "OfflineCheck.java". The usage of the methods is explained in the code comments.