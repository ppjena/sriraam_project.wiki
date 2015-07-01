1) https://github.com/ppjena/sriraam_project/blob/master/src/dao/BookDAO.java#L21

Why create new file everytime the method is called?
This makes no sense as we are trying to build a library.

2) https://github.com/ppjena/sriraam_project/blob/master/src/dao/BookDAO.java#L21

Pass in this name from outside of the class.
Filedao responsibility is writing to any file.So, it shouldn't know what file it is writing to.

3) Why the hell did you remove the database dao?
You should have created another bookdao that writes to file and replaced this in the orchestrator.