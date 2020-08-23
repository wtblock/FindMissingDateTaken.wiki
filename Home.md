# Welcome to the FindMissingDateTaken wiki!
FindMissingDateTaken is a Windows command line program that will search the given pathname and all sub-folders for image files that do not have the "Date Taken" metadata defined in the image's **EX**changeable **I**mage **F**ile (EXIF) metadata.

***
## Usage
Executing FindMissingDateTaken without any parameters will provide some quick help on the usage of the application:

![FindMissingDateTaken usage.](http://www.wtblock.org/images/save/FindMissingDateTakenUsage.jpg)

The scenario I was trying to address while curating my family photographs was that some photographs did not have the "Date Taken" recorded in the image's metadata. Since modern photograph viewing applications organize photographs by the "Date Taken" metadata of the images, I noticed I had photographs from the same vacation at multiple time periods. In the case of missing "Date Taken" I am sure applications behave differently, but my experience was the application I am using was falling back to the modification date.

***
## Example
I setup the following test case with four folders where three of the folders contain several images but only one image with missing "Date Taken" data:

![Test folder example.](http://www.wtblock.org/images/save/FindMissingDateTakenSetup.jpg)

Looking at the first folder above:

![A single file is missing "Date Taken" information.](http://www.wtblock.org/images/save/FindMissingDateTakenSetup2.jpg)

The last file above (**TroutStreet.jpg**) is missing its "Date Taken" information.

> **NOTE:** the modification times do not always match the "Date Taken" time (possibly as a result of image enhancement software). This is the reason the photo viewer application was organizing files into the wrong time frame when "Date Taken" is missing...the modification time can be radically different than the "Date Taken" time.

With the console's directory set to **c:\temp\Camera Role** this is the output after running FindMissingDateTaken:

![Output after running FindMissingDateTaken.](http://www.wtblock.org/images/save/FindMissingDateTakenRun1.jpg)

The given pathname is a **period** which means use the current directory of the console. If the console's current directory is somewhere else, then the command line would have been: **FindMissingDateTaken "c:\temp\Camera Roll\"**, which is enclosed in quotes because the pathname contains a space.

The result of the run is that three files were found in the four folders that contained images with missing "Date Taken" metadata.

In my case at home, there are over 30,000 files spread out over hundreds of folders, so I needed to redirect the output to a text file like this:

![Redirecting the output to a text file.](http://www.wtblock.org/images/save/FindMissingDateTakenRun2.jpg)

The output is being redirected to a text file called **MissingDateTaken.txt**:

![Content of the MissingDateTaken.txt file.](http://www.wtblock.org/images/save/FindMissingDateTakenRedirected.jpg)

***
## Conclusion
While curating my family photographs, which as I mentioned above includes more than 30,000 photographs, the FindMissingDateTaken program was able to search them all in 23 seconds and generate a text file containing a list of images that needed to be mitigated. There are several similar utility application on my GitHub site that can assist in your own mitigation projects:

* [DeltaDateTaken](https://github.com/wtblock/DeltaDateTaken)...finds the difference in hours between two image's "Date Taken" metadata.
* [OffsetHours](https://github.com/wtblock/OffsetHours)...will use the value found above to correct the "Date Taken" of image files.
* [ReadDateTaken](https://github.com/wtblock/ReadDateTaken)...will set the "Date Taken" by reading encoded date and time from the image filename.
* [RenameByDate](https://github.com/wtblock/RenameByDate)...will rename image files based on the "Date Taken" and/or a given date parameter.

***


