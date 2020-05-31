## Integromat Scenarios of the Procurement Process of Hazlenut Ltd.

Integromat scenarios serve the purpose of implementing service integration in the procurement of Hazlenut Ltd. 

### Starting the Process through Chatbot Entries
In the first scenario the data collected by the chatbot is added as a new row in the spreadsheet “Basic Data Sheet Dialogflow” after which the procurement process is started by the second scenario.

##### 00 Figure Dialogflow
![00_Figure_Dialogflow](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/00_Figure_Dialogflow.png)

 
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

##### 01 Figure Start Process
![01_Figure_Start_Process](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/01_Figure_Start_Process.png)

Starting the process in Camunda is triggered by the following HTTP Post request.

The body of the HTTP POST Request with exemplary values is:

{<br>
"variables": {"productName" : {"value" : "pipe", "type": "String"},<br>
"ProductSpecification" : {"value" : "100x20x30", "type": "String"},<br>
"newProduct" : {"value" : "Yes", "type": "String"},<br>
"inhouseproduction" : {"value" : "Yes", "type": "String"},<br>
"comment" : {"value" : "urgent", "type": "String"},<br>
"testreport" : {"value" : "freetext", "type": "String"},<br>
"latestarrivaldate" : {"value" : "24.07.2020", "type": "String"},<br>
"productioncw" : {"value" : "29-2020", "type": "String"},<br>
"plannedLaunch" : {"value" : "07.08.2020","type": "String"}<br>
}<br>

### Supplier Quotation Request
This scenario looks for the suppliers offering the previously entered products by accessing the spreadsheet “Supplier Product Information” containing information on suppliers, their products, prices and qualities.

The POST body sent to Integromat to start the supplier quotation contains the following values:

{<br>
"productName": productName,<br>
"ProductSpecification": ProductSpecification,<br>
"latestarrivaldate": latestarrivaldate,<br>
}<br>

##### 02.1 Figure Supplier Quotation Criteria 
![02_1_Figure_Supplier_Quotation_Criteria](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/02_1_Figure_Supplier_Quotation_Criteria.png)

Suppliers with a high and medium ranking are selected to be sent a price quotation E-Mail.

##### 02.2 Figure Supplier Quotation Address
![02_2_Figure_Supplier_Quotation_Address](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/02_2_Figure_Supplier_Quotation_Address.png)


The supplier E-Mail-address is collected from the tab “Supplier Address Information”.

##### 02.3 Figure Supplier Quotation Mail
![02_2_Figure_Supplier_Quotation_Mail](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/02_2_Figure_Supplier_Quotation_Mail.png)

##### 02.4 Figure Supplier Quotation Form
![02_4_Figure_Supplier_Quotation_Form](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/02_4_Figure_Supplier_Quotation_Form.png) 

By the automatically generated quotation request E-Mail, suppliers are asked to complete the “Quote Request Answer” form, collecting their price offering as well as the expected delivery dates of components.
Integration Production Preparation
The production timeslot is scheduled in the production department’s calendar by adding the relevant production data to the spreadsheet “Production Preparation” (representing the department’s calendar).

##### 03 Figure Product Preparation
![03_Figure_Product_Preparation](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/03_Figure_Product_Preparation.png)
 

The POST body sent to Integromat to schedule the production timeslot contains the following values:

{<br>
"material1": material1,<br>
"amountmaterial1": amountmaterial1,<br>
"material2": material2,<br>
"amountmaterial2": amountmaterial2,<br>
"material3": material3,<br>
"amountmaterial3": amountmaterial3,<br>
"material4": material4,<br>
"amountmaterial4": amountmaterial4,<br>
"hours": hours,<br>
"productName": productName,<br>
"ProductSpecification": ProductSpecification,<br>
"plannedLaunch": plannedLaunch,<br>
"productioncw": productioncw<br>
}<br>

### Integration Master Data Spreadsheet

##### 04 Figure Integration Master Data
![04_Figure_Integration_Master_Data](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/04_Figure_Integration_Master_Data.png)

 

Previously entered data in the spreadsheet “Basic Data Sheet Dialogflow” is inserted into the “Master Data Spreadsheet”, illustratively representing Hazelnut’s SAP.

The POST body sent to Integromat is:

{<br>
"productName": productName,<br>
“PrdouctSpecification”: ProductSpecification,<br>
"plannedLaunch": plannedLaunch,<br>
"newProduct": newProduct,<br>
"inhouseproduction": inhouseproduction,<br>
"articleNumber": articleNumber<br>
}<br>

### Get Data from Quotation Request

##### 05 Figure Get Data Quotation
![07_Figure_Get_Data_Quotation](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/07_Figure_Get_Data_Quotation.png)
 
The quotation data received from the contacted suppliers is collected by the spreadsheet “Quote Request Answers” to be processed in Camunda.

An exemplary representation of the collected variables sent to Camunda reads as follows:

{<br>
"priceperUnitCheap":"16",<br>
"minimumQuantityCheap":"10",<br>
"earliestDeliveryCheap":"3 Weeks",<br>
"supplierCheap":"supplier8",<br>
"priceperUnitFast":"16",<br>
"minimumQuantityFast":"10",<br>
"earliestDeliveryFast":"3 Weeks",<br>
"supplierFast":"supplier8"<br>
}<br>

### Place Order at Supplier

##### 06 Figure Place Order Supplier
![08_Figure_Place_Order_Supplier](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/08_Figure_Place_Order_Supplier.png)
 

Order data from the selected supplier is collected in the spreadsheet “Quote Request Answer”. The order is sent to the supplier and, simultaneously, the spreadsheet “Master Data Spreadsheet” illustratively representing the company’s SAP is updated with this order data.
An example of the collected order data contains the following, illustrative values:

{<br>
“supplier_selected”:”supplier6”;<br>
“productName”:”valve”,<br>
“ProductSpecification”:”100x20x30”,<br>
“orderQuantity”:”100”<br>
}<br>

### Calculate material cost estimate and sales price

##### 07 Figure Calculation
![09_Figure_Calculation](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/09_Figure_Calculation.png)
 
This scenario fulfills the function of calculating the material cost estimate and the sales price. The relevant data is looked for in the “Master Data Spreadsheet” (representing Hazelnuts’ SAP) and inserted into the “Calculation Spreadsheet”. The calculated values are updated in the “Master Data Sheet” and, simultaneously, sent to Camunda.

The Post request to Camunda contains the following exemplary values:

{<br>
"IndirectMaterialLabourCosts":"2",<br>
"OverheadCostAllocation":"2",<br>
"ProductSelfCost":"14",<br>
"ProfitMargin":"3",<br>
"SalesPrice":"17"<br>
}<br>
