# Welcome to the Wiki of Hotel Reservation System!
## Downloading the project
1. Download the project from [GitHub](https://github.com/anirudhp06/Major-Project/) as zip file.

![image](https://user-images.githubusercontent.com/71212295/189528874-142a4587-29d2-4d0b-b379-5f3de56777df.png)


2. Extract zip folder to a location of your choice.
# Setting up all requisites
### Setting up database for the program
1. Download Oracle 10g Express edition from [here](https://drive.google.com/file/d/1RskuCuDlyTsa_2pV0sqLxbJUK0RpM3co/view?usp=sharing)
2. Run the `.exe` file
3. During installation it will ask you for username & password, please enter what ever you want and REMEMBER THESE CREDENTIALS as u need those to establish connection with database.
4. Refer the `database.sql` file in the github repo to setup the tables
5. You can either set up tables using SQL CLI or their web based application by clicking on `Go to database Homepage`.

### Setting up the environment for execution of program.
1. Download your desired IDE.
   - [IntelliJ Community Edition](https://www.jetbrains.com/idea/download/) does not support database connection
   - If you have official license of IntelliJ then you can download their ultimate version and use it.
   - For this project I have used [Visual Studio Code](https://code.visualstudio.com/Download)
2. Setting up Visual Studio Code for java project
   - First of all after downloading the `.zip` file of the project extract all the files in a folder and open the folder in Visual Studio Code.
   - By default VS Code recognizes the language of the code and suggests you to download extensions to provide support, download those extensions.
   - Extensions I used for java Project:
     1. [Code runner](https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner) this extension helps you in executing any programming files given that you have installed their compiler/interpreter.
     2. [Debugger for java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-debug) this extension helps you in case code runner extension fails to execute your code, to run your code using this extension use `F5` key.
     3. [Java Extension Pack](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack) this extension pack contains all the extensions required for java project, helps in building gradle,maven projects.
     4. [IntelliCode](https://marketplace.visualstudio.com/items?itemName=VisualStudioExptTeam.vscodeintellicode) this extension is helpfull in getting familarised with methods of various classes
     5. [Language Support for Java(TM) by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.java) provides extended support for java project and formatting your code.
     6. [Java Test Runner](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-test) this extension helps you in running your test cases.
3. Adding the SQL dependency for the project.
   - When you download and setup oracle 10g express edition it also installs a driver for java to connect to the database.
   - The driver is located in `C:\oraclexe\app\oracle\product\10.2.0\server\jdbc\lib\ojdbc14_g.jar`.
   - To add this into your java project:
     1. Expand the JAVA PROJECT section and in the `Referenced Libraries` click `+` icon and add the `.jar` file.![image](https://user-images.githubusercontent.com/71212295/189528117-1ee03828-c1b1-4de4-b282-051493a1dc7a.png)
     2. Once this jar dependency has been added try to run any file, `Client.java` or `server_side.java` by pressing `ctrl+alt+n` if the program runs without any errors then fine.
     3. If the java file throws error please use `debugger for java` to run the program, press `F5`. The program will be executed now.
4. Setting up the database connection.
   - In the `server_side.java` & `Client.java` file you will find the following code:
     ```java
            Connection con;
            Class.forName("oracle.jdbc.driver.OracleDriver");
            String url="jdbc:oracle:thin:@localhost:1521:XE";
            String username="project",password="project";
            con=DriverManager.getConnection(url,username,password);
            System.out.println("Connected to "+username+" database");
     ```
    - Change the `username` and `password` variables to the credentials you entered during installation of oracle 10g express edition.

## Now you are good to go & use this project however you want.
1. If this project or any of its code helped you in any way then please give it a star & please do mention from where you have obtained it.
2. If you have found any issues and you have fixed it then please do create a pull request & I'll check on it and will be happy to merge it.
3. If you have any suggestions or you want to add any feature then please do create an issue & I'll check on it and will be happy to work on it.
4. If you have any doubts regarding the project or you want to know how a particular code works then please do create an issue & I'll try to help you out.

## Notes
1. This project is made using java & oracle 10g express edition.
2. This project is made for educational purposes only.
3. This project is made by me.
4. This project is made as a part of my college curriculum.
5. This project is made in 2022.
6. This project is made in 6th semester.
7. This project is made in 3rd year.


## References
1. [Oracle 10g express edition](https://drive.google.com/file/d/1RskuCuDlyTsa_2pV0sqLxbJUK0RpM3co/view?usp=sharing)
2. [Oracle 10g express edition installation guide](https://docs.oracle.com/cd/E17781_01/install.112/e18802/toc.htm)
3. [Oracle 10g express edition documentation](https://docs.oracle.com/cd/E17781_01/index.htm)
4. [Oracle 10g express edition JDBC driver](https://www.oracle.com/java/technologies/appdev/jdbc-downloads.html)
5. [Oracle 10g express edition JDBC driver documentation](https://docs.oracle.com/cd/E11882_01/java.112/e16548/oracle/jdbc/OracleDriver.html)
6. [Java](https://www.java.com/en/)
7. [Java documentation](https://docs.oracle.com/en/java/)
8. [Java Swing](https://docs.oracle.com/javase/tutorial/uiswing/)
9. [Java Swing documentation](https://docs.oracle.com/javase/8/docs/api/javax/swing/package-summary.html)
10. [Java JDBC](https://docs.oracle.com/javase/tutorial/jdbc/)
11. [Java JDBC documentation](https://docs.oracle.com/javase/8/docs/api/java/sql/package-summary.html)
12. [Java GUI](https://docs.oracle.com/javase/tutorial/uiswing/components/index.html)
13. [Java GUI documentation](https://docs.oracle.com/javase/8/docs/api/java/awt/package-summary.html)
14. [Java AWT](https://docs.oracle.com/javase/tutorial/uiswing/components/index.html)
15. [Java AWT documentation](https://docs.oracle.com/javase/8/docs/api/java/awt/package-summary.html)
16. [Java Event Handling](https://docs.oracle.com/javase/tutorial/uiswing/events/index.html)
17. [Java Event Handling documentation](https://docs.oracle.com/javase/8/docs/api/java/awt/event/package-summary.html)
## Thank you.
* Thank you for investing your time in reading this far, I hope you have a great day ahead.