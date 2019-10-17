The [aspen-xr.jar](https://github.com/mickleness/aspen-birdcage/blob/master/lib/aspen-xr.jar) file is what lets us actually inspect code for compiler errors.

This jar contains most of the data structures and functions available in Aspen, but all the functions are empty. (For example, this knows that you can call `student.getPerson()`, but the function "getPerson()" just returns null.)

# Creating Jars

The aspen-xr.jar file referenced above is based on a particular version of Aspen. (Which version? I can't make any promises. I update it on an as-needed basis.)

If that version is out-of-date, or if it includes tantalizing new features your school can't support yet: you can create your own jar.

Just import and run [this export](https://github.com/mickleness/aspen-birdcage/blob/master/target/bundles/X-ray%20Jar%20Export.bundle) and you'll create an aspen-xr jar modeled after your exact Aspen environment.