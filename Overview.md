# What is Microsoft Fabric
Microsoft Fabric is an all-in-one analytics solution for enterprises that covers everything from data movement to data science, Real-Time Analytics, and business intelligence. It offers a comprehensive suite of services, including data lake, data engineering, and data integration, all in one place. Fabric is built on a foundation of Software as a Service (SaaS) and OneLake, the unified data lake platform. The platform brings together new and existing components from Power BI, Azure Synapse, and Azure Data Factory into a single integrated environment. Fabric solutions for ISVs provide an extensive range of deeply integrated analytics in the industry 1. With Fabric, you don’t need to piece together different services from multiple vendors. Instead, you can enjoy a highly integrated, end-to-end, and easy-to-use product that is designed to simplify your analytics needs.

![image](https://github.com/AngeloParana/AllAboutMSFabric/assets/116395561/e20be94b-d474-4d78-b30c-29f4ad5d29ce)


# Project Design
This project is strategically crafted to illuminate and delve into the multifaceted features of Fabric within the data world. By thoroughly exploring and highlighting these distinctive attributes, the project seeks to showcase the diverse capabilities and practical use cases that Fabric brings to the forefront. Through an in-depth examination of its features, the aim is to provide a nuanced understanding of how Fabric excels and contributes significantly to the dynamic landscape of the data domain.

![image](https://github.com/AngeloParana/AllAboutMSFabric/assets/116395561/2b070b3a-78d7-4a9f-b9c3-18f277b987a8)

### Datasource
Data is consist of 29 tables in CSV format residing on a [Github repo](https://github.com/AngeloParana/Public/tree/main/AdventureWorksDW2022/CSVs) . It is base on the demo dataset that the Microsoft provided. 
* DatabaseLog
* DimAccount
* DimCurrency
* DimCustomer
* DimDate
* DimDepartmentGroup
* DimEmployee
* DimGeography
* DimOrganization
* DimProduct
* DimProductCategory
* DimProductSubcategory
* DimPromotion
* DimReseller
* DimSalesReason
* DimSalesTerritory
* DimScenario
* FactAdditionalInternationalProductDescription
* FactCallCenter
* FactCurrencyRate
* FactFinance
* FactInternetSales
* FactInternetSalesReason
* FactProductInventory
* FactResellerSales
* FactSalesQuota
* FactSurveyResponse
* NewFactCurrencyRate
* ProspectiveBuyer
