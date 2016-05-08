_I made this project using NetBeans so this tutorial assumes that you use NetBeans , if you use some other IDE the shortcuts, paths and menus maybe be different but it's possible to do exactly the same task in your IDE (except running JAVA DB Server)_

## 1. Download and install the [NetBeansIDE](https://netbeans.org/downloads/)_(select the bundle with JavaEE if you want the JavaDB Server)_ and [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

## 2. Clone the project in your machine or download the zip and extract the files

## 3. Run the NeatBeans IDE and open the project (Fille -> OpenProject) and select project folder (BookingManagment inside the BookingManagment-master folder)

## 4. Follow the instructions [here](https://netbeans.org/kb/docs/ide/java-db.html) to set up the Java DB. Use Database Name: Hotel , User Name: alex and Password: alex so no need to change my code

## 5. In projects window, right-click in _BookingManagment _and choose _Properties_

## 6. Let's install the JavaDB drivers! Select libraries and in Compile _tab press the Add JAR/Folder button and choose to open the file on _ C:\Program Files\Java\jdk1.8.0_92\db\lib\derbyclient.jar _ directory _(jdk version maybe be different)_.

## 7. Open the DatabaseConnectionJavaDB.java class from the project and ensure that main is exactly like below and run the file _(shift+f6 or right-click -> Run File)_
`public static void main(String[] args) {`
        `new Internationalization();`
        `DatabaseConnection db = new DatabaseConnectionJavaDB();`
        `db.initializeRoomTable();`
    `}`
## 8. Open the HotelFrame.java class from the project and ensure that db initialization in constructor  is exactly like below
  `db = new DatabaseConnectionJavaDB();`

## 9. Run the HotelFrame.java file. Congratulations, you make the app running!!! 

## 10. You could try to connect to Heroku Postgres or Azure MS SQL by adding the corresponded drivers, set the right properties in jdbcurl and call the appropriate class