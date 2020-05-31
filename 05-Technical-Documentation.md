## Integromat Scenarios of the Procurement Process of Hazlenut Ltd.

Integromat scenarios serve the purpose of implementing service integration in the procurement of Hazlenut Ltd. 

### Starting the Process through Chatbot Entries
In the first scenario the data collected by the chatbot is added as a new row in the spreadsheet “Basic Data Sheet Dialogflow” after which the procurement process is started by the second scenario.


#### 00_Figure_Dialogflow
 
The POST body sent to Integromat contains the following values:
{<br>
"productName": productName,<br>
"ProductSpecification": ProductSpecification,<br>
"newProduct": newProduct,<br>
"inhouseproduction": inhouseproduction,<br>
"comment": comment,<br>
"testreport": testreport,<br>
"latestarrivaldate": latestarrivaldate,<br>
"productioncw": productioncw,<br>
"plannedLaunch": plannedLaunch,<br>
}<br>


#### 01_Figure_Start_Process
 

Starting the process in Camunda is triggered by the following HTTP Post request.

The body of the HTTP POST Request with exemplary values is:
{
"variables": {"productName" : {"value" : "pipe", "type": "String"},
"ProductSpecification" : {"value" : "100x20x30", "type": "String"},
"newProduct" : {"value" : "Yes", "type": "String"},
"inhouseproduction" : {"value" : "Yes", "type": "String"},
"comment" : {"value" : "urgent", "type": "String"},
"testreport" : {"value" : "freetext", "type": "String"},
"latestarrivaldate" : {"value" : "24.07.2020", "type": "String"},
"productioncw" : {"value" : "29-2020", "type": "String"},
"plannedLaunch" : {"value" : "07.08.2020","type": "String"}
}

### Supplier Quotation Request
This scenario looks for the suppliers offering the previously entered products by accessing the spreadsheet “Supplier Product Information” containing information on suppliers, their products, prices and qualities.

The POST body sent to Integromat to start the supplier quotation contains the following values:

{
"productName": productName,
"ProductSpecification": ProductSpecification,
"latestarrivaldate": latestarrivaldate,
}

#### 02_1_Figure_Supplier_Quotation_Criteria 

Suppliers with a high and medium ranking are selected to be sent a price quotation E-Mail.

#### 02_2_Figure_Supplier_Quotation_Address
 

The supplier E-Mail-address is collected from the tab “Supplier Address Information”.

#### 02_2_Figure_Supplier_Quotation_Mail
 
#### 02_4_Figure_Supplier_Quotation_Form
 

By the automatically generated quotation request E-Mail, suppliers are asked to complete the “Quote Request Answer” form, collecting their price offering as well as the expected delivery dates of components.
Integration Production Preparation
The production timeslot is scheduled in the production department’s calendar by adding the relevant production data to the spreadsheet “Production Preparation” (representing the department’s calendar).

#### 03_Figure_Product_Preparation
 

The POST body sent to Integromat to schedule the production timeslot contains the following values:
{
"material1": material1,
"amountmaterial1": amountmaterial1,
"material2": material2,
"amountmaterial2": amountmaterial2,
"material3": material3,
"amountmaterial3": amountmaterial3,
"material4": material4,
"amountmaterial4": amountmaterial4,
"hours": hours,
"productName": productName,
"ProductSpecification": ProductSpecification,
"plannedLaunch": plannedLaunch,
"productioncw": productioncw
}

### Integration Master Data Spreadsheet

#### 04_Figure_Integration_Master_Data
 

Previously entered data in the spreadsheet “Basic Data Sheet Dialogflow” is inserted into the “Master Data Spreadsheet”, illustratively representing Hazelnut’s SAP.

The POST body sent to Integromat is:
{
"productName": productName,
“PrdouctSpecification”: ProductSpecification,
"plannedLaunch": plannedLaunch,
"newProduct": newProduct,
"inhouseproduction": inhouseproduction,
"articleNumber": articleNumber
}

### Get Data from Quotation Request


#### 07_Figure_Get_Data_Quotation
 
The quotation data received from the contacted suppliers is collected by the spreadsheet “Quote Request Answers” to be processed in Camunda.

An exemplary representation of the collected variables sent to Camunda reads as follows:
{
"priceperUnitCheap":"16",
"minimumQuantityCheap":"10",
"earliestDeliveryCheap":"3 Weeks",
"supplierCheap":"supplier8",
"priceperUnitFast":"16",
"minimumQuantityFast":"10",
"earliestDeliveryFast":"3 Weeks",
"supplierFast":"supplier8"
}

### Place Order at Supplier
#### 08_Figure_Place_Order_Supplier
 

Order data from the selected supplier is collected in the spreadsheet “Quote Request Answer”. The order is sent to the supplier and, simultaneously, the spreadsheet “Master Data Spreadsheet” illustratively representing the company’s SAP is updated with this order data.
An example of the collected order data contains the following, illustrative values:
{
“supplier_selected”:”supplier6”;
“productName”:”valve”,
“ProductSpecification”:”100x20x30”,
“orderQuantity”:”100”
}

### Calculate material cost estimate and sales price

#### 09_Figure_Calculation
 

This scenario fulfills the function of calculating the material cost estimate and the sales price. The relevant data is looked for in the “Master Data Spreadsheet” (representing Hazelnuts’ SAP) and inserted into the “Calculation Spreadsheet”. The calculated values are updated in the “Master Data Sheet” and, simultaneously, sent to Camunda.

The Post request to Camunda contains the following exemplary values:
{
"IndirectMaterialLabourCosts":"2",
"OverheadCostAllocation":"2",
"ProductSelfCost":"14",
"ProfitMargin":"3",
"SalesPrice":"17"
}
