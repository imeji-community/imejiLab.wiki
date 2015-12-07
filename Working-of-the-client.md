# Working of the client

Here we will explain working of this client based upon a fully functional [Example-Script](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m). 

## Aim

Our aim is to upload a set of .jpeg images directly from Matlab. The metadata associated with each of these images is stored in an excel sheet [Data.xlsx](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/Data.xlsx). Caption of image is used to identify the relevant metadata from excel sheet.

## Code flow

We start by parsing the excel sheet in [line 9](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m#L9). We filter out the Epidat-Id list in [line 10](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m#L10) and store it in a separate variable because it is the main value which is common in the caption and in excel sheet, hence it is used to identify correct metadata for the image. Then we specify the location of images in local drive in [lines 14-16](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m#L14-L16).

Now we have to create an instance of Imeji which is done as follows

    api = py.pyimeji.api.Imeji();

Here py at the beginning tells Matlab to call the Python libraries, pyimeji is a package inside python, api a script inside pyimeji and Imeji is a class inside api. This creates an api object for the user details given in the configuration file.

