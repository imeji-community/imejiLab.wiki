# Working of the client

Here we will explain working of this client based upon a fully functional [Example-Script](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m). 

## Aim

* upload a set of .jpeg images directly from Matlab. 
* metadata associated with each of these images is stored in an excel sheet [Data.xlsx](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/Data.xlsx). 
* Image filename is used to identify relevant metadata from excel sheet that should be associated with the image

## Code flow

We start by parsing the excel sheet in [line 9](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m#L9). We filter out the Epidat-Id list in [line 10](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m#L10) and store it in a separate variable because it is the main value which is common in the caption and in excel sheet, hence it is used to identify correct metadata for the image. Then we specify the location of images in local drive in [lines 14-16](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m#L14-L16) (This path needs to be specified to the local drive explicitly by ever user).

Now we have to create an instance of Imeji which is done as follows

    api = py.pyimeji.api.Imeji();

Here py at the beginning tells Matlab to call the Python libraries, pyimeji is a package inside python, api a script inside pyimeji and Imeji is a class inside api. This creates an api object for the user specifications given in the configuration file.

Next is to specify the metadata profile which is shown below

    profile = py.dict(pyargs('id','krGDA8kbH9GdLAS','method','reference'));

The profile id specified must be one to which user has access authorization. The id used in our example script is publicly availabe and hence usable by any user. The two methods available are copy and reference. We have used the reference method as it does not change the statement and type URIs of metadata fields. This is important for uploading metadata in raw syntax. From [lines 33-88](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m#L33-L88) the URIs are specified for each individual metadata field.

A new collection is created with the specified metadata profile in the following syntax

    collection = api.create('collection', pyargs('title','Title','profile',profile));

This collection is now available for uploading images. From [lines 102-300](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m#L102-L300) metadata is parsed from the excel sheet for an individual image and stored in a variable called metadata. The path variable defined in [line 303](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m#L303) needs to be defined explicitly by the user. After that the image is uploaded as follows

    item = collection.add_item(pyargs('_file',path,'metadata',metadata));

The path here is complete path to the image in the local directory and metadata is the same as described above. This uploads the image specified by the path with the meatadata parsed from excel sheet to the collection which was created in the beginning.

## Use different imeji metadata profile
* Create another metadata profile from the imeji web application (or mark-down the id of another existing profile)
* Change the metadata URIs accordingly at [lines 33-88](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m#L33-L88)


## Use different excel schema fields
* The script provides comments in the code, so you may reuse the code with small changes to match to your own excel fields
