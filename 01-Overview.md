# What is Microsoft Fabric
Microsoft Fabric is an all-in-one analytics solution for enterprises that covers everything from data movement to data science, Real-Time Analytics, and business intelligence. It offers a comprehensive suite of services, including data lake, data engineering, and data integration, all in one place. Fabric is built on a foundation of Software as a Service (SaaS) and OneLake, the unified data lake platform. The platform brings together new and existing components from Power BI, Azure Synapse, and Azure Data Factory into a single integrated environment. Fabric solutions for ISVs provide an extensive range of deeply integrated analytics in the industry 1. With Fabric, you don’t need to piece together different services from multiple vendors. Instead, you can enjoy a highly integrated, end-to-end, and easy-to-use product that is designed to simplify your analytics needs.

![image](https://github.com/AngeloParana/AllAboutMSFabric/assets/116395561/e20be94b-d474-4d78-b30c-29f4ad5d29ce)


# Project Design
This project is strategically crafted to illuminate and delve into the multifaceted features of Fabric within the data world. By thoroughly exploring and highlighting these distinctive attributes, the project seeks to showcase the diverse capabilities and practical use cases that Fabric brings to the forefront. Through an in-depth examination of its features, the aim is to provide a nuanced understanding of how Fabric excels and contributes significantly to the dynamic landscape of the data domain.

![image](https://github.com/AngeloParana/AllAboutMSFabric/assets/116395561/2b070b3a-78d7-4a9f-b9c3-18f277b987a8)
### The Entity
Adventure Works Cycles is a large, multinational manufacturing company that produces and sells metal and composite bicycles to North American, European, and Asian commercial markets. The company is based in Bothell, Washington, and has 290 employees. In addition to bicycles, Adventure Works Cycles also sells clothing and accessories

# Datasource
* Data is consist of 29 tables in CSV format residing on a [Github repo](https://github.com/AngeloParana/Public/tree/main/AdventureWorksDW2022/CSVs) . It is base on the demo dataset that the Microsoft provided. 


* Another data source is from Azure IOT, this is real time streaming data from Stores inventory systems. Dataset is in JSON format being feed on Fabric EventStream

Date Extraction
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



