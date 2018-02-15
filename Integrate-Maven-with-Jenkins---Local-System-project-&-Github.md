Steps to integrate maven local system project with jenkins :
1.Run Local Maven Project in jenkins

Provide pom path in root pom & apply changes

2.Run Github Maven Project 

Add github repo url in source code management -> git section

3.Re-run failures automatically
-> This can be acheived by implementing "IretryAlayzer" , by mentioned the maxretry count 
-> This can also be acheived using profiles by providing different environment configurations

4.Parllel Execution in Multiple Threads
This can be acheived by adding thread count & parllel=methods/tests/classes in testng.xml/pom.xml 

5.Run multiple jobs at the same time(Enable “Execute concurrent builds if necessary”)
https://www.youtube.com/watch?v=f0U_u2f_hQk 

6.Run Builds Periodically 
http://blogs.microsoft.co.il/meravk/2015/06/10/how-to-schedule-a-build-in-jenkins/


7 Rerun Build if in case of failures
-> Install "Naginator" plugin & then select "Retry Build after failure" -> in post build actions
-> Provide no.of max build retry count
https://www.360logica.com/blog/how-to-retry-a-failed-build-in-jenkins/

