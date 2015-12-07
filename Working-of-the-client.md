# Working of the client

Here we will explain working of this client based upon a fully functional [Example-Script](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m). 

## Aim

Our aim is to upload a set of .jpeg images directly from Matlab. The metadata associated with each of these images is stored in an excel sheet [Data.xlsx](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/Data.xlsx). Caption of image is used to identify the relevant metadata from excel sheet.

## Code flow

We start by parsing the excel sheet in [line 9](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m#L9).