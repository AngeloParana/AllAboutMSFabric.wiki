# Date Extraction with Data Factory
Data Extraction will be done using Data Factory, specifically Copy pipeline activity.

Here is the initial set up.

![image](https://github.com/AngeloParana/AllAboutMSFabric/assets/116395561/48d9d924-e799-4fbd-afda-d3342d44f466)

Initially getting all the list of files residing on the repository then loop on each of them to copy the files on our Lakehouse

![image](https://github.com/AngeloParana/AllAboutMSFabric/assets/116395561/7afb70cb-0b3c-4672-80a2-38c3328c7844)

From the result on Lookup activity, we are going to loop on each item and get the "name" property of a result.

![image](https://github.com/AngeloParana/AllAboutMSFabric/assets/116395561/92a2eab2-a318-4912-abf3-8c3cab97faea)

Then, setting the dynamic source

![image](https://github.com/AngeloParana/AllAboutMSFabric/assets/116395561/f6793d91-a141-4202-be83-65101b9d9d4a)

Store the files on a File Section in our Lakehouse by configuring a dynamic destination

![image](https://github.com/AngeloParana/AllAboutMSFabric/assets/116395561/0d48019a-b50a-4371-94c5-0d1150071369)



