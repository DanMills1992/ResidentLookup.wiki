# ResidentLookup 
This ResidentLookup window was built to read data out of a csv file or an xml file. It will do this based on the extension that is passed into the file path "DataSource" in the appsettings of the config. If the file path passed is valid it will then go into one of two methods

## GetXMLDataFile
To get the xml data this method uses an inbuilt method of the DataSet class called ReadXML. In the example I was using this was creating a data table with 1 column which contained the record with multiple values. To split these out it converts the record to a JObject from the Newtonsoft NuGet package. This is then used to recreate the data table in the format it needs to be and returns the data table. 

To convert the string of data to the JObject i had to replace the = with : and also add commas after every parameter which was possible due to the carriage returns after each parameter. 

**If more parameters need adding it must follow this logic.**

## GetCSVDataFile
To get the csv data this method uses the NuGet package IronXL. This will load the csv into a WorkBook class object. The program can then use the WorkSheet method ToDataTable to convert this into the data table that is returned.

To make sure the column names matched the xml column names I first loop through all of the columns and remove the spaces. I also force all of the columns to be a type of string to avoid casting issues further down the line. This also makes the data table format the same as the xml datatable to avoid issues when running through the filter method. 

## SearchButton_Click
In the SearchButton_Click method which is triggered by the on click event of the search button. The program will first check whether data has been loaded correctly. If it hasn't it will do nothing as the program should already have informed the user of the issue. If the data was loaded correctly a query will be run on it to find all of the records that match the users input based. StreetName will be contained and is not case sensitive so the user does not need to input exactly what the StreetName is to find it. The HouseNumber will not be a container and will need to match exactly. The query will then order by the age field in descending order. 

**The example data age ranges from 12 to 65 but if we got below 10 or above 99 this will cause issues with the sort due to age being a string. A string type is needed as values include "Not Known"**

## StreetNumberTextbox_KeyPress
The StreetNumberTextbox keypress event will trigger this method. It will simply check whether the key pressed is a control character like backspace or a number. If it is not either of these it will set e.Handled to true. This will stop the event from continuing, only allowing numbers as an input. 

