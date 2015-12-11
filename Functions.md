##GET Collection

This function implements the GET method for collection. A pre-requisite for this function is a utility called INIFILE freely available on Matlab file exchange (<http://de.mathworks.com/matlabcentral/fileexchange/2976-inifile>). It should be added to the Matlab base path.

This function takes id of a collection as an input and returns an object of type collection. It allows the user to upload data to an already existing collection in a similar manner as demostrated in the [Example-Script](https://github.com/imeji-community/imejiLab/blob/master/Example-Script/ExampleScript.m). The syntax for getting a collection is as follows:

    collection = Get_Collection( 'collection id' )