# lab2-solution
CMPT 225's lab 2 solution



FileManager.writeLines() is missing throws IOException in its header.


StatsCalculator.average() should use values.length in its return statement. 


FileManager.readFirstLine() is missing finally statement. 


RecordParser.RecordParser() must use new keyword when throwing NullPointerException.


StudentRecord.StudentRecord() is missing length argument in Arrays.copyOf(scores, scores.length).





In one or two sentences, explain why the main method should be static.
The main method is static because the JVM must be able to start the program before any object of your class exists.


In one or two sentences, explain the difference between an absolute path and a relative path.
An absolute path specifies the complete location of a file or directory starting from the root, while a relative path specifies its location relative to the current working directory.

What is the difference between FileWriter(fileName, true) and FileWriter(fileName)? Explain in one or two sentences. 
If a file exists, FileWriter(fileName, true) appends to it, whereas FileWriter(fileName) overwrites it. 


Explain the difference between checked and unchecked exceptions in one or two sentences. 
The compiler requires handling or exception declaration for checked exceptions, but it’s optional for unchecked exceptions. Unchecked exceptions usually indicate invalid data or a programming error.  


Given two consecutive catch statements, should the catch statement for the more specific exception appear before the catch statement for the less specific exception? Yes or no? Yes



















