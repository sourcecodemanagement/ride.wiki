                       Installation Procedures for RobotFramework
1)	Python Installation:  
a)	Install Python 2.7.13 
b)	run “python-2.7.13.msi”

 1. After Installing the Python we need to set the Environment variables
    Two ways:   
•	My Computer ‣ Properties ‣ Advanced ‣ Environment Variables
                  Add Python in Environment variable - Path, “C:\Python27” & “C:\Python27\Scripts”
•	Another way of adding variables to your environment is using the SET command 
                  set  PYTHONPATH=%PYTHONPATH%;C:\My_python_lib
                    Viewing environment variables in command prompt using  echo  %PATH%
            2. Open  “Command Prompt”   and verify python.
 In “Command Prompt” run “python  --version”
                 
	wxPython Installation:
               1. Install wxPython 2.8 
               2. Run -“wxPython2.8-win32-unicode-2.8.12.1-py27.exe”      
                         
	Robot Setup Installation:
1. Robot Framework:
                   1.1. Copy the local path of Robot framework 3.0.
 For example: “C:\RobotSetup\robotframework- 3.0”                      
                    
                 
                  1.2. Open “Command Prompt” and change directory to local path of Robot framework 3.0        
                  1.3. Run “python setup.py install” command
                   
                 1.4. Copy the local path of robotframework-ride-1.5.2.1
                 1.5. Open “Command Prompt” and change directory to local path of
  Robot framework-ride-   1.5.2.1 same like the above procedure.
                 1.6. Run “python  setup.py  install”
               

                 1.7. Copy/download the below setup folders in local machine.
                                a) decorator-3.3.2
                                 b)docutils-0.8.1
                                 c)robotframework-selenium2library-1.8.0
                                d)selenium-2.32.0
              1.8. Copy the local path of decorator-3.3.2. For example: “C:\RobotSetup\decorator-3.3.2”
              1.9. Open “Command Prompt”  and change directory  to local path of decorator-3.3.2 shown as below
            1.10. Run “python  setup.py  install”
              
           1.11. Follow the same procedure to all the files Copy the local path of docutils-0.8.1.
           1.12. Open “Command Prompt” and change directory to local path of docutils-0.8.1.
           1.13. Run “python setup.py install”
           1.14. Copy the local path of selenium-2.32.0.
           1.15. Open “Command Prompt” and change directory to local path of selenium-2.32.0.
           1.16. Run “python setup.py install”
           1.17. Copy the local path of robotframework-selenium2library-1.8.0  
           1.18. Open “Command Prompt” and change directory to local path of  “robotframework-selenium2library-1.8.0”.
           1.19. Run “python setup.py install”
           1.20. Copy/download (dist folder) the below setup folders in local machine.
                 a)xlwt-1.1.2
                 b)xlrd-1.0.0
                 c)xlutils-1.7.1
                d)natsort-3.3.0
  e)robotframework-excellibrary-0.0.2

               1.21. Follow the same steps as above to install these files. (Copy the path of file, Open command prompt and change the directory, Run the “python setup.py install” command )
               1.22. pip freeze  command can be used to view all the  installed file and versions     
                
	Working with RIDE
                1. Open RIDE IDE.
                2. Create “New project” using “File” Menu option.
                      
 In the parent directory we can browse where the file has to be stored.
              3. For creating new test case right click the Project and give Test case name  then new test case can be created
             4. To run the scripts we need to add the libraries
 5. Click “Library” button (shown below)            
      6. In the name field type “Selenium2Library” and click OK. 
    7. Simple example script for Robot framework
 
 



 8. After running the scripts  you will get the Report,Log and Output files
    
9. Copy the Log Link and paste it on the browser then you will get the Log 
        





10. Copy the Log Link and paste it on the browser then you will get the Report
   
  11. We can also run the entire Test suite on command prompt using  
        “robot SuiteName.robot”
   
  12. To run the particular Test case from Suite
          use->”robot  –t or –test  testcaseName  SuiteName.robot”

    13. Robot framework provides more built in keywords, for keyword search press F5
        
    14. Ctrl+Tab -> start to type any keyword will show the possible keywords   
    15. To track the detail description of particular keyword just click that keyword and long press Ctrl             
   16. We can import scripts to Robot framework, File->Open directory (ctrl+shift+O) 

*** Settings ***
Library           Selenium2Library
Library           Collections
Library           String
Library           AutoItLibrary
Library           ExcelLibrary 

