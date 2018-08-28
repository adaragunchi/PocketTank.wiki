                     **  Pocket Tank **

**1. Back ground :**

                 Pocket tank is the fight game between user and the opponent .
            Here user has to choose the weapons with the power and do the actions like hit the target or miss the target. 
            Based on the each weapon he will select  the score got counted when he do the actions. After 5 rounds based on 
            the highest score will publish the results


**2. Use cases :**
        1.	Create New fighter :
                  i.	Create profile:
                  ii.	Choose weapons:
                  iii.	Play Fights :
                  iv.	Save and Exit :
       2.	View Fighter Profile:
       3.	View existing fights:
       4.	Resume the previous game :
       5.	Exit :

****3. Technical Details :****
           We have used below technologies in Pocket tank game.
           1.	Maven
           2.	Java
           3.	PMD 
           4.	Sonar ( in order to check this need to have sonar qube)
           5.	Jacoco 

       ** Description :**
             PMD : This plugin will generates the reports for the code quality with exisitng rulesets.
                 Steps :
                       1.	Run the “mvn clean install” in the command .
                       2.	Once the build is success then run the “ mvn pmd:pmd“.
                       3.	Once the report generation is successful then go to target folder and open the 
                                 pmd.xml which will provide the code quality 
                  Example Report :
                  
          **  Jacoco : **
                   This plugin in used to check the code coverage and it also reports the jacoco report .
                  Steps :
                       1.	Run the “mvn clean install” in the command .
                       2.	Once the build is success then run the “ mvn jacoco:report “.
                       3.	Once the report generation is successful then go to  target/site/jacoco 
                                Location then open the index.html whch will give the coverage report .
                  
        **Junit Test case execution in eclipse IDE:**
 

4. Use case diagram
5. Sample Output
6. Execution of the project 