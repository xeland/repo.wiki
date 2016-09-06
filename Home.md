
### Example code which cause exception ArrayIndexOutOfBoundsException.

Exception occurs in "ClassWhichCauseException" class.
I found out that if in line 22 remove @NonNull anotation then PIT test work fine.
*  Example:
*  If in file "ClassWhichCauseException.java" in line 22:
*           "final Supplier<@NonNull ? extends ClassST> supplier = ..."; 
*  we change to:
*           "final Supplier<? extends ClassST> supplier = ..."  
*  then pittest works fine.


In command line if  run command "gradlew pitest" I get exception:

[[https://github.com/xeland/repo/blob/master/img/Exception.png]]

If remove @NonNull annotation PIT test in Gradle  works fine:
![](https://github.com/xeland/repo/blob/master/img/Normal.png)