
1. public static boolean isFileWriting(String )
   (1)Parameter String:file Name
   (2)Use: Is there any other thread writing contents to that file 

2. public static void writeToFile(String fileName,List<String> contents) throws DatabaseException
   (1)Parameter String:file Name
                List<String>: content to be written
   (2)Use: write contents to the file

3. public static List<String>  readContents(String fileName) throws DatabaseException
   (1)Parameter String:file name
               
   (2)Use: read contents from the file
