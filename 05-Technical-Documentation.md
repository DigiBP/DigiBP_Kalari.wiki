#### Contents:
[05.1 Dialogflow Description](https://github.com/DigiBP/DigiBP_Kalari/wiki/05-Technical-Documentation#dialogflow-description)

[05.2 Integromat Scenarios of the Procurement Process of Hazlenut Ltd.](https://github.com/DigiBP/DigiBP_Kalari/wiki/05-Technical-Documentation#integromat-scenarios-of-the-procurement-process-of-hazlenut-ltd)

## 05.1 Dialogflow Description

<p align=justify> To trigger the process in the process engine, a person from the R&D department is having a conversation with a Google Dialogflow Chatbot. The chatbot requests various information about the new launch such as the product’s name or additional specifications from the user. Advantages of collecting the data through the chatbot are to make data collection more entertaining, enhance the data completeness and ensure that the process is directly triggered as soon as all data is available. </p>

![Fields for basic data sheet](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/00_Fields_for_basic_data_sheet.png)

<p align=justify> The chatbot’s prototype entails three intents: the Default Fallback Intent, the Default Welcome Intent as well as an intent called Product Specifications. The Default Welcome Intent, furthermore, contains the two follow-up intents “Yes” and “No”. Behind these three intents, the chatbot is made-up of five entities, structuring and standardizing user inputs. The data collected by the chatbot is directly sent to Integromat in order to trigger the process in Camunda.</p>

### Overview of the Intents

#### Default Fallback Intent
<p align=justify> Dialogflow’s default fallback intent was left untouched as, in case of a non-readable user answer, no specific chatbot reply was needed apart from the bot asking for the non-processible information again. </p>

#### Default Welcome Intent
<p align=justify> The default welcome intent was changed as to match the specific requirements of Hazlenut’s initial procurement process. The chatbot introduces itself as “Procuri” and informs the user that he is going to collect the data necessary to subsequently trigger and carry out the initial procurement process. As a very first question, the chatbot inquires whether the product the user is planning to specify is completely new or if it has already been sold by Hazlenut before. This is crucial as the follow-up intent “No” informs the user about the fact that only completely new products are covered by the initial procurement process, directs him to a discussion with their supervisor and terminates the data collection on the spot. In case of users trying to introduce existing sales articles to the initial procurement process, the process is stopped at its very first step of chatbot data collection without any human intervention. Only a “Yes” answer to the first question triggers the intent “Product Specifications”, asking the user for the information necessary to subsequently start the initial procurement process. </p>

#### Product Specifications
<p align=justify> Through this intent, Procuri collects upfront all necessary data to launch the new product. As a conversation overview will be provided below, the technical details behind the intent Product specifications will only be roughly outlined here.
The Parameters ProductionLocation and PackagingParty are quite straight-forward: through an easily understandable question, Procuri promots the user to enter the information outlined in the table below, standardizing user inputs through an entity carrying the same name as the respective parameter.
As its name implies, the parameter ProductName prompts the user to specify the name of their product. As chosen names might be very individual, the prototype exemplarily simplified this parameter by pre-specifying user input’s to pipe, valve, watertap and armature by the eponymous entity. If taken to real-life use, users could be given greater freedom by choosing the system entity “any” for this prompt.
The user’s input to PlannedLaunchDate is steered through the system entity “sys.date”, translating a wide array of potential user answers into the pre-defined date format yyyy-mm-dd and, by doing so, allowing for a later automated processing of the planned launch date.
The entity “any” behind the prompt of ProductSpecification allows the user to freely enter any additional information he already knows about the product.
All of the parameters listed here are mandatory inputs as they are marked as “required” and will be further used in the initial procurement process. As the chatbot, too, is a first prototype version of how it could look like in reality, the parameters, intents and entities could be further complemented by additional information needed by the company under observation. </p>

### Overview of the conversation in Dialogflow
![01 Overview of the conversation in Dialogflow ](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/01_Overview_of_the_conversation_in_Dialogflow.png)

![02 Overview of the conversation in Dialogflow](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/02_Overview_of_the_conversation_in_Dialogflow.png)

-------------------------------------------------------


## 05.2 Integromat Scenarios of the Procurement Process of Hazlenut Ltd.

Integromat scenarios serve the purpose of implementing service integration in the procurement of Hazlenut Ltd. 

### Starting the Process through Chatbot Entries
In the first scenario the data collected by the chatbot is added as a new row in the spreadsheet “Basic Data Sheet Dialogflow” after which the procurement process is started by the second scenario.

##### 00 Figure Dialogflow
![00_Figure_Dialogflow](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/00_Figure_Dialogflow.png)

 
The POST body sent to Integromat contains the following values:
```
{
"productName": productName,
"ProductSpecification": ProductSpecification,
"newProduct": newProduct,
"inhouseproduction": inhouseproduction,
"comment": comment,
"testreport": testreport,
"latestarrivaldate": latestarrivaldate,
"productioncw": productioncw,
"plannedLaunch": plannedLaunch,
}
```
##### 01 Figure Start Process
![01_Figure_Start_Process](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/01_Figure_Start_Process.png)

Starting the process in Camunda is triggered by the following HTTP Post request.

The body of the HTTP POST Request with exemplary values is:
```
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
```
### Supplier Quotation Request
This scenario looks for the suppliers offering the previously entered products by accessing the spreadsheet “Supplier Product Information” containing information on suppliers, their products, prices and qualities.

The POST body sent to Integromat to start the supplier quotation contains the following values:
```
{
"productName": productName,
"ProductSpecification": ProductSpecification,
"latestarrivaldate": latestarrivaldate,
}
```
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

### Integration Production Preparation
The production timeslot is scheduled in the production department’s calendar by adding the relevant production data to the spreadsheet “Production Preparation” (representing the department’s calendar).

##### 03 Figure Product Preparation
![03_Figure_Product_Preparation](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/03_Figure_Product_Preparation.png)
 

The POST body sent to Integromat to schedule the production timeslot contains the following values:
```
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
```
### Integration Master Data Spreadsheet

##### 04 Figure Integration Master Data
![04_Figure_Integration_Master_Data](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/04_Figure_Integration_Master_Data.png)

 

Previously entered data in the spreadsheet “Basic Data Sheet Dialogflow” is inserted into the “Master Data Spreadsheet”, illustratively representing Hazelnut’s SAP.

The POST body sent to Integromat is:
```
{
"productName": productName,
“PrdouctSpecification”: ProductSpecification,
"plannedLaunch": plannedLaunch,
"newProduct": newProduct,
"inhouseproduction": inhouseproduction,
"articleNumber": articleNumber
}
```
### Get Data from Quotation Request

##### 05 Figure Get Data Quotation
![07_Figure_Get_Data_Quotation](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/07_Figure_Get_Data_Quotation.png)
 
The quotation data received from the contacted suppliers is collected by the spreadsheet “Quote Request Answers” to be processed in Camunda.

An exemplary representation of the collected variables sent to Camunda reads as follows:
```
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
```
### Place Order at Supplier

##### 06 Figure Place Order Supplier
![08_Figure_Place_Order_Supplier](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/08_Figure_Place_Order_Supplier.png)
 

Order data from the selected supplier is collected in the spreadsheet “Quote Request Answer”. The order is sent to the supplier and, simultaneously, the spreadsheet “Master Data Spreadsheet” illustratively representing the company’s SAP is updated with this order data.
An example of the collected order data contains the following, illustrative values:
```
{
“supplier_selected”:”supplier6”;
“productName”:”valve”,
“ProductSpecification”:”100x20x30”,
“orderQuantity”:”100”
}
```
### Calculate material cost estimate and sales price

##### 07 Figure Calculation
![09_Figure_Calculation](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/09_Figure_Calculation.png)
 
This scenario fulfills the function of calculating the material cost estimate and the sales price. The relevant data is looked for in the “Master Data Spreadsheet” (representing Hazelnuts’ SAP) and inserted into the “Calculation Spreadsheet”. The calculated values are updated in the “Master Data Sheet” and, simultaneously, sent to Camunda.

The Post request to Camunda contains the following exemplary values:
```
{
"IndirectMaterialLabourCosts":"2",
"OverheadCostAllocation":"2",
"ProductSelfCost":"14",
"ProfitMargin":"3",
"SalesPrice":"17"
}
```

## 05.3 Details of Supplier Selection Process
<p align=justify>
The automated supplier selection was done with a combination of Google Spreadsheet and Integromat. First a supply chain management spreadsheet was created in order to display which supplier offers which product. Then the quality and the price were categorized in a scale from 1-3 where 1 stands for a bad quality and a high price and 3 stands for a very good quality and a very good price. Thus, the highest rating for a supplier would be a 6. As the prices and the quality for different products can differ, the evaluation was done for each product line.
</p>

![Supplier Selection 1](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/Supplier%20Selection%201.png)

<p align=justify>
In Integromat we used search row in order to find all suppliers which offer the product ant then used the function “set up a filter” so that quotation requests are only sent to supplier with a medium or high as a ranking. </p>

![Supplier Selection 2](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/Supplier%20Selection%202.png)

<p align=justify> With the help of the data in the supply chain management system a individualized mail is sent to all valid suppliers. In the mail is a link to the quotation tool (a Google Form) where the suppliers can enter their product offering.</p>

![Supplier Selection 3](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/Supplier%20Selection%203.png)


![Mail Request](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/Supplier%20Selection%205.png)

<p align=justify> After collecting all supplier quotations in the google spreadsheet later the Integromat Webhook is triggered to automatically find the cheapest offer and the offer fastest available. This is done with search row and giving out the row ordered accessing by earliest Delivery or price per unit. </p>

![07_Figure_Get_Data_Quotation](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/07_Figure_Get_Data_Quotation.png)

<p align=justify> After the responsible procurement manager decides from which supplier he/she would like to order a order placement mail is sent. </p>

![Order Placement](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/Supplier%20Selection%204.png)

#### Link to the next section:
[06 Limitations and Outlook](https://github.com/DigiBP/DigiBP_Kalari/wiki/06-Limitations-and-Outlook)