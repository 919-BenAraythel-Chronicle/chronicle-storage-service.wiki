### Project Lombok v.1.18.16
#### For IntelliJ Users
If you encounter an issue with project Lombok not automapping accessor methods, mutator methods, constructors, etc you may need to install the Lombok plugin in IntelliJ. Below are some instructions.

1) Go to *File->Settings->Plugins*
2) Look for the plugin names 'Lombok'
3) Install and Restart IntelliJ
4) Test that the plugin has been successfully installed by viewing one of the models, and then opening the 'Structure' tab in IntelliJ.
If you see accessors/mutators in the structure you are good to go!

5) If you continue to get issues, try going to 
*File->Settings->Build, Execution, Deployment->Compiler->Annotation Processors*
and check 'Enable annotation processing'

8) If all else fails, please reach out.

#### For Eclipse Users
1) Find the Java jar on Maven Central
2) Run the jar and a UI for your installation should appear
3) Under IDEs, make sure that Eclipse is recognized. If not, specify a location.
4) After your IDE is selected, click the 'Install/Update' button.
5) Restart Eclipse if you have it open and you should be good to go!
