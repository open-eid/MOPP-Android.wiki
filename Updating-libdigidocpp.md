Download all 6 Android artifacts from the build server project `MOPP > libdigidocpp_mopp`

* libdigidocpp.androidarm64.zip
* libdigidocpp.androidarm64-testtsl.zip
* libdigidocpp.androidarm.zip
* libdigidocpp.androidarm-testtsl.zip
* libdigidocpp.androidx86.zip
* libdigidocpp.androidx86-testtsl.zip

Change current working directory to `MOPP-Android` and execute the update task

`./gradlew sign-lib:updateLibdigidocpp --dir=../../Downloads`